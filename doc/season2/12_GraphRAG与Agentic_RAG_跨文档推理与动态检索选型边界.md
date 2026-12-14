# 12｜GraphRAG 与 Agentic RAG：跨文档推理与动态检索选型边界

> **引导语**：混合检索和 Rerank 已经做到极致，为什么问“这五十份合同里哪些供应商存在关联风险”依然答不上来？因为常规 RAG 只擅长局部定位，跨文档全局推理与多跳追问需要 GraphRAG 与 Agentic RAG 接棒。

## 一、大白话切入：为什么“翻书找一页”解决不了“总结整座图书馆”？

常规 RAG 的工作方式，本质上是“带着关键词去翻书的索引页，找到最像的 5 页撕下来交给模型”。面对单点事实问题（“A 产品的保修期是多久”），这套打法又快又准。

但业务方很快会提出两类让常规 RAG 束手无策的问题：
1. **全局归纳与多跳关系问题**：例如“汇总今年所有项目复盘报告中反复出现的三大共性架构风险”，或者“查一下和供应商甲共享同一个法人或关键上游的下游项目有哪些”。答案分散在几十篇文档里，Top-5 切片连冰山一角都拼不齐。
2. **模糊多步追问问题**：用户问“为什么上周华东区订单转化突然掉了？”，系统需要先查上周活动变更记录、再查网关故障公告、再比对客服工单高频词——单次静态检索根本不可能一步命中全部线索。

**GraphRAG 解决的是“跨文档实体关联与全局结构化归纳”，而 Agentic RAG 解决的是“动态规划检索路径与自我校验追问”。**

## 二、工业级架构设计：按查询复杂度分层的路由式 RAG 架构

在生产环境切忌“全量无脑上 GraphRAG”（离线建图 Token 账单会让你怀疑人生）。工业级架构一定是**按意图分级路由**，把不同检索范式用在最划算的场景上：

```mermaid
flowchart TB
    Q["用户提问"] --> Router["查询意图与复杂度路由器"]
    Router -- 单点事实/条款查询 --> Hybrid["L1: Hybrid RAG + Rerank<br/>毫秒~秒级直出，成本最低"]
    Router -- 多跳实体关系/全局归纳 --> Graph["L2: LazyGraphRAG / LightRAG<br/>实体子图遍历 + 社区摘要"]
    Router -- 开放式排障/多源对比 --> Agentic["L3: Agentic RAG 循环<br/>规划子查询 -> 多工具检索 -> 充分性自检"]
    Agentic -- 证据不足且未超步数 --> Agentic
    Hybrid --> Synth["证据融合与溯源生成"]
    Graph --> Synth
    Agentic --> Synth
```

### 三种 RAG 范式核心工程权衡对比

| 维度 | Hybrid RAG + Rerank | GraphRAG / LazyGraphRAG | Agentic RAG |
| :--- | :--- | :--- | :--- |
| **擅长题型** | 局部事实问答、制度查询、精确参数查找 | 跨文档实体多跳推理、全局主题归纳 | 复杂排障、多源交叉验证、模糊意图澄清 |
| **离线索引成本** | 低（解析 + Embedding） | 传统 GraphRAG 极高；LazyGraphRAG/LightRAG 显著降低 | 低（复用现有检索接口与数据库工具） |
| **在线响应延迟** | 低（1–3 秒） | 中（需图遍历或社区聚合） | 高（多轮 LLM 决策 + 多次检索，5–15 秒） |
| **核心风险** | 跨文档全局视野盲区 | 实体抽取噪声、同名实体消歧难、图谱增量更新复杂 | 陷入检索死循环、Token 成本不可控 |

## 三、技术底层原理深潜

### 1. 从重型 GraphRAG 到 LazyGraphRAG / LightRAG 的演进
微软初代 GraphRAG 在离线阶段用大模型遍历全部文本抽取实体和关系，再做 Leiden 社区发现并逐层预生成社区摘要——效果惊艳，但面对百万级文档库时，离线建图成本和更新延迟极高。
2025–2026 年的工业界演进（如 Microsoft **LazyGraphRAG** 与 **LightRAG / KET-RAG**）抓住了核心优化点：**推迟昂贵的摘要生成，用轻量 NLP/图结构做廉价索引，只在在线查询命中的局部子图和相关社区上按需触发大模型归纳**，从而把建图成本压降到可控区间。

### 2. Agentic RAG 的核心闭环：Corrective & Iterative Retrieval
Agentic RAG 不是简单把检索封装成一个 Tool 丢给 Agent 就完事，而是建立**“检索 → 相关性评估（Grader）→ 缺口识别 → 改写再检索”**的受控闭环：
- 当第一轮检索回来的片段经评估无法完整覆盖问题子项时，触发 Query Decomposition（拆分子问题）或切换数据源（比如从文档库切去查结构化 SQL）；
- 必须强制设定最大迭代轮次（通常 2–3 轮）与单次检索 Token 预算上限，防止模型为了追求完美证据无限循环检索。

## 四、全真工业级实战案例：带迭代预算的 Agentic RAG 核心控制器

```python
from pydantic import BaseModel, Field


class EvidenceGrade(BaseModel):
    is_sufficient: bool = Field(description="当前证据是否已足够完整、无歧义地回答用户问题")
    missing_aspects: list[str] = Field(default_factory=list, description="若不足，列出缺失的具体信息维度")
    next_search_queries: list[str] = Field(default_factory=list, description="针对缺失维度的下一轮精准检索词")


def run_agentic_rag(user_query: str, hybrid_retriever, graph_retriever, llm, max_hops: int = 3) -> dict:
    collected_evidence: list[dict] = []
    seen_ids: set[str] = set()
    pending_queries = [user_query]

    for hop in range(max_hops):
        # 1. 执行本轮检索（首轮走 Hybrid，后续若涉及实体关联可并行补查图谱）
        for q in pending_queries[:2]:
            hits = hybrid_retriever.search(q, top_k=5)
            if hop >= 1:
                hits.extend(graph_retriever.search_subgraph(q, top_k=3))
            for h in hits:
                if h["id"] not in seen_ids:
                    seen_ids.add(h["id"])
                    collected_evidence.append(h)

        # 2. 证据充分性自检（Corrective Grader）
        grade: EvidenceGrade = llm.evaluate_evidence(
            query=user_query,
            evidence=collected_evidence,
            schema=EvidenceGrade,
        )
        if grade.is_sufficient or not grade.next_search_queries:
            break
        pending_queries = grade.next_search_queries

    return llm.synthesize_with_citations(query=user_query, evidence=collected_evidence)
```

### 生产避坑 Checklist
- **不要为了炫技全库建 GraphRAG**：先梳理业务高频问题，如果 80% 都是单点条款查询，把 Hybrid RAG + Contextual Retrieval 做透性价比远高于建图谱。
- **做好实体消歧规范**：企业里同一个系统常有简称、英文代号、历史旧名，建图谱前必须挂接一份企业标准术语别名表，否则图谱会分裂成无数孤岛节点。
- **Agentic RAG 必须暴露中间进度**：多跳检索耗时较长，前端应通过流式事件实时展示“正在查阅故障公告 → 正在比对发布记录”，避免用户误以为系统卡死。

## 五、未来展望

未来的企业知识系统不会再纠结“选向量库还是选图数据库”，而是走向**多模态统一检索原语 + 轻量图索引 + 智能体动态编排**的融合形态：日常高频查询走低延迟静态快路径，复杂分析任务自动升级为多源迭代推理，在成本、速度与推理深度之间实现全自动平衡。
