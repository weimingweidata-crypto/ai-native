# 16｜Agent 记忆系统工程：上下文压缩、长期记忆分层与冲突遗忘机制

> **引导语**：没有记忆的 Agent 每次对话都像“失忆的实习生”，但把所有历史聊天记录一股脑塞进向量库，又会让 Agent 记住过期的偏好和自相矛盾的事实。本文拆解工业级分层记忆架构、双时态对账与遗忘机制。

## 一、大白话切入：为什么“把聊天记录全存向量库”不是真正的记忆？

很多团队给 Agent 做长期记忆的第一版方案极其简单：把用户以前说过的每一句话都做 Embedding 存进向量库，下次对话时搜 Top-5 塞进 Prompt。

运行不到一个月，各种离谱现象就出现了：
- 用户三个月前说“我正在出差住上海”，上周已经回了北京，结果每次问推荐餐厅，向量库依然把三个月前那句高相似度的“住上海”召回出来；
- 用户的临时吐槽（“今天接口老超时烦死了”）和长期硬偏好（“所有代码回复请默认用 Java 21”）混在一起，噪音把真正有用的画像彻底淹没；
- 一段耗时两小时的复杂排障任务，上下文窗口越滚越大，模型逐渐忘掉最开始的约束条件。

**真正的记忆工程，不是无限囤积原始日志，而是模仿人类认知系统，建立“短期工作记忆压缩 + 长期分层记忆抽取 + 事实冲突覆盖与时间衰减”的动态生命周期。**

## 二、工业级架构设计：四层认知记忆与异步对账架构

```mermaid
flowchart TB
    Conv["实时对话与工具轨迹"] --> WM["1. 短期工作记忆（Working Memory）<br/>滑动窗口 + 结构化摘要 Compaction"]
    Conv -. 异步后台管线 .-> Ext["记忆抽取与分类器"]
    Ext --> Sem["2. 语义记忆（Semantic Memory）<br/>用户画像 / 偏好 / 客观事实（支持版本覆盖）"]
    Ext --> Epi["3. 情景记忆（Episodic Memory）<br/>历史关键事件 / 排障经历（带时间戳衰减）"]
    Ext --> Proc["4. 程序性记忆（Procedural Memory）<br/>沉淀出的可复用 SOP / Skill / 避坑规则"]
    Sem --> Recon["冲突消解与遗忘引擎<br/>ADD / UPDATE / DELETE / NOOP"]
    Epi --> Recon
    Recon --> Store["结构化图/表 + 向量混合存储"]
    Store -. 按需精准召回 .-> WM
```

### 三类长期记忆的存储与治理差异

| 记忆类型 | 典型内容示例 | 生命周期与更新策略 | 最佳存储形态 |
| :--- | :--- | :--- | :--- |
| **语义记忆（Semantic）** | “用户偏好 Java 21”“当前常驻北京”“负责车联网 TSP 项目” | 强一致性覆盖（新事实直接取代旧事实，保留变更时间线） | 结构化 KV/图谱 + 向量索引 |
| **情景记忆（Episodic）** | “11 月 20 日排查过一次网关 OOM，原因是缓存未设上限” | 只追加，随时间推移按衰减因子降低默认召回权重 | 时序元数据 + 向量检索 |
| **程序性记忆（Procedural）** | “查询该司账单表时必须关联 `tenant_id` 并排除测试账号” | 经人工或 Eval 验证后固化为稳定规则/Skill，显式版本管理 | 版本化 Markdown / Prompt Registry |

## 三、技术底层原理深潜

### 1. 记忆写入的“四态对账机制”
工业级记忆引擎（如 Mem0、Letta/MemGPT 与双时态知识图谱 Graphiti 的核心思路）绝不直接盲目 `INSERT` 新记忆，而是在异步抽取阶段先检索已有相关记忆，再由模型执行四态对账决策：
- **ADD**：全新有效信息，写入记忆库；
- **UPDATE**：与旧记忆同主题但信息演进（如“常驻上海 → 常驻北京”），覆盖现行值并将旧记录标记为历史失效（`valid_to = now`），实现**双时态（Bi-temporal）可追溯**；
- **DELETE**：用户明确要求遗忘或撤回的信息，物理/逻辑删除；
- **NOOP**：寒暄、一次性临时状态或重复信息，直接丢弃不污染记忆库。

### 2. 检索时的复合打分：相关性 × 时效性 × 重要度
只按余弦相似度召回记忆会导致陈年旧事反复霸榜。成熟记忆检索采用复合加权公式：
$$\text{Score}(m) = \alpha \cdot \text{Sim}(q, m) + \beta \cdot e^{-\lambda \cdot \Delta t} + \gamma \cdot \text{Importance}(m)$$
其中 $e^{-\lambda \cdot \Delta t}$ 对情景记忆施加指数时间衰减，而对高重要度的核心偏好赋予更高基础权重。

### 3. 短期工作记忆的结构化 Compaction
当单次长会话逼近上下文预算红线时，系统触发结构化压缩：保留系统契约、保留最近 N 轮完整原文、把更早的对话与工具输出提炼为结构化状态对象（已确认结论、已生成的产物路径、待办项），做到“瘦身不丢魂”。

## 四、全真工业级实战案例：双时态记忆对账管线

```python
from datetime import datetime, timezone
from typing import Literal
from pydantic import BaseModel, Field


class MemoryOp(BaseModel):
    op: Literal["ADD", "UPDATE", "DELETE", "NOOP"]
    target_memory_id: str | None = Field(default=None, description="UPDATE 或 DELETE 时必填已有记忆 ID")
    memory_type: Literal["semantic", "episodic", "procedural"] = "semantic"
    content: str = Field(default="", description="规范化后的精炼记忆陈述")
    reason: str = Field(description="执行该对账动作的简短依据")


def reconcile_memories_async(
    user_id: str,
    recent_dialogue: str,
    memory_store,
    llm,
) -> list[str]:
    # 1. 先检索该用户可能冲突或相关的现有记忆（最多取 8 条避免噪声）
    existing = memory_store.search_active(user_id=user_id, query=recent_dialogue, top_k=8)

    # 2. 让模型对比“现有记忆”与“本轮新对话”，输出严格的对账操作指令
    ops: list[MemoryOp] = llm.extract_memory_ops(
        existing_memories=existing,
        dialogue=recent_dialogue,
        schema=list[MemoryOp],
    )

    now = datetime.now(timezone.utc).isoformat()
    applied = []
    for item in ops:
        if item.op == "ADD":
            memory_store.insert(user_id=user_id, mtype=item.memory_type, content=item.content, valid_from=now)
            applied.append(f"ADD:{item.content[:20]}")
        elif item.op == "UPDATE" and item.target_memory_id:
            # 双时态更新：把旧记忆标记失效时间，再写入新事实，避免新旧冲突并存
            memory_store.invalidate(item.target_memory_id, valid_to=now)
            memory_store.insert(user_id=user_id, mtype=item.memory_type, content=item.content, valid_from=now)
            applied.append(f"UPDATE:{item.target_memory_id}")
        elif item.op == "DELETE" and item.target_memory_id:
            memory_store.delete(item.target_memory_id)
            applied.append(f"DELETE:{item.target_memory_id}")
    return applied
```

### 生产避坑 Checklist
- **记忆抽取必须异步执行**：绝不要阻塞在用户主对话响应链路里做记忆抽取与对账，应投递到后台队列异步落库。
- **严禁默认把敏感隐私写入长期记忆**：密码、临时验证码、未授权的医疗/金融隐私必须在抽取前经过 PII 过滤。
- **给用户提供“记忆透明与一键遗忘”入口**：既符合数据合规要求，也是解决模型记错偏好的最快兜底手段。

## 五、未来展望

记忆系统正在成为 AI 应用最难被竞争对手抄走的“个人与企业护城河”。未来三到五年，随着程序性记忆（Procedural Memory）与自动 Skill 沉淀成熟，企业级 Agent 将不仅记住“你是谁”，还能从每一次人工纠偏中自动提炼出可验证的组织经验，越用越懂业务、越用越稳定。
