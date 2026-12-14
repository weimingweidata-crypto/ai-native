# 17｜长任务可靠性设计：Durable Execution 断点续跑与 HITL 审批

> **引导语**：一个跨系统执行十分钟的复杂 Agent 任务，跑到第八分钟时因为容器重启或等待人工审批超时直接前功尽弃，重跑一次又把前面已经扣过款的接口重复调了一遍。解决长任务可靠性，靠的不是大号 `try-catch`，而是 Durable Execution（持久化执行）。

## 一、大白话切入：为什么长链路 Agent 不能只跑在普通内存进程里？

写简单聊天机器人时，一次 HTTP 请求三秒内结束，进程崩了让用户点个重试就行。但工业级 Agent 接手的往往是长周期业务任务：比如“分析一份百页投标文件 → 交叉核对 ERP 库存与报价 → 等待财务主管审批特批折扣 → 生成正式合同并推送签署”。

这类任务有三个致命特征：
1. **跨度极长**：可能跨越几分钟、几小时甚至等待人工审批三天；
2. **充满外部副作用**：中间调用了扣款、建单、发邮件等真实业务接口；
3. **基础设施随时会重启**：K8s Pod 滚动发版、抢占式节点回收、下游模型限流超时每天都在发生。

如果把整个 Agent 状态只存在内存变量里，进程一重启全部进度清零；如果粗暴重跑，还会引发严重的**重复下单/重复扣款**事故。**Durable Execution + Human-in-the-Loop（HITL）审批中断恢复机制**，正是让长任务“睡三天不丢状态、崩十次不重做副作用”的工业解药。

## 二、工业级架构设计：持久化状态机 + 异步审批挂起架构

```mermaid
flowchart TB
    Start["触发长任务（唯一 workflow_id）"] --> S1["Step 1: 检索与方案生成（Activity）"]
    S1 --> CP1[("持久化 Checkpoint<br/>保存完整状态与输出快照")]
    CP1 --> Risk{"高危动作策略判定<br/>（资金/删改/外发）"}
    Risk -- 低风险 --> S2["Step 2: 带幂等键执行业务动作"]
    Risk -- 高风险 --> Suspend["挂起执行（释放全部计算资源）<br/>发送交互式审批卡片（飞书/企微/Web）"]
    Suspend -. 等待数分钟至数天 .-> Signal["人工审批 Signal 回调<br/>批准 / 修改参数 / 拒绝"]
    Signal -- 批准或修改 --> S2
    Signal -- 拒绝 --> Comp["执行补偿逻辑并安全收口"]
    S2 --> CP2[("持久化最终 Checkpoint")]
```

### 长任务持久化方案选型对比

| 方案 | 代表技术 | 核心优势 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **原生事件溯源工作流引擎** | Temporal / Restate | 工业级确定性重放（Event Sourcing）、超长休眠（数月零内存占用）、原生重试与 Saga 补偿 | 金融、交易、供应链、强一致性企业级长任务 Agent |
| **AI 图状态机持久化** | LangGraph Checkpointer (Postgres/Redis) | 与 LLM 消息历史、Tool Call 状态天然契合，原生支持 `interrupt()` 挂起与 Time-Travel 调试 | 多轮交互式 Agent、研发/客服审批流 |
| **自研数据库状态表 + MQ** | MySQL 状态机 + Kafka | 零新中间件引入成本，传统 Java/Go 团队最熟悉 | 步骤相对固定、分支较少的存量业务改造 |

## 三、技术底层原理深潜

### 1. 确定性重放（Deterministic Replay）与副作用隔离
以 Temporal 为代表的 Durable Execution 引擎，其底层核心在于严格区分两类代码：
- **编排逻辑（Workflow）**：必须是确定性的，严禁直接发网络请求或读随机时间；
- **外部交互（Activity）**：所有调 LLM、查数据库、发 HTTP 的非确定性动作都封装为独立 Activity。每完成一个 Activity，引擎把结果持久化进事件历史日志（Event History）。

哪怕执行到第 8 步时机器突然断电，新拉起的 Worker 只需重放事件日志：前 7 步直接从日志读取历史结果瞬间跳过，**绝不重复调用大模型或扣款接口**，精准从第 8 步接着往下跑。

### 2. Human-in-the-Loop（HITL）的本质是“状态冻结与信号唤醒”
工业级人工审批绝不是开个线程 `sleep` 死等回调，而是**零资源占用的持久化挂起**：
- 当 Agent 准备调用高危工具（如退款、修改线上配置、群发客户邮件）时，状态机立即落盘当前快照并进入 `WAITING_FOR_APPROVAL` 状态，彻底释放进程与内存；
- 审批人在卡片上点击“批准”、“驳回”或**直接修改 Agent 拟定的参数**后，系统通过外部 Signal 唤醒对应 `workflow_id`，将人工修正后的状态注入下一步继续执行。

### 3. Time-Travel（时光倒流）调试价值
因为每一步都有持久化 Checkpoint，当线上某个复杂 Agent 在第 6 步走偏时，工程师可以直接拉取第 5 步的快照到本地复现、修改 Prompt 或工具逻辑后从第 5 步重放，不必把前 4 步昂贵的推理和外部调用重跑一遍。

## 四、全真工业级实战案例：带断点续跑与 HITL 挂起的持久化执行骨架

```python
from enum import Enum
from pydantic import BaseModel


class RunStatus(str, Enum):
    RUNNING = "running"
    WAITING_APPROVAL = "waiting_approval"
    COMPLETED = "completed"
    REJECTED = "rejected"


class AgentCheckpoint(BaseModel):
    run_id: str
    step_index: int
    status: RunStatus
    planned_action: dict | None = None
    idempotency_key: str
    history: list[dict]


def resume_or_start_task(run_id: str, store, planner, notifier, executor, approval_payload: dict | None = None):
    cp = store.load_checkpoint(run_id)

    # 1. 处理人工审批回调唤醒
    if cp.status == RunStatus.WAITING_APPROVAL:
        if not approval_payload:
            return {"status": "still_waiting"}
        if not approval_payload.get("approved"):
            cp.status = RunStatus.REJECTED
            store.save_checkpoint(cp)
            return {"status": "rejected_by_human"}
        # 支持人工在审批时微调执行参数（如调低退款金额）
        if "edited_action" in approval_payload:
            cp.planned_action = approval_payload["edited_action"]
        cp.status = RunStatus.RUNNING
        store.save_checkpoint(cp)

    # 2. 若尚未规划动作，先执行规划并落盘（防止崩溃重算 LLM）
    if cp.step_index == 0:
        cp.planned_action = planner.plan_next_action(cp.history)
        cp.step_index = 1
        if cp.planned_action.get("risk_level") == "high":
            cp.status = RunStatus.WAITING_APPROVAL
            store.save_checkpoint(cp)
            notifier.send_approval_card(run_id=run_id, action=cp.planned_action)
            return {"status": "suspended_for_human_approval"}
        store.save_checkpoint(cp)

    # 3. 执行真实业务动作：强制透传确定性幂等键，防止网络超时重试导致重复扣款
    result = executor.execute_with_idempotency(
        action=cp.planned_action,
        idempotency_key=cp.idempotency_key,
    )
    cp.status = RunStatus.COMPLETED
    cp.step_index = 2
    store.save_checkpoint(cp)
    return {"status": "completed", "result": result}
```

### 生产避坑 Checklist
- **高危审批必须设置过期超时策略（TTL）**：如果审批人三天没点，任务不能永远僵尸挂起，应自动触发催办或超时安全取消。
- **幂等键必须由业务唯一标识派生**：例如 `f"{run_id}:step_{step_index}"`，绝不能在重试循环里每次重新生成随机 `uuid4()`。
- **序列化快照注意 Schema 向前兼容**：长任务可能休眠几天，期间代码发版了，Checkpoint 结构必须保留版本号并做好反序列化兼容。

## 五、未来展望

当企业 Agent 从几秒钟的问答走向跨天、跨周的端到端业务托管（如持续跟踪一场供应链异常处理或一次软件迭代发布），**Durable Execution 引擎将成为 Agent 运行时的标准内核**——如同今天关系型数据库之于交易系统一样不可或缺。
