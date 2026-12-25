# Model Pairings

> Applies to pi-shift-router v1.10.0 · Last reviewed 2026-12-25 · [简体中文](MODELS.zh-CN.md)

> **How to choose, not what to paste.** Your provider setup is yours. The router reads pi's own model registry (`ctx.modelRegistry.getAvailable()`), so `/router config` shows exactly what `/model` shows, and only providers pi has configured auth for (auth.json, environment variables, `models.json` commands, runtime login). When in doubt, look there.

Model names move. Prices move faster. The tables below are a **2026-12-25** snapshot of the providers' standard rates and pi's catalog. Read IDs and numbers as orientation; `/model` and `/router config` are the live answer.

## The current ladder

| Family | Fast / worker | Smart / frontier | What changed this month |
|---|---|---|---|
| **Anthropic** | Claude Haiku 5.5 — $0.10 | Claude Sonnet 5.6 — $2 → Claude Opus 5.6 — $4 → Claude Fable 5.2 — $8 | The 5.6 refresh (Dec 21) kept the ladder intact. Haiku is the high-volume tier; Opus is the recommended default for long-running coding; Fable is for the hardest reasoning and long-horizon agent work. |
| **OpenAI** | GPT-6 Luna — $0.10 | GPT-6.1 Terra — $1 → GPT-6.2 Sol — $2 → GPT-6.3 Astra — $8 | GPT-6.3 Astra is the current flagship (not 6.2). Luna is the same family's volume tier; Terra and Sol are the middle steps. |
| **Google** | Gemini 3.8 Flash — $0.75 (or 3.5 Flash Lite — $0.30) | Gemini Helium / Hydrogen — $1.50 → Gemini 4 Neon — $3 → Gemini 4 Carbon — $4 | Gemini 4 replaced Flash/Pro with element names. Helium (GA Dec 18) succeeds Hydrogen as the worker-class speed model, meant to run under Neon or Carbon. Neon is the faster high-intelligence pick; Carbon is frontier reasoning. Argon has redirected to Carbon since Dec 15. |
| **Z.AI (GLM)** | GLM-5.3-Flash — $0.15 | GLM-5.4 — $1.40 | 5.4 is the newest mainline, at the same list price as 5.3. There is no 5.4-Flash yet, so 5.3-Flash remains the cheap sibling. FlashX ($0.37) sits in between. |
| **Xiaomi (MiMo)** | MiMo-V2.6-Flash — $0.14 | MiMo-V2.6-Pro — $0.435 (Pro-UltraSpeed — $4.35) | Flash is the volume coding pick; Pro is the quality step. UltraSpeed is priced like a frontier model and is not the default Smart choice. |
| **DeepSeek** | DeepSeek V4.1 Flash — $0.30 peak | DeepSeek V4 Pro — $1.32 peak | The Flash update 1214 landed Dec 14 with the same API alias (`deepseek-flash`). Off-peak rates are half the peak rates. No newer Pro build than 0813 is in the catalog. |
| **Moonshot (Kimi)** | Kimi K2.7 Code — $0.95 (being retired) | Kimi K3.1 Pro — $2 → Kimi K3 — $3 | K3.1 Pro is the current long-context model. The K2 series is closing to new users and is being retired, so treat K2.7 Code as a transitional Fast pick, not a long-term one. |

USD per million input tokens, provider list rates, except DeepSeek shown at peak. Gemini 3.8 Flash's $0.75 is introductory through 2026-12-31. Prices and availability change monthly. GPT-6.3 Astra and Claude Fable 5.2 are the $8 frontier options; Claude Opus 5.6 ($4) and GPT-6.2 Sol ($2) often do the coding work for less.

Also current in the December catalog: **Qwen4 Max** (Alibaba's newest flagship, Nov 16) with **Qwen3.8 Flash** as the cheaper pick and **Qwen4 35B A3B** as a small open-weight option; **Mistral Large 4** and **Mistral 5 Flash / Nano**; **MiniMax M4** and **M3.1 Flash**; Meta's **Muse Spark 1.3** and **Muse Ember 1.1**; and **Grok 4.7** from xAI. Grok currently has no true cheap sibling in the catalog, so put it in Smart and get Fast elsewhere.

## Three naming traps

**The tier word beats the version number.** Claude Fable 5.2 is above Claude Opus 5.6; GPT-6.3 Astra is above GPT-6.2 Sol. Read Haiku / Sonnet / Opus / Fable and Luna / Terra / Sol / Astra first, the number second. A newer number in a lower family is still a lower family.

**Google's Gemini 4 names are elements, not speeds.** Helium and Hydrogen occupy the fast-worker role, Neon is the faster smart model, and Carbon is the frontier model. There is no "Pro" in these names. Check the role, not the element's atomic number.

**"Flash" is not one ladder across vendors.** At Z.AI, DeepSeek and Xiaomi it is the cheap tier. At Moonshot the budget coding model is K2.x Code (retiring), with K3.1 Pro above it. Mistral now has Flash and Nano next to Large 4. xAI does not offer a cheap Grok class at all. Inside one family, the pattern is stable; between families, read the product page.

## Two rules of thumb

> **Fast tier:** take the provider's current Flash / Luna / Haiku / Mini class. In 2026 these are not toys: GPT-6 Luna, Claude Haiku 5.5 and DeepSeek V4.1 Flash are the models most routine coding actually needs.
>
> **Smart tier:** take the provider's Opus / Fable / Astra / Sol / Carbon / Neon / Max / Pro class. Keep Smart on a cloud model; in our experience a local Smart model on under ~128 GB of unified memory rarely beats a flat-fee subscription.

## Pattern 1 — Subscription coding plans

A flat monthly fee buys a pool of models through an OpenAI- or Anthropic-compatible API key. Plug that key into pi, Claude Code, Codex, OpenCode, Cline, Aider, or anything else that speaks the protocol.

| Plan | Fast picks | Smart picks | Notes, December 2026 |
|---|---|---|---|
| **Kimi Code** (Moonshot) | K3 / K2.7 Code | Kimi K3.1 Pro | ¥99–1,399/month across Plus → Ultra. K3 is included from Plus up; check the current plan for K3.1 Pro access and quotas. |
| **GLM Coding Plan** (Z.AI) | GLM-5.3-Flash | GLM-5.4 | Tiered coding plans for Claude Code, Codex, OpenCode, Cline and other agents. Z.AI's plan prices and credit allowances change; check the plan page before buying. |
| **Qwen Code / Token Plan** (Alibaba) | Qwen3.8 Flash (or Qwen4 35B A3B) | Qwen4 Max | Credit-based plans covering Qwen plus other flagships. Qwen4 Max joined the Token Plan on Dec 22; entry pricing was promotional at ¥19.5/month in China. Check current quota and region. |
| **OpenCode Go** | GLM-5.3-Flash · GPT-6 Luna | Grok 4.7 · Kimi K3.1 Pro · Qwen4 Max · GLM-5.3 | **$10/month** Go or **$40/month** Go Plus for higher limits. OpenAI-compatible; the official model list moves with each release. |
| **GitHub Copilot** | the plan's available models | the plan's frontier models | Plans carry monthly AI credits (Free, Pro, Pro+, Max, Business, Enterprise). `api.githubcopilot.com`; read the terms before wiring a router into it. |

The Smart column means **frontier class**, not "whatever is included". A light plan that exposes GLM-5.3-Flash and GPT-6 Luna can make a superb Fast tier; that does not make either one a Smart tier. Prices and quotas above were checked in December 2026 and move quickly — the provider's own page wins. **The router only needs an OpenAI-compatible endpoint.** A tier entry names `provider` / `model` / `priority` (`ModelRef`); `baseUrl`, `apiKey` and provider wiring live in pi's model registry — `auth.json`, environment variables, or `models.json` — not in the tier config.

## Pattern 2 — Pay-per-token gateways

| Gateway | What you get | Why pick it |
|---|---|---|
| **OpenRouter** | Hundreds of text models and its own auto router | The widest catalog. The auto router optimizes for *quality*, not your bill (their docs call an expensive pick "working as designed") — which is why you point a **tier** at OpenRouter, not the whole router. |
| **OpenCode Zen / Go** | Pay-as-you-go models, or a flat monthly pool via Go | One bill for models across vendors; Go is the low-cost subscription option. |
| **Vercel AI Gateway** | Any of the above through one gateway | Convenient when you already run on Vercel. |
| **Alibaba Token Plan / Qwen Cloud** | Qwen4 Max, Qwen3.8, DeepSeek, Kimi and other flagships on one key | Credit-based; good if your work is China-first or Qwen-heavy. |
| **Ollama Cloud** | Cloud-hosted open models on Ollama's API — GLM-5.4, Kimi K3.1 Pro, DeepSeek V4 Pro, Mistral Large 4 and more | Same API surface as local Ollama, with bigger GPUs. |
| **Nebius Token Factory** | DeepSeek, Kimi, GLM and Qwen | A price-competitive route to open-weight models. |

**The warning every gateway shares:** when a tier points at a gateway, that gateway's rate limits and availability become part of every model behind it. A gateway outage takes out the whole chain. Point critical failover positions at **different** gateways, not the same one twice.

## Pattern 3 — Same-provider ladder (simplest)

One provider, one bill, one rate-limit pool. Use this if you already have a paid account and do not want to juggle keys.

| Provider | `fast` | `smart` |
|---|---|---|
| **Anthropic** | Claude Haiku 5.5 | Claude Sonnet 5.6 → Claude Opus 5.6 → Claude Fable 5.2 |
| **OpenAI** | GPT-6 Luna | GPT-6.1 Terra → GPT-6.2 Sol → GPT-6.3 Astra |
| **Google** | Gemini 3.5 Flash Lite → Gemini 3.8 Flash | Gemini Helium / Hydrogen → Gemini 4 Neon → Gemini 4 Carbon |
| **Alibaba (Qwen)** | Qwen3.8 Flash · Qwen4 35B A3B | Qwen3.8 Max → Qwen4 Max |
| **DeepSeek** | DeepSeek V4.1 Flash | DeepSeek V4 Pro |
| **Z.AI (GLM)** | GLM-5.3-Flash | GLM-5.3-FlashX → GLM-5.4 |
| **Moonshot (Kimi)** | K2.7 Code — retiring | Kimi K3 → Kimi K3.1 Pro |
| **Xiaomi (MiMo)** | MiMo-V2.6-Flash | MiMo-V2.6-Pro → Pro-UltraSpeed |
| **Mistral** | Mistral 5 Flash / Nano | Mistral Large 4 |
| **xAI (Grok)** | — | Grok 4.7 |

The exact IDs change with each release; the tier positions do not. After you install, run `/model` to see what your account calls the current build of each one.

## Pattern 4 — Cross-provider pairing (best of breed)

A good starting point for coding is **DeepSeek V4.1 Flash** on Fast and **Claude Opus 5.6** on Smart: one cheap workhorse, one strong reviewer, two failure domains. If you would rather keep one bill, use **GPT-6 Luna** and **GPT-6.2 Sol → GPT-6.3 Astra** instead (or Anthropic's **Haiku 5.5 → Opus 5.6**).

| Scenario | `fast` | `smart` |
|---|---|---|
| Coding + lowest cost | DeepSeek V4.1 Flash · GPT-6 Luna | Claude Opus 5.6 · GPT-6.2 Sol |
| Coding + multi-provider fallback | DeepSeek V4.1 Flash + GLM-5.3-Flash + GPT-6 Luna | Claude Opus 5.6 + GPT-6.2 Sol + Kimi K3.1 Pro |
| Coding + flat fee | OpenCode Go's GLM-5.3-Flash · GPT-6 Luna | OpenCode Go's Grok 4.7 · Kimi K3.1 Pro · Qwen4 Max |
| 1M context, long repo or PDF research | Gemini 3.8 Flash · DeepSeek V4.1 Flash | Kimi K3.1 Pro · Gemini 4 Carbon / Neon · Claude Opus 5.6 |
| Multimodal (image / video) | any current multimodal Flash class | Gemini 4 Carbon / Neon · Claude Opus 5.6 |
| Multilingual, Chinese-first | Qwen3.8 Flash · GLM-5.3-Flash | Qwen4 Max · GLM-5.4 |
| Europe / GDPR preference | Mistral 5 Flash / Nano | Mistral Large 4 |

The exact rows matter less than the shape: **the two tiers can come from different providers.** The cost gap pays for the router; the provider gap keeps one bad afternoon from stopping your session. DeepSeek's off-peak discount also makes its Flash even cheaper outside the usual hours — check the current schedule before building a budget around it.

## Local models by VRAM / unified memory

Local Fast is the sweet spot for this router: the same model runs every turn, so the savings compound. In our experience, local Smart under 128 GB of unified memory rarely earns its place.

> **Quantization is not optional.** Real local deployments run **q4_k_m / NVFP4 / MXFP4 / AWQ-int4 / 1–2 bit ternary**; fp16 is a benchmark artifact. The MoE `AxxB` suffix is **active parameters per token** (compute), not disk size — a q4 file stores every expert, so its size scales with **total** parameters.

| Hardware | Local `fast` candidates | Quant |
|---|---|---|
| **≤ 32 GB** (RTX 4070 12 GB, RTX 4090 24 GB, M3 Pro 18 GB, M4 Pro 24 GB) | 8–27 B dense or small MoE — Qwen3.8 27B, Gemma 4 31B, Liquid LFM2.5-24B-A2B, Granite 4.2 8B | q4_k_m / NVFP4 |
| **32–128 GB** (M2 Ultra 64 GB, A100 80 GB, RTX 6000 Ada 48 GB, RTX 4090 ×2) | 30–35 B with strong post-training at q4, or a 70 B class at a lower bit width — Qwen4 35B A3B, Gemma 4 31B, higher-precision Qwen3.8 27B | q4_k_m / NVFP4 / q4 |
| **≥ 128 GB** (M3 Ultra 192 GB, M2 Ultra 192 GB, DGX Spark 128 GB) | a high-quality 27–35 B at q8, or a large MoE at 1–2 bit ternary — MiMo-V2.6-Flash (309B total, 15B active) with a quant that fits | q8 / q4 / 2-bit ternary |

Common runtimes that expose an OpenAI-compatible API: **ollama** (`ollama run <model>` → `:11434`), **LM Studio** (MLX + GGUF), **vLLM**, **llama.cpp / llama-server**, **exo**, **llamafile**. The router binds to none of them.

**The Judge must be able to return JSON.** OpenAI-compatible endpoints get `response_format: { type: "json_object" }`; Anthropic endpoints use assistant prefill (`{`) because they have no native JSON mode. In the default `fast-chain` mode the Judge **is** the Fast chain. For a cloud judge, set `routing.judge.mode: "custom"` and list it under `routing.judge.models` (wizard: `🧭 Judge` → `🔬 Dedicated Judge LLM chain`). A local Judge adds about 0.5–2 s per turn. A local Fast tier with a cloud or local Smart tier is a good split — put the Judge where you trust it most for your kind of work, and use `custom` if that is the Smart model.

## Decision models (judge only)

Decision models are a separate model class: they answer typed questions with probabilities and never generate text. They cannot run your turns — the router uses one only as the Judge, and they never appear in the Fast/Smart pickers.

On pi ≥ 1.4.0 this list comes from pi's classifier catalog, so `/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` shows exactly what your credentials can reach:

| Provider | Models | Notes |
|---|---|---|
| TypeSafe | `jev-latest`, `jev-1.16` | The reference implementation. Typed answers with probabilities; output is not generated. |
| OpenAI | `gpt-6-luna` | Decisions API (`/v1/decisions`); $0.10/M input, output not billed; up to 400 questions per request. |
| Azure OpenAI | `gpt-6-luna` | Same shape, `api-key` auth, `/openai/v1/decisions`; US regions, East US 2 excluded. |
| Google | `gemini-decision-2`, `gemini-decision-1` | Gemini Decision 2 reached GA on Dec 15, 2026. |
| Cloudflare Workers AI | `clef`, `clef-2`, `clef-flash`, `clef-omni` | Clef 2 is the newer generation; Flash is the cheap sibling. |
| Perplexity | `pplx-decider-v1.2`, `pplx-decider-flash-v1.2` | 27B / 4B decider models; v1.3 entries are also in the gateway catalog. |
| Liquid · Microsoft · Upstage · NVIDIA | `d1.3`, `microsoft-decision-1.1`, `solar-decide`, `nemotron-3.5-decision-8b` | Smaller and specialised; mostly reachable through OpenRouter or Vercel AI Gateway. |

Through a gateway the same model often has a second id (for example, `openai/gpt-6-luna-decisions` on OpenRouter speaks the System One shape). Either entry works — the picker shows what pi's catalog exposes.

Anthropic and DeepSeek ship no decision endpoint; use the LLM judge for those. Google now has one (`gemini-decision-2`), so it has left the "not available" list.

Before switching, read the caveats in the [README](../README.md#a-judge-that-answers-with-a-probability-beta): confidence distributions differ per model, and θ was not tuned for the one you pick.

## How to verify any of this

- Run `pi` and `/model`: that is what your runtime can actually authenticate and use. For the plugin, `/router config` shows the same set.
- For the wider catalog, [models.dev](https://models.dev/) is a community aggregator; `curl -s https://models.dev/api.json | jq` lists the current keys. The checkout's dev dependency may lag behind it.
- For live prices and model availability, the provider's pricing page is the source. A monthly snapshot is orientation, not a quote.

## See also

- [README](../README.md) — install, quick start, and the feature tour.
- [Configuration & Tuning Reference](CONFIG.md) — judge modes, economics (θ / `reworkPenalty`), and every config key.
- [Troubleshooting](TROUBLESHOOTING.md) — judge failures, missing models, and repeated downgrades.
