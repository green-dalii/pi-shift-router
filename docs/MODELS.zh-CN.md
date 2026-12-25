# 模型选型

> 适用版本 pi-shift-router v1.10.0 · 最近校对 2026-12-25 · [English](MODELS.md)

> **这一篇教的是怎么挑，不是该贴哪个 ID。** Provider 怎么配是你自己的事。路由器直接读 pi 自己的模型目录（`ctx.modelRegistry.getAvailable()`），所以 `/router config` 显示的列表和 `/model` 完全一致，只含 pi 已配鉴权的 Provider（auth.json / 环境变量 / `models.json` 命令 / 运行时登录）。拿不准的时候，那里就是答案。

模型名字会变，价格变得更快。下面所有表都是 **2026-12-25** 的快照，取自各 Provider 的标准价和 pi 目录。把 ID 和数字当作方向；`/model` 和 `/router config` 才是实时答案。

## 当下的模型阶梯

| 家族 | 快档 / worker 档 | 强档 / 前沿档 | 这个月变了什么 |
|---|---|---|---|
| **Anthropic** | Claude Haiku 5.5 — $0.10 | Claude Sonnet 5.6 — $2 → Claude Opus 5.6 — $4 → Claude Fable 5.2 — $8 | 5.6 这轮更新（12-21）没有改阶梯。Haiku 干高频活；Opus 是官方推荐的长程编码默认档；Fable 留给最难的推理和长程 agent 工作。 |
| **OpenAI** | GPT-6 Luna — $0.10 | GPT-6.1 Terra — $1 → GPT-6.2 Sol — $2 → GPT-6.3 Astra — $8 | GPT-6.3 Astra 是当季旗舰（不是 6.2）。Luna 是同家族的走量档；Terra 和 Sol 是中间台阶。 |
| **Google** | Gemini 3.8 Flash — $0.75（或 3.5 Flash Lite — $0.30） | Gemini Helium / Hydrogen — $1.50 → Gemini 4 Neon — $3 → Gemini 4 Carbon — $4 | Gemini 4 把 Flash / Pro 改成了元素名。Helium（12-18 GA）接替 Hydrogen，成为高速干活档，定位是给 Neon 或 Carbon 当 worker。Neon 是更快的高智能选择；Carbon 是前沿推理档；Argon 从 12-15 起转到 Carbon。 |
| **智谱 Z.AI（GLM）** | GLM-5.3-Flash — $0.15 | GLM-5.4 — $1.40 | 5.4 是最新的正代，目录价和 5.3 一样。还没有 5.4-Flash，所以 5.3-Flash 仍是便宜搭档。FlashX（$0.37）卡在中间。 |
| **小米（MiMo）** | MiMo-V2.6-Flash — $0.14 | MiMo-V2.6-Pro — $0.435（Pro-UltraSpeed — $4.35） | Flash 是走量编码档；Pro 是质量台阶；UltraSpeed 的价钱已经是前沿档，不该当默认 Smart。 |
| **DeepSeek** | DeepSeek V4.1 Flash — $0.30 峰时 | DeepSeek V4 Pro — $1.32 峰时 | Flash 的 1214 更新 12-14 上线，API 别名仍是 `deepseek-flash`。谷时价是峰时的一半。Pro 在目录里还没有比 0813 更新的构建。 |
| **月之暗面（Kimi）** | Kimi K2.7 Code — $0.95（正在退役） | Kimi K3.1 Pro — $2 → Kimi K3 — $3 | K3.1 Pro 是当前的长上下文模型。K2 系列对新用户关闭并走向退役，所以 K2.7 Code 只是过渡期的便宜选择，不是长期方案。 |

美元 / 百万输入 token，Provider 目录价，DeepSeek 取峰时。Gemini 3.8 Flash 的 $0.75 是截至 2026-12-31 的首发价。价格和可用性每月都变。GPT-6.3 Astra 和 Claude Fable 5.2 是 $8 的前沿档；Claude Opus 5.6（$4）和 GPT-6.2 Sol（$2）通常能用更低的价格把编码活干好。

十二月的目录里还有：**Qwen4 Max**（阿里 11-16 发布的最新旗舰），便宜一档是 **Qwen3.8 Flash**，小开源权重选项是 **Qwen4 35B A3B**；**Mistral Large 4** 和 **Mistral 5 Flash / Nano**；**MiniMax M4** 和 **M3.1 Flash**；Meta 的 **Muse Spark 1.3** 和 **Muse Ember 1.1**；还有 xAI 的 **Grok 4.7**。Grok 现在目录里没有真正的便宜档，把它放 Smart，Fast 另找别家。

## 三个命名陷阱

**档位词比版本号大。** Claude Fable 5.2 在 Claude Opus 5.6 之上；GPT-6.3 Astra 在 GPT-6.2 Sol 之上。先读 Haiku / Sonnet / Opus / Fable 和 Luna / Terra / Sol / Astra，再读数字。低阶家族里的新版本，仍然是低阶家族。

**Google 的 Gemini 4 是元素名，不是速度档。** Helium 和 Hydrogen 站在高速干活位，Neon 是更快的高智能档，Carbon 是前沿档。这些名字里没有“Pro”。看角色，不要看原子序数。

**“Flash”不是跨厂商统一的阶梯。** 在 Z.AI、DeepSeek、小米，它是便宜档；在月之暗面，便宜的编码模型是 K2.x Code（正在退役），上面才是 K3.1 Pro；Mistral 现在有 Flash、Nano 和更大一号的 Large 4；xAI 根本没有便宜档 Grok。同一家内部的规律稳定，跨厂商要看产品页。

## 两条经验法则

> **Fast 档**：直接选 Provider 当季的 Flash / Luna / Haiku / Mini 系列。2026 年的这一档已经不是玩具：GPT-6 Luna、Claude Haiku 5.5、DeepSeek V4.1 Flash，就能接住大多数日常编码。
>
> **Smart 档**：选 Provider 的 Opus / Fable / Astra / Sol / Carbon / Neon / Max / Pro 系列。Smart 尽量走云；以我们的经验，统一内存不到约 128 GB 的本地 Smart 很难赢过一份包月套餐。

## Pattern 1 — 编程套餐（一个 key 走多模型）

一份月费换一个模型池，通过 OpenAI 或 Anthropic 兼容的 API key 交给你。把它接进 pi、Claude Code、Codex、OpenCode、Cline、Aider，或者任何会说这套协议的工具。

| 套餐 | 快档选择 | 强档选择 | 说明，2026 年 12 月 |
|---|---|---|---|
| **Kimi Code**（月之暗面） | K3 / K2.7 Code | Kimi K3.1 Pro | Plus → Ultra 四档，¥99–1,399/月。Plus 起可用 K3；K3.1 Pro 的权限和额度看当前套餐。 |
| **GLM 编程套餐**（智谱） | GLM-5.3-Flash | GLM-5.4 | 面向 Claude Code、Codex、OpenCode、Cline 等 agent 的分档编程套餐。套餐价格和 credits 规则会变，买之前看官方页面。 |
| **Qwen Code / Token Plan**（阿里） | Qwen3.8 Flash（或 Qwen4 35B A3B） | Qwen4 Max | 按 credits 计费的套餐，覆盖 Qwen 及其他旗舰。Qwen4 Max 12-22 加入 Token Plan；中国区个人版活动价 ¥19.5/月起。额度和地区看当前页面。 |
| **OpenCode Go** | GLM-5.3-Flash · GPT-6 Luna | Grok 4.7 · Kimi K3.1 Pro · Qwen4 Max · GLM-5.3 | **$10/月** Go，**$40/月** Go Plus，后者额度更高。OpenAI-compatible；官方模型清单随版本变化。 |
| **GitHub Copilot** | 套餐内可用模型 | 套餐内前沿模型 | 各档月度带 AI credits（Free、Pro、Pro+、Max、Business、Enterprise）。走 `api.githubcopilot.com`；接进路由器前先读条款。 |

`smart` 这一列指的是**前沿级别**，不是“套餐里带什么就算什么”。一个轻量套餐如果给了 GLM-5.3-Flash 和 GPT-6 Luna，能做出很好的 Fast 档；这不代表它们就能当 Smart 档。上面的价格和配额核对于 2026 年 12 月，而且变得很快——以 Provider 自己的页面为准。**对路由器来说，标准只有一条：能说 OpenAI-compatible API。** 一个 tier 条目只写 `provider` / `model` / `priority`（`ModelRef`）；`baseUrl`、`apiKey` 和 Provider 专属接线来自 pi 的模型目录——`auth.json`、环境变量或 `models.json`——不在 tier 配置里。

## Pattern 2 — 按量付费网关

| 网关 | 你能拿到什么 | 为什么选它 |
|---|---|---|
| **OpenRouter** | 几百个文本模型，还有自己的 auto router | 目录最全。auto router 优化的是*质量*，不是你的账单（他们的文档说选到贵模型“是设计如此”）——所以你应该把**某一档**指向 OpenRouter，而不是把整个路由器架在它上面。 |
| **OpenCode Zen / Go** | 按量付费模型，或经 Go 拿包月池 | 一张账单走多家；Go 是低月费的订阅选项。 |
| **Vercel AI Gateway** | 上面这些通过一个网关 | 你已经在 Vercel 生态时最方便。 |
| **阿里 Token Plan / Qwen Cloud** | Qwen4 Max、Qwen3.8、DeepSeek、Kimi 等旗舰一个 key | 按 credits 计费；中文优先或 Qwen 用得多时顺手。 |
| **Ollama Cloud** | Ollama API 上的云端开放模型——GLM-5.4、Kimi K3.1 Pro、DeepSeek V4 Pro、Mistral Large 4 等 | 同一套本地 Ollama API，GPU 更大。 |
| **Nebius Token Factory** | DeepSeek、Kimi、GLM、Qwen | 开放权重模型里价格有竞争力的一条路。 |

**所有网关共通的提醒：** 当某一档指向网关，网关的限流和可用性就成了后面每个模型的共同故障点。网关一挂，整条链一起挂。**关键 fallback 要指向不同的网关**，不要同一个网关放两次。

## Pattern 3 — 同 Provider 自带阶梯（最简）

一个 Provider、一张账单、一个限流池。已经有某家付费账户、不想多 key 管理，就用这个。

| Provider | `fast` | `smart` |
|---|---|---|
| **Anthropic** | Claude Haiku 5.5 | Claude Sonnet 5.6 → Claude Opus 5.6 → Claude Fable 5.2 |
| **OpenAI** | GPT-6 Luna | GPT-6.1 Terra → GPT-6.2 Sol → GPT-6.3 Astra |
| **Google** | Gemini 3.5 Flash Lite → Gemini 3.8 Flash | Gemini Helium / Hydrogen → Gemini 4 Neon → Gemini 4 Carbon |
| **阿里 Qwen** | Qwen3.8 Flash · Qwen4 35B A3B | Qwen3.8 Max → Qwen4 Max |
| **DeepSeek** | DeepSeek V4.1 Flash | DeepSeek V4 Pro |
| **智谱 GLM** | GLM-5.3-Flash | GLM-5.3-FlashX → GLM-5.4 |
| **月之暗面 Kimi** | K2.7 Code — 正在退役 | Kimi K3 → Kimi K3.1 Pro |
| **小米 MiMo** | MiMo-V2.6-Flash | MiMo-V2.6-Pro → Pro-UltraSpeed |
| **Mistral** | Mistral 5 Flash / Nano | Mistral Large 4 |
| **xAI（Grok）** | — | Grok 4.7 |

具体的模型 ID 每次发版都会变，档位的位置不会。装好之后**跑一次 `/model`**，看你的账号把每一档的当前版本叫什么。

## Pattern 4 — 跨 Provider 拼装（每档选最强的）

编码的一个好起点是 Fast 用 **DeepSeek V4.1 Flash**，Smart 用 **Claude Opus 5.6**：一个便宜的主力，一个强的审查者，两个故障域。要是你想只留一张账单，就换成 **GPT-6 Luna** 配 **GPT-6.2 Sol → GPT-6.3 Astra**，或者 Anthropic 的 **Haiku 5.5 → Opus 5.6**。

| 场景 | `fast` | `smart` |
|---|---|---|
| Coding + 最低价 | DeepSeek V4.1 Flash · GPT-6 Luna | Claude Opus 5.6 · GPT-6.2 Sol |
| Coding + 多 Provider fallback | DeepSeek V4.1 Flash + GLM-5.3-Flash + GPT-6 Luna | Claude Opus 5.6 + GPT-6.2 Sol + Kimi K3.1 Pro |
| Coding + 包月 | OpenCode Go 的 GLM-5.3-Flash · GPT-6 Luna | OpenCode Go 的 Grok 4.7 · Kimi K3.1 Pro · Qwen4 Max |
| 1M 上下文、长 repo 或 PDF 研究 | Gemini 3.8 Flash · DeepSeek V4.1 Flash | Kimi K3.1 Pro · Gemini 4 Carbon / Neon · Claude Opus 5.6 |
| 多模态（图 / 视频） | 任意当季多模态 Flash 档 | Gemini 4 Carbon / Neon · Claude Opus 5.6 |
| 多语言、中文优先 | Qwen3.8 Flash · GLM-5.3-Flash | Qwen4 Max · GLM-5.4 |
| 欧洲 / GDPR 优先 | Mistral 5 Flash / Nano | Mistral Large 4 |

具体选哪一行没那么重要，重要的是这个形状：**两档可以来自不同 Provider。** 价差替你买单，Provider 差异让某家一个糟糕的下午不至于停掉你的会话。DeepSeek 的谷时折扣也让 Flash 在非高峰时段更便宜——把预算压在这上面之前，先看当前的时段表。

## 本地模型按显存 / 统一内存分级

本地跑 `fast` 是这台路由器最甜的用法：同一个模型每轮都在跑，省下来的钱会复利。以我们的经验，统一内存不到 128 GB 的本地 Smart 很难值回票价。

> **量化不是可选项。** 真正跑本地几乎都是 **q4_k_m / NVFP4 / MXFP4 / AWQ-int4 / 1–2 bit ternary**；fp16 是 benchmark 产物。MoE 型号名里的 `AxxB` 是**每个 token 激活的参数**（算力），不是磁盘体积——q4 文件存**每一个** expert，体积按**总量**算。

| 硬件 | 本地 `fast` 候选 | 量化 |
|---|---|---|
| **≤ 32 GB**（RTX 4070 12 GB、RTX 4090 24 GB、M3 Pro 18 GB、M4 Pro 24 GB） | 8–27 B 稠密模型或小 MoE——Qwen3.8 27B、Gemma 4 31B、Liquid LFM2.5-24B-A2B、Granite 4.2 8B | q4_k_m / NVFP4 |
| **32–128 GB**（M2 Ultra 64 GB、A100 80 GB、RTX 6000 Ada 48 GB、RTX 4090 ×2） | 30–35 B、后训练强的 q4，或者 70 B 级别压到更低位宽——Qwen4 35B A3B、Gemma 4 31B、更高精度的 Qwen3.8 27B | q4_k_m / NVFP4 / q4 |
| **≥ 128 GB**（M3 Ultra 192 GB、M2 Ultra 192 GB、DGX Spark 128 GB） | 高质量 27–35 B 跑 q8，或者大 MoE 跑 1–2 bit ternary——MiMo-V2.6-Flash（总量 309B，激活 15B），挑一个放得下的量化 | q8 / q4 / 2-bit ternary |

常用、能提供 OpenAI-compatible API 的运行时：**ollama**（`ollama run <model>` → `:11434`）、**LM Studio**（MLX + GGUF）、**vLLM**、**llama.cpp / llama-server**、**exo**、**llamafile**。路由器对运行时没有特殊绑定。

**Judge 必须能返回 JSON。** OpenAI 兼容端点用 `response_format: { type: "json_object" }`；Anthropic 端点没有原生 JSON mode，改用 assistant prefill（`{`）。默认的 `fast-chain` 模式下，Judge **就是** Fast 链。想用云端模型判定，设置 `routing.judge.mode: "custom"`，并把模型列进 `routing.judge.models`（向导：`🧭 Judge` → `🔬 Dedicated Judge LLM chain`）。本地 Judge 每轮多花约 0.5–2 秒。本地 Fast 配云端或本地 Smart 是个好组合——把 Judge 放在你最信得过的模型上，如果那是 Smart 模型，就用 `custom`。

## 决策模型（仅作 Judge）

决策模型是另一类模型：用概率回答类型化问题，不生成文本。它们不能跑你的任务——路由器只拿它们当 Judge，也永远不会出现在 Fast / Smart 选择器里。

pi ≥ 1.4.0 时，下表来自 pi 的 classifier 目录，所以 `/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` 列出的就是你的凭据能够到的范围：

| Provider | 模型 | 说明 |
|---|---|---|
| TypeSafe | `jev-latest`、`jev-1.16` | 参考实现。带概率的类型化答案；不生成输出。 |
| OpenAI | `gpt-6-luna` | Decisions API（`/v1/decisions`）；$0.10/百万输入，输出不计费；单请求最多 400 个问题。 |
| Azure OpenAI | `gpt-6-luna` | 同形状，`api-key` 鉴权，`/openai/v1/decisions`；仅美国区，不含 East US 2。 |
| Google | `gemini-decision-2`、`gemini-decision-1` | Gemini Decision 2 于 2026-12-15 GA。 |
| Cloudflare Workers AI | `clef`、`clef-2`、`clef-flash`、`clef-omni` | Clef 2 是更新的一代；Flash 是便宜搭档。 |
| Perplexity | `pplx-decider-v1.2`、`pplx-decider-flash-v1.2` | 27B / 4B 的 decider；网关目录里还有 v1.3。 |
| Liquid · Microsoft · Upstage · NVIDIA | `d1.3`、`microsoft-decision-1.1`、`solar-decide`、`nemotron-3.5-decision-8b` | 更小、更专门；多数经 OpenRouter 或 Vercel AI Gateway 可达。 |

同一个模型经网关常有两个 id（例如 OpenRouter 上 `openai/gpt-6-luna-decisions` 走 System One 形状）。两个都行——选择器展示的是 pi 目录里实际有的。

Anthropic 和 DeepSeek 不提供决策端点，这两家继续用 LLM 判定。Google 现在有了 `gemini-decision-2`，已经不在“不提供”的名单里。

切换前先读 [README 里的代价](../README.zh-CN.md#用概率回答的判定器beta)：不同模型的置信度分布不同，θ 不是按你挑的那个调的。

## 怎么验证

- 跑一下 `pi` 和 `/model`：那才是你的运行时真正能鉴权、能用的模型。在本插件里，`/router config` 展示的是同一批。
- 目录本身可以用 [models.dev](https://models.dev/) 这类社区聚合——`curl -s https://models.dev/api.json | jq` 拉当前键名。本仓库的开发依赖目录可能落后于它。
- 实时价格和上下架以各 Provider 的定价页为准。月度快照只是方向，不是报价。

## 相关文档

- [README](../README.zh-CN.md) —— 安装、快速上手与功能总览。
- [配置与调参参考](CONFIG.zh-CN.md) —— Judge 模式、经济学（θ / `reworkPenalty`）与全部配置项。
- [故障排查](TROUBLESHOOTING.zh-CN.md) —— Judge 失败、模型缺失与反复降级。
