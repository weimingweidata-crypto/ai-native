# 24｜推理成本治理：Model Routing 智能路由、Prefix KV-Cache 与语义缓存实战

> **引导语**：AI 项目从百人内测走向十万用户公测，最先拦路虎往往不是技术做不出来，而是 CFO 看着暴涨的 Token 账单喊停项目。真正优雅的降本，不是一刀切全换廉价烂模型，而是建立“三层漏斗式成本治理体系”。

## 一、大白话切入：为什么你花着旗舰模型的钱，干的却是实习生都能干的活？

排查企业线上 AI 流量日志时，常会发现一个惊人的结构性浪费：
- 大量用户问的是高度重复的高频问题（如“怎么开发票”“密码忘了怎么重置”），系统却每次都老老实实调一遍最贵的旗舰模型从头算一遍；
- 绝大多数请求只是简单的格式提取、情感分类或短文本改写，完全不需要动用顶配深度推理模型；
- 每次调用都带着几千字相同的系统规则和业务手册，却因为组装细节不规范，连一分钱的 Prefix Cache 折扣都没吃到。

**推理成本治理的本质，是把有限的推理预算精准分配给真正需要高智商的难题**：高频重复请求走毫秒级缓存拦截，简单任务分流给轻量小模型，复杂推理才放行给旗舰大模型。

## 二、工业级架构设计：三级漏斗成本优化架构

```mermaid
flowchart LR
    Req["在线业务请求"] --> L1{"L1 语义缓存层<br/>（向量相似度 >= 高阈值 + 租户/版本隔离）"}
    L1 -- 命中 --> FastOut["毫秒级零 Token 成本直出"]
    L1 -- 未命中 --> L2["L2 Model Routing 智能路由器<br/>（轻量分类器 / 规则 / 难度打分）"]
    L2 -- 简单意图/抽取/常规问答 --> Small["轻量高性价比模型<br/>+ Prefix KV-Cache 复用"]
    L2 -- 复杂规划/代码/多跳推理 --> Flagship["旗舰推理模型<br/>+ Prefix KV-Cache 复用"]
    Small --> WriteCache["合规结果回写语义缓存"]
    Flagship --> Out["返回客户端"]
    WriteCache --> Out
```

### 三大降本手段的工程特征与适用边界对比

| 降本手段 | 生效机制 | 对响应延迟的影响 | 最大工程风险与防线 |
| :--- | :--- | :--- | :--- |
| **语义缓存（Semantic Cache）** | 将查询向量化，命中高相似度历史缓存直接返回 | 极大幅降低（毫秒级直出） | **误命中风险**：必须严控相似度阈值、绑定租户/权限/知识库版本号，且禁止缓存含实时状态（如查订单余额）的请求 |
| **Model Routing 智能路由** | 按任务难度动态分配大小模型（甚至先小后大级联） | 简单请求延迟显著降低 | **路由误判风险**：路由器本身必须极快（<30ms），且对低置信度输出支持自动升级（Escalation）到强模型兜底 |
| **Prefix KV-Cache 优化** | 稳定静态前缀 + 共享知识块前置 + 粘性路由 | 显著压低 TTFT 首字延迟 | 前缀任何字符变动即全量失效，必须配合确定性组装与缓存命中率监控 |

## 三、技术底层原理深潜

### 1. Model Routing 的两种核心范式
- **前置意图路由（Pre-Routing）**：在调大模型前，由一个极轻量的本地分类器（如微调的小参数 Encoder 或规则+嵌入聚类）在十几毫秒内判定问题难度，直接把流量分往小模型或旗舰模型。
- **级联升级路由（Cascading / FrugalGPT 范式）**：默认先由低价小模型尝试作答，同时输出置信度或经由轻量校验器（如 Schema 校验、单测验证、Logprob 熵值判断）检查；只有小模型搞不定时，才升级转交旗舰模型重算。在有明确客观校验标准的场景（代码、SQL、格式抽取）里，级联路由性价比极高。

### 2. 语义缓存的“防串味”铁律
很多团队试过语义缓存后觉得“坑太多”，核心原因是直接拿裸文本做全局向量匹配——结果用户 A 问“我的订单到哪了”，命中了用户 B 的缓存回复！
工业级语义缓存的 Key 必须是复合隔离维度：`cache_namespace = f"{tenant_id}:{prompt_version}:{kb_version}:{intent_category}"`，且**只对纯静态公共知识问答、政策咨询、通用文档解释开启缓存**，严禁对个性化实时查询开启缓存。

### 3. Batch API 离线批处理红利
对于不需要实时响应的后台任务（如夜间批量清洗文档、全量历史工单打标、离线 Eval 回归跑分），主流云厂商均提供异步 **Batch API**（通常享显著的价格折扣），将非实时流量全面切入离线批处理，是零精度损失的纯利润优化。

## 四、全真工业级实战案例：带命名空间隔离的语义缓存与级联路由器

```python
from dataclasses import dataclass


@dataclass
class RouteContext:
    tenant_id: str
    prompt_version: str
    kb_version: str
    is_cacheable_intent: bool


class CostAwareOrchestrator:
    def __init__(self, semantic_cache, small_llm, flagship_llm, validator):
        self.cache = semantic_cache
        self.small_llm = small_llm
        self.flagship_llm = flagship_llm
        self.validator = validator

    def handle(self, query: str, ctx: RouteContext) -> dict:
        namespace = f"{ctx.tenant_id}:{ctx.prompt_version}:{ctx.kb_version}"

        # 1. L1 语义缓存：仅对明确允许缓存的静态类意图开启，严格高阈值防误命中
        if ctx.is_cacheable_intent:
            hit = self.cache.lookup(namespace=namespace, query=query, min_similarity=0.95)
            if hit:
                return {"source": "semantic_cache", "answer": hit["answer"]}

        # 2. L2 级联路由：先走低价快模型 + 确定性/置信度校验
        draft = self.small_llm.generate(query)
        if self.validator.is_high_confidence(query, draft):
            if ctx.is_cacheable_intent:
                self.cache.store(namespace=namespace, query=query, answer=draft.text, ttl_sec=3600)
            return {"source": "small_model", "answer": draft.text}

        # 3. 校验未通过，自动升级（Escalation）至旗舰大模型兜底
        final_resp = self.flagship_llm.generate(query)
        if ctx.is_cacheable_intent:
            self.cache.store(namespace=namespace, query=query, answer=final_resp.text, ttl_sec=3600)
        return {"source": "flagship_escalation", "answer": final_resp.text}
```

### 生产避坑 Checklist
- **优化永远先看 Eval 账本**：任何路由降级策略上线前，必须用黄金测试集核对“成本下降曲线 vs 核心准确率变化”，严禁为了省钱把业务转化率打穿。
- **监控升级率（Escalation Rate）**：级联路由里如果小模型频繁校验失败触发旗舰兜底，反而会造成“付两份钱、等双倍时间”，此时应及时调优前置路由阈值。
- **定期压缩冗余输出**：限制无意义的客套开场白与冗长重复总结，因为输出 Token 单价远高于输入 Token，精简输出立竿见影。

## 五、未来展望

随着模型家族内部持续分化出“极速轻量版 / 均衡主力版 / 深度推理版”以及企业自蒸馏专用小模型的普及，**自动化成本感知路由器**将像今天的数据库查询优化器（Query Optimizer）一样成为基础设施标配，在不牺牲用户体验的前提下把单位任务推理成本压到极致。
