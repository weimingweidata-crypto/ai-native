# 22｜【阶段实战】基于 OpenTelemetry 的 AI 全链路可观测平台（脚手架 v1.0）

> **引导语**：线上用户投诉“回答又慢又胡说”，你翻遍业务日志却只看到一行 `HTTP 200 OK`——不知道当时搜出哪几段知识、模型调了几次工具、每步花了多少毫秒和 Token。本篇带你给脚手架装上“黑匣子”，完成 v1.0 里程碑。

## 一、大白话切入：为什么传统 APM 监控搞不定 AI 应用排障？

在传统微服务世界里，接口慢了看一眼 SkyWalking 或 Jaeger 链路瀑布图，立刻就能定位到是哪条 MySQL 慢查询拖垮了响应。

但到了 AI 应用里，传统 APM 瞬间变“瞎”了：它只能告诉你“调用外部 LLM 接口耗时 6.4 秒”，却完全看不见这 6.4 秒背后的真相——
- 到底是因为前端没命中 Prefix Cache 导致 Prefill 耗了 4 秒，还是 Agent 在内部偷偷重试了三次工具？
- 回答出现幻觉，是 RAG 检索没召回正确文档，还是精排把正确文档挤出去了，亦或是某次 Prompt 热更新改坏了约束？
- 这个月账单飙升，到底是哪条业务线、哪个租户的哪几个长会话把预算吃干的？

**可观测性是 1 → 2 阶段的收官基石**：只有把每一次检索、重排、推理、工具调用和评估分数全部纳入标准化的 **OpenTelemetry GenAI 链路追踪体系**，你的 AI 系统才算真正告别黑盒盲飞。

## 二、工业级架构设计：OpenTelemetry GenAI 标准化可观测架构

```mermaid
flowchart LR
    subgraph App["AI 业务底座脚手架 v1.0"]
        S0["Root Span: ai.workflow.run"]
        S1["Child Span: rag.retrieve / rerank"]
        S2["Child Span: gen_ai.chat（LLM 推理）"]
        S3["Child Span: gen_ai.execute_tool"]
        S0 --> S1
        S0 --> S2
        S0 --> S3
    end
    App -->|"OTLP 异步批量上报<br/>（零阻塞主链路 + PII 脱敏）"| Coll["OpenTelemetry Collector"]
    Coll --> Trace["LLMOps 链路平台<br/>（Langfuse / Arize Phoenix）"]
    Coll --> Metric["指标与告警大盘<br/>（Prometheus / Grafana）"]
    Trace -. 线上 Bad Case 一键回流 .-> Eval["Golden Dataset 回归评测集"]
```

### 生产级 AI 可观测必须采集的四大核心维度

| 监控维度 | 核心指标 / 属性（对齐 OTel GenAI 规范） | 解决的核心工程问题 |
| :--- | :--- | :--- |
| **延迟拆解** | `TTFT`、`TTFVT`、`TPOT`、RAG 检索耗时、各 Tool 耗时 | 精准定位“用户感觉慢”到底卡在检索、思考链还是外部接口 |
| **成本与缓存** | `gen_ai.usage.input_tokens`、`output_tokens`、`cached_tokens`、`reasoning_tokens` | 按租户、业务线与 Prompt 版本实时分摊 FinOps 账单，监控缓存命中率 |
| **内容与版本血缘** | `prompt_id`、`prompt_version`、`gen_ai.request.model`、脱敏后的输入输出与召回文档 ID | 复现任意线上幻觉现场，精确追溯是数据、检索还是模型变更导致 |
| **质量与业务反馈** | 契约自愈重试次数、拒答率、人工接管率、在线抽样 Judge 分数、用户点赞/点踩 | 第一时间捕捉“接口 200 但回答质量静默滑坡”的软故障 |

## 三、技术底层原理深潜

### 1. 为什么必须坚持 OpenTelemetry GenAI 语义规范？
市面上的 LLMOps 平台层出不穷（Langfuse、Arize Phoenix、Datadog LLM Observability 等）。如果在业务代码里深度耦合某一家厂商的私有 SDK，未来切换监控后端或对接公司现有可观测中台会极其痛苦。
基于 **OpenTelemetry GenAI Semantic Conventions**（标准 `gen_ai.*` 属性命名）埋点，并通过 OTLP 协议统一发往 Collector，可以实现**“业务零锁定、后端随心切”**，并且天然把 AI 推理 Span 与下游 Java/Go 微服务 Trace 串在同一条 `trace_id` 瀑布图里。

### 2. 旁路异步上报与敏感内容脱敏
一条包含完整上下文与检索切片的 Trace 体积可能高达数十 KB。工业级上报必须遵循两条原则：
- **全异步批处理（BatchSpanProcessor）**：埋点采集绝不能阻塞主请求链路，Collector 故障时宁可丢弃部分 Trace 也绝不影响业务正常响应；
- **采集侧 PII 脱敏与采样分层**：默认对所有请求上报元数据指标（延迟、Token、状态码、版本号），对完整 Prompt/Completion 正文可按配置执行手机号/身份证正则脱敏，高并发场景下采用“100% 采集异常与低分请求 + 按比例采样正常请求”的尾部采样策略。

## 四、全真工业级实战案例：OTel GenAI 埋点装饰器核心实现（脚手架 v1.0）

```python
import time
from contextlib import contextmanager
from opentelemetry import trace

tracer = trace.get_tracer("ai.native.scaffold", "1.0.0")


@contextmanager
def trace_llm_call(
    system: str,
    model: str,
    prompt_id: str,
    prompt_version: str,
    tenant_id: str,
):
    """对齐 OpenTelemetry GenAI 规范的轻量追踪上下文管理器。"""
    t0 = time.perf_counter()
    with tracer.start_as_current_span(f"gen_ai.chat {model}") as span:
        span.set_attribute("gen_ai.system", system)
        span.set_attribute("gen_ai.request.model", model)
        span.set_attribute("app.prompt.id", prompt_id)
        span.set_attribute("app.prompt.version", prompt_version)
        span.set_attribute("app.tenant.id", tenant_id)

        metrics = {}
        try:
            yield metrics
            # 在调用结束后写入实际消耗的 Token、缓存命中与首字延迟
            span.set_attribute("gen_ai.usage.input_tokens", metrics.get("input_tokens", 0))
            span.set_attribute("gen_ai.usage.output_tokens", metrics.get("output_tokens", 0))
            span.set_attribute("gen_ai.usage.cached_tokens", metrics.get("cached_tokens", 0))
            span.set_attribute("gen_ai.response.finish_reason", metrics.get("finish_reason", "unknown"))
            span.set_attribute("app.latency.ttft_ms", metrics.get("ttft_ms", -1))
        except Exception as exc:
            span.record_exception(exc)
            span.set_attribute("error", True)
            raise
        finally:
            span.set_attribute("app.latency.total_ms", round((time.perf_counter() - t0) * 1000, 2))
```

### 生产避坑 Checklist
- **打通前端“点踩/转人工”事件与后端 `trace_id` 关联**：前端每次展示 AI 回复时携带对应 `trace_id`，用户一点踩，后台直接把该条完整 Trace 推入 Bad Case 待审核队列，无缝喂给 Golden Dataset。
- **监控“缓存命中率骤降”告警**：很多时候研发无意间在前缀塞了个动态字段导致账单暴涨，给 `cached_tokens / input_tokens` 配一条突降告警，能第一时间止损。
- **不要把未脱敏的客户机密原文发往外部公有云监控平台**：涉及金融、政企与隐私数据时，优先私有化部署 Langfuse / Phoenix + 自建 ClickHouse/Postgres 存储。

## 五、未来展望

至此，我们的开源脚手架已完成 **v1.0 里程碑**（具备了 0→1 契约底座 + 1→2 企业级 RAG、Agent 编排、Eval 门禁与 OTel 全链路可观测）。未来可观测平台将不再只是“被动看日志的仪表盘”，而是与在线评估、自动提示词优化和数据飞轮打通的**自愈控制中枢**。下一季，我们将正式迈入 **2 → N 规模化深水区**，攻克高并发网关、极致降本、私有化推理加速与安全合规防线。
