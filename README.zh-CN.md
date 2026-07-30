# spec-flow

[English](README.md) | [简体中文](README.zh-CN.md)

一套面向 [opencode](https://opencode.ai) 的规划、执行与审查 skill 集合,
融合了 [OpenSpec](https://github.com/Fission-AI/OpenSpec) 与
[Superpowers](https://github.com/obra/superpowers) 的核心思想,重新适配
opencode 的 orchestrator + specialist 调度模型。

## 为什么有这个项目

OpenSpec 带来一个强大的**规划引擎**:proposal/design/specs/tasks 产物分类法、
场景化需求、以及防止规范腐朽的基线/增量模型。Superpowers 带来强大的**执行纪律**:
衔接规划与实现的执行契约、系统化根因调试、带熔断的结构化审查。

spec-flow 把这两套思想引入 opencode 提供的 **orchestrator + specialist** 模型:
一个 agent 负责规划与派发,其他 agent 执行有边界的工作。它回答的问题是——
每个概念在该模型中*如何表达*:作为 orchestrator 遵循的纪律,以及 specialist 消费
的产物,而不是一个端到端拥有整个流程的自包含框架。

最终产物是一组纯 markdown skill:无 CLI、无插件、无 hooks。状态以纯 markdown
存放在 `.slim/` 下。

## OpenSpec + Superpowers 如何映射到 orchestrator 模型

每个概念都是适配而非照搬。下表展示每个想法的来源,以及 spec-flow 在
orchestrator + specialist 语境下如何表达它:

| 概念 | 来源 | 在 spec-flow 中 |
|---|---|---|
| Proposal / design / specs / tasks 产物分类法 | OpenSpec | `spec-plan` - 由 orchestrator 撰写的产物 DAG;specialist 不做规划 |
| 场景化需求(`#### Scenario:`、RFC 2119) | OpenSpec | `spec-plan` - 同格式,复用为 `review-gate` 的行为基准 |
| 基线 vs 增量规范模型 | OpenSpec | `spec-sync` - `baseline/` 是活的真实来源;每个变更的增量合并回去 |
| ADDED / MODIFIED / REMOVED / RENAMED 操作 | OpenSpec | `spec-sync` - 同操作;MODIFIED 必须复制整个需求块 |
| 衔接规划->实现的执行契约 | Superpowers | `execution-contract` - 扩展了 `Interfaces: Consumes/Produces` 以驱动 wave 规划 |
| 系统化四阶段调试 | Superpowers | `debug-methodically` - 根因 -> 模式 -> 假设 -> 修复 |
| 多次失败后停下来,质疑模型 | Superpowers | `debug-methodically` - 升级到 `@oracle` 做架构审查 |
| 带严重级别 + 裁决的结构化审查 | Superpowers | `review-gate` - Blocker/Major/Minor,Yes/No/With-fixes 裁决,记录回执 |
| 修复循环熔断 | Superpowers | `review-gate` - 3 轮,之后升级到 `@oracle` |
| 分层快速路径(不强制所有工作走全流程) | 综合 | `spec-flow` - Tweak / Hotfix / Spec 路由 |

统一点在于:**OpenSpec 和 Superpowers 各自端到端拥有自己的工作流。spec-flow
把那个所有权交给 orchestrator,只保留产物和纪律。** 规划产物变成 orchestrator
撰写、specialist 读取的东西。审查变成 orchestrator 据以放行的回执。升级变成对
`@oracle` 的委派。概念完整保留;控制流跟随 orchestrator。

## 内容一览

```
skills/
├── spec-flow/             # 路由器(简化版,日常入口)
├── spec-plan/             # 结构化规划:proposal/design/specs/tasks
├── execution-contract/    # 规划 -> 实现的桥接(填补最大缺口)
├── spec-sync/             # 基线/增量合并,规范防腐
├── debug-methodically/    # 系统化根因调试 + 3-fail 升级
└── review-gate/           # 结构化代码级审查 + 合并裁决
```

另有 `spec-flow-complete/SKILL.md` - 六个 skill 合并为单个自包含文件,
便于一次复制安装全部。

## 两层结构

### 简化层(日常工作)

**`spec-flow`** 是默认入口。它把任何任务路由到合适重量的流程:

| 层级 | 适用场景 | 流程 |
|------|----------|------|
| **Tweak** | 单文件、琐碎改动 | 直接做 + 跑该文件的 lint/test |
| **Hotfix** | 多文件、行为变更 | 3-10 行 mini-contract + 派发 + 验证 |
| **Spec** | 跨切、高风险 | 下面的完整流水线(大型工作外加 `deepwork`) |

大多数工作是 Tweak 或 Hotfix。完整流水线留给真正需要的工作。从比你以为的轻一档
起步;如果工作反推,再升级。

### 完整层(Tier 3 流水线)

```
spec-plan ──▶ execution-contract ──▶ [实现] ──▶ review-gate ──▶ spec-sync
   │                  │                      │             │             │
   │                  │                      │             │             └─ 增量合并到基线,归档
   │                  │                      │             └─ 代码级审查,严重级别 + 裁决
   │                  │                      └─ specialist 执行任务块
   │                  └─ 把任务展开为 Files/Interfaces/Acceptance/Steps
   └─ proposal/design/specs/tasks DAG
```

对于大型、高风险、多阶段的工作,用 `deepwork` skill(orchestrator 的工作流)
包裹整条流水线,获得阶段门控和 `@oracle` 架构审查。

## Skill 概览

### spec-plan
结构化规划,产出一套可审查的产物:`proposal.md`(why/what/capabilities/impact)、
`specs/<capability>.md`(用 RFC 2119 + `#### Scenario:` 块的场景化需求)、可选的
`design.md`(仅跨切复杂度时需要)、`tasks.md`(交接面)。DAG 依赖是使能器而非刚性
门控。以用户审批门结束。

### execution-contract
**本集合填补的最大缺口。** 把 `tasks.md` 变成每个任务带四个必填字段的块:
**Files**(精确路径 + 行锚点)、**Interfaces**(Consumes/Produces 签名 - 这驱动
并行 vs 串行 wave 规划)、**Acceptance**(可测条件)、**Steps**(具体,无占位符)。
缺任何字段的块即契约违规。specialist 只收到它自己的任务块,永远不给整个契约。

### spec-sync
规范的防腐层。把活的 `baseline/` 与每个变更的增量(ADDED/MODIFIED/REMOVED/RENAMED
操作)分离。把已验证、已发版的增量合并回基线并归档变更。支持长任务或并行变更的
sync-without-archive。捕获名称不匹配和部分 MODIFIED 块,而不是静默丢信息。

### debug-methodically
根因调试纪律。按顺序四阶段:根因 -> 模式分析 -> 假设测试 -> 实现修复。铁律:
**无确认根因不修复。** 熔断:**3 次修复失败后**停下,升级到 `@oracle` 做架构审查 -
同一处反复失败说明是模型问题,不是努力不够。

### review-gate
结构化代码级审查,五个维度(契约合规、正确性、测试质量、集成安全、生产就绪)、
三个严重级别(Blocker/Major/Minor)、明确的裁决(Yes / No / With fixes)。产出回执。
补充而非替代 `@oracle` 架构审查。它自己的 3 轮修复循环熔断在同一处持续产生
blocker 时升级到 `@oracle`。

### spec-flow
路由器。分层快速路径(Tweak/Hotfix/Spec)给流程定重量。中途可升降级。原则:
让工作安全的最小流程。

## 在任何 opencode 安装上都能用

spec-flow 是针对 opencode 的 **orchestrator + specialist** 调度模型编写的。该模型
是 opencode 原生的 - 一个 agent 规划与派发,其他 agent 执行有边界的工作 - 而
`@oracle`(架构审查)也是 orchestrator 层的概念。这里没有任何东西依赖 opencode 之上
的某个特定配置层。

部分 skill 引用提到了具体的配套 skill(`deepwork`、`worktrees`、
`verification-planning`、`simplify`)和 `@oracle` 架构审查 agent。这些**不是硬性
要求**。它们描述的是 skill 在这些能力存在时如何接入,不存在时优雅降级:

- `deepwork` 引用 -> "用 orchestrator 的重型工作流阶段门控",有就用;没有就用带阶段
  间审查的顺序阶段。
- `@oracle` 引用 -> "请求你的资深/架构 subagent 做审查" - 或任何你配置的审查
  subagent,或人工用户审查。
- `worktrees` 引用 -> "用你喜欢的方式隔离工作(分支、worktree 等)"。
- `.slim/` 状态目录是唯一的路径约定 - 任何路径都行;只需保持 git-ignored 且 opencode
  可读。

skill 的价值在于**纪律**(派发前写契约;修复前根因;合并前审查;发版后同步)。这套
纪律在任何 opencode 安装上都成立,无论你跑 OMO、omo-slim,还是纯 opencode 配置。
OMO 和 omo-slim 只是开箱提供了配套 skill 和路由预设;spec-flow 有没有它们都一样工作。

## 与现有 skill 的关系

spec-flow 设计为与现有 skill 并存,而非替代:

| spec-flow skill | 搭配 |
|-----------------|------|
| spec-plan | `deepwork`(其规划阶段)、`verification-planning`(证据路径) |
| execution-contract | `deepwork`(满足其"起草计划"步骤)、`verification-planning` |
| spec-sync | `deepwork`(用 sync 关闭一个 deepwork 阶段) |
| debug-methodically | `verification-planning`、`@oracle`(升级目标) |
| review-gate | `@oracle`(架构)、`debug-methodically`(审查中发现的 bug) |
| spec-flow | 以上全部(它是路由器) |

现有的 `worktrees` 提供隔离 lane;`simplify` 处理实现后的清理。这些都不与
spec-flow 的范围重叠。

## 安装

### 方式 A:按需复制 skill(推荐)

把任意子集的 `skills/<name>/SKILL.md` 复制到你的 opencode skill 目录:

```bash
# 全局 skill(所有项目)
cp -r skills/spec-flow          ~/.config/opencode/skills/
cp -r skills/spec-plan          ~/.config/opencode/skills/
cp -r skills/execution-contract ~/.config/opencode/skills/
cp -r skills/spec-sync          ~/.config/opencode/skills/
cp -r skills/debug-methodically ~/.config/opencode/skills/
cp -r skills/review-gate        ~/.config/opencode/skills/

# 或项目本地
cp -r skills/spec-flow .opencode/skills/
```

至少安装 `spec-flow`(路由器)。完整层 skill 按需添加。

### 方式 B:单文件完整版

如果偏好一个自包含文件(丢失 per-skill 触发精度,但一次复制装全部):

```bash
mkdir -p ~/.config/opencode/skills/spec-flow-complete
cp spec-flow-complete/SKILL.md ~/.config/opencode/skills/spec-flow-complete/
```

### 然后重启 opencode

skill 在启动时加载,**不热重载**。复制后,退出并重启 opencode 才能让 skill 出现在
可用列表。在双容器(OpenChamber + opencode)部署中,重启 **opencode 容器**。

## 设计原则

1. **orchestrator 拥有流程。** 每个 skill 是 orchestrator 遵循的纪律。specialist
   消费产物;不夺取流程控制。这让 OpenSpec 的规划分类法和 Superpowers 的执行纪律
   与 orchestrator 调度共存,不产生竞争性控制流。

2. **无二进制依赖。** 纯 markdown。无 CLI、无 npm 包、无 JS 插件、无 hooks。零额外
   故障面。

3. **状态在 `.slim/`,git-local。** 所有工作产物(spec、契约、调试笔记、审查)放在
   `.slim/` 下,沿用与 `deepwork`、`worktrees` 相同的 gitignore + `.ignore` 白名单
   约定。本机本地、opencode 可读、不会误提交。

4. **定重量,不最大化。** spec-flow 把多数工作路由到 Tweak 或 Hotfix。完整流水线按
   任务 opt-in,不是强制仪式。从轻起步;仅在需要时升级。

5. **熔断,不硬磨。** `debug-methodically`(3 次修复失败)和 `review-gate`(3 轮
   修复)都升级到 `@oracle` 而非循环。反复失败说明模型错了,不是努力不够。

6. **产物即契约。** 文件、接口、验收标准、审查裁决都写下来。规划到实现、实现到合并
   的交接是无损的,因为产物承载了完整意图。

## 来源与归属

核心概念改编自两个优秀的开源项目:

- **OpenSpec**(Fission-AI/OpenSpec,MIT):proposal/design/specs/tasks 产物分类法、
  带 `#### Scenario:` 的场景化需求、基线 vs 增量规范模型、ADDED/MODIFIED/REMOVED/
  RENAMED 操作。
- **Superpowers**(obra/superpowers,MIT):执行契约桥接、系统化四阶段调试、
  3-fail 升级规则、带严重级别的结构化审查、修复循环熔断。

spec-flow 不是 fork 也不是 wrapper。它是对这些想法的从头重建,以适配 orchestrator
+ specialist 模型。具体集成点见各 skill 的 `## When to use` 和
`## Relationship to other skills` 章节。

## 许可证

MIT
