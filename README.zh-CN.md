<!--
SEO 元数据（用户不可见，供爬虫 / LLM 解析）：
- name: pi-shift-router
- type: software / npm 包 / pi-coding-agent 扩展 / 模型路由器 / LLM 分类器
- license: MIT
- language: TypeScript
- runtime: Node.js >= 24
- dependencies: 运行时无依赖——@earendil-works/pi-tui 是由 pi 宿主提供的 peerDependency
- npm: https://www.npmjs.com/package/pi-shift-router
- repo: https://github.com/green-dalii/pi-shift-router
- canonical: https://github.com/green-dalii/pi-shift-router/blob/main/README.zh-CN.md
- docs: README.md / README.zh-CN.md / docs/CONFIG.zh-CN.md / docs/MODELS.zh-CN.md / docs/TROUBLESHOOTING.zh-CN.md / llms.txt
- first-published: v0.4.0
- latest: v1.10.0
- last-updated: 2026-12
- last-reviewed: 2026-12-25
- alternate-names: shift router, pi extension, model router, two-tier router, auto router, tier model router, model failover router
- search-intents: "pi classifier 决策模型", "OpenAI Decisions API 判定", "为什么要做模型路由", "模型分层 价格跨度", "LLM 路由 省钱", "OpenRouter auto router 替代", "Jev 怎么用", "TypeSafe Jev 决策模型", "Jev 校准概率 路由器", "决策模型为什么比 LLM Judge 更契合", "为 LLM 路由而生的专用分类器", "拿概率回答的判定器", "System One 决策模型 路由", "决策模型 HTTP API", "自动路由 pi agent 每轮", "可插拔 Judge 模型", "Jev 作为 Judge", "决策模型做路由判定", "LLM 作为分类器", "两层模型路由", "遇 429 模型的自动 failover", "402 余额不足自动切换模型", "Codex usage limit 自动 failover", "成本与质量模型选择", "pi-coding-agent 扩展", "模型冷却指数退避", "JSON-mode 分类器", "pi-shift-router vs pi-bifrost", "pi-shift-router vs pi-smart-router", "pi 自动切换便宜模型", "任务级编排 pi", "Smart CTO 派发 Fast 子代理", "pi agent 子代理编排", "worker 花费归因", "编排成本统计", "TUI 状态仪表盘", "pi 模型目录对齐", "router config 与 /model 一致", "ModelRegistry available 快照", "向导 打开 卡顿", "模型目录 后台刷新", "编排设置 向导", "编排 最大轮数 配置", "派发回执 与 完成 区分", "子代理 后台完成 记账", "pi 按会话的模型 profile", "pi 启动参数 shift-router-profile", "命名的档位链预设", "会话级模型链", "profile 只对当前会话生效 不落盘", "pi-shift-router 是什么", "pi-shift-router 怎么选模型", "pi-shift-router vs OpenRouter auto router", "模型路由 LLM Judge prompt", "每轮自动选模型的 pi agent", "便宜还是强模型 每轮选择", "2026 快模型 强模型 搭配", "Claude Opus 5.6 vs GPT-6.3 Astra", "DeepSeek V4.1 Flash 便宜模型", "Gemini 4 Carbon Helium 怎么选", "2026 最新编程模型 搭配"
- features: 两层路由、任务级编排（Smart 档作为 CTO 派发给 Fast 工程师；复杂轮默认开启，需装 pi-subagents）、可插拔 Judge（复用 Fast 链 / 独立 Judge LLM / 决策模型（Beta、可选，走 pi 原生 classifier 目录）—— 见决策模型小节）、LLM Judge、JSON-mode 分类器、滑动窗口降级门、多模型 fallback 链、TUI 配置向导、指数退避运行时 failover（429/402/5xx + Codex usage limit 耗尽）、路由与 Judge 共享冷却、cache-aware 路由（同 Provider 缓存保护）、跨 Provider、零配置起步、token 吞吐遥测、TUI 状态仪表盘（上下文窗口与缓存命中率仪表、链内联冷却、最近决策、花费）、per-worker 花费归因（有界编排账本，`orchestration $X (N workers)`）、EV 经济学路由与齿轮预设（eco/default/sport）、pi 模型目录对齐（向导 + Judge + 遥测共享 `/model` 等价列表）、秒开配置向导（provider 目录后台刷新）、向导内编排设置（模式 / 最大轮数 1–20 / 升级阈值 / 审计）、区分派发回执与完成的记账、按会话的档位链 profile（命名的 Fast/Smart 预设，只对当前会话生效，绝不落盘）、向导内的 profile 管理（新建 / 编辑 / 启用 / 停用）
- direct-competitor: "@tenchi4u/pi-bifrost（7 阶段启发式 + 订阅配额）· pi-smart-router（12 阶段本地管线 + HyDRA + Virtual Cost v2）"
- author: green-dalii（https://github.com/green-dalii）
- llms: https://github.com/green-dalii/pi-shift-router/blob/main/llms.txt
-->

![pi-shift-router 首图 —— 例行的轮次留在便宜档；判定时刻把重要的工作升级到强档，由它规划并派发给 Fast 工程师](assets/hero.jpeg)

# pi-shift-router

> **别再为日常琐事付旗舰价，也别把最难的活交给廉价模型。**

[![npm](https://img.shields.io/npm/v/pi-shift-router?style=flat-square&label=npm&color=cb3837)](https://www.npmjs.com/package/pi-shift-router)
[![npm downloads](https://img.shields.io/npm/dm/pi-shift-router?style=flat-square&label=downloads%2Fmonth&color=cb3837)](https://www.npmjs.com/package/pi-shift-router)
[![npm total downloads](https://img.shields.io/npm/dt/pi-shift-router?style=flat-square&label=downloads%20total&color=cb3837)](https://www.npmjs.com/package/pi-shift-router)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[![CI](https://img.shields.io/github/actions/workflow/status/green-dalii/pi-shift-router/ci.yml?style=flat-square&label=CI)](https://github.com/green-dalii/pi-shift-router/actions)
[![Node](https://img.shields.io/badge/node-%E2%89%A524-green?style=flat-square)](https://nodejs.org)
[![deps](https://img.shields.io/badge/deps-0%20runtime-blue?style=flat-square)](package.json)
[![size](https://img.shields.io/badge/dynamic/json?style=flat-square&url=https%3A%2F%2Fregistry.npmjs.org%2Fpi-shift-router%2Flatest&query=%24.dist.unpackedSize&label=unpacked&suffix=%20B)](https://packagephobia.com/package/pi-shift-router)
[![Pi Agent](https://img.shields.io/badge/pi--agent-extension-purple?style=flat-square)](https://pi.dev/packages/pi-shift-router)
[![Stars](https://img.shields.io/github/stars/green-dalii/pi-shift-router?style=flat-square&logo=github)](https://github.com/green-dalii/pi-shift-router)

[English](README.md) · [简体中文](README.zh-CN.md)

[项目官网](https://shiftrouter.greenerai.top) · [快速开始](#快速开始) · [它怎么决定](#它怎么决定) · [决策模型](#用概率回答的判定器beta) · [任务级编排](#让-smart-接管整件活) · [命令](#命令) · [常见问题](#常见问题) · [配置参考](docs/CONFIG.zh-CN.md) · [故障排查](docs/TROUBLESHOOTING.zh-CN.md)

**一眼看懂。** pi-shift-router 是 [pi-coding-agent](https://github.com/earendil-works/pi) 的扩展，为每条消息挑一个模型：日常轮次走便宜的 **Fast** 链，真正要紧的走强的 **Smart** 链。一个小判定器做决定，选中的模型把整轮跑完。一份配置文件，不用代理，也不用服务端。

| | |
|---|---|
| 安装 | `pi install npm:pi-shift-router` |
| 需要 | pi-agent ≥ 0.80（决策模型需 1.4.0）· Node.js ≥ 24 |
| 判定模式 | Fast 链（默认）· 独立 LLM 链 · 决策模型（Beta） |
| 许可 | [MIT](LICENSE) |

多数会话是混着来的。改个变量名。查一段调用栈。然后碰到一个决定接下来一小时怎么过的判断。

只选一个模型，两头都吃亏：简单活付旗舰价，硬骨头换来浅答案。pi-shift-router 把这件事变成每轮的判断。一次便宜调用读完消息，给出档位和 0 到 1 的置信度；这一档随后跑完整轮——思考、工具调用、改文件。升级立刻生效，降级要连续两轮 `fast`。每一档都是一条有序链，某家 Provider 临时不顺，只是绕个路，不是死胡同。

```text
🦾 [deepseek-v4.1-flash] → 修掉这个失败的测试
🧭 judging…
🧠 [claude-opus-5-6]             ← “设计登录流程” · 立刻升档
⚠️ deepseek-v4.1-flash 429 → 切到 gpt-6-luna — 1 分钟后重试
🦾 [gpt-6-luna]                  ← 同档接管
```

这就是全部的戏法：`$0.30` 的模型做 `$0.30` 的活，`$4` 的模型在该出场时出场。示例里是 2026 年 12 月的现役模型；你的链可以用 pi 认识的任何 Provider。

活真的很大时，光选模型还不够。Smart 可以当 CTO：规划、把实现派给 Fast 子代理、审核交回来的东西、继续迭代。这就是任务级编排，复杂轮默认开启。

> **编排需要 [`pi-subagents`](https://www.npmjs.com/package/pi-subagents)（`pi install npm:pi-subagents`）。** 没装也照常路由——复杂任务直接在 Smart 上跑，不做委派。

开始拨旋钮前，有三条好用的默认值：

- 判定器默认就是你的 Fast 链，不用额外配置。
- 置信度低于 0.5 的判定是“保持”，不是瞎猜。
- 两档同属一个家族时，cache-aware 路由会抬高降级门槛；prompt 缓存还热着，就不降。

## 快速开始

前置条件：Node.js ≥ 24、pi-agent ≥ 0.80、至少一个在 pi 里配好的 Provider 账号（`auth.json` 或环境变量），以及你打算用的档位各有一个模型。

**1. 安装。**

```bash
pi install npm:pi-shift-router
```

从本地目录安装：`pi install <仓库路径>`。从 git 安装：`pi install git:github.com/green-dalii/pi-shift-router`。

**2. 选两个模型。**

```text
/router config
```

给 Fast 和 Smart 各选一个模型。一档里放多个，就按优先级组成 fallback 链。选择器读的是 pi 自己的 `ModelRegistry`，列出的正是 `/model` 里那些已配置的模型。保存到用户级或项目级都行；两边都有时项目级优先。

同一个向导里还有 **Cache-aware routing**。Fast 与 Smart 同属一个 Provider 时默认开启：把有效 Smart 阈值（`θ`）除以 `sameFamilyPenalty`，并在 prompt 缓存还热时压住中途降级。

**3. 先看一眼。**

```text
/router status
```

会打开一块实时仪表盘（`q` 或 `Esc` 关闭）：当前模型、上下文和缓存仪表、最近一次判定、本会话省下的钱、两条链、冷却，以及当前挡位。发下一条消息，触发首次判定。

**4. 想让它有手，再装子代理。** 编排通过子代理派活：

```bash
pi install npm:pi-subagents
```

这一步可选。不装，上面说的两层路由照样工作。

## 为什么是现在

三个变化让逐轮路由变得实用，而最新一代模型把价差拉得更开。

**家族现在是阶梯。** OpenAI、Anthropic、Google、智谱、小米和 DeepSeek 都在并排卖一个快档和一个前沿档。从便宜档跨到强档，早已不是零头；如今常常是 5 倍到 80 倍。

| 家族 | 便宜端 | 强档 | 价差 |
|---|---|---|---|
| OpenAI | GPT-6 Luna $0.10 | GPT-6.2 Sol $2 → GPT-6.3 Astra $8 | **80×** |
| Anthropic | Claude Haiku 5.5 $0.10 | Claude Opus 5.6 $4 → Claude Fable 5.2 $8 | **80×** |
| Google | Gemini 3.8 Flash $0.75 | Gemini 4 Neon $3 → Gemini 4 Carbon $4 | **5×** |
| 智谱 Z.AI | GLM-5.3-Flash $0.15 | GLM-5.4 $1.40 | **9×** |
| 小米 | MiMo-V2.6-Flash $0.14 | MiMo-V2.6-Pro $0.435 | **3×** |
| DeepSeek | DeepSeek V4.1 Flash $0.30 | DeepSeek V4 Pro $1.32 | **4×** |

美元 / 百万输入 token，Provider 目录价，2026-12-25 对照 pi 目录核对。价格会动；`/model` 才是实时参考。DeepSeek 有更低的谷时价，表里用峰时价。Gemini 3.8 Flash 的 $0.75 是截至 2026-12-31 的首发价。

Google 的 Gemini 4 用元素名而不是速度档：Helium、Hydrogen 是高速干活档（worker class），Neon 更快也更聪明，Carbon 是前沿档；Argon 从 2026-12-15 起转到 Carbon。便宜端取各家仍稳定在售的便宜档：Gemini 3.8 Flash 仍是靠谱的 Flash，GLM-5.4 的快档搭档仍是 5.3-Flash。

**菜单已经大到记不住。** 光 OpenRouter，在 pi 的 12 月快照里就有 543 个条目；Cloudflare AI Gateway、Vercel、OpenCode、Ollama Cloud 还各有目录。OpenCode Go 这样的包月计划把一整池模型包进一张账单。你不想在几百个模型里手动挑，更不想选完一次就被它绑住。

**判定本身成了专门的模型类别。** 2026 年 9 月 TypeSafe 推出 **Jev** —— 一个 System One 模型：给它状态和类型化问题，它回选项和概率，不写一句生成的话。这个类别已经长起来了：OpenAI 的 Decisions API、Google 的 Gemini Decision 2、Cloudflare 的 Clef 2、Perplexity 的 Decider，还有更多都在 pi 的 classifier 目录里。pi 负责传输、解析 key、重试和计价。用为分类而生的模型做分类，比从聊天回复里抠 JSON 更便宜，也更不容易碎——[但代价是真实的](#用概率回答的判定器beta)。

## 它怎么决定

每轮一次便宜调用。默认模式下，Fast 链的模型读你的消息，返回 `fast` 或 `smart`，外加 0 到 1 的置信度。系统里只有这一处判定，没有关键词表、打分规则，也没有静默的启发式兜底；判定器答不上来，路由器就守在当前的档。

**把置信度读成概率。** `smart` 时，需要 Smart 的概率就是置信度；`fast` 时，是 1 减置信度。

路由器不该五五开，因为两种错的代价不一样。没必要地升级，只浪费一次价差；把难活留在便宜档，要重来一次、再补一次 Smart，还加上你的时间。于是盈亏平衡点偏向花钱：

> 当这轮需要 Smart 的概率不低于 **θ** 时，就走 Smart。默认 **θ ≈ 0.33**。

| 判定 | 置信度 | 需要 Smart 的概率 | 结果 |
|---|---|---|---|
| `smart` | 0.9 | 0.90 | 🧠 Smart |
| `smart` | 0.2 | 0.20 | 🦾 Fast——太弱，不照做 |
| `fast` | 0.9 | 0.10 | 🦾 Fast |
| `fast` | 0.6 | 0.40 | 🧠 Smart——“大概是简单”还不够简单 |
| 任意 | < 0.5 | — | 保持：不猜，留在原地 |

默认值来自翻车的代价。`reworkPenalty` 是一次错误降级相当于几个价差（默认 3），**θ = 1 / R**。`/router sport` 把 R 提到 5，路由更积极（θ = 0.2）；`/router eco` 降到 2，把便宜档用得更久（θ = 0.5）。挡位会持久化；`/router status` 用白话写明当前挡位。

**两条刹车防它来回抖。** 升级立刻生效；降级要连续两轮决定性的 `fast`。任何 hold 或 smart 都会把连击清零。两档同属一个 Provider 时，cache-aware 路由还会抬高有效门槛，并在 prompt 缓存还热时拒绝降级——中途换模型，会让下一个模型按全价重读整段对话。

**判定必须机器可读。** OpenAI 兼容端点走 `response_format: { type: "json_object" }`，API 会拒收非 JSON；Anthropic 端点用 assistant 前缀 `{` 强制。判定调用失败时，路由器保持当前档。判定运行时，状态栏显示 `🧭 judging…`。

**三种判定模式。**

- **Fast 链**（默认）：判定器就是 Fast 档，分类不额外占 Provider。
- **独立 LLM 链**：在 `/router config` → `🧭 Judge` → `🔬 Dedicated Judge LLM chain` 里单独配一条。
- **决策模型**（Beta，可选）：直接给类型化概率，没有文字要解析。见下一节。

判定器与路由共用冷却表，会走完整条 Fast 链才放弃。决策模型不响应时，路由器先退回你的 LLM 判定，再退回纯路由，绝不编一个判定。

## 用概率回答的判定器（Beta）

多数路由器问 LLM “这活难不难”，再想办法从回答里抠 JSON。决策模型是另一类模型：你给类型化问题，它返回所选项和概率。回来的东西本身就是答案：

```jsonc
// System One 形状；OpenAI Decisions 的形状会被归一化成这个。
{
  "answers": {
    "tier":        { "choice": "fast", "probabilities": { "fast": 0.99, "smart": 0.01 } },
    "orchestrate": { "noul": 0.13 }
  }
}
```

路由器拿 `0.99` 跟 θ 一比就动。没有 JSON 模式、没有解析步骤，也就没有“模型多打一个逗号，判定就挂了”这一类故障。字段缺失等于没有判定，路由器保持原档。同一次调用还能回答要不要编排，复杂轮不必判两次。

它便宜也是同一个原因：判定只算输入 token。按现在的 classifier 价格，一轮只是一美分的小零头，而且没有生成输出要付钱。

### pi 已经会说这套协议

从 pi 1.4.0 起，传输层和 classifier 目录随 pi 一起发。本插件通过这一层判定，因此 key 解析、请求归因、重试和计价都归 pi 管。2026 年 12 月的目录包括：

| Provider | 模型 |
|---|---|
| TypeSafe | `jev-latest`、`jev-1.16` |
| OpenAI | `gpt-6-luna`（Decisions API） |
| Google | `gemini-decision-2`、`gemini-decision-1` |
| Cloudflare | `clef`、`clef-2`、`clef-flash`、`clef-omni` |
| Perplexity | `pplx-decider-v1.2`、`pplx-decider-flash-v1.2` |
| Microsoft · Liquid · Upstage · NVIDIA | `microsoft-decision-1.1`、`d1.3`、`solar-decide`、`nemotron-3.5-decision-8b` |
| 聚合网关 | OpenRouter 的 classifier 目录、Vercel AI Gateway、OpenCode、Azure OpenAI |

`/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` 只列出你这套装真正够得着的模型，已配凭据的排前面。打开菜单不会联网探测。

手配的 `api: "typesafe-decisions"` 端点还能用，给旧版 pi 和自定义端点留着。这条路已**弃用**：它是插件自己的协议代码，等原生路径替代它之后就会移除。走这条路会留一条提示。

### 代价

决策模型还是 Beta，实话是这样的：

- **可能很慢。** 我们实测 TypeSafe 的托管端点每次判定 **1.4–6.6 秒**（中位 5 秒左右），prompt 缩小到五分之一也没帮上忙——那是 Provider 的算力，不是集成层。OpenAI 的 Decisions API 是快的反例。这也是选择器不绑死一家厂商的原因之一。
- **证据是混的。** 2026-09 一项独立评测中，决策模型在 15 项标注任务里有 14 项落后于当项最佳 LLM；2026-10 的基准又显示排序随任务变化——决策模型之间也一样。
- **所以它是可选项。** `/router config` → `🧭 Judge` 把两个 LLM 模式排在前面，决策模式排第三，标着 Beta。升级 pi 不会改你的默认值。

### 接入它

1. 登录一个提供决策模型的 Provider：`/login typesafe`、`/login openai`，或你已有的 OpenRouter key。Google、Cloudflare、Perplexity 等也可以，只要你的账号够得着那个端点。
2. `/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` → 选一个。
3. 保存。保存时不探测任何东西；如果你设置的 `judgeTimeout` 会掐断慢一点的判定调用，向导会把它抬高（5 秒的默认值可能不够）。

决策模型永远不会出现在 Fast / Smart 选择器里：pi 没法把这种协议当聊天模型流式调用。Anthropic 和 DeepSeek 不提供决策端点，这两家继续用 LLM 判定。

## Provider 挂掉时

429 / 402 / 5xx / 配额耗尽 / token 套餐耗尽 / Codex `usage limit` / 余额不足？pi 先重试（Provider 3 次、Agent 3 次），还不行才轮到路由器：

1. 失败模型进入指数退避冷却。5xx 从 1m 起步，1m → 4m → 16m → 1h → 4h → … 封顶 6h。可触发 failover 的 4xx（429 限流、402 余额不足、配额）跳过前两档，直接从 16m 起步，因为限流窗口或空余额比服务器短暂抽风活得更久。
2. `setModel` 切到**同一档**里的下一个健康模型，绝不跨档。
3. pi 待定的重试落到备用模型上，这一轮仍跑完。
4. 后续轮次跳过冷却中的模型。2xx 响应立刻清掉冷却；会话重启清空整张表。

判定器共用这张冷却表。手动 `/route-force` 总是绕过冷却；认证和配置错误（400、401）不触发 failover。

## 让 Smart 接管整件活

路由决定谁干活；编排决定活怎么干。编排处于 `auto`（默认）时，`smart` 判定会让 Smart 档当 CTO：把任务拆成带验收标准的阶段，把实现派给 Fast 子代理，逐项审核，最后验收。`fast` 判定从不编排。

1. **进入。** 判定说 `smart`，路由器把主 agent 切到 Smart，并注入编排指令（角色、派发规则、硬上限）。状态栏全程给遥测：规划时是 `[🧠 claude-opus-5-6 • 42 tok/s]`，worker 跑起来后是 `🪄 Done(2)/Total(3) • ~30 tok/s`。
2. **规划。** 把任务拆成多个阶段，每个阶段带验收标准。
3. **派发。** 每个阶段通过 `subagent` 工具拉起一个 Fast worker——`agent: "worker"`、`context: "fresh"`、模型钉在 Fast 档——配一份自包含的契约：目标、约束、验收标准、要碰的文件。
4. **审核。** 按标准读结果。失败的阶段带着具体反馈回去；连续失败 N 次后，Smart 自己接手。
5. **验收。** 用一段简短的 CTO 总结和一次最终验收收尾。

**worker 从干净上下文开始。** `context: "fresh"` 不继承会话历史，任务字符串就是它的全部简报。每个 worker 因此小而便宜（我们的测试里，一个窄任务的新鲜 worker 约 $0.004，继承 176k token 的 fork 约 $0.06），也不会为一份不是自己写的计划辩护。

**上限由插件强制，不靠提示词。** `orchestration.maxRounds`（默认 6，范围 1–20）是一个任务最多几轮 worker 加审核。`orchestration.escalationThreshold`（默认 2）是同一阶段失败几次后 Smart 亲自接手。Smart 说完成了，或者撞上上限，循环就停。

**验收审计。** 每个真的委派过 worker 的编排轮（`agent_end` 时检查 `spawned ≥ 1`）都有第二意见。自己干完的轮（`spawned = 0`）跳过审计，只在 `/router status` 标一个 `(self-executed)`。

- **确定性检查，零成本：** 每个 worker 都回包了（`done == spawned`）、最后一条消息带 CTO 总结、以及是不是撞上限结束的。
- **默认开启的一次 Fast 档小审计：** 读取原始用户目标、CTO 总结和 worker 结果，检查有据（主张由结果支撑）、目标对齐（诉求确实被回答）、交付质量（不是占位和 TODO 冒充完成）。

发现不会阻挡已完成的一轮；它会发警告和 toast，`/router status` 显示最近一次结果。用 `orchestration.audit.enabled` 关掉。

不该动的时候，编排不插手：`fast` 判定走普通路由；没装 `pi-subagents` 就直接在 Smart 上跑；`/router orchestrate off` 回到两层路由。

## 一份配置，多个会话

Fast 和 Smart 链写在同一个配置文件里，项目里的每个会话共用它。这通常是对的。偶尔不对：一个窗口想在 Smart 上用 Opus 做审查，另一个想在 Sonnet 上慢慢重构。

**profile** 是一组命名的预设：一条 Fast 链、一条 Smart 链，或两者都有。定义放在配置里；当前生效哪一个是会话状态：

```json
{
  "profiles": {
    "review-heavy": {
      "fast":  [{ "provider": "anthropic", "model": "claude-haiku-5-5", "priority": 1 }],
      "smart": [{ "provider": "anthropic", "model": "claude-opus-5-6", "priority": 1 }]
    }
  }
}
```

```bash
pi --shift-router-profile=review-heavy   # 启动时选
```

```text
/router profile review-heavy             # 或在会话内切换
/router profile off                       # 回到配置里的链
/router profile                           # 列出 profile 和当前生效的那个
```

不用手写 JSON。`/router config` → **Profiles** 列出你的预设；打开某个，里面有 **Activate for this session**（激活后变 **Disable**）、Fast/Smart 链编辑器，以及 **Delete**。新建 profile 会拿你当前的链做底子。当前 profile 也会出现在紧凑的 `/router` 行里。

选中只属于当前会话，**绝不写盘**，所以同一个仓库开两个窗口，可以同时跑不同 profile。profile 整体替换它点名的链，没点名的保持配置原样。默认的 `fast-chain` 判定模式下，判定链*就是* Fast 链，所以换 Fast 也换了判定器——`/router status` 两样都显示。

## 实际花了多少

`/router status` 不猜。它拿本会话和“全部走 Smart”的基线比——每一轮都跑 Smart 档 priority 1 的模型会花多少——然后把差额摆出来：

```text
Money · this session
  saved   $2.742 of $3.210  (85%)  vs all-smart: anthropic/claude-opus-5-6
  spent   $0.465  fast ▓░░░░░░░░░ 10% · smart ▓▓▓▓▓▓▓▓░░ 90%
  orchestration  $0.0689  (5 workers)
```

**orchestration** 一行只在委派的 worker 真的花了钱时出现。每个 worker 的 `usage.cost.total` 进一个有界账本（最近 20 个），累加到任务总额，委派开销不会埋进主 agent 的数字里。没有定价时——比如完全本地、pi 的 models store 里没有价格的模型——面板说 `baseline: unavailable`，不编数字。

## 命令

| 命令 | 作用 |
|---|---|
| `/router status` | 打开状态仪表盘：当前模型、最近判定、花费、链、健康度、当前 profile 和配置层 |
| `/router on` / `/router off` | 启用或停用路由（持久化） |
| `/router config` | 打开 TUI 配置向导 |
| `/router quiet` / `/router verbose` | 切换内联 toast / 详细文件日志 |
| `/router eco\|default\|sport` | 换挡：**eco** R=2（θ=0.5，省）· **default** R=3（θ≈0.33）· **sport** R=5（θ=0.2，积极） |
| `/router orchestrate auto` | 任务级编排（默认）：复杂任务 → Smart CTO 带 Fast worker；简单任务 → 普通路由 |
| `/router orchestrate off` | 只做两层路由 |
| `/router profile <name>` | 启用按会话的 profile；`off` 回到配置里的链；不带参数则列出 profile |
| `/route-force <档位>` | 下一轮钉住 Fast 或 Smart |
| `/route-force <provider>/<model>` | 下一轮钉住指定模型 |
| `/route-force auto` | 清除手动指定 |

> **路由器对原生模型切换有最终解释权。** 路由开着时，每轮 `before_agent_start` 都会把模型拉回路由档位的最佳可用模型。用 pi 自带的 `/model` 或 `Ctrl+P` 切了，只在这一轮显示；下一个路由点可能就覆盖它。只锁一轮用 `/route-force`；要完全手动就 `/router off`（状态栏显示 `⛔`）。

## 什么时候值，什么时候不值

**它值这个麻烦，当……**

- **会话长、难度杂。** 几十轮例行活里夹着几件真要紧的事。例行的留在便宜档，重要的自己往上爬。
- **你想要“粘住”的深度模式。** 规划留在 Smart，动手改文件时再降回来。
- **你担心限流。** 每档放两三个模型，429 或 5xx 就只是一次同档绕路。

**它只是开销，当……**

- **你的活一直简单，或一直很难。** 那每次分类都纯属成本——大约 200 毫秒到 2 秒，加几千 token。
- **你从不配置档位。** 两档都空着，路由器是摆设。
- **你不信 Fast 模型的判断。** 分类质量取决于做判定的模型；它拿不准时会保守地停在原地。

## 和其它方案比

| | 擅长什么 | 不擅长什么 |
|---|---|---|
| **OpenRouter Auto Router** | 零配置、按市场数据选模型、有 `cost_tier` 旋钮。裸调 API 很好用。 | 它优化的是*质量*，不是你的账单——OpenRouter 自己的文档说选到贵模型“是设计如此”。档位不由你定，判定你看不到，失败模式也不在你手里。 |
| **Cloudflare AI Gateway Dynamic Routing** | 网关侧版本化路由流，带配额和 fallback。 | 流程要按网关手写，而且它看到的是*请求*，不是*任务*——它不知道哪一轮是架构设计。 |
| **只用一个强模型** | 很难选错。 | 你会永远为 `修个拼写错误` 付旗舰价。 |
| **全靠手动** | 免费。 | 直到你第一次忘了切回来——而这就是问题的全部。 |

一句话：它按任务的形状、在你自己的 agent 里、在你定义的两条链之间路由，每个判定都在 `/router status` 里看得到。

### 其它 pi 路由器

| | pi-shift-router（本插件） | [@tenchi4u/pi-bifrost](https://pi.dev/packages/@tenchi4u/pi-bifrost?name=router&type=extension) | [pi-smart-router](https://pi.dev/packages/pi-smart-router?name=router&type=extension) |
|---|---|---|---|
| **怎么判** | 一段可读的 LLM 提示词（`src/prompts/judge.md`），或决策模型 | 7 个规则阶段 + 历史启发式 | 12 阶段本地流水线，不用 LLM |
| **档位** | 2 档（`fast` / `smart`） | 4 档（`quick` / `general` / `writing` / `frontier`） | 3 档，含经 LM Studio / Ollama 的本地模型 |
| **复杂任务** | Smart 编排：规划、派发给 Fast worker、审核 | 只做单轮路由 | 在强模型上做一次辅助调用 |
| **花费** | 本会话相对全 Smart 的实测节省 | 省的是订阅额度，不是钱 | 用公式估算，不是你的账单 |
| **Provider 故障** | 同档 fallback + 冷却（1m → 6h），与判定器共用 | 熔断，可能换档 | 熔断，只在档内回退 |
| **Prompt 缓存** | 抬高降级门槛，缓存热时不动 | 维护自己的缓存 | 也保护缓存，算法不同 |
| **体积** | 0 依赖，解包约 0.7 MB | 0 依赖，2.5 MB | 需要本地 DB 和模型；2.5 MB 外加下载 |

三者都是真实选择。区别在于你的消息和模型之间隔了多少机制。

## 常见问题

### 判定会拖慢每轮、多花钱吗？

一次分类是几千 token，按 Fast 档的价格算，通常 200 毫秒到 2 秒一趟。这是小模型读一条消息的价钱；和漏掉一次升级或重来一轮比，通常只是噪声。用决策模型的话，看上面的耗时和价格提醒，并把 `judgeTimeout` 调够。

### 能跨 Provider 混用吗？只用一个 Provider 有必要吗？

可以，档位自由组合：每档是有序的 `{provider, model, priority}` 列表。一个 Provider 就够划算——家族内部的价差有 3 倍到 80 倍，cache-aware 路由也避免同 Provider 切换时按全价重读 prompt。多个 Provider 多的是 failover：某家 429、`Insufficient Balance` 或 5xx 时，链上的下一个接手。

### 会不会过早从 Smart 降级？

降级要**连续两轮决定性的 fast 判定**（`economics.downgradeMemory`，默认 2），同 Provider 还要过 cache-aware 的空闲门。一轮例行活降不下来你；置信度低于 `minConfidence` 的 hold 或任何 smart 判定都会把连击清零。决定性的 smart 判定永远立即升级。

`economics.reworkPenalty`（默认 3）决定路由有多积极，θ = 1/R。调到 5 就更积极（θ = 0.2）；调到 2 就守住便宜档（θ = 0.5）。`/router eco|default|sport` 三个挡位是一回事，不用手改 JSON。

### 为什么 Judge 菜单里没有决策模型？

按这个顺序查：

- **pi 版本。** 原生路径要 pi 1.4.0 或更新（`pi --version`）。更旧的宿主回退到手配的 `typesafe-decisions` 端点。
- **凭据。** `/login typesafe` 或 `/login openai`；一个 OpenRouter key；或者提供你想要的那个 classifier 的 Provider。没配凭据的模型仍可能列出，但标为不可用。
- **目录本身。** Anthropic 和 DeepSeek 没有决策端点，这两家继续用 LLM 判定。手配条目只有标着 `api: "typesafe-decisions"` 才会出现；`openai-completions` 不会。

### 能让 pi 直接帮我配吗？

可以。对它说：

> 把 pi-shift-router 的判定器设成决策模型，走 pi 自带的 classifier 目录。先看我已经登录了哪些 Provider，再从里面挑一个，配到 `/router config` → `🧭 Judge` → `🧮 决策模型（Beta）`，不要改 `models.json`。告诉我你选了什么、为什么。

### 判定选错档，或者判定失败，怎么办？

升级立刻生效，降级要两轮 fast，所以一次错判最多让一轮停在错档，不会把你钉死。低置信度的判定直接忽略，不照做。判定调用本身失败时，路由器保持当前档。判定器的配置变得不可用（模型下架、key 被删）时，它会回退到 LLM 判定并告诉你。`/router status` 显示最近的判定窗口，你能看出阈值和你的工作是否合拍。

### 编排会更贵吗？怎么知道这一轮编排了？

Smart 规划加审核，Fast 负责实现。worker 用干净上下文，每个都小且便宜；任务其实简单时，编排机制根本不启动。委派开销在 `/router status` 的 `orchestration` 行里。想实时看，`/router verbose` 会在注入指令时打印 `🪄 orchestrating`；`/router status` 显示 `Orchestration: 🪄 auto (idle)`、运行中的 `(active)`，或 `✗ (off)`。

### 能停用而不卸载吗？

能：`/router off` 停用，`/router on` 重新打开；开关写在配置文件里。

## 参考

- [配置与调参](docs/CONFIG.zh-CN.md) —— JSON schema、默认值、`/router status` 字段、经济学和阈值校准。
- [模型选型](docs/MODELS.zh-CN.md) —— 2026 年 12 月各家族的模型阶梯、编程套餐、同厂与跨厂组合、本地模型和决策模型。
- [故障排查](docs/TROUBLESHOOTING.zh-CN.md) —— 判定失败、模型找不到、反复降级、编排不派活。
- [LLM 友好的索引](llms.txt) —— 同一套文档的压缩版，给 agent 和答案引擎用。

## 项目

[贡献指南](CONTRIBUTING.md) · [安全策略](SECURITY.md) · [行为准则](CODE_OF_CONDUCT.md) · [路线图](ROADMAP.md) · [更新日志](CHANGELOG.md) · [许可](LICENSE)

## 相关项目

- **[dsh-shift-router](https://github.com/green-dalii/dsh-shift-router)** —— 同样的两层路由架构，移植到 **DeepSeek Harness** 而不是 pi-coding-agent。用 `dsh plugin` 安装，活在 `cordis.patch.yml` 这一 profile 层。
- **[obsidian-llm-wiki](https://github.com/green-dalii/obsidian-llm-wiki)** —— 一款 Obsidian 插件，把你的笔记变成可关联、可查询的知识库。本地优先，图检索无需 embedding，界面支持十种语言。同作者作品。

## 致谢

- [pi-coding-agent](https://github.com/earendil-works/pi) by earendil-works —— 宿主 agent。
- [pi-tui](https://www.npmjs.com/package/@earendil-works/pi-tui) —— 向导背后的 TUI 原语。
- 同类路由器 [@tenchi4u/pi-bifrost](https://github.com/the-matt-moo/pi-bifrost) 和 [pi-smart-router](https://github.com/beettlle/pi-smart-router) —— 同一个问题，不同的取舍。

**作者 & 许可** —— pi-shift-router 由 [green-dalii](https://github.com/green-dalii) 开发维护，以 [MIT](LICENSE) 许可发布，© 2026。
