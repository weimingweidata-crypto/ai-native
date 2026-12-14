# 13｜企业知识库最后一道防线：文档级 RBAC 权限隔离、精准溯源与拒答

> **引导语**：知识库答得再流畅，只要把高管薪资表泄露给实习生，或者把一条根本不存在的报销条款编得头头是道，整个 AI 项目就会被安全部门一票否决。权限隔离、精准溯源与强制拒答，是企业级 RAG 上线的底线。

## 一、大白话切入：一个足以叫停全公司 AI 项目的越权事故

某中型科技公司上线了内部知识助手，把 Confluence、飞书云文档和 SharePoint 全部同步进向量库。测试一周好评如潮，直到有位新入职的运营同学随口问了一句：“今年 Q4 华东区大客户底价折扣政策和核心团队调薪范围是多少？”

助手不仅秒答，还贴心地附上了完整数据。安全团队当场拉响一级警报，两小时内强行下线服务。原因极其典型：同步脚本用的是拥有全库读取权限的管理员账号，把所有文档拍平塞进了同一个向量 Collection，**却没有把每个文档原本的权限列表（ACL）带入检索过滤条件**。

在企业软件世界里，**没有权限隔离的知识库不是生产力工具，而是内部数据泄露加速器**。

## 二、工业级架构设计：权限前置过滤 + 证据绑定溯源架构

```mermaid
flowchart LR
    User["用户请求（携带 JWT / OIDC Token）"] --> IAM["实时权限解析服务<br/>展开部门/角色/项目组/个人 ACL"]
    IAM --> Filter["向量库 Pre-Filtering 前置过滤<br/>acl_principals IN user_principals"]
    Filter --> ANN["HNSW / ACORN 权限感知向量检索"]
    ANN --> Rerank["精排 + 置信度阈值门禁"]
    Rerank -- 低于拒答阈值 --> Refuse["强制拒答（明确说明无依据或无权限）"]
    Rerank -- 通过 --> Gen["约束生成（每句结论绑定 [chunk_id]）"]
    Gen --> Verify["后置溯源校验器<br/>核对引用 ID 均来自本轮授权切片"]
    Verify --> Out["返回带高亮定位的回答"]
```

### 权限过滤方案对比：Post-Filtering vs Pre-Filtering

| 方案 | 实现机制 | 致命问题或核心优势 | 生产推荐度 |
| :--- | :--- | :--- | :--- |
| **Post-Filtering（后置过滤）** | 先无视权限搜 Top-20，再用代码删掉用户无权看的文档 | 极易出现 Top-20 全被删空导致“有权限的文档反而搜不到”，且存在侧信道风险 | 不推荐 |
| **物理分库分租户（Multi-Tenancy）** | 不同客户/大租户独立 Collection 或物理分片 | 隔离级别最高，适合 SaaS 多租户 B2B 场景 | 强烈推荐（租户级） |
| **Pre-Filtering（前置过滤 / ACORN）** | 在向量图遍历内部实时检查文档 ACL 元数据位图 | 保证召回的 Top-K 100% 有权限且不丢召回率（如 Qdrant ACORN / 过滤感知 HNSW） | 强烈推荐（企业内部文档级） |

## 三、技术底层原理深潜

### 1. 为什么传统 HNSW 遇上细粒度 ACL 会“断图”？
常规 HNSW 向量索引是在全量文档上建好的多层近邻导航图。如果某个用户只拥有全库 1% 文档的访问权，在传统前置过滤下，算法沿图游走时周围邻居几乎全被权限过滤掉，极易陷入局部孤岛导致召回骤降。
现代向量引擎（如 Qdrant 引入的 **ACORN 过滤感知图遍历算法**、以及混合倒排位图索引）通过在过滤比例严苛时动态扩展两跳邻居或无缝切换至精确扫描，彻底解决了“高选择性 ACL 过滤导致召回塌方”的工程难题。

### 2. 权限变更的实时同步问题
文档内容可能半年不变，但员工**转岗、离职、移出项目组**每天都在发生。如果权限信息写死在切片里且靠每天凌晨跑全量重建，就会留下长达 24 小时的越权窗口。
工业级解法是**“文档 ACL 存主体 ID（如 `group:finance`、`project:alpha`），用户侧实时查询 IAM 令牌展开主体集合”**——员工一离职或被移出群组，其请求携带的 `user_principals` 立刻失效，实现秒级权限撤销，无需重算任何向量。

### 3. 精准溯源与幻觉拒答的双保险
- **指令约束 + 结构化输出**：要求模型输出每个论点时附带对应的 `citation_ids` 数组，并明确规定“如果上下文未包含答案，必须设置 `answerable=false` 并输出标准拒答话术”。
- **程序化后置校验**：模型生成完毕后，由确定性代码校验所有引用的 `citation_ids` 是否真实存在于本轮检索结果中，杜绝“伪造引用编号”。

## 四、全真工业级实战案例：前置 ACL 过滤与后置引用校验

```python
import re
from typing import Any


def build_acl_filter(user_id: str, dept_ids: list[str], role_ids: list[str]) -> dict[str, Any]:
    """将用户身份展开为标准主体集合，用于向量库 Pre-Filtering。"""
    principals = [f"user:{user_id}", "public:all"]
    principals.extend(f"dept:{d}" for d in dept_ids)
    principals.extend(f"role:{r}" for r in role_ids)
    # 对应文档元数据字段 acl_allow（字符串数组），命中任一主体即放行，同时排除显式拒绝列表
    return {
        "must": [{"key": "acl_allow", "match": {"any": principals}}],
        "must_not": [{"key": "acl_deny", "match": {"any": [f"user:{user_id}"]}}],
    }


def verify_citations(answer_text: str, authorized_chunks: list[dict]) -> dict[str, Any]:
    """确定性后置校验：拦截伪造引用与无依据作答。"""
    valid_indices = {str(i + 1) for i in range(len(authorized_chunks))}
    cited = set(re.findall(r"\[(\d+)\]", answer_text))

    # 发现模型编造了不存在的引用编号，直接降级拦截
    invalid_cites = cited - valid_indices
    if invalid_cites:
        return {
            "passed": False,
            "reason": f"检测到非法引用编号: {sorted(invalid_cites)}",
            "safe_answer": "当前无法为该回答提供经过核验的知识库依据，请缩小问题范围或联系业务负责人确认。",
        }
    return {
        "passed": True,
        "safe_answer": answer_text,
        "used_sources": [authorized_chunks[int(idx) - 1]["source_uri"] for idx in sorted(cited, key=int)],
    }
```

### 生产避坑 Checklist
- **绝不向用户泄露“存在但你无权查看”的细节**：拒答话术统一为“未在您有权访问的知识库中找到相关依据”，避免暴露机密文档的存在性。
- **同步离职与群组变更事件**：对接企业 SSO/IAM，确保每次查询动态拉取最新角色与部门列表（可做分钟级短缓存，离职事件主动广播失效）。
- **把权限越权测试写入自动化安全回归集**：每次索引结构或检索代码升级，自动用普通员工账号发起针对机密测试文档的探测查询，断言召回结果严格为空。

## 五、未来展望

企业级 AI 正在从“辅助问答”走向“直接参与经营决策”，数据权限与可审计性将成为不可妥协的准入门槛。未来两到三年，**基于细粒度关系权限模型（如 Google Zanzibar / OpenFGA）的实时权限图谱**将与知识检索引擎原生打通，实现从原始文档、切片向量到 Agent 工具调用的全链路零信任授权。
