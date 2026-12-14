# 14｜Workflow 还是 Autonomous Agent？生产级任务编排架构取舍原则

> **引导语**：把一个原本五步就能走完的报销审批流，强行塞进全自主 ReAct Agent 里，结果每次执行路径都不一样、延迟翻倍还偶尔漏掉风控校验。工业级智能体架构的第一铁律是：能用确定性编排解决的，绝不交给自由循环。

## 一、大白话切入：为什么“全自主智能体”在生产环境里常常最难用？

这两年技术圈热衷于演示“全自主 Agent”：给模型一句模糊目标，挂上十几个工具，让它自己规划、自己调接口、自己反思、直到完成任务。演示视频看着极其酷炫，但真正放到企业核心业务里，架构师很快就会发现不对劲：
- **确定性流程被玩出了随机性**：订单退货明明固定走“核验签收时间 → 判断金额阈值 → 触发退款或人工审核”三步，交给自由 Agent 后，它今天先查物流、明天忘了查金额直接退款、后天又陷入无意义的重复查询；
- **延迟与成本失控**：每多绕一轮 ReAct 思考，就要把整段越来越长的上下文重新 Prefill 一遍，既慢又贵。

Anthropic 在其广受业界认同的《Building Effective Agents》工程指南中一针见血地指出：生产系统必须严格区分 **Workflow（确定性代码编排 + 局部 LLM 节点）** 与 **Autonomous Agent（由模型动态主导控制流）**。

## 二、工业级架构设计：混合编排架构（Deterministic Spine + Agentic Nodes）

真正经得起线上考验的工业级架构，不是在 Workflow 和 Agent 之间二选一，而是采用**“确定性状态机做脊柱 + 局部受控 Agent 做关节”**的混合模式：

```mermaid
flowchart LR
    In["用户请求"] --> Router["L1 确定性意图路由<br/>（分类模型 / 规则引擎）"]
    Router -- 标准化高频流程 --> WF["确定性 Workflow / StateGraph<br/>固定步骤：校验 -> 查库 -> 审批 -> 执行"]
    Router -- 开放式排障/深度调研 --> AG["受控 Autonomous Agent 节点<br/>ReAct 循环 + 最大步数/预算硬熔断"]
    AG --> Policy["确定性策略网关<br/>权限校验 / 敏感操作拦截"]
    WF --> Out["结构化结果与审计日志"]
    Policy --> Out
```

### 主流编排模式工程选型决策表

| 编排模式 | 控制流归属 | 适用场景 | 可控性与成本 |
| :--- | :--- | :--- | :--- |
| **Prompt Chaining（链式流水线）** | 代码完全控制 | 固定多步转换（如文档提取 → 翻译 → 合规检查） | 极高可控、延迟可预测 |
| **Routing + Parallelization（路由与并行）** | 代码控制 | 多意图分流、多维度并行审查（安全/质量/格式同时跑） | 吞吐高、易扩展 |
| **Evaluator-Optimizer（生成与评审循环）** | 代码控制循环上限 | 代码生成 + 单测校验、SQL 生成 + 执行纠错 | 质量显著提升，需设硬步数上限 |
| **Autonomous Agent（自主规划循环）** | 模型动态决定下一步 | 开放式故障排查、复杂跨源调研、难以穷举分支的任务 | 灵活性最高，但必须配沙箱、预算熔断与 HITL |

## 三、技术底层原理深潜

### 1. 复合错误率（Compounding Error）的数学现实
假设单步 LLM 决策正确率是 $p$，在一个完全由模型自由串联的 $k$ 步无校验长链条里，端到端完全正确的概率会按 $p^k$ 指数衰减。如果每一步有 95% 准确率，连走 10 步后整体成功率就只剩约 60%。
**确定性编排的核心数学价值，就是把 $k$ 降到最小，并在关键节点插入确定性代码校验（把局部 $p$ 强制拉回 100%）**，从而打破复合错误率魔咒。

### 2. Multi-Agent 的诱惑与反模式
很多团队一上来就设计五个角色 Agent（产品经理、架构师、开发、测试、审核）互相聊天。生产实践表明，盲目上 Multi-Agent 极易陷入三大反模式：
- **上下文传话失真**：上游 Agent 把原始信息总结一遍传给下游，关键边界条件在两次转述后彻底丢失；
- **Token 指数膨胀**：多个 Agent 互相客套、反复质疑，消耗成倍算力却没有引入任何新的外部信息；
- **责任边界模糊**：只有当**子任务天然需要隔离上下文窗口、不同权限边界或可独立并行执行**（例如同时调研五个互不干扰的子模块）时，拆分 Multi-Agent 才具备真实工程收益。

## 四、全真工业级实战案例：有界混合状态机编排骨架

```python
from dataclasses import dataclass, field
from typing import Literal


@dataclass
class TaskState:
    query: str
    intent: Literal["standard_refund", "complex_investigation", "unknown"] = "unknown"
    step_count: int = 0
    max_steps: int = 5
    tokens_used: int = 0
    token_budget: int = 20000
    findings: list[str] = field(default_factory=list)
    final_result: str | None = None


def run_hybrid_orchestrator(state: TaskState, router, refund_wf, agent_node) -> TaskState:
    # 1. 确定性前置路由：把高频明确需求锁进确定性 Workflow
    state.intent = router.classify(state.query)
    if state.intent == "standard_refund":
        state.final_result = refund_wf.execute_deterministically(state.query)
        return state

    # 2. 开放式复杂问题才进入受控 Agent 循环，并施加步数与 Token 双熔断
    while state.step_count < state.max_steps and state.tokens_used < state.token_budget:
        state.step_count += 1
        step_out = agent_node.step(query=state.query, findings=state.findings)
        state.tokens_used += step_out.tokens_consumed

        if step_out.is_done:
            state.final_result = step_out.answer
            return state
        state.findings.append(step_out.observation)

    # 3. 触及硬熔断上限，触发确定性收口（总结已有线索或转人工）
    state.final_result = agent_node.force_summarize_or_escalate(state.query, state.findings)
    return state
```

### 生产避坑 Checklist
- **先写确定性流程，只在“规则写不尽”的地方开口子给 Agent**：从简单 Workflow 起步，等线上真实 Bad Case 证明静态分支不够用时，再局部升级为 Agent 节点。
- **任何循环必须具备三重熔断**：最大步数上限（`max_steps`）、总 Token/费用上限、以及“连续两次调用完全相同工具与参数”的死循环检测器。
- **工具副作用必须与规划层解耦**：Agent 只负责“提出动作意图”，真正的资金、删改、外发动作必须经过确定性策略层二次校验。

## 五、未来展望

未来两到三年，“Workflow vs Agent”的对立会彻底消融，演进为**弹性自主度架构（Adaptive Autonomy）**：常规成熟路径自动固化为高速、低成本的确定性状态机（甚至沉淀为可复用 Skill），而遇到未知异常分支时无缝切换为高自主推理模式探索解法，并在验证通过后反哺固化为新流程。
