# 32｜企业级合规护栏：PII 敏感信息双向脱敏、最小权限校验与决策审计日志

> **引导语**：金融、医疗、车企和政务客户评估一个 AI 系统能不能上线，第一个问题往往不是准确率多高，而是“客户手机号和身份证会不会传给外部大模型？AI 做错决策后能不能拿得出不可篡改的审计证据？”

## 一、大白话切入：为什么“直接把业务数据传给云端模型”在政企场景寸步难行？

很多开发者在内部试点时顺手就把包含真实客户姓名、手机号、身份证号、银行卡号、VIN 车架号甚至生产源码的工单原文直接发给了第三方大模型接口。一旦走正式法务与安全评审，立刻会被一票否决：
- **隐私泄露与监管违规**：个人敏感信息（PII）未经脱敏出境或送入第三方日志，直接触碰《数据安全法》《个人信息保护法》及行业等保红线；
- **输出失控风险**：模型在回复中意外吐出违规承诺（如金融刚性兑付承诺、医疗确诊结论、竞品拉踩言论），可能直接引发法律纠纷；
- **出事无法追责**：当 AI 辅助批准了一笔异常退款或修改了生产配置，如果事后查不出“当时是谁发起的、依据了哪条规则和哪份数据、哪个版本模型做的判断”，整个系统根本过不了合规审计。

**企业级合规护栏（Guardrails）的使命，就是在不拖垮主链路延迟的前提下，建起“双向可逆脱敏 + 实时合规审查 + 最小权限与不可篡改审计”三道铁闸。**

## 二、工业级架构设计：双向脱敏与策略护栏网关架构

```mermaid
flowchart LR
    User["业务请求（含真实 PII 敏感信息）"] --> InGuard["输入护栏（毫秒级并发）<br/>1. 违规意图拦截<br/>2. PII 识别与可逆假名化替换"]
    InGuard -->|"发送脱敏文本<br/>如：客户 <PERSON_1> 手机 <PHONE_1>"| LLM["云端 / 私有化大模型"]
    InGuard -. 临时加密映射表（随会话销毁） .-> Vault[("内存态短期映射表<br/>TTL 随请求结束清空")]
    LLM --> OutGuard["输出护栏<br/>1. 行业合规/禁语审查<br/>2. 按权限还原假名化占位符"]
    Vault -.-> OutGuard
    OutGuard --> Client["安全合规响应"]
    InGuard -. 异步落盘 .-> Audit[("不可篡改审计存储（WORM / 哈希链）")]
    OutGuard -. 异步落盘 .-> Audit
```

### 常见脱敏与护栏方案选型对比

| 手段 | 原理与代表工具 | 延迟开销 | 适用场景与局限 |
| :--- | :--- | :--- | :--- |
| **确定性正则 + 校验和算法** | 手机号、身份证（含校验位）、银行卡（Luhn 算法）、邮箱、密钥模式匹配 | 极低（< 5ms） | 强格式敏感信息拦截，零漏报、首选第一道防线 |
| **轻量级 NER 实体识别模型** | Microsoft Presidio / 本地小参数 BERT-NER | 低（15–40ms） | 识别非固定格式的中文人名、家庭住址、企业合同实体名 |
| **专用安全护栏小模型** | Llama Guard / ShieldGemma / NeMo Guardrails | 中（30–80ms，可并行跑） | 识别隐蔽的合规违规承诺、医疗/金融越界建议、有害内容 |

## 三、技术底层原理深潜

### 1. 为什么企业级场景必须做“可逆假名化（Reversible Pseudonymization）”？
简单的打码脱敏（把所有手机号都替换成 `***`）会破坏模型的上下文推理：如果工单里出现两个手机号，全变成 `***` 后，模型根本分不清哪个是发件人、哪个是收件人，也没法在最终回复里准确指代。
**可逆假名化**将不同实体替换为带编号的语义占位符（如 `<PHONE_1>`、`<PHONE_2>`、`<PERSON_1>`），把真实值与占位符的映射暂存在请求级内存/加密短缓存中；外部模型全程只看到占位符，却能完美完成逻辑推理；输出返回内部系统后，再由输出护栏按用户权限将占位符还原为真实值（或部分掩码展示），**既保住了模型智商，又守住了隐私零外泄**。

### 2. 并行流式护栏（Streaming Guardrails）防延迟暴涨
如果等大模型把 1000 字全部生成完再送去输出护栏审查，用户就彻底失去了流式打字的丝滑体验。成熟做法是采用**滑动句窗口异步护栏**：一边流式输出，一边每累积一个短句就并行送入轻量护栏校验；对极高合规红线（如金融交易指令）则采用“整句缓冲确认后再推送前端”，在体验与绝对安全之间精细拿捏。

### 3. 决策审计日志的“可重现性”要求
合规审计日志绝不是打一行普通 `INFO` 文本，而必须具备**防篡改（WORM 存储或链式哈希校验）与完整决策血缘**：记录 `actor_id`、`timestamp`、`model_id`、`prompt_version`、`input_digest`、`retrieved_doc_ids`、`tool_calls`、`hitl_approver_id` 以及 `guardrail_verdict`。

## 四、全真工业级实战案例：请求级可逆 PII 双向脱敏器

```python
import re


class ReversiblePIIScrubber:
    PATTERNS = {
        "PHONE": re.compile(r"(?<!\d)1[3-9]\d{9}(?!\d)"),
        "ID_CARD": re.compile(r"(?<!\d)\d{17}[\dXx](?!\d)"),
        "EMAIL": re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"),
    }

    def __init__(self):
        # 仅存在于单次请求生命周期内，处理完毕即随对象回收，不落明文日志
        self._real_to_token: dict[str, str] = {}
        self._token_to_real: dict[str, str] = {}
        self._counters: dict[str, int] = {}

    def scrub(self, text: str) -> str:
        result = text
        for label, pattern in self.PATTERNS.items():
            def _replace(match: re.Match) -> str:
                real_val = match.group(0)
                if real_val not in self._real_to_token:
                    idx = self._counters.get(label, 0) + 1
                    self._counters[label] = idx
                    token = f"<{label}_{idx}>"
                    self._real_to_token[real_val] = token
                    self._token_to_real[token] = real_val
                return self._real_to_token[real_val]

            result = pattern.sub(_replace, result)
        return result

    def restore(self, llm_output: str, mask_sensitive: bool = True) -> str:
        result = llm_output
        for token, real_val in self._token_to_real.items():
            if mask_sensitive and token.startswith("<ID_CARD_"):
                display = real_val[:6] + "********" + real_val[-4:]
            else:
                display = real_val
            result = result.replace(token, display)
        return result
```

### 生产避坑 Checklist
- **脱敏逻辑同时覆盖 Tool 返回值**：很多团队只脱敏了用户输入，却忘了查订单工具从数据库里带出来的真实手机号和住址也会被直接塞回上下文发给外部模型。
- **给占位符格式加明确提示**：在 System Prompt 中告知模型“`<PHONE_1>` 这类标签代表已脱敏实体，回答时请原样保留标签不要改写”，防止模型把 `<PHONE_1>` 改成 `PHONE1` 导致还原失败。
- **审计日志严禁裸存明文 PII**：审计存储里保留脱敏后的上下文与原始输入的哈希摘要，满足“既可追责又不造成二次数据泄露”。

## 五、未来展望

合规护栏不会永远是拖慢体验的“事后补丁”。未来两到三年，随着极低延迟的端侧/网关级小护栏模型普及，以及机密计算（Confidential Computing / TEE GPU）在云端的成熟，企业将实现**“硬件级加密推理 + 全链路自动化合规策略即代码（Policy-as-Code）”**，让高敏行业也能放心释放 AI 生产力。
