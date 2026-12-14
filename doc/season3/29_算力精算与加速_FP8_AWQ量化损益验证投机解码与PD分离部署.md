# 29｜算力精算与加速：FP8/AWQ 量化损益验证、投机解码与 PD 分离部署

> **引导语**：GPU 算力是私有化 AI 项目最沉重的固定成本。同样一套硬件，粗放部署只能扛 20 并发、首字卡顿；吃透显存精算公式、量化无损验证、投机解码与 PD 分离后，才能真正把每一张显卡的 ROI 算明白、榨干。

## 一、大白话切入：为什么同样的显卡，别人能跑 3 倍吞吐还不掉智商？

很多团队采购 GPU 时只看一个朴素问题：“70B 模型 BF16 占 140GB 显存，那买两张 80GB 显卡总够了吧？”结果一跑上线，刚进来十个长对话请求就疯狂 OOM——因为他们忘了给 **KV-Cache、激活值与并行通信缓冲** 留显存。

另一个常见痛点是延迟与吞吐互相打架：客服高峰期并发一上来，长文本输入的 Prefill 阶段把短文本生成的 Decode 阶段死死堵住，大家一起卡顿；而低峰期想把单个用户的吐字速度提上去，又卡死在显存带宽物理上限上。

解决这三座大山的工业级三板斧，就是：**显存精算 + 低损量化（FP8/AWQ）、无损提速的投机解码（Speculative Decoding）、以及打破相互干扰的 PD 分离架构（Prefill-Decode Disaggregation）。**

## 二、工业级架构设计：PD 分离集群与投机解码协同架构

```mermaid
flowchart LR
    Req["推理请求"] --> Sched["PD 调度网关"]
    Sched --> PrefillPool["Prefill 专用集群（计算密集型优化）<br/>专注高算力吞吐，极速算出初始 KV-Cache"]
    PrefillPool -->|"RDMA / NVLink / 高速网络<br/>零拷贝传输 KV-Cache"| DecodePool["Decode 专用集群（显存带宽密集型优化）<br/>高并发稳定吐字 + 投机解码加速"]
    DecodePool --> Out["低抖动流式返回（稳控 TTFT 与 TPOT）"]
```

### 主流量化方案工程选型与损益对比

| 量化格式 | 位宽 | 显存压缩率（相对 BF16） | 硬件要求与精度特征 | 生产推荐场景 |
| :--- | :--- | :--- | :--- | :--- |
| **FP8 (W8A8)** | 8-bit 浮点 | 约减半 | 需 Hopper/Ada/Blackwell 等原生 FP8 Tensor Core（如 H100/H20/L40S），精度几乎无损且算力翻倍 | 拥有新一代 GPU 集群时的**首选工业默认格式** |
| **AWQ / GPTQ (W4A16)** | 4-bit 权重 | 约压缩至 1/4 | 兼容 A100 等旧架构卡；激活值保持 FP16，对低并发访存密集的 Decode 阶段提速显著 | 显存吃紧、单卡跑 32B/70B 模型、中小并发场景 |
| **INT8 (SmoothQuant)** | 8-bit 整数 | 约减半 | 适合无原生 FP8 硬件的 A100/国产算力卡，需离线校准激活异常值 | 存量旧卡集群降本扩容 |

## 三、技术底层原理深潜

### 1. 架构师必背的 GPU 显存占用精算公式
规划算力前，单卡/多卡总显存需求由三部分构成：
$$\text{VRAM}_{\text{total}} \approx \text{Weight\_Size} + \text{KV\_Cache\_Size} + \text{Runtime\_Overhead}$$
- **权重显存**：参数量 $P$（十亿）× 单参数字节数（BF16 乘 2GB，FP8 乘 1GB，INT4 乘 0.5GB）。例如 32B 模型 FP8 权重约占 32GB。
- **KV-Cache 显存**：与并发数、平均序列长度、层数、KV 注意力头数（GQA 分组查询注意力已大幅压缩此项）及 KV 精度成正比。**开启 FP8 KV-Cache** 还能在权重之外再把并发容量翻倍。
- **运行时开销**：通常预留 10%–15% 给 PyTorch/CUDA Graph 与临时激活值。

### 2. 投机解码（Speculative Decoding）为什么能“数学严格无损”提速？
前面讲过 Decode 阶段是访存密集型——GPU 把几十 GB 权重搬进计算核心只为了算 1 个 Token，极其浪费；实际上同时验证 5 个候选 Token 的耗时和算 1 个几乎一样！
**投机解码（含 Draft Model、Medusa、Eagle 等路线）** 的精妙之处在于：**先让一个极小的草稿模型（或模型内置的轻量预测头）飞快猜出接下来的 4–6 个 Token，再让主大模型一次前向并行验算这几个 Token**。只要前几个猜对了就直接全部采纳，在第一个猜错的位置按严格拒绝采样修正——最终输出的概率分布与主大模型逐字生成**在数学上完全等价（零精度损失）**，特别适合代码补全、JSON 固定结构与长文档编辑场景。

### 3. PD 分离（Prefill/Decode Disaggregation）的本质
Prefill 吃算力、Decode 吃显存带宽，两者混部在同一张卡上必然互相拖累。大规模生产集群将算力池拆分为 **Prefill 池**（小批量、低并发、全速吃满计算核心压低 TTFT）与 **Decode 池**（大批量、高并发、稳态控制 TPOT），通过高速互联将计算好的 KV-Cache 移交过去，实现 TTFT 与 TPOT 两个 SLA 指标的独立弹性伸缩。

## 四、全真工业级实战案例：量化模型上线前的“精度损益验证”脚本思路

绝不要盲信网上说“某某量化无损”，上线前必须在**自己业务的黄金测试集**上做 BF16 基线 vs 量化版的端到端对照验证：

```python
def run_quantization_regression_gate(
    golden_cases: list[dict],
    baseline_client,
    quantized_client,
    evaluator,
    max_allowed_drop: float = 0.015,
) -> dict:
    """量化模型准入门禁：严格校验业务关键指标下降幅度不超过容忍红线。"""
    base_scores, quant_scores = [], []
    for case in golden_cases:
        b_out = baseline_client.generate(case["prompt"], temperature=0.0)
        q_out = quantized_client.generate(case["prompt"], temperature=0.0)
        base_scores.append(evaluator.score(case, b_out))
        quant_scores.append(evaluator.score(case, q_out))

    base_avg = sum(base_scores) / len(base_scores)
    quant_avg = sum(quant_scores) / len(quant_scores)
    drop = base_avg - quant_avg

    return {
        "baseline_score": round(base_avg, 4),
        "quantized_score": round(quant_avg, 4),
        "accuracy_drop": round(drop, 4),
        "gate_passed": drop <= max_allowed_drop,
    }
```

### 生产避坑 Checklist
- **4-bit 量化务必专项测试“复杂 JSON Schema 与工具调用”**：低位宽量化在普通聊天上看不出差距，但在长上下文多工具参数抽取与精细数学计算上最先露馅。
- **中小规模团队不必过早强上 PD 分离**：PD 分离需要高速节点互联（RDMA/InfiniBand）和复杂调度运维；日请求量不大时，单机 vLLM/SGLang 开启 `Chunked Prefill + Prefix Caching` 性价比最高。
- **高并发满载时慎用投机解码**：当 GPU 已经因为超高并发进入计算饱和状态时，投机解码额外的验证计算反而可能拖慢总吞吐，它最适合**中低并发、追求极致单用户吐字速度**的场景。

## 五、未来展望

硬件与算法正在双向奔赴：原生支持 FP4/FP8 超低精度矩阵运算的新一代算力芯片、与推理引擎原生融合的 Eagle/MTP（多 Token 预测）原生投机头，以及云原生自动 PD 弹性调度，将把私有化大模型推理推入“像部署普通无状态微服务一样廉价且丝滑”的新阶段。
