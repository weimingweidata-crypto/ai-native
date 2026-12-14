# 11｜召回与精排调优：Contextual Retrieval、多路混合检索与 Rerank 实测

> **引导语**：文档解析干净了，为什么搜出来的 Top-5 依然答非所问？关键在于传统切块割裂了上下文、单路检索存在先天盲区。本文拆解 Contextual Retrieval、多路混合融合（RRF）与 Cross-Encoder 精排的完整调优方法论。

## 一、大白话切入：一段脱离背景的切片，谁也看不懂

假设公司季度财报里有一段话被单独切成了 Chunk：“该季度核心业务营收同比实现了显著跃升，毛利率也同步改善。”

问题来了：如果用户问“XX 公司 2026 年 Q2 云计算板块的营收表现如何？”，这段切片里既没有公司名，也没有“2026 年 Q2”，更没有“云计算”三个字！无论是 BM25 关键词检索还是稠密向量检索，都很难把它和用户问题匹配起来。

这就是 RAG 召回环节最隐蔽的痛点——**切块本身破坏了文档的全局指代与语境**。要让召回率真正跨过生产及格线，必须打出一套组合拳：**入库时做上下文增强（Contextual Retrieval）+ 检索时做多路混合（BM25 + Dense）+ 末尾用 Cross-Encoder 精排把关。**

## 二、工业级架构设计：上下文增强 + 混合召回 + 两阶段重排漏斗

```mermaid
flowchart LR
    subgraph Ingest["离线增强入库"]
        Full["完整文档 + 当前切片"] --> CtxLLM["轻量模型生成 50–100 字语境头<br/>（含文档归属/时间/主体）"]
        CtxLLM --> Enriched["语境头 + 原切片文本"]
        Enriched --> Dual["双路建索引<br/>Contextual BM25 + Contextual Embedding"]
    end
    subgraph Query["在线两阶段漏斗"]
        UQ["用户查询"] --> R1["BM25 召回 Top-50"]
        UQ --> R2["Dense 向量召回 Top-50"]
        R1 --> RRF["RRF 倒数排名融合 -> Top-30"]
        R2 --> RRF
        RRF --> Rerank["Cross-Encoder 精排 -> Top-5"]
    end
    Dual -.-> R1
    Dual -.-> R2
```

### 各召回与重排组件优劣对照

| 组件 | 核心能力 | 计算延迟 | 适用角色 |
| :--- | :--- | :--- | :--- |
| **BM25 / 稀疏检索** | 精确字面、专有名词、错误码、型号硬匹配 | 极低（毫秒级） | 第一阶段广度召回 |
| **Bi-Encoder 稠密向量** | 同义改写、跨语言、口语化语义理解 | 低（ANN 索引毫秒级） | 第一阶段语义召回 |
| **Contextual Retrieval** | 为每个孤立切片补齐文档级主体、时间与章节背景 | 离线一次性开销（可复用 Prompt Cache） | 根治切块语义孤岛 |
| **Cross-Encoder Rerank** | 将 Query 与候选文档拼在一起做全注意力交叉打分 | 中等（几十至百毫秒，仅跑 Top-30） | 第二阶段高精度排序把关 |

## 三、技术底层原理深潜

### 1. Contextual Retrieval 如何低成本落地？
Anthropic 公开的 Contextual Retrieval 实测表明，在建索引前把整篇文档与单个切片一起喂给轻量模型，生成简短的语境前缀拼接到切片开头，再同时做 BM25 和向量索引，结合 Rerank 可大幅压低检索失败率。关键工程技巧在于**利用 Prefix Caching**：同一篇文档切出 100 个切片时，完整文档作为固定前缀只需 Prefill 一次，后续 99 个切片全部命中前缀缓存，离线构建成本极低。

### 2. RRF（Reciprocal Rank Fusion）为什么比直接加权分数更稳？
BM25 的相关性得分没有固定上界（可能是 18.5），而余弦相似度落在 `[-1, 1]` 之间，两者的分数分布完全不同，直接做 `0.5 * bm25 + 0.5 * dense` 极难调参且换个数据集就失效。
**RRF 抛弃了不可比的原始分数，只看各路召回的排名位置**：
$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)}$$
其中平滑常数 $k$ 通常取 60。只要一段文本在 BM25 和向量两路里排名都靠前，就会自然浮到顶部；即便只在其中一路排第 1，也能稳进精排候选池。

### 3. Bi-Encoder 与 Cross-Encoder 的精度代差
- **Bi-Encoder（双塔向量）**：Query 和文档各自独立编码成一个向量，两者在编码阶段“互不见面”，不可避免地丢失细粒度词间交互信息。
- **Cross-Encoder（精排模型）**：把 `[CLS] Query [SEP] Document [SEP]` 拼接送入 Transformer，让 Query 的每一个词和文档的每一个词做完整的交叉注意力计算，因此排序精度远高于双塔——代价是无法离线预计算，所以工业界一律采用**“双塔/BM25 粗召回 + Cross-Encoder 精排”**的漏斗架构。

## 四、全真工业级实战案例：RRF 融合与精排漏斗实现

```python
from collections import defaultdict


def reciprocal_rank_fusion(
    ranked_lists: list[list[str]],
    weights: list[float] | None = None,
    k: int = 60,
    top_n: int = 30,
) -> list[tuple[str, float]]:
    """多路召回结果 RRF 融合，避免不同量纲分数直接相加失真。"""
    if weights is None:
        weights = [1.0] * len(ranked_lists)

    scores: dict[str, float] = defaultdict(float)
    for docs, w in zip(ranked_lists, weights):
        for rank, doc_id in enumerate(docs, start=1):
            scores[doc_id] += w / (k + rank)

    fused = sorted(scores.items(), key=lambda item: item[1], reverse=True)
    return fused[:top_n]


def build_contextual_prefix_prompt(full_doc: str, chunk_text: str) -> list[dict]:
    """利用前缀缓存：full_doc 放前部静态消息，chunk_text 放尾部动态消息。"""
    return [
        {
            "role": "system",
            "content": "你是企业知识库索引助手。请根据完整文档，为给定切片生成一段不超过80字的精简背景说明，明确主体、时间、章节归属，不要复述切片原文。",
        },
        {
            "role": "user",
            "content": f"<document>\n{full_doc}\n</document>",
        },
        {
            "role": "user",
            "content": f"<chunk>\n{chunk_text}\n</chunk>\n请输出该切片的精简语境说明：",
        },
    ]
```

### 生产避坑 Checklist
- **切块重叠（Overlap）不要设过大**：在引入 Contextual Retrieval 和父子索引后，过大的 Overlap 只会制造大量重复召回挤占 Top-K 名额，保持 5%–10% 或按段落边界切分即可。
- **精排候选数量控制在 20–40 条**：送 200 条进 Cross-Encoder 会直接把在线延迟拉爆，且边际收益极低。
- **中文场景优先做专业词典分词**：如果业务包含大量设备型号、缩写词或中文行业黑话，BM25 索引层（如 Elasticsearch/OpenSearch）必须配置自定义词典，否则默认分词会把关键专有名词切碎。

## 五、未来展望

检索技术正在从固定静态管道走向**统一多向量与自适应检索**：一方面，基于 Late Interaction（如 ColBERT）和原生多模态检索的硬件加速让高精度细粒度匹配延迟不断逼近传统向量库；另一方面，轻量级专用 Reranker 正在进化为支持指令跟随（Instruction-Following Reranker），能够根据“优先最新政策”或“只看故障排查步骤”等业务意图动态调整排序偏好。
