# 07｜AI 研发范式重构：Spec 驱动开发与 Agentic Coding 工程工作流

> **引导语**：把 AI 编程工具当成“高级自动补全”，你只能拿到零散的代码片段，还顺手引入一堆风格割裂的屎山。真正拉开研发效能代差的，是 Spec-Driven Development（规格驱动开发）与带确定性护栏的 Agentic Coding 工程流。

## 一、大白话切入：为什么“一句话让 AI 写功能”越写越难维护？

不少团队兴冲冲买了全套 AI 编程工具，两周后代码评审却彻底崩溃了：AI 写代码确实快，几秒钟吐出几百行，但问题随之而来——
- 它不知道你们团队禁止在 Controller 里写 SQL、不知道统一响应包装类叫 `ApiResult`，随手造了一套新轮子；
- 需求一句话说得模棱两可，AI 自行脑补了一堆边界逻辑，改一个 Bug 顺手把另外两个正常接口改坏；
- 研发自己都没读懂 AI 生成的大段代码，直接提 PR，评审人面对几千行 Diff 根本无从下手。

问题不在于 AI 写代码不行，而在于**你把一个没有看清设计图纸、也没有验收标准的施工队直接放进了正在运转的机房**。工业级 AI Coding 的破局点，在于把重心从“手写每一行代码”前移到**“写清无歧义的 Spec 规格 + 搭建自动化确定性护栏”**。

## 二、工业级架构设计：指导面与控制面分离的 Agentic Coding 闭环

```mermaid
flowchart TB
    Req["模糊业务需求"] --> Spec["1. Spec 规格化（EARS / OpenSpec）<br/>前置条件 / 触发事件 / 异常分支 / 验收标准"]
    Spec --> Plan["2. 架构拆解与任务计划<br/>明确改动文件清单与接口契约"]
    Plan --> Coding["3. Agentic Coding 执行<br/>隔离 Git Worktree + 读取 AGENTS.md / Rules"]
    Coding --> Gate["4. 确定性控制面门禁（Hooks & CI）"]
    subgraph Gate["确定性控制面（不靠模型自觉）"]
        G1["Lint / 类型检查 / 静态安全扫描"]
        G2["TDD 单元测试 & 集成测试自动回归"]
        G3["Deny Rules 拦截高危命令与敏感文件修改"]
    end
    Gate -- 未通过 --> Coding
    Gate -- 全部绿灯 --> Review["5. 人工聚焦架构与安全边界 Review"]
```

### 传统对话式 AI 编程 vs 工业级 Spec 驱动 Agentic Coding

| 维度 | Vibe Coding（随性对话生成） | Spec-Driven Agentic Coding |
| :--- | :--- | :--- |
| **输入形态** | 聊天框里临时打一句口语需求 | 结构化 Spec 文档（需求边界、契约、异常分支、测试用例） |
| **团队规范注入** | 每次靠复制粘贴提醒 | 仓库级持久化规范（`AGENTS.md` / `CLAUDE.md` / `.cursor/rules`） |
| **质量保障机制** | 肉眼扫一遍代码，跑通主流程就提交 | Pre/Post Hooks + 自动编译 + 单测门禁，测试不通过禁止结束 |
| **并行与回滚** | 多任务混在主分支互相污染 | Git Worktree 物理隔离分支，任务级原子提交 |

## 三、技术底层原理深潜

### 1. 为什么 Spec 能显著压低编码幻觉？
大语言模型在面对欠约束（Under-specified）需求时，会根据训练语料中的统计高频模式自动“填补空白”——这正是它乱造工具类、忽略并发锁、漏掉幂等校验的根源。
采用 **EARS（Easy Approach to Requirements Syntax）** 这类结构化需求语法（`WHEN <事件> IF <条件> THE SYSTEM SHALL <明确行为>`），相当于在代码生成前就把隐含假设全部显性化，极大收敛了模型的解空间。

### 2. 非确定性“指导面” vs 确定性“控制面”
工业级 Agentic Coding 工作流（如围绕 Claude Code、Cursor、GitHub Spec Kit 等实践）最核心的架构原则是双平面分离：
- **非确定性指导面（Guidance Plane）**：写在仓库根目录的 `AGENTS.md` / `CLAUDE.md` 与模块化规则文件，用来告诉 AI 项目目录分层、命名规范、常用构建命令和架构禁忌。但必须清醒认识到：文字规则本质是概率引导，长上下文下仍有可能被模型忽略。
- **确定性控制面（Control Plane）**：通过 CLI Hooks（如写入文件后自动触发格式化与静态检查）、Deny Rules（硬禁止执行 `rm -rf`、修改 `.env` 或强推主分支）以及 TDD 测试套件，把质量红线变成**代码级的硬门禁**。

## 四、全真工业级实战案例：仓库规范模板与 Hooks 护栏

### 1. 仓库级 `AGENTS.md` 精简高密度范例
```markdown
# Project Engineering Rules (AGENTS.md)
## Architecture Boundaries
- 分层严格遵循 `controller -> service -> repository`，严禁跨层调用。
- 所有对外接口必须使用 `Result<T>` 包装，异常统一抛出 `BizException`。
## Mandatory Verification
- 修改任何业务逻辑后，必须执行 `pytest tests/unit -q`（或 `mvn test`），全部通过方可汇报完成。
## Prohibited Actions
- 严禁修改 `migrations/` 中已发布的历史 SQL 文件。
- 严禁在代码中硬编码任何密钥、Token 或真实客户手机号。
```

### 2. 确定性控制面：Agentic CLI Hooks 护栏配置示例
```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)",
      "Read(.env*)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "ruff check --fix . && pytest tests/unit -q --maxfail=3"
      }
    ]
  }
}
```

### 生产避坑 Checklist
- **规则文件宁短勿长**：把两千行公司手册全塞进 `AGENTS.md` 只会稀释注意力，保持核心规范精炼在百行以内，复杂子模块按目录就近存放局部规则。
- **先让 AI 写失败的测试，再写实现代码（AI-TDD）**：先人工确认测试用例覆盖了边界条件，再放手让 Agent 迭代实现直到全部绿灯，比直接 Review 几百行业务代码省力得多。
- **多任务并行必用 Git Worktree**：需要同时让两个 Agent 分别修 Bug 和开发新特性时，通过 `git worktree add` 分配独立工作目录，避免文件锁冲突与脏工作区。

## 五、未来展望

未来三到五年，软件研发将彻底从“人写代码、机器编译”演进为“**人维护高精度的 Spec、架构契约与验收测试集，多个后台 Agent 在沙箱里并行实现、互审并持续重构代码**”。代码本身会越来越像今天的编译产物，而把控领域建模、系统边界与验收标准的工程能力，将成为开发者的核心护城河。
