# 26｜垂直领域后训练实战：SFT、DPO 偏好对齐与 GRPO 强化微调原理及落地

> **引导语**：同样是微调模型，为什么有的团队训完只会生硬背模板，而头部 AI 团队训出的小模型却能自主推演复杂业务难题？答案藏在从 SFT（模仿学习）向 DPO（偏好对齐）与 GRPO/RLVR（可验证强化微调）的范式跃迁里。

## 一、大白话切入：三种后训练方式，就像教徒弟的三个境界

如果你想把一个刚毕业的通才培养成垂直领域的专家工程师，大致会经历三个阶段：
1. **SFT（监督微调）＝“照着标准答案抄作业”**：给他看几千份标准解题范例，让他快速掌握你们行业的格式、术语、工具调用套路。见效快，但缺点是容易死记硬背，遇到没见过的变体题就卡壳。
2. **DPO（直接偏好优化）＝“对比好答案和坏答案纠偏”**：把同一个问题下的“优质回答（Chosen）”和“踩坑回答（Rejected，比如爱胡编、太啰嗦、格式错位）”成对摆在一起，让他明确知道边界红线在哪。
3. **GRPO / RLVR（基于可验证奖励的强化微调）＝“只给考题和自动判卷机，自己摸索高分思路”**：只要任务有客观判卷标准（比如生成的 SQL 能不能跑出正确结果、写的代码能不能过单测、抽取的字段符不符合业务校验），模型就能通过反复试错和组内优胜劣汰，自己“悟”出超越人工示范的推理路径。

## 二、工业级架构设计：三阶段后训练演进流水线

```mermaid
flowchart LR
    Base["开源基座模型（如 Qwen / Llama / DeepSeek 系列）"] --> S1["阶段 1: SFT（LoRA / QLoRA / Full）<br/>注入格式规范、领域术语与工具调用冷启动"]
    S1 --> E1{"Eval 评估"}
    E1 --> S2["阶段 2: DPO / ORPO 偏好对齐<br/>压制幻觉、过度拒答与冗余话术"]
    S2 --> S3["阶段 3: GRPO / RLVR 强化微调<br/>针对可客观验证任务（代码/SQL/规则推理）拉升上限"]
    S3 --> Gate["多维防遗忘回归门禁<br/>（领域任务 + 通用推理 + 安全红队）"]
    Gate -- 全部通过 --> Prod["导出合并权重 -> 量化部署上线"]
```

### SFT、DPO 与 GRPO/RLVR 核心技术选型对比

| 维度 | SFT（LoRA / Full） | DPO / ORPO | GRPO / RLVR（强化微调） |
| :--- | :--- | :--- | :--- |
| **所需数据形态** | `(Prompt, 标准答案)` | `(Prompt, 好答案, 差答案)` 成对数据 | 只需 `(Prompt, 自动化验证函数 Verifier)`，无需人工写长思维链 |
| **显存与算力开销** | 低（QLoRA 单卡可起步） | 中（DPO 需参考模型，ORPO 可省去参考模型） | 较高（需在线对每题采样一组多条轨迹并计算组内优势） |
| **核心能力收益** | 极快对齐输出格式、结构化契约与工具调用 | 显著改善语气风格、减少幻觉与边界误杀 | 真正激发复杂多步推理与自我纠错能力，泛化性最强 |
| **最佳适用场景** | 数据抽取、工单分类、冷启动规范对齐 | 客服话术合规、减少编造、偏好打磨 | Text-to-SQL、代码修复、风控规则校验、数学与逻辑推演 |

## 三、技术底层原理深潜

### 1. LoRA 与 QLoRA 为什么能“四两拨千斤”？
全量微调（Full Fine-Tuning）需要更新模型全部几十亿甚至几百亿参数并保存庞大的优化器状态，显存门槛极高。**LoRA（Low-Rank Adaptation）** 冻结原始权重矩阵 $W$，只在旁边并联两个极小的低秩分解矩阵 $A$ 和 $B$（训练时只更新极小比例的增量参数 $\Delta W = B \cdot A$），推理上线时可以把 $\Delta W$ 无损合并回原权重，**零额外推理延迟**。QLoRA 进一步把冻结的基座权重量化为 4-bit（NF4），让中小团队也能在单台多卡服务器上完成领域微调。

### 2. GRPO（Group Relative Policy Optimization）的工程突破
传统强化学习 PPO 除了策略模型外，还得额外训练并常驻一个和策略模型一样大的 Critic（价值网络），显存吃紧且训练极不稳定。
DeepSeek 推动普及的 **GRPO** 直接砍掉了昂贵的 Critic 网络：针对同一个问题 $q$，让当前模型一次采样生成一组 $G$ 条候选回答 $\{o_1, o_2, \dots, o_G\}$，用确定性规则验证器给每条回答算出客观奖励 $r_i$，然后直接用**组内均值和标准差归一化**算出每条轨迹的相对优势：
$$A_i = \frac{r_i - \text{mean}(r_1, \dots, r_G)}{\text{std}(r_1, \dots, r_G) + \epsilon}$$
奖励高于组内平均的推理路径被强化，低于平均的被抑制，同时配以 KL 散度约束防止模型跑偏。这一机制让 **RLVR（可验证奖励强化学习）** 真正走进了普通企业团队的工程视野。

## 四、全真工业级实战案例：面向 SQL/JSON 任务的 GRPO 可验证奖励函数设计

在基于 TRL / veRL / OpenRLHF 落地 GRPO 强化微调时，成败的核心在于**无漏洞的复合奖励函数（防止模型钻空子 Reward Hacking）**：

```python
import json
import re


def compute_verifiable_reward(completion: str, ground_truth: dict, sql_sandbox) -> float:
    """组合格式奖励 + 客观执行正确性奖励，避免稀疏奖励导致训练前期无法收敛。"""
    reward = 0.0

    # 1. 格式合规奖励：引导模型遵循 <think>...</think> + 规范 JSON/SQL 输出结构
    think_match = re.search(r"<think>(.*?)</think>", completion, re.DOTALL)
    if think_match and len(think_match.group(1).strip()) > 10:
        reward += 0.15

    # 提取最终 JSON 负载
    json_match = re.search(r"```json\s*(\{.*?\})\s*```", completion, re.DOTALL)
    if not json_match:
        return reward  # 格式破损直接给低分

    try:
        parsed = json.loads(json_match.group(1))
        reward += 0.15
    except json.JSONDecodeError:
        return reward

    # 2. 客观执行验证奖励（核心信号）：在只读沙箱真实执行 SQL 并比对结果集
    sql = parsed.get("sql", "")
    exec_ok, actual_rows = sql_sandbox.run_readonly(sql)
    if not exec_ok:
        return reward

    reward += 0.20  # 语法与表字段合法可执行
    if actual_rows == ground_truth["expected_rows"]:
        reward += 0.50  # 端到端业务结果完全一致，拿到满分 1.0

    return reward
```

### 生产避坑 Checklist
- **严防 Reward Hacking（奖励黑客行为）**：强化微调极其聪明，如果奖励函数有漏洞（例如只要输出够长就加分、或者没检查 SQL 是否硬编码了常量结果），模型会立刻学会钻空子拿高分却丧失真实泛化能力。
- **先 SFT 冷启动，再上 DPO/GRPO**：直接拿基础模型跑 RL 很容易因为前期格式全错导致全部奖励为 0、梯度消失；先用少量精标 SFT 把格式和基本动作教会，再做 GRPO 效果最稳。
- **监控灾难性遗忘**：每次微调产物上线前，必须在“业务专项集 + 通用基准抽样 + 安全红队集”三个维度同时验收。

## 五、未来展望

未来三到五年，后训练将从算法研究员的专属手艺，下沉为标准化的 **“企业业务自进化流水线”**：只要你把业务的 Eval 断言和沙箱验证器建扎实，夜间离线集群就能自动基于白天沉淀的疑难工单持续运行 RLVR 强化微调，让企业专属模型越跑越准。
