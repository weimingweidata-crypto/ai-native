# 34｜【阶段实战】生产级 ChatBI（Text-to-SQL）落地：大库选表与语义层攻坚（脚手架 v2.0）

> **引导语**：把三张演示表的 `CREATE TABLE` 塞进 Prompt，大模型写 SQL 准得惊人；一换到公司真实的三千张业务表、满屏缩写字段和复杂口径，ChatBI 立刻沦为“胡算大师”。本篇拆解生产级 Text-to-SQL 的破局架构，交付脚手架 v2.0。

## 一、大白话切入：为什么老板问一句“上个月华东区净营收”，ChatBI 能算出三个不同的数？

几乎每家企业都想做 ChatBI，但真正上线后被业务方天天用的寥寥无几。失败原因高度一致：
1. **千表选表迷失**：企业数仓动辄上千张表，你根本不可能把所有表结构塞进上下文；随便搜几张名字带 `order` 的表，模型分不清哪张是 `dwd_order_detail` 汇总宽表、哪张是三年前早就废弃的 `ods_order_bak_2023`；
2. **业务口径歧义（最致命）**：老板嘴里的“净营收”，到底是含税还是不含税？扣不扣已退款未完结订单？算不算内部测试账号？这些潜规则**根本不在数据库表结构里**，模型只能靠猜，结果算出来的数和财务报表对不上，用两次老板就彻底弃用了；
3. **语法报错与慢查询打死主库**：生成的 SQL 漏写分区条件，一脚全表扫描把生产业务库 CPU 打到 100%。

**生产级 ChatBI 的核心突破口，绝不是让模型直接裸写底层物理表 SQL，而是引入“语义指标层（Semantic Layer）+ 两阶段 Schema Linking + 只读沙箱执行自愈”。**

## 二、工业级架构设计：语义层驱动的 ChatBI（脚手架 v2.0）架构

```mermaid
flowchart TB
    Q["业务提问：上个月华东区各品类净营收同比"] --> Sem["1. 语义层与指标检索（Semantic Layer）<br/>精准召回：指标口径定义 + 授权宽表子集 + 历史黄金 SQL"]
    Sem --> Gen["2. Text-to-SQL 生成（带业务口径硬约束）"]
    Gen --> AST["3. SQL AST 静态安全审查（sqlglot）<br/>强制只读 SELECT / 校验必带分区条件 / 强制 LIMIT"]
    AST -- 拦截高危或全表扫描 --> Heal["注入安全/语法报错反馈自愈重试（<=2次）"] --> Gen
    AST -- 放行 --> Exec["只读数仓 / 从库沙箱执行（带超时与行数配额）"]
    Exec -- 执行报错 --> Heal
    Exec -- 返回结果集 --> Viz["结构化数据 + 生成式图表配置 + SQL 透明溯源"]
```

### 裸写物理表 vs 引入语义层（Semantic Layer）生产效果对比

| 维度 | 直接喂物理表 DDL | 引入语义层（Semantic Layer） |
| :--- | :--- | :--- |
| **指标口径一致性** | 每次靠模型临场猜，同一问题前后两次口径可能打架 | 所有核心指标（GMV/净营收/活跃率）计算公式与过滤条件唯一定义 |
| **选表准确率** | 容易误选历史废弃表、中间临时表或错误 Join 路径 | 只暴露经数据治理认证的宽表/语义模型及合法关联关系 |
| **权限与安全** | 极难精细控制行级数据权限（如华东区经理只能看华东数据） | 在语义层/AST 改写层自动强制注入 `WHERE region_id IN (...)` |
| **维护成本** | 底层表改字段名后，无数提示词全部失效 | 只需更新语义层 YAML 映射，上层 AI 与报表同步生效 |

## 三、技术底层原理深潜

### 1. 两阶段精准选表（Schema Linking）
面对大库千表，绝不能一股脑灌入上下文。成熟做法是离线为每张认证表与关键字段构建“业务中文描述 + 典型枚举值样例 + 高频黄金 SQL 案例”索引；在线检索时分两步：
- 第一步先召回 Top-5 候选语义模型与 Top-3 相似历史黄金 SQL（Few-Shot 示范关联路径与方言语法）；
- 第二步只把这几张相关表的精简字段列表和业务口径定义送入生成模型，大幅压缩上下文噪声。

### 2. 基于 AST（抽象语法树）的确定性安全改写
绝不能用简单正则去防 SQL 注入或删库！使用专业 SQL 解析库（如 Python `sqlglot`）将生成的 SQL 解析为 AST 后，做四项硬门禁：
1. 根节点必须是纯 `SELECT` 语句（彻底封杀 `DROP / DELETE / UPDATE / INSERT`）；
2. 所有引用的表名和字段名必须在当前用户的授权白名单内；
3. 自动注入行级权限条件（RLS）与默认 `LIMIT 500`，并检查超大事实表是否携带了时间分区过滤条件；
4. 仅在只读从库或数仓独立低优资源组中执行，设置硬超时（如 15 秒）。

### 3. 透明溯源建立高管信任
ChatBI 给出数字的同时，必须折叠展示**“本次采用的业务口径说明 + 实际执行的 SQL”**。数据团队一眼能验真，业务方用得才踏实。

## 四、全真工业级实战案例：语义层 YAML 规范与 AST 安全门禁

### 1. 语义指标层 YAML 定义示例（`semantic_models/revenue.yaml`）
```yaml
model: dws_sales_order_daily
description: 每日已核对销售订单汇总宽表（ChatBI 唯一认证营收数据源）
required_partition_column: dt
row_level_security_column: region_code
metrics:
  net_revenue:
    alias: ["净营收", "净销售额", "实际收入"]
    expression: "SUM(CASE WHEN order_status = 'COMPLETED' AND is_test_account = 0 THEN paid_amount - refund_amount ELSE 0 END)"
    description: "仅统计已完成且非测试账号订单，扣除已退金额（单位：元）"
dimensions:
  region_name: { column: "region_name", sample_values: ["华东", "华南", "华北", "西南"] }
  category_name: { column: "category_name", sample_values: ["电子配件", "智能硬件", "增值服务"] }
```

### 2. 基于 `sqlglot` 的 SQL AST 安全校验与行权注入器
```python
import sqlglot
from sqlglot import exp


def validate_and_secure_sql(
    raw_sql: str,
    allowed_tables: set[str],
    user_allowed_regions: list[str],
    dialect: str = "mysql",
) -> str:
    parsed = sqlglot.parse_one(raw_sql, read=dialect)

    # 1. 强制仅允许单条只读 SELECT 查询
    if not isinstance(parsed, exp.Select):
        raise ValueError("安全拦截：仅允许执行只读 SELECT 查询。")

    # 2. 校验所有引用表均在授权认证白名单内
    used_tables = {tbl.name for tbl in parsed.find_all(exp.Table)}
    unauthorized = used_tables - allowed_tables
    if unauthorized:
        raise ValueError(f"安全拦截：包含未授权数据表 {sorted(unauthorized)}")

    # 3. 强制注入行级数据权限（RLS）与结果行数上限，防止越权与 OOM
    region_literals = [exp.Literal.string(r) for r in user_allowed_regions]
    rls_cond = exp.In(this=exp.column("region_code"), expressions=region_literals)
    parsed = parsed.where(rls_cond)
    if not parsed.args.get("limit"):
        parsed = parsed.limit(500)

    return parsed.sql(dialect=dialect)
```

### 生产避坑 Checklist
- **绝不把 ChatBI 直接连向核心在线交易主库**：必须走只读数仓、ClickHouse/Doris/StarRocks 或独立只读从库。
- **处理“模糊时间词”要显式锚定当前日期**：在上下文中清晰注入 `today = 2026-12-05`，避免模型把“上个月”错算成去年或训练截止日期。
- **遇到未知指标直接追问澄清**：当用户问了一个语义层里根本没定义的新词，系统应主动反问确认口径，而不是自己胡乱拼一个公式蒙混过关。

## 五、未来展望

至此，我们的开源脚手架正式演进至 **v2.0 里程碑**（具备了高并发网关、成本治理、安全脱敏、存量微服务融合与生产级 ChatBI 实战能力）。未来 ChatBI 将与企业数据中台的语义层（如 dbt Semantic Layer / Cube）深度合一，从“被动查数画表”升级为**主动发现指标异动、自动下钻归因并推送经营建议的智能经营分析师**。
