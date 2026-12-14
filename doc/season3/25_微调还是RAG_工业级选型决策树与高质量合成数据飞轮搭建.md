# 25｜微调还是 RAG？工业级选型决策树与高质量合成数据飞轮搭建

> **引导语**：业务效果不够理想，团队一拍脑袋就想租卡微调大模型——结果花了十几万算力费，模型依然记不住上周刚改的新规，还把原本好好的通用推理能力训傻了。本文给出工业级选型决策树与高质量数据飞轮搭建方法。

## 一、大白话切入：微调是“学手艺”，RAG 是“查资料”

在企业 AI 落地咨询中，被问得最多的问题就是：“我们有几万份公司文档和历史工单，应该做 RAG 还是微调模型？”

打个最直白的比方：**微调（Fine-Tuning）像考前集训学解题风格、行业黑话和特定输出范式；RAG 像开卷考试时手边实时更新的参考书。**
- 如果你想让模型回答“今年最新报销标准是多少”“昨天刚上线的产品参数是什么”，这是**高频动态事实知识**——拿去微调不仅更新极慢、还极易产生事实幻觉，老老实实做 RAG 2.0 才是正解；
- 如果你需要模型在极短提示词下稳定输出极其复杂的垂直领域格式、精准掌握特定代码库/工业协议的推理风格、或者想用 7B/14B 小模型替代昂贵大模型承接海量高并发请求，**微调（尤其是数据飞轮驱动的后训练）**才是杀手锏。

## 二、工业级架构设计：选型决策树与数据飞轮闭环

```mermaid
flowchart TB
    Start["业务效果未达标"] --> Q1{"核心瓶颈是缺少最新/私有事实知识？"}
    Q1 -- 是 --> RAG["优先攻克企业级 RAG 2.0<br/>（解析/混合检索/Rerank/权限）"]
    Q1 -- 否 --> Q2{"通过 Context Engineering 与强模型<br/>能否达到目标准确率？"}
    Q2 -- 不能（垂直推理/协议太专） --> FT["进入领域微调（SFT / DPO / GRPO）"]
    Q2 -- 能，但延迟或单次成本扛不住 --> Distill["用强模型构建合成数据飞轮<br/>蒸馏训练轻量级专用小模型"]
    RAG --> Flywheel["线上真实日志 + 人工纠偏 + Eval 筛选"]
    FT --> Flywheel
    Distill --> Flywheel
    Flywheel -. 清洗/去重/合成高质量样本 .-> FT
```

### Prompt / RAG / Fine-Tuning 三维决策对照表

| 评估维度 | Context Engineering | 企业级 RAG 2.0 | 领域微调（Fine-Tuning） |
| :--- | :--- | :--- | :--- |
| **适合解决的问题** | 指令清晰化、流程约束、少样本风格引导 | 动态知识问答、可溯源合规检索、权限隔离 | 领域深层风格/格式固化、复杂工具调用强化、小模型降本提速 |
| **知识更新时效** | 分钟级热更新 | 秒级/分钟级增量索引 | 慢（需重新准备数据、训练、回归评测与发版） |
| **幻觉与溯源控制** | 依赖输入上下文 | 极强（天然支持原文切片引用与强制拒答） | 较弱（权重记忆难以精确溯源，不适合直接背诵易变事实） |
| **前置投入成本** | 最低 | 中等（解析与检索引擎建设） | 高（高质量标注/合成数据管线 + GPU 训练 + 防遗忘回归集） |

## 三、技术底层原理深潜

### 1. 决定微调上限的 80% 是数据质量，而不是超参数
工业界反复验证过一条铁律：**1000 条经过严苛清洗、无矛盾、覆盖长尾边界的高质量样本，远胜 10 万条充满噪声和格式错误的脏数据。**
盲目把线上未经筛选的历史客服聊天记录直接喂给 SFT，只会让模型精准学会客服人员的敷衍话术、错别字和错误承诺。

### 2. 高质量合成数据飞轮（Synthetic Data Flywheel）的四步法
当企业缺乏海量人工精标数据时，成熟团队普遍采用**“种子数据 + 强模型合成 + 确定性过滤 + 困难样本挖掘”**飞轮：
1. **线上日志脱敏与聚类抽样**：剔除重复水题，按语义聚类确保样本覆盖长尾场景；
2. **强模型多路采样（Rejection Sampling）**：用顶级旗舰模型对同一难题生成多条候选轨迹；
3. **客观验证器自动筛优**：只保留通过单元测试、SQL 执行正确、JSON Schema 合法或高分 Judge 校验的轨迹进入训练集；
4. **通用指令配比防灾难性遗忘**：在垂直领域训练集中按一定比例混入高质量通用指令数据，防止模型微调后丧失基本的指令跟随与安全边界能力。

## 四、全真工业级实战案例：基于客观验证的合成数据清洗管线

```python
import hashlib
import json


def build_verified_sft_dataset(
    raw_queries: list[dict],
    teacher_llm,
    verifier,
    output_jsonl_path: str,
) -> dict:
    """拒绝盲目堆量：只有通过确定性验证器 + 去重校验的轨迹才允许写入训练集。"""
    seen_hashes: set[str] = set()
    stats = {"total": len(raw_queries), "accepted": 0, "rejected": 0, "duplicated": 0}

    with open(output_jsonl_path, "w", encoding="utf-8") as fout:
        for item in raw_queries:
            q_hash = hashlib.sha256(item["prompt"].strip().encode("utf-8")).hexdigest()
            if q_hash in seen_hashes:
                stats["duplicated"] += 1
                continue
            seen_hashes.add(q_hash)

            # 让教师模型生成候选推理轨迹与最终输出（可采样多条择优）
            accepted_sample = None
            for _ in range(3):
                cand = teacher_llm.generate_candidate(item["prompt"], temperature=0.6)
                # 关键：用代码/SQL/Schema 等客观验证器做硬过滤，拒绝“肉眼觉得像”
                if verifier.verify(item, cand):
                    accepted_sample = cand
                    break

            if accepted_sample:
                record = {
                    "messages": [
                        {"role": "system", "content": item["system_prompt"]},
                        {"role": "user", "content": item["prompt"]},
                        {"role": "assistant", "content": accepted_sample},
                    ]
                }
                fout.write(json.dumps(record, ensure_ascii=False) + "\n")
                stats["accepted"] += 1
            else:
                stats["rejected"] += 1

    return stats
```

### 生产避坑 Checklist
- **没有先建立 Eval 基线，绝不要启动微调**：否则训练完你根本无法证明微调模型比“原模型 + 优化 Prompt”强在哪。
- **严防训练集与评测集数据泄露**：必须做精确哈希去重与语义近邻去重，防止把测试题混进训练集制造虚假高分。
- **把 RAG 与微调结合使用（RAFT 范式）**：让微调小模型专门学会“在充满干扰切片的 RAG 上下文中精准定位依据并学会无依据拒答”，往往能打出 1+1>2 的生产效果。

## 五、未来展望

未来两到三年，随着模型微调工具链进一步傻瓜化，“要不要微调”不再是一道高门槛科研题，而是常规架构迭代环路：**用顶级云端模型快速跑通 0→1 业务并积累真实交互轨迹，待流量起量后通过自动化数据飞轮蒸馏出专属小模型接管主干流量**，实现质量与成本的动态最优。
