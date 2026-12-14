# 28｜私有化推理引擎调优：vLLM 与 SGLang 核心机制、吞吐压测与参数配置

> **引导语**：把开源模型用默认 HuggingFace `transformers` 跑上线，并发刚到 5 个请求显存就炸了。私有化部署想把昂贵的 GPU 算力榨干，必须吃透 vLLM 与 SGLang 的底层显存调度、连续批处理与压测调优参数。

## 一、大白话切入：为什么直接跑 `model.generate()` 扛不住线上并发？

刚接触私有化部署的工程师常踩同一个坑：本地拿 PyTorch 和 `transformers` 写了个 FastAPI 接口，单人测试挺流畅，结果一上压测，10 个用户同时发问，延迟瞬间飙到几十秒甚至直接 `CUDA Out of Memory`。

原因非常朴素：传统静态批处理（Static Batching）就像“必须等一辆大巴坐满 10 个人才能发车，而且全车人必须等最慢那个写完 2000 字长文的乘客下车，大家才能一起下车”；更糟的是，为了防显存溢出，旧框架会按最大序列长度给每个请求提前划死一大块连续显存，导致大量显存白白闲置浪费。

现代工业级推理引擎 **vLLM** 与 **SGLang** 彻底改写了这套游戏规则：通过**显存分页、连续动态批处理、前缀树共享与分块预填充**，把同一张 GPU 的有效吞吐量拉升数倍甚至一个数量级。

## 二、工业级架构设计：高吞吐私有化推理集群架构

```mermaid
flowchart LR
    GW["AI Gateway<br/>前缀亲和一致性哈希路由"] --> N1["推理节点 A（vLLM / SGLang）<br/>Radix / Prefix Cache 热点区"]
    GW --> N2["推理节点 B（vLLM / SGLang）<br/>Radix / Prefix Cache 热点区"]
    subgraph Engine["单节点推理引擎内部核心"]
        CB["Continuous Batching<br/>迭代级动态插队调度"]
        CP["Chunked Prefill<br/>长输入切块，防止阻塞短输出"]
        KV["PagedAttention / RadixAttention<br/>非连续显存块分页与前缀复用"]
    end
    N1 --- Engine
    Engine --> Metrics["Prometheus /metrics 实时指标<br/>排队数 / KV-Cache 使用率 / TTFT / TPOT"]
```

### vLLM 与 SGLang 核心机制与工程选型对比

| 维度 | vLLM | SGLang |
| :--- | :--- | :--- |
| **核心显存/缓存招牌** | PagedAttention（显存分页）+ Automatic Prefix Caching (APC) | RadixAttention（基数树自动前缀复用，LRU 驱逐） |
| **结构化输出加速** | 支持 Guided Decoding（XGrammar / Outlines） | 原生深度优化受限解码与压缩状态跳跃（Jump-Forward），JSON/正则场景吞吐极亮眼 |
| **多轮/Agent 树状共享** | 支持前缀块哈希复用 | 在多分支 Agent、多轮对话、长公共前缀共享场景下命中率与吞吐优势突出 |
| **生态成熟度与运维** | 社区体量最大、模型首日适配最快、K8s 生态极成熟 | 性能迭代极其激进，在高并发 Agent 与 DeepSeek/Qwen 大规模部署中广泛采用 |

## 三、技术底层原理深潜

### 1. PagedAttention 与 RadixAttention 解决什么问题？
- **PagedAttention（vLLM）**：直接借鉴操作系统的虚拟内存分页思想，把每个请求的 KV-Cache 切成一个个固定大小的物理显存块（Block），不再要求连续分配，按需动态申请、用完即还，几乎彻底消除了显存内部与外部碎片。
- **RadixAttention（SGLang）**：更进一步，请求结束后不立刻销毁 KV-Cache，而是把所有历史 Token 序列的 KV 块组织成一棵**基数树（Radix Tree）**留在显存空闲区，只在显存紧张时按 LRU 淘汰最久未用的叶子节点。只要新请求的前缀和树上某条路径重合，瞬间零计算复用。

### 2. Continuous Batching（连续批处理）与 Chunked Prefill（分块预填充）
- **Continuous Batching**：不再等整批请求全部生成完毕，而是在**每一个 Token 解码步（Iteration）**动态检查：谁刚吐出 `<EOS>` 结束符就立刻腾出槽位，排队队列里的下一个请求马上插队补位。
- **Chunked Prefill**：没有分块预填充时，只要突然进来一个 30,000 Token 的超长文档请求，GPU 就会被它的 Prefill 独占几秒，导致同卡上正在流畅吐字的其他 20 个并发用户集体卡顿（毛刺延迟）。开启 Chunked Prefill 后，超长输入被切成小块（如每次 2048 Token）与 Decode 请求穿插调度，极大平滑了 P99 延迟。

## 四、全真工业级实战案例：生产级启动参数调优与压测要点

### 1. vLLM 生产级推荐启动配置示例（以 32B 模型双卡部署为例）
```bash
vllm serve /models/Qwen-32B-Instruct-FP8 \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 32768 \
  --enable-prefix-caching \
  --enable-chunked-prefill \
  --max-num-batched-tokens 8192 \
  --max-num-seqs 128 \
  --port 8000
```

### 2. SGLang 生产级推荐启动配置示例
```bash
python3 -m sglang.launch_server \
  --model-path /models/Qwen-32B-Instruct-FP8 \
  --tp 2 \
  --mem-fraction-static 0.88 \
  --context-length 32768 \
  --chunked-prefill-size 8192 \
  --port 8000
```

### 关键调优与压测监控清单（生产避坑 Checklist）
- **不要无脑把 `--max-model-len` 拉满到 128K**：如果业务 99% 的请求都在 16K 以内，把最大上下文设到 128K 会导致引擎预留过多调度缓冲、降低最大并发槽位。按业务 P99.9 输入+输出长度留适当余量即可。
- **压测必须模拟真实输入/输出分布**：不要拿“你好”这种 5 字短输入去测吞吐，必须按真实业务日志分布（例如平均输入 4000 Token、输出 500 Token、并发阶梯 10/30/60/100）观测 **TTFT P95、TPOT P95 与系统总 Output Tokens/s** 的拐点。
- **死盯 `kv_cache_usage_perc` 和 `num_requests_waiting` 指标**：一旦显存 KV 占用率长期超过 85% 且出现请求抢占重算（Preemption），说明单卡并发已达物理极限，必须触发 K8s 水平扩容或调整限流阈值。

## 五、未来展望

私有化推理引擎正在从“单机多卡调优”全面迈向**分布式集群级推理操作系统**：跨节点 KV-Cache 池化（如 Mooncake / LMCache）、前缀感知全局负载均衡以及对 MoE 稀疏专家模型的细粒度并行调度，将让企业私有集群的算力利用率逼近头部公有云厂商的水平。
