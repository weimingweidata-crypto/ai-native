# 23｜AI Gateway 网关设计：多模型统一抽象、租户限流配额与多供应商容灾

> **引导语**：业务团队各自申请密钥直连五家大模型厂商，出了限流报错无处兜底、月底根本分不清谁烧了多少账单。跨过 2 → N 的第一道坎，就是把所有模型流量统一收口到工业级 AI Gateway。

## 一、大白话切入：为什么微服务需要 API Gateway，AI 系统更需要 AI Gateway？

当公司里只有一个 AI 项目时，研发直接把供应商密钥写进配置文件发请求，看起来最省事。但只要扩展到五个业务线、对接四家国内外模型商，混乱立刻爆发：
- 某家商业模型突发区域性抖动或触发 RPM/TPM 限流，业务侧毫无兜底能力，线上直接大面积报错；
- 市场部做活动跑了一个批量生成脚本，把全公司共用的主账号额度瞬间打满，顺手把核心客服接口拖垮；
- 每家厂商的流式 SSE 格式、工具调用字段、计费单价各不相同，业务代码里塞满了一堆 `if provider == ...` 的胶水逻辑。

**AI Gateway 就是大模型时代的流量调度与治理中枢**：对外提供一套统一的 OpenAI 兼容协议，对内承接多供应商容灾、Token 级精细限流、多租户成本分摊（FinOps）与全局安全审计。

## 二、工业级架构设计：企业级 AI Gateway 控制面与数据面分离架构

```mermaid
flowchart LR
    Apps["多业务线应用（客服/研发/BI/IoT）"] --> Auth["1. 虚拟密钥鉴权与租户识别<br/>（Virtual API Key / 隐藏真实供应商 Key）"]
    Auth --> Quota["2. 令牌桶双维限流与预算门禁<br/>RPM（请求/分）+ TPM（Token/分）+ 月度美元配额"]
    Quota --> Router["3. 多供应商智能容灾路由<br/>主备 Fallback / 权重负载均衡 / 熔断隔离"]
    Router --> P1["云端商业模型 A（主）"]
    Router --> P2["云端商业模型 B（备）"]
    Router --> P3["私有化 vLLM/SGLang 集群"]
    Router -. 异步旁路 .-> FinOps["FinOps 计费账本 & OTel 观测大盘"]
```

### 主流开源与自研 AI Gateway 选型对比

| 方案 | 代表产品 | 核心优势 | 适用阶段 |
| :--- | :--- | :--- | :--- |
| **Python 生态代理网关** | LiteLLM Proxy | 适配上百种模型协议最快、内置虚拟 Key 与预算管理、社区活跃 | 中小规模快速落地、快速验证多模型路由 |
| **云原生高性能网关** | Envoy AI Gateway / Higress / Kong AI | C++/Rust/Go 底层极低转发延迟、原生融入 K8s Ingress 与服务网格 | 高并发大规模生产集群、对 P99 延迟极度敏感 |
| **商业托管网关** | Portkey / Cloudflare AI Gateway | 开箱即用的全球边缘节点、缓存、护栏与可视化账单 | 追求零运维、跨国低延迟接入的团队 |

## 三、技术底层原理深潜

### 1. 为什么传统 QPS 限流管不住大模型？
传统网关按“每秒请求数（QPS）”限流，但大模型请求的算力开销极度不均：一条 50 Token 的闲聊和一条 30,000 Token 的长文档总结，在 QPS 上都只算 1 次，但对算力和账单的冲击相差数百倍。
因此 AI Gateway 必须实现**“预扣 + 事后校准”的 TPM（Tokens Per Minute）令牌桶算法**：请求到达时先按输入 Token 数加预估输出数预扣配额；待流式响应结束拿到 `usage.total_tokens` 真实值后，立即把多扣的退回或补扣差额。

### 2. 虚拟密钥（Virtual Key）与凭据零暴露
业务服务永远不直接持有真实的供应商 API Key，而是向 AI Gateway 申请带明确权限范围的 Virtual Key（绑定所属部门、允许调用的模型白名单、每分钟 TPM 上限和每月费用硬顶）。一旦某个业务脚本失控或密钥意外泄露，平台侧一键吊销或自动触发配额熔断，绝不影响其他核心业务线。

### 3. 流式响应（SSE）下的无缝容灾边界
如果主供应商在**首字吐出之前**返回 429/502 或首包超时，AI Gateway 可以在客户端完全无感知的情况下，毫秒级自动切换到同级别备选模型重放请求；但一旦已经向客户端吐出了部分正文字符后再发生断流，则不能静默切换模型续写，必须显式返回可恢复错误码交由前端决定重绘。

## 四、全真工业级实战案例：TPM 预扣限流与主备容灾路由核心逻辑

```python
import time
from dataclasses import dataclass


@dataclass
class TenantQuota:
    tenant_id: str
    tpm_limit: int
    monthly_budget_usd: float
    spent_usd: float = 0.0


class GatewayRouter:
    def __init__(self, redis_client, providers: dict):
        self.redis = redis_client
        self.providers = providers

    def check_and_reserve_tpm(self, tenant: TenantQuota, estimated_tokens: int) -> bool:
        if tenant.spent_usd >= tenant.monthly_budget_usd:
            return False
        bucket_key = f"ai_gw:tpm:{tenant.tenant_id}:{int(time.time() // 60)}"
        current = self.redis.incrby(bucket_key, estimated_tokens)
        if current == estimated_tokens:
            self.redis.expire(bucket_key, 65)
        return current <= tenant.tpm_limit

    def dispatch_with_fallback(self, payload: dict, route_chain: list[dict]) -> dict:
        last_err = None
        for target in route_chain:
            provider = self.providers[target["provider"]]
            try:
                resp = provider.invoke(
                    model=target["model"],
                    messages=payload["messages"],
                    timeout=target.get("timeout_s", 15.0),
                )
                return {"route_used": f"{target['provider']}:{target['model']}", "response": resp}
            except Exception as err:
                last_err = err
                # 仅在首包前失败触发自动 Fallback，防止半截文本拼接污染
                continue
        raise RuntimeError(f"所有主备模型通道均不可用: {last_err}")
```

### 生产避坑 Checklist
- **跨供应商 Fallback 必须保证“能力对等”**：不要把需要严格 JSON Schema 或复杂 Tool Calling 的业务，降级到一个不支持受限解码的廉价旧模型上。
- **网关自身必须极简无状态**：尽量避免在网关转发层做重型同步数据库写入，计费与日志一律走异步队列落盘。
- **把厂商单价表配置化**：大模型价格调整频繁，成本核算模块必须支持按生效时间戳动态维护各模型输入/输出/缓存单价。

## 五、未来展望

未来的 AI Gateway 将从单纯的“协议代理与限流器”演进为企业的**智能算力调度平面**：向上承接统一安全策略与 FinOps 预算，向下实时感知各云端模型拥堵度、私有化 GPU 队列深度与 Prefix Cache 分布，在毫秒级完成全局最优推理路由。
