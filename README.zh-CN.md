# spec-flow

[English](README.md) | [简体中文](README.zh-CN.md)

一套为 [opencode](https://opencode.ai) 打造的规划、执行与审查 skill 合集，
融合了 [OpenSpec](https://github.com/Fission-AI/OpenSpec) 与
[Superpowers](https://github.com/obra/superpowers) 的核心理念，并针对 opencode 的
调度主理人 + 执行者分工模型做了重新适配。

## 为什么有这个项目

OpenSpec 带来一套强大的**规划引擎**：proposal/design/specs/tasks 的产物分类、
场景化需求，以及防止规范腐化的基线/增量模型。Superpowers 带来一套强大的
**执行纪律**：打通规划与实现的执行契约、系统化的根因调试、带熔断机制的结构化审查。

spec-flow 把这两套思想引入 opencode 的 **调度主理人 + 执行者** 分工模型：
一个 agent 负责规划与派发，其他 agent 执行有边界的工作。它要回答的问题是——
这些概念在该模型中*如何落地*：是作为调度主理人遵循的纪律，还是作为执行者
消费的产物，而不是把整个流程端到端包揽下来的自包含框架。

最终的产物是一组纯 markdown 的 skill：没有 CLI、没有插件、没有 hooks。所有状态
都以纯 markdown 存放在 `.slim/` 目录下。

## OpenSpec + Superpowers 如何映射到调度主理人模型

每个概念都是针对模型重新适配，而非照搬。下表列出每个想法的来源，以及 spec-flow
在调度主理人 + 执行者分工下如何表达：

| 概念 | 来源 | 在 spec-flow 中 |
|---|---|---|
| Proposal / design / specs / tasks 产物分类 | OpenSpec | `spec-plan` —— 由调度主理人撰写的产物 DAG；执行者不做规划 |
| 场景化需求（`#### Scenario:`、RFC 2119） | OpenSpec | `spec-plan` —— 同格式，复用为 `review-gate` 的行为基准 |
| 基线 vs 增量规范模型 | OpenSpec | `spec-sync` —— `baseline/` 是活的唯一事实来源；每次变更的增量都会合并回去 |
| ADDED / MODIFIED / REMOVED / RENAMED 操作 | OpenSpec | `spec-sync` —— 同操作；MODIFIED 必须复制整个需求块 |
| 打通规划 -> 实现的执行契约 | Superpowers | `execution-contract` —— 扩展了 `Interfaces: Consumes/Produces`，用来驱动串/并行批次规划 |
| 系统化四阶段调试 | Superpowers | `debug-methodically` —— 根因 -> 模式 -> 假设 -> 修复 |
| 多次失败后停下来，质疑模型 | Superpowers | `debug-methodically` —— 升级到 `@oracle` 做架构审查 |
| 带严重级别 + 裁决的结构化审查 | Superpowers | `review-gate` —— Blocker/Major/Minor，Yes/No/With-fixes 裁决，记录回执 |
| 修复循环熔断 | Superpowers | `review-gate` —— 3 轮，之后升级到 `@oracle` |
| 分层快速路径（不强制所有工作走全流程） | 综合 | `spec-flow` —— Tweak / Hotfix / Spec 路由 |

统一的一点在于：**OpenSpec 和 Superpowers 各自端到端地把工作流握在自己手里。
spec-flow 把这种"所有权"交还给调度主理人，只留下产物和纪律。** 规划产物变成
由调度主理人撰写、供执行者读取的内容；审查变成调度主理人用来放行的
回执；升级变成对 `@oracle` 的委派。概念都保留下来，只是控制流跟着调度主理人走。

## 内容一览

```
skills/
├── spec-flow/             # 路由器（简化版，日常入口）
├── spec-plan/             # 结构化规划：proposal/design/specs/tasks
├── execution-contract/    # 规划 -> 实现的桥接（填补最大缺口）
├── spec-sync/             # 基线/增量合并，规范防腐
├── debug-methodically/    # 系统化根因调试 + 3-fail 升级
└── review-gate/           # 结构化代码级审查 + 合并裁决
```

另有 `spec-flow-complete/SKILL.md` —— 把六个 skill 合并成一个自包含文件，
方便一次性复制安装。

## 两层结构

### 简化层（日常工作）

**`spec-flow`** 是默认入口。它先把方向想清楚（按需），再把任务路由到重量合适的流程：

1. **按需澄清（方向层）**：路由前先判断需求是否清晰。大部分任务是清晰的，直接进
   路由；只有目标模糊、有多个方案、或只是"想法"时才触发一次简短澄清——调度主理人
   先自己形成判断，再拿去和用户对齐（1-2 轮来回，不是采访）。这决定**方向**，不决定
   流程重量。
2. **路由（重量层）**：用下面的表把澄清后的任务路由到合适重量的流程。

| 层级 | 适用场景 | 流程 |
|------|----------|------|
| **Tweak** | 单文件、琐碎改动 | 直接做 + 跑该文件的 lint/test |
| **Hotfix** | 多文件、行为变更 | 3-10 行 mini-contract + 派发 + 验证 |
| **Spec** | 跨切、高风险 | 下面的完整流水线（大型工作外加 `deepwork`） |

大多数工作用 Tweak 或 Hotfix 就够了，完整流水线留给真正需要的工作。起步时选比你
以为的更轻一档；如果过程中发现不够，再升级。

### 完整层（Tier 3 流水线）

```
spec-plan ──▶ execution-contract ──▶ [实现] ──▶ review-gate ──▶ spec-sync
   │                  │                      │             │             │
   │                  │                      │             │             └─ 增量合并到基线，归档
   │                  │                      │             └─ 代码级审查，严重级别 + 裁决
   │                  │                      └─ 执行者执行任务块
   │                  └─ 把任务展开为 Files/Interfaces/Acceptance/Steps
   └─ proposal/design/specs/tasks DAG
```

对于大型、高风险、多阶段的工作，可以用 `deepwork` skill（调度主理人的重型
工作流）把整条流水线包起来，获得阶段门控和 `@oracle` 架构审查。

## Skill 概览

### spec-plan
结构化规划，产出一套可审查的产物：`proposal.md`（why/what/capabilities/impact）、
`specs/<capability>.md`（用 RFC 2119 + `#### Scenario:` 块的场景化需求）、可选的
`design.md`（只在跨切复杂度时需要）、`tasks.md`（交接面）。DAG 依赖只是辅助工具，
不是死板的门槛。最后以用户审批收尾。

### execution-contract
**这是本套件填补的最大缺口。** 它把 `tasks.md` 展开成每个任务都带四个必填字段的块：
**Files**（精确路径 + 行锚点）、**Interfaces**（Consumes/Produces 签名——这一项
决定了任务是并行还是串行批次执行）、**Acceptance**（可测条件）、**Steps**
（具体步骤，不留占位符）。任何一个字段缺失都算契约违规。执行者只会收到属于
它自己的任务块，永远不会拿到整份契约。

**完成前验证（补"交付前确认真的行了"的缺口）：** 一个任务不是"代码写完"就算完成，
而是 **Acceptance 可测条件被真正跑过并通过**才算。派发时强制要求执行者返回
**验证报告**（每个 Acceptance 判 PASS/FAIL/NOT RUN + 命令/证据），而不是只交代码。
派发方把关（即调度主理人）：任何 FAIL 或 NOT RUN 都不算完成
——退回执行者，或当验收条件本身不可验证时改契约（绝不伪造通过）。这和
review-gate 区分开：review-gate 是完成**后**的代码质量审查，验证是完成**前**确认
"能跑"。它复用契约的 Acceptance 字段，不新增产物。

### spec-sync
规范的防腐层。它把"活"的 `baseline/` 与每次变更的增量（ADDED/MODIFIED/REMOVED/
RENAMED 操作）分开存放，再把已验证、已发版的增量合并回基线、归档变更。对长任务
或并行变更，支持"只同步不归档"。遇到名称对不上、或者 MODIFIED 块只改了一半的
情况，会明确报出来，而不是悄悄丢信息。

### debug-methodically
根因调试的纪律。按顺序走四个阶段：根因 -> 模式分析 -> 假设验证 -> 实现修复。
铁律：**没确认根因，不动手修。** 熔断：**3 次修复失败后**就停下来，升级到
`@oracle` 做架构审查——同一处反复失败，说明是模型本身的问题，不是再多努力一下
就能解决。

### review-gate
结构化的代码级审查，覆盖五个维度（契约合规、正确性、测试质量、集成安全、生产就绪）、
三个严重级别（Blocker/Major/Minor），给出明确裁决（Yes / No / With fixes）并产出
回执。它是 `@oracle` 架构审查的补充，而不是替代。当它自己的 3 轮修复循环在同一处
反复出现 blocker 时，也会升级到 `@oracle`。

### spec-flow
路由器。先按需澄清方向（目标模糊/多方案/只是想法时，用 1-2 轮简短来回对齐），再用
分层快速路径（Tweak/Hotfix/Spec）给流程定"重量"。中途可以升档或降档。原则是：用能
让工作安全完成的最小流程。澄清决定方向，路由决定重量，两者分开。

## 在任何 opencode 安装上都能用

spec-flow 是针对 opencode 的调度主理人 + 执行者分工模型写的。这个模型是
opencode 原生的——一个 agent 负责规划与派发，其他 agent 执行有边界的工作。`@oracle`
这个具名审查 agent 由 oh-my-opencode 预设家族（omo 和 omo-slim 都内置同名 `@oracle`，
职责一致——只读架构审查）提供，不是 opencode 核心自带的；spec-flow 依赖的是"独立
架构审查"这个**能力**，而不是 `@oracle` 这个名字——在纯 opencode 上，任何配置的
只读审查 subagent 或人工审查都能顶上同一个角色。

部分 skill 里会提到一些配套 skill（`deepwork`、`worktrees`、`verification-planning`、
`simplify`）和 `@oracle` 架构审查 agent。这些**都不是硬性依赖**。它们描述的是
"当这些能力存在时如何接入，不存在时如何降级"：

- 提到 `deepwork` -> "用调度主理人的重型工作流做阶段门控"，有就用；没有就退回到
  带阶段间审查的顺序执行。
- 提到 `@oracle` -> "请你的资深 / 架构 subagent 做审查"，或者换成你配置的任何审查
  subagent，再或者由人工来审。如果没配置审查 subagent，那就**建议用户挑选一个具备资深
  架构审查能力的模型**，或者**自动把审查路由到比干活那个更强的模型**。具体机制由你定
  ——关键是"没配 `@oracle`"时仍要落到一次强而独立的审查，而不是静默跳过。
- 提到 `worktrees` -> "用你顺手的方式隔离工作（分支、worktree 等）"。
- `.slim/` 状态目录是唯一的路径约定——别的路径都行，只要保持 git-ignored 且 opencode
  可读。

skill 的价值在于**纪律**（派发前先写契约；修复前先找根因；合并前先审查；发版后做
同步）。这套纪律在任何 opencode 安装上都成立，无论你跑的是 OMO、omo-slim，还是纯
opencode 配置。OMO 和 omo-slim 只是开箱带了配套 skill 和路由预设，spec-flow 有没有
它们都照常工作。

## 与现有 skill 的关系

spec-flow 的设计目标是和现有 skill 并存，而不是替代：

| spec-flow skill | 搭配 |
|-----------------|------|
| spec-plan | `deepwork`（其规划阶段）、`verification-planning`（证据路径） |
| execution-contract | `deepwork`（满足其"起草计划"步骤）、`verification-planning` |
| spec-sync | `deepwork`（用 sync 关闭一个 deepwork 阶段） |
| debug-methodically | `verification-planning`、`@oracle`（升级目标） |
| review-gate | `@oracle`（架构）、`debug-methodically`（审查中发现的 bug） |
| spec-flow | 以上全部（它是路由器） |

现有的 `worktrees` 提供隔离的工作 lane；`simplify` 负责实现完成后的清理。这些都不和
spec-flow 的职责范围重叠。

## 安装

### 方式 A：按需复制 skill（推荐）

把任意子集的 `skills/<name>/SKILL.md` 复制到你的 opencode skill 目录：

```bash
# 全局 skill（所有项目）
cp -r skills/spec-flow          ~/.config/opencode/skills/
cp -r skills/spec-plan          ~/.config/opencode/skills/
cp -r skills/execution-contract ~/.config/opencode/skills/
cp -r skills/spec-sync          ~/.config/opencode/skills/
cp -r skills/debug-methodically ~/.config/opencode/skills/
cp -r skills/review-gate        ~/.config/opencode/skills/

# 或项目本地
cp -r skills/spec-flow .opencode/skills/
```

至少装上 `spec-flow`（路由器）。完整层的 skill 按需添加。

### 方式 B：单文件完整版

如果你更想要一个自包含文件（代价是丢失 per-skill 的触发精度，但一次复制就能装全部）：

```bash
mkdir -p ~/.config/opencode/skills/spec-flow-complete
cp spec-flow-complete/SKILL.md ~/.config/opencode/skills/spec-flow-complete/
```

### 然后重启 opencode

skill 在启动时加载，**不支持热重载**。复制完之后，要退出并重启 opencode，新 skill
才会出现在可用列表里。如果是双容器（OpenChamber + opencode）部署，重启的是
opencode 容器。

## 设计原则

1. **调度主理人拥有流程。** 每个 skill 都是调度主理人要遵循的纪律。specialist
   只消费产物，不抢夺流程控制权。这样 OpenSpec 的规划分类法和 Superpowers 的执行纪律
   就能和调度主理人调度共存，不会出现互相打架的控制流。

2. **无二进制依赖。** 纯 markdown，没有 CLI、没有 npm 包、没有 JS 插件、没有 hooks，
   也就没有额外的故障面。

3. **状态放在 `.slim/`，留在本地。** 所有的工作产物（spec、契约、调试笔记、审查）都
   放在 `.slim/` 下，沿用和 `deepwork`、`worktrees` 一样的 gitignore + `.ignore`
   白名单约定。只在本机本地、opencode 可读，不会被误提交。

4. **按需定重量，不求最重。** spec-flow 把多数工作路由到 Tweak 或 Hotfix。完整流水线
   是按任务 opt-in 的，不是非走不可的仪式。从轻起步，需要时再升级。

5. **熔断，不硬磨。** `debug-methodically`（3 次修复失败）和 `review-gate`（3 轮修复）
   都会升级到 `@oracle`，而不是在那死循环。反复失败说明模型本身有问题，不是再使劲
   就能解决的。

6. **产物即契约。** 文件、接口、验收标准、审查裁决全部写下来。从规划到实现、从实现
   到合并的交接是"无损"的，因为产物本身已经承载了完整的意图。

## 来源与归属

核心概念改编自两个优秀的开源项目：

- **OpenSpec**（Fission-AI/OpenSpec，MIT）：proposal/design/specs/tasks 的产物分类、
  带 `#### Scenario:` 的场景化需求、基线 vs 增量规范模型、ADDED/MODIFIED/REMOVED/
  RENAMED 操作。
- **Superpowers**（obra/superpowers，MIT）：执行契约桥接、系统化四阶段调试、
  3-fail 升级规则、带严重级别的结构化审查、修复循环熔断。

spec-flow 既不是 fork，也不是 wrapper。它是对这些想法的从头重建，为的是适配
调度主理人 + 执行者分工模型。具体的集成点可以看各个 skill 的 `## When to use`
和 `## Relationship to other skills` 章节。

## 许可证

MIT
