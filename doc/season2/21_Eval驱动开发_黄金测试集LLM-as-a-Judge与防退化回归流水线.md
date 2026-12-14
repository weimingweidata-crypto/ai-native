# 21｜Eval 驱动开发：构建黄金测试集、LLM-as-a-Judge 与防退化回归流水线

> **引导语**：改了两行提示词，肉眼试了五个问题觉得不错就敢发版，结果第二天把线上三个老场景改崩——这种“玄学开发（Vibe Checking）”是 AI 项目最大的质量黑洞。没有自动化 Eval 门禁，就谈不上工业级 AI 工程。

## 一、大白话切入：为什么大模型开发比传统软件更需要“自动化测试”？

在传统后端开发里，写完一段核心计费逻辑如果不写单元测试、不跑 CI 流水线就直接上线，研发主管绝对会把你的 PR 打回来。但奇怪的是，很多人一做 AI 应用，立刻把几十年的软件工程常识全扔了：改 Prompt 凭感觉、换模型看运气、调 RAG 参数靠玄学。

原因在于大模型的输出是非确定性的自然语言，没法简单用 `assert response == "标准答案"` 来判断对错。于是团队干脆放弃量化测试，陷入“按下葫芦浮起瓢”的死循环——每修一个线上 Bad Case，都不知道悄悄破坏了多少原本正常的存量场景。

**Eval-Driven Development（评估驱动开发）的核心思想很简单：先建黄金测试集与自动化裁判，再动 Prompt、检索或模型，每次变更像跑单元测试一样过 CI 回归门禁。**

## 二、工业级架构设计：三层评估金字塔与防退化 CI/CD 流水线

```mermaid
flowchart TB
    PR["Prompt / 模型 / RAG / Tool 变更 PR"] --> Runner["批量评测执行器<br/>（针对 Golden Dataset 并行回放）"]
    Runner --> L1["L1 确定性代码断言（毫秒级 / 零成本）<br/>JSON Schema / 必填字段 / 禁词 / 工具名与参数"]
    L1 --> L2["L2 LLM-as-a-Judge 自动化裁判<br/>按细粒度 Rubric 评分（忠实度/相关性/推理严谨度）"]
    L2 --> Gate{"回归门禁判定<br/>关键指标不得低于基线"}
    Gate -- 退化拦截 --> Block["阻断合并并输出退化样本 Diff 报告"]
    Gate -- 达标放行 --> Deploy["灰度发布 + 线上抽样监控"]
    Deploy -. 线上 Bad Case 采集 .-> Human["L3 人工标注与 Judge 一致性校准<br/>（定期补充进 Golden Dataset）"]
    Human -.-> Runner
```

### 三层评估手段的工程分工对比

| 评估层级 | 评判方式 | 成本与速度 | 最佳适用维度 |
| :--- | :--- | :--- | :--- |
| **L1 确定性断言** | 正则、Schema、SQL 可执行性、引用编号校验、工具调用轨迹匹配 | 极快、零模型成本 | 结构合法性、硬安全红线、精确数值与工具选择 |
| **L2 LLM-as-a-Judge** | 强模型依据明确评分细则（Rubric）对输出做二元/分级判定 | 中等（可批量离线跑） | 语义忠实度（有无幻觉）、回答完整度、语气规范 |
| **L3 人工专家校准** | 领域专家盲评抽检 + 线上 Bad Case 复盘 | 高、低频 | 构建黄金基准、校准 L2 裁判一致性（Cohen's Kappa） |

## 三、技术底层原理深潜

### 1. 如何构建高价值的 Golden Dataset（黄金测试集）？
不要一开始就空想造一万条假数据。工业级黄金测试集讲究**“小而痛、持续生长”**：
- **冷启动阶段（50–100 条）**：覆盖核心主干场景、边界模糊场景、无答案拒答场景以及安全对抗注入样本；
- **演进阶段（Bad Case 驱动飞轮）**：线上每出现一次用户点踩、人工接管或故障复盘，**必须把该真实样本脱敏后沉淀为一条永久回归用例**，确保同一个坑绝不踩第二次。

### 2. 消除 LLM-as-a-Judge 的三大系统偏置
直接让模型给回答打 1–10 分，结果往往极不稳定，且存在三类典型偏置：
- **长度偏置（Verbosity Bias）**：裁判模型天然偏爱写得长、条理看起来花哨但其实废话连篇的回答；
- **位置偏置（Position Bias）**：做 A/B 成对对比时，模型倾向于判排在前面的选项胜出；
- **自我偏爱（Self-Preference）**：用同一家族模型给自己打分往往偏松。

**工业级纠偏铁律**：
1. 尽量把模糊的“1–10 分打分”改为**可核查的二元检查项（Pass/Fail Rubric）**（例如“是否包含无依据编造的金额？是/否”）；
2. 成对比较时执行**位置互换双跑**，只有两次判定一致才计分；
3. 定期抽样与人类专家标注计算 **Cohen's Kappa 一致性系数**，只有裁判与人类高度一致时，才配作为自动化 CI 门禁。

## 四、全真工业级实战案例：双层 Eval 回归门禁核心代码

```python
from pydantic import BaseModel, Field


class JudgeVerdict(BaseModel):
    reasoning: str = Field(description="先逐条对照参考依据分析是否存在编造或遗漏")
    has_hallucination: bool = Field(description="回答中是否包含参考证据未支撑的编造事实")
    answers_user_question: bool = Field(description="是否准确直接回应了用户核心诉求")


def evaluate_case(case: dict, actual_output: dict, judge_llm) -> dict:
    # 1. L1 确定性硬断言：工具调用、必填引用格式等直接代码核验
    if case.get("expect_refusal") and not actual_output.get("is_refusal"):
        return {"case_id": case["id"], "passed": False, "reason": "L1失败：无依据问题未触发强制拒答"}

    if case.get("expected_tool") and actual_output.get("called_tool") != case["expected_tool"]:
        return {"case_id": case["id"], "passed": False, "reason": "L1失败：工具路由选择错误"}

    # 2. L2 LLM-as-a-Judge 二元维度核验（拒绝模糊 1-10 分制）
    verdict: JudgeVerdict = judge_llm.judge(
        question=case["query"],
        evidence=case["reference_evidence"],
        candidate_answer=actual_output["answer"],
        schema=JudgeVerdict,
    )
    passed = (not verdict.has_hallucination) and verdict.answers_user_question
    return {
        "case_id": case["id"],
        "passed": passed,
        "reason": "PASS" if passed else f"L2失败：{verdict.reasoning}",
    }
```

### 生产避坑 Checklist
- **区分“单次波动”与“真实退化”**：对非零温度的生成任务，CI 门禁可将关键用例运行多次取多数结果，或将评估阶段温度固定为 `0`。
- **把 Agent 轨迹（Trajectory）纳入评测**：不能只看最终答案对了没，还要评估中间是否绕了十步弯路、有没有调用冗余或越权工具。
- **绝不用训练集里的示例当测试集**：Few-Shot 提示词里放过的样本必须与黄金测试集严格隔离，防止虚高假象。

## 五、未来展望

在未来的 AI-Native 工程体系里，**高质量的业务 Eval 数据集本身就是企业最值钱的数字资产**——它不仅能在平时守住上线质量底线，还能在底层新模型发布时帮你半小时内算清“换新模型到底值不值”，更能直接化身为强化微调（RLVR/GRPO）的奖励函数，驱动系统持续自我进化。
