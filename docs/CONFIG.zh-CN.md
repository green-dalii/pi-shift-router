# 配置参考 & 调参指南

> 适用版本 pi-shift-router v1.10.0 · 最近校对 2026-12 · [English](CONFIG.md)
>
> 推荐用 TUI 向导（`/router config`）配置，正常情况下不需要手写 JSON。本页供脚本化、跨机共享配置、固定到项目仓库时查阅。

## 配置文件的两种作用域

```text
~/.pi/agent/pi-shift-router.json         （用户级 —— 基础层）
<cwd>/.pi/pi-shift-router.json           （项目级 —— 冲突时覆盖用户层）
```

## TUI 可配项（/router config）

- 总开关（`/router on` / `/router off`）
- 每档模型 chain —— 添加 / 删除 / 重排（`a`、`x`、`J`/`K`、`d` 保存、`Esc` 取消）
- 保存作用域：用户级或项目级
- Judge 模式与 Judge 链（`🧭 Judge`）：复用 Fast 链、独立 LLM 链或决策模型
- 编排设置（`🪄 Orchestration`）：模式、最大轮数、升级阈值、审计
- profile（`📋 Profiles`）：新建、编辑、为本会话启用、删除
- cache-aware 路由（`🔒`）与 UX 开关（`🎨 UX settings`）

## 只能手改 JSON 的项（高级，不在 TUI 里）

- `routing.judgeTimeout`、`routing.window.size`、`routing.window.minConfidence`
- `routing.economics.reworkPenalty`、`routing.economics.downgradeMemory`（命名预设用 `/router eco|default|sport`）
- `routing.cacheAware.sameFamilyPenalty`、`routing.cacheAware.idleBoundaryMs`
- `orchestration.requireSmartModel`、`orchestration.audit.timeoutMs`
- `routing.mode` —— 只供状态面板读取，不会关掉路由（要关用 `/router off`）
- 旧旋钮：`routing.window.threshold`、`routing.cacheAware.sameFamilyThreshold`（见下方迁移说明）

手改后请**重启 pi**。运行中的会话仍用内存里的配置，`/router config` 打开的也是那份
快照——在向导里保存会把你刚改的值写回旧值。

向导在打开瞬间就重新读取 `~/.pi/agent/models.json` 与 `auth.json`（约 1 ms），并在**后台**校正 provider 目录：pi 的可用性检查是网络请求（每个 provider 0.19–4.3 秒，并发执行），因此绝不会卡住菜单。若刚添加的模型仍未出现，选向导里的 `🔄 Model catalog — refresh now` 等提示，或重启 pi。

## JSON Schema

配置分两层：TUI 向导自动写“常规项”，高级项需手写。结构如下：

```text
pi-shift-router.json
├── enabled                    boolean  总开关；默认 true
├── tiers
│   ├── fast
│   │   └── models[]           按优先级排序；首个为 primary，其余为 fallback
│   │       ├── provider       string   必须与 pi-agent 的 auth.json 中某个 Provider 对应
│   │       ├── model          string   该 Provider 下的模型 ID
│   │       └── priority       integer  1 = primary，2 = 第一个 fallback，…
│   └── smart                  与 fast 同形
├── routing
│   ├── mode                   "auto" | "manual" | "off"；默认 "auto"（仅状态面板标签）
│   ├── judgeTimeout           ms；默认 5000
│   ├── judge
│   │   ├── mode               "fast-chain" | "custom" | "decision"；默认 "fast-chain"
│   │   └── models[]           custom / decision 使用的 Judge 链（结构与档位链相同）
│   ├── window
│   │   ├── size               滑动窗口长度；默认 5
│   │   ├── threshold          旧版 θ 覆盖（仅 ≠0.6 生效；0.6=旧默认值已死）
│   │   └── minConfidence      低于该置信度的投票被忽略；默认 0.5
│   ├── economics
│   │   ├── mode               eco | default | sport；设置后覆盖 reworkPenalty
│   │   ├── reworkPenalty      θ = 1/R；默认 3
│   │   └── downgradeMemory    降级所需连续 decisive fast 次数；默认 2
│   └── cacheAware
│       ├── enabled            提高降级阈值 + 保护热缓存；默认 true（仅同家族生效）
│       ├── sameFamilyPenalty  cache-aware 同家族时的 θ 除数；默认 1.5
│       ├── sameFamilyThreshold  旧版旋钮（仅 ≠0.9 蕴含强惩罚 3.0；0.9=旧默认值已死）
│       └── idleBoundaryMs     视为“缓存已过期”的空闲间隔；默认 300000（5 分钟）
└── ux
    ├── quietMode              关闭 inline toast；默认 false
    ├── statusBar              显示 🦾 / 🧠 徽章；默认 true
    ├── inlineToast            模型切换提示；默认 true
    └── routerLogVerbose       调试日志写入 ~/.pi/agent/logs/shift-router.log；默认 false
├── profiles                 （SPEC §9.6；可选——按会话选择的预设）
│   └── <name>               一个预设，可在单个会话里选用
│       ├── fast[]           存在时整体替换 tiers.fast.models
│       └── smart[]          存在时整体替换 tiers.smart.models
├── orchestration            （SPEC §9.3，v1.0.0；全部可选）
    ├── mode                   "auto" | "off"；默认 auto（/router orchestrate off 关闭）
    ├── maxRounds              每任务 delegate→review 轮数上限；默认 6（1–20）
    ├── escalationThreshold    worker 失败 ≥N 次 → Smart 接管该阶段；默认 2
    ├── requireSmartModel      Smart 模型不可用时跳过编排；默认 true
    └── audit
        ├── enabled            委派轮结束后的验收审计；默认 true
        └── timeoutMs          审计 LLM 调用超时；默认 5000
```

**最小配置**（每档一个模型，其余全默认）：

```json
{
  "enabled": true,
  "tiers": {
    "fast": [{ "provider": "openai", "model": "gpt-5.6-luna" }],
    "smart": [{ "provider": "openai", "model": "gpt-5.6-sol" }]
  }
}
```

**多 Provider + 每档 fallback chain**（典型生产配置）：

```json
{
  "enabled": true,
  "tiers": {
    "fast": [
      { "provider": "deepseek", "model": "deepseek-v4.1-flash", "priority": 1 },
      { "provider": "z.ai", "model": "glm-5.3-flash", "priority": 2 },
      { "provider": "xai", "model": "grok-4.5-fast", "priority": 3 }
    ],
    "smart": [
      { "provider": "anthropic", "model": "claude-opus-5", "priority": 1 },
      { "provider": "openai", "model": "gpt-5.6-sol", "priority": 2 },
      { "provider": "moonshotai", "model": "kimi-k3", "priority": 3 }
    ]
  }
}
```

**按会话的 profile**（SPEC §9.6）——同样的链，起个名字，按会话选用：

```json
{
  "profiles": {
    "review-heavy": {
      "fast": [{ "provider": "anthropic", "model": "claude-haiku-4-5", "priority": 1 }],
      "smart": [{ "provider": "anthropic", "model": "claude-opus-4-1", "priority": 1 }]
    },
    "cheap-local": {
      "fast": [{ "provider": "ollama", "model": "qwen3-coder", "priority": 1 }]
    }
  }
}
```

在当前会话里选用：

```bash
pi --shift-router-profile=review-heavy      # 启动时指定
```

> **`off` 是保留名。** `/router profile off` 用来清除当前会话的选择，所以
> 没有任何 profile 可以叫 `off` —— 向导会拒绝这个名字。用 `baseline`、
> `disabled` 之类的名字代替。

```text
/router profile review-heavy                # 会话内切换
/router profile off                          # 回到配置的链
/router profile                              # 列出所有 profile 与当前生效的
```

这份 JSON 不必手写：`/router config` → **📋 Profiles** 列出你的预设。点进某一个，它
自己的菜单里就是关于它的一切：「📋 Activate for this session」（生效后就变成
「⛔ Disable」）、Fast/Smart 链的编辑器、以及「🚫 Delete this profile」。新建的 profile
默认拿你当前的链做底子。当前生效的 profile 也会显示在 `/router` 的紧凑状态行里。

profile 是**整体替换**而非追加——上面的 `review-heavy` 让 Fast 档*就是* Haiku，而不是
“Haiku 加上原来配的那些”。profile 里没写的字段保持原配置值，所以只写 `smart` 的
profile 不会动 Fast 档。

选择只对**当前会话**生效，绝不落盘。定义写在用户级文件里，可以跨项目复用；至于当前
生效哪一个，是会话状态。所以同一仓库开两个窗口，可以同时跑不同的 profile。

启动参数的行为跟 `pi --model` 一样：它是**进程级默认值**，所以同一窗口里 `/new`
之后依然生效。它需要 pi 1.0.0 或更新（更老的宿主没有扩展参数 API，`/router profile`
命令仍然可用）。`/router config` 改的永远是**保存的配置**，不是本会话实际跑的链——
profile 生效时，向导会明确提示这一点。

**两点值得知道**：默认的 `fast-chain` Judge 模式下，Judge 链*就是* Fast 链——所以替换
了 Fast 档的 profile 也换掉了判分的模型，`/router status` 会显示当前 profile 及其
Judge。另外，不存在的 profile 不会改变任何东西，只会明确告诉你，不会静默退回原配置。

### 逐字段默认值

| 字段 | 默认 | 含义 |
|------|------|------|
| `enabled` | `true` | 总开关。`/router off` 停用。 |
| `tiers.<tier>.models[]` | `[]` | 按 `priority` 排序。首个命中；其余项作运行时备用。 |
| `routing.judgeTimeout` | `5000` | ms。Judge 调用超时。 |
| `routing.judge.mode` | `"fast-chain"` | Judge 链来源：`fast-chain`（复用 Fast 档，默认）、`custom`（专用 `routing.judge.models` LLM 链）、`decision`（类型化决策模型——走 pi 的 classifier 目录，或 `models.json` 里标 `typesafe-decisions` 的端点）。 |
| `routing.judge.models` | `[]` | `custom` / `decision` 使用的模型链（按优先级，结构与档位链相同）。`decision` 模式下先按 pi 的 classifier 目录匹配；只在 `models.json` 里存在的引用走旧传输。`fast-chain` 下忽略。 |
| `routing.window.size` | `5` | 判定记忆窗口长度（保留用于降级连胜分析与展示）。 |
| `routing.window.minConfidence` | `0.5` | Judge 置信度低于此 = 无信号（hold：绝不切换，且打断 fast 连胜）。 |
| `routing.window.threshold` | 旧版 | v1.4.0 之前的旧旋钮。**平滑迁移：旧默认值 `0.6` 已死**——配置里带着它（例如向导快照）会静默回落到新规则 `θ = 1/reworkPenalty`，而不是被重解释成保守的 θ=0.6。只有**不等于** `0.6` 的值才作为**原始 θ** 覆盖（并在 `/router status` 中显示）。优先用 `economics.reworkPenalty` 或 `/router eco` / `/router default` / `/router sport`。 |
| `routing.economics.mode` | 未设置 | `/router eco` / `default` / `sport` 的命名预设：`eco`（R=2，θ=0.5，更省——只有明确需要 smart 的轮才升级）、`default`（R=3，θ≈0.33）、`sport`（R=5，θ=0.2，更积极——只要有需要 Smart 的苗头就升级）。R 越大 → θ 越低 → 越倾向 Smart（θ = 1/R）。设置后**优先于** `reworkPenalty`；删除它（或改文件）回到手动 R。旧版 `window.threshold`（仅非 0.6 的值）仍然压过两者。 |
| `routing.economics.reworkPenalty` | `3` | 错误降级的代价（以价差计）。θ = 1/R：期望成本智能闸（SPEC §2.3）。设了 `economics.mode` 时被忽略。 |
| `routing.economics.downgradeMemory` | `2` | smart → fast 降级所需的连续 decisive fast 判定次数。 |
| `routing.cacheAware.enabled` | `true` | fast 与 smart 同 Provider 时，把 θ 除以 `sameFamilyPenalty`（更少降级）并在 prompt 缓存仍热时抑制中途切换（SPEC §9.2）。跨家族配置不生效（无共享缓存）。 |
| `routing.cacheAware.sameFamilyPenalty` | `1.5` | 启用 cache-aware 且同家族时的 θ 除数（更少降级 → 缓存存活）。 |
| `routing.cacheAware.sameFamilyThreshold` | 旧版 | v1.4.0 之前的旋钮。**平滑迁移：旧默认值 `0.9` 已死**（向导快照回落到 `sameFamilyPenalty` 1.5）；只有**不等于** `0.9` 的值才蕴含强默认惩罚 3.0，保留显式调过它的旧配置的保守意图。 |
| `routing.cacheAware.idleBoundaryMs` | `300000` | 空闲超过该时长视为 prompt 缓存已过期，恢复允许降级。 |
| `ux.quietMode` / `statusBar` / `inlineToast` / `routerLogVerbose` | 各自 | 界面开关；`routerLogVerbose` 把诊断追加到 `~/.pi/agent/logs/shift-router.log`。 |
| `orchestration.mode` | `"auto"` | 任务级编排模式。`"auto"`（默认）：由 Judge 驱动——简单任务（fast 判定）走普通路由；复杂任务（smart 判定）升级为 Smart 编排执行（需安装 `pi-subagents` 扩展；未安装时退化为普通 smart 档运行）。`"off"`（`/router orchestrate off`）：永不编排——行为与现有路由完全一致。没有“总是”模式。 |
| `orchestration.maxRounds` | `6` | 每任务的**轮数**硬上限。一轮 = 一个 worker 加验收它的那次 review（`reviewer` 不单独占一轮）；可设 1–20。达到即停，无论 Smart 想继续多少轮。可在向导里改：`/router config → 🪄 Orchestration`。仍带着 v1.0.0 默认值 `3` 的配置会在加载时提升到 `6`（记一条日志）；其它值不动。 |
| `orchestration.escalationThreshold` | `2` | 某阶段 worker 失败 ≥N 次 → Smart 亲自接管该阶段。可设 1–6，向导内可改。 |
| `orchestration.requireSmartModel` | `true` | 为 true 且 Smart 模型不可解析时跳过编排，按现有 smart 档运行（不崩溃）。 |
| `orchestration.audit.enabled` | `true` | 每个**实际委派过 worker（spawned ≥ 1）**的编排轮结束后运行验收审计（托底 review）。确定性检查（worker 全部返回、CTO summary、cap 标记）始终在委派轮执行；为 true 时再让 Fast 档跑一次 LLM 审计，核验 CTO 的验收主张是否建立在 worker 结果之上。自执行轮（spawned = 0）完全豁免——零 violation、零警告，仅在 `/router status` 标记 `self-executed`。绝不阻断已完成轮次——发现的问题写入路由日志文件并弹 toast，同时出现在 `/router status` → `audit:`。 |
| `orchestration.audit.timeoutMs` | `5000` | 审计 LLM 调用超时（尽力而为；失败降级为警告，不崩溃）。 |

## 调参指南

每个参数都有取舍。按你的工作负载选择：

| 你的会话看起来像… | 试试… | 为什么 |
|---|---|---|
| 很多例行任务（CRUD、测试、文档）；架构很少 | `/router eco`（R=2, θ=0.5） | 更省/保守：只有明确需要 smart 的轮才升级 |
| 重架构 / 规划 / 代码审查 | `/router sport`（R=5, θ=0.2） | 更积极/粘 Smart：只要有需要 Smart 的苗头就升级——错误降级比省下的差价贵 |
| 混合 —— 有时连续 20 轮快任务，有时规划 | 默认（`default`，R=3, θ≈0.33） | 平衡：边界判定倾向 smart |
| Judge 很自信但常判错 | 提高 `minConfidence`（例如 `0.7`） | 低于门槛的判定变成 hold：路由器停在原处，不跟着这次判定走 |
| Judge 倾向不确定（许多投票 0.3–0.6） | `minConfidence: 0.3` | 更少 hold——更多判定跟着 Judge 走 |
| Primary fast 模型频繁 429 | 在 `tiers.fast.models[1]` 加一个 Provider | 多一个备用，v0.6.0 运行时 failover 自动接管 |
| 重 streaming / 长 agent 运行 | 监控 `/router status` tokens/sec | 查看每轮实际吞吐 |

### 旋钮详解

**`routing.judge`** —— Judge 有三种模式（向导：`/router config` → 🧭 Judge）：

1. `fast-chain`（默认）——复用 Fast 档链，无需额外配置，与旧版本行为一致；链解析为空时回落到"最便宜的已鉴权模型"（旧行为）。
2. `custom` —— 在 `routing.judge.models` 单独配置 Judge LLM 链，编辑方式与档位链完全相同。适合想让分类器比 Fast 档更便宜/更严格的场景。**不**做最便宜模型回落：专用链解析不到端点时**保持原档**，不会跑在你没选过的模型上。
3. `decision` —— 使用**决策模型**：返回类型化答案 + 概率，不生成文本。pi ≥ 1.4.0 时判定走 pi 自己的 classifier 层：模型从 pi 的 classifier 目录里选（TypeSafe Jev、OpenAI `gpt-6-luna` Decisions、Cloudflare Clef、Perplexity Decider 等），Key 解析、请求归因、重试和计价都由 pi 负责——不用写 `models.json`，也不用核对 base URL。更旧的宿主，或自定义端点，由插件自己说 System One 协议（`api: "typesafe-decisions"`）；那条传输已**弃用**并会写日志。两种情况下，端点不可用都是逐级降级而不是卡住：**决策模型 → 你的 LLM 判定 → 关闭路由**（不切模型、不编排、只提示一次），失败绝不产生伪造判定。

**模型 id：用 `jev-latest`。** Jev 每次响应都会回传实际解析到的版本（即使请求用的是别名，也返回 `"model": "jev-1.13.0"`），路由器发现版本变化就写日志——所以别名移动是**可见的**，不是静默的。固定版本（`jev-1.13.0`）用这份韧性换取逐位可复现，代价是厂商下架该 build 的那天直接失效。优先用别名，并盯日志。

决策传输。**原生（默认）：** `registry.classify(model, { state: { prompt }, questions })`，一个 `choice`（`tier`：fast/smart，criteria 就是 rubric）加一个 `bool`（`orchestrate`）；pi 会把 `bool` 映射成 System One 的 `noul`、OpenAI Decisions 的 `predicate`。路由器读 `answers.tier.choice`，用 `answers.tier.probabilities[choice]` 作置信度，并把 `answers.orchestrate.probability >= 0.5` 作编排信号；`stopReason !== "stop"`、答案缺失或 `refusal` 都算 hold。**旧路径（已弃用）：** `POST {baseUrl}/v1/systemone`，请求体 `{model, state, questions:{tier:{type:"choice",…}, orchestrate:{type:"noul",…}}}`。决策模式没有 `reason`（模型不生成文本），仪表盘 "Last:" 行只显示档位 + 概率。

**顺序：老默认在前，决策模型作为 Beta 放最后。** 向导顺序是 `🦾 Reuse the Fast tier chain (default)` → `🔬 Dedicated Judge LLM chain` → `🧮 Decision model (Beta)`。决策模型处于公测：独立验证少于 LLM 判定，模型之间的排序也随任务变化，所以它是**可选**而非推荐默认。配置默认值仍是 `fast-chain`，升级不会把你悄悄换成另一类模型来判定。若专用链 / 决策链解析不到任何端点（模型下架、Key 被删、Provider 消失），路由器会**回退到 LLM 判定并写入日志**，而不是每轮保持原档；向导行也会告诉你实际生效的是谁（`Decision model unavailable — LLM judge active`）。单次调用失败仍然保持原档：那是瞬时故障，不是配置腐化。

注意：切到决策模型会改变置信度**分布**；现有阈值（θ、`minConfidence`）是按 LLM 置信度调过的，请拿到实测数据后再重新标定。

**`routing.judgeTimeout`** (ms) — Judge API 调用超时。默认 `5000`。慢 Provider 提高；不稳定网络降低。

**判定器阶梯。** 无论你选哪个模式，路由器都走两级阶梯，绝不猜：

1. **你配置的判定链** —— 决策模型（`decision`，原生 classifier 或旧端点）、独立 LLM 链（`custom`）、或 Fast 档链（`fast-chain`）。
2. **你的 LLM 判定** —— Fast 档链（v1.7.0 之前的默认行为）。第一级**解析不到**（模型下架、Key 被删、Provider 消失）**或在调用时失败**（429 / 5xx / 超时 / 冷却中），都会落到这里——是同轮落到，不是下一轮。
3. 若第二级也耗尽：这一轮**停止路由**——不切模型、不编排，并把你**会话开始时用的模型**还给你（手动 `/route-force` 覆盖会被尊重）。每会话提示一次。最差情况就是"像没装这个插件一样"。

**老配置无需迁移。** v1.7.0 之前的配置根本没有 `routing.judge`，默认即 `fast-chain`，行为与之前完全一致。另两种形态也已处理：有 `judge.models` 但没有 `mode` → 迁移为 `custom`（否则合并后的默认值会静默忽略这个列表）；`mode` 拼错或未知 → 降级为 `fast-chain`，绝不让路由崩掉。向导显示的是归一化后的模式，菜单与实际行为永远一致。

**决策模式需要自己的超时。** 对 `api.typesafe.ai` 的实测（2026-09-18）：**1.4–6.6 秒**（中位 ~5 秒），且 payload 缩小 5 倍也不会更快——等待来自 Provider 侧算力，与 payload 或集成层无关。路由器按**协议下限**生效且不改写你的配置：System One 15,000 ms，OpenAI Decisions 8,000 ms（后者外部基准是几百毫秒级）。`/router config` 在你的值更低时也会**抬到 15,000 ms**，并在通知里说明。低于下限时，大多数决策调用会被超时打断，路由器于是"每轮都默默保持原档"。

**`routing.window.size`** — 保留的判定历史条数，默认 `5`。超出窗口的旧条目会被丢弃；降级连胜要的是连续判定，所以窗口至少要留够 `downgradeMemory` 条。

**`routing.economics.reworkPenalty`** (≥1) — 一次错误降级的返工代价（以几个价差计）。**θ = 1 / reworkPenalty** 是期望成本智能闸（SPEC §2.3）：Judge 置信度读作 `pSmart`（smart 判定：`c`；fast 判定：`1−c`），`pSmart ≥ θ` 时跑 smart。因为返工比省下的差价贵，边界判定倾向 smart。**注意方向：R 越大 → θ 越低 → 越倾向 Smart**。
- `5` → θ=0.2（`/router sport`）：积极/粘——大部分边界情况都升级，多在 Smart 停留
- `3` → θ≈0.33（默认 `default`）：平衡
- `2` → θ=0.5（`/router eco`）：保守/省——只有明确需要 smart 的轮才跑 smart

**`routing.economics.downgradeMemory`** (≥1) — smart → fast 降级所需的连续 decisive fast 判定次数，默认 `2`。hold（置信度 < `minConfidence`）或任意 smart 判定都会打断连胜。

**`routing.window.threshold`**（0–1，旧版）— v1.4.0 之前的旋钮。**平滑迁移：旧默认值 `0.6` 已死**——带着它的配置（例如向导快照）会静默回落到新规则 `θ = 1/reworkPenalty`，不会被重新解释成保守的 θ=0.6。只有**不等于** `0.6` 的值才作为**原始 θ** 覆盖（并在 `/router status` 中显示）。优先用 `economics.reworkPenalty` / `/router eco|default|sport`；删掉 `threshold` 就回到 economics 默认。

**`routing.window.minConfidence`** (0–1) — 低于它，这次判定的置信度就当作**无信号**（hold）：不切档，并且打断 fast 连胜。默认 `0.5`。设为 `0` 则永远跟着 Judge 走。

**`routing.cacheAware`** — cache-aware 路由（SPEC §9.2）。Prompt 缓存属于单个模型：会话中途换 tier 会丢掉热缓存（缓存读按基础输入价 0.1x–0.5x 计费），所以路由到更便宜模型可能反而更贵。当 `enabled: true` **且** fast 与 smart 共享 Provider 家族（自动检测）时：
- 有效 θ 除以 `sameFamilyPenalty`（默认 1.5）——更少降级，以及
- 距最后一条消息 `idleBoundaryMs`（默认 5 分钟）内抑制降级——缓存仍热；只有空闲超过缓存 TTL 后才恢复降级。
升级（fast → smart）永不受影响。跨家族配置不受影响。开关：`/router config → 🔒 Cache-aware routing`。

**`tiers.<tier>.models[]`** — 按优先级排序。第一项是 primary，后续项是运行时 fallback（v0.6.0）。最便宜的健康模型放第一。

**`ux.routerLogVerbose`** — 设为 `true`（或 `/router verbose`），把每次决策、Judge 调用与每轮诊断追加写入 **`~/.pi/agent/logs/shift-router.log`**（目录不存在时自动创建）。这些诊断**刻意不写控制台**：终端由 pi 独占，任何杂散写入都会打乱 TUI 帧——助手消息会被日志行截断、折行重叠——把诊断写进文件正是为了避免这一点。可用 `PI_SHIFT_ROUTER_LOG` 环境变量改路径。校准 `reworkPenalty` / 齿轮时很有用。

## 读 /router status

> **原生模型切换仅同步显示（方案 A）。** pi 自带的 `/model` 或 `Ctrl+P`
> 切换器只更新状态栏——路由器保留每轮模型决定权，所以原生切换在下一轮就
> 可能被重新路由。需要锁定一轮用 `/route-force`；需要完全手动控制请
> `/router off`。（v1.2.0+，已作为明确契约记录。）

```text
pi-shift-router v1.10.0 — routing ON (auto)

Now: 🦾 deepseek-v4.1-flash
  Context  ▓▓▓▓░░░░░░  42% · 84k / 200k
  Cache hit 71%  (14,300 of 20,100 prompt tokens from cache)
Last: judge fast (conf 0.91) → · stay — "routine fix"

Money · this session
  saved   $2.742 of $3.210  (85%)  vs all-smart: opencode-go/deepseek-v4.1-flash
  spent   $0.465  fast ▓░░░░░░░░░ 10% · smart ▓▓▓▓▓▓▓▓░░ 90%
  speed   42 tok/s (avg 38) · 1.2k tokens

Chains (priority ↓ · price per Mtok in)
🦾 Fast
     1  deepseek/deepseek-v4.1-flash  $0.30/M ← live
     2  zai/glm-5.3-flash  $0.15/M
🧠 Smart
     1  anthropic/claude-opus-5  $5.00/M ← live

Health
  profile 📋 none (using the configured chains)
  judge 🧭 deepseek/deepseek-v4.1-flash · cooldowns: 0
  recent turns  ●●●●●   ● smart · ● fast
  orchestration: 🪄 auto, idle · audit: —

How routing decides
  Gear: default — a turn goes to Smart when the judge is at least 33% confident; back to Fast after 2 straight fast turns.
  Other gears: /router eco (save more · bar 50%) · /router sport (smarter sooner · bar 20%)

Config: project (/…/.pi/pi-shift-router.json) — user layer merged underneath
```

- **标题行** — 版本号与路由 ON/OFF，以及 `routing.mode` 标签。手动 `/route-force` 生效时，模型名后会跟 `(manual override)`。
- **Now 与仪表** — 下一轮将使用的模型、上下文窗口占用、本会话缓存命中率，以及最近一次判定与它带来的动作。hold（`stay`）也是一次决定：不切换，且 fast 连胜清零。
- **`Money · this session`** — `saved` 是相对"全部走 Smart"基线的节省（基线是 Smart 档 priority 1 的模型）；`spent` 把它拆到两档。`orchestration` 行只在委派的 worker 真的花过钱时出现。
- **`Health`** — 当前生效的 profile、正在判定的模型、冷却中的模型数、最近判定的符号，以及编排状态与最近一次审计结果（`audit: —` 表示还没有委派轮被审计过）。
- **`How routing decides`** — 当前齿轮的通俗说法：置信度门槛（θ 的百分比）、连续多少轮 fast 才降级，以及一条命令就能切换的其它齿轮。
- **`Config`** — 哪个层生效：`project`、`user`，还是 `defaults (no config file yet)`。

## 相关文档

- [README](../README.zh-CN.md) —— 路由器做什么、一轮怎么被决定
- [模型选型](MODELS.zh-CN.md) —— 每档该放哪些模型
- [故障排查](TROUBLESHOOTING.zh-CN.md) —— 某个设置没有按这页说的生效时
