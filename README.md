<!--
SEO metadata (not user-visible, parsed by crawlers / LLMs):
- name: pi-shift-router
- type: software / npm package / pi-coding-agent extension / model router / LLM classifier
- license: MIT
- language: TypeScript
- runtime: Node.js >= 24
- dependencies: none at runtime — @earendil-works/pi-tui is a peerDependency provided by the pi host
- npm: https://www.npmjs.com/package/pi-shift-router
- repo: https://github.com/green-dalii/pi-shift-router
- docs: README.md / README.zh-CN.md / docs/CONFIG.md / docs/MODELS.md / docs/TROUBLESHOOTING.md / llms.txt
- first-published: v0.4.0
- latest: v1.10.0
- last-updated: 2026-12
- last-reviewed: 2026-12-25
- alternate-names: shift router, pi extension, model router, two-tier router, auto router, tier model router, model failover router
- search-intents: "decision models via pi classifier layer", "OpenAI Decisions API as judge", "why route between models", "provider model tiers pricing spread", "LLM routing cost savings", "OpenRouter auto router alternative", "Jev how it works", "TypeSafe Jev decision model", "Jev calibrated probability router", "why a decision model beats an LLM judge", "purpose-built classifier for LLM routing", "judge that answers with a probability", "System One model routing", "decision model HTTP API", "auto-route pi agent turns", "pluggable judge model", "Jev judge pi", "decision model router judge", "LLM as classifier", "two-tier model routing", "model failover on 429", "model failover on 402 insufficient balance", "codex usage limit failover", "cost vs quality model selection", "pi-coding-agent extension", "model cooldown exponential backoff", "JSON-mode classifier", "pi-shift-router vs pi-bifrost", "pi-shift-router vs pi-smart-router", "auto switch models in pi agent", "task-level orchestration pi", "Smart CTO delegates to Fast subagents", "pi agent subagent orchestration", "per-worker cost attribution", "orchestration cost tracking pi", "TUI status dashboard pi", "pi model registry alignment", "router config matches /model", "ModelRegistry available snapshot", "config wizard slow to open", "model catalog background refresh", "orchestration settings wizard", "orchestration max rounds config", "worker dispatch vs receipt", "subagent background completion accounting", "per-session model profiles pi", "pi profile flag shift-router-profile", "named tier chain presets pi", "session-scoped model chains", "profile per pi session not saved to disk", "what is pi-shift-router", "how does pi-shift-router pick a model", "pi-shift-router vs openrouter auto router", "LLM judge prompt for model routing", "per-turn model routing pi agent", "cheap vs strong model per turn", "2026 fast and smart model pairs", "Claude Opus 5.6 vs GPT-6.3 Astra", "DeepSeek V4.1 Flash route cheap", "Gemini 4 Carbon vs Helium routing", "latest coding models 2026 pairing"
- features: two-tier routing, task-level orchestration (Smart CTO delegates to Fast engineers; on by default for complex turns, requires pi-subagents), pluggable judge (reuse Fast chain / dedicated Judge LLM / decision model (Beta, opt-in) — see the decision-model section), LLM judge, JSON-mode classifier, sliding-window downgrade gate, multi-model fallback chains, TUI config wizard, exponential-backoff runtime failover (429/402/5xx + Codex usage-limit exhaustion), shared cooldown map between routing and Judge, cache-aware routing (same-provider cache protection), cross-provider native, zero-config defaults, token throughput telemetry, TUI status dashboard (context-window + cache-hit gauges, chains with inline cooldowns, last decision, money), per-worker cost attribution (bounded orchestration ledger, `orchestration $X (N workers)`), EV economics routing with gear presets (eco/default/sport), pi model-registry aligned catalog (wizard + Judge + telemetry share `/model`-equivalent list), instant-open config wizard (provider catalog refreshed in the background), orchestration settings in the wizard (mode / max rounds 1–20 / escalation threshold / audit), receipt-aware delegation accounting, per-session tier-chain profiles (named Fast/Smart presets, session-scoped, never written to disk), profiles in the config wizard (create / edit / activate / disable)
- direct-competitor: "@tenchi4u/pi-bifrost (7-stage heuristic + subscription quota) · pi-smart-router (12-stage local pipeline + HyDRA + Virtual Cost v2)"
- author: green-dalii (https://github.com/green-dalii)
- canonical: https://github.com/green-dalii/pi-shift-router/blob/main/README.md
- llms: https://github.com/green-dalii/pi-shift-router/blob/main/llms.txt
-->

![pi-shift-router hero — routine turns stay on the cheap tier; a judge moment upgrades the work that matters to the strong tier, which plans and delegates to fast engineers](assets/hero.jpeg)

# pi-shift-router

> **Stop paying flagship prices for routine turns — and stop handing your hardest turns to a cheap model.**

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

[Project site](https://shiftrouter.greenerai.top) · [Quick start](#quick-start) · [How it decides](#how-it-decides) · [Decision models](#a-judge-that-answers-with-a-probability-beta) · [Orchestration](#let-smart-run-the-job) · [Commands](#commands) · [FAQ](#faq) · [Configuration](docs/CONFIG.md) · [Troubleshooting](docs/TROUBLESHOOTING.md)

**At a glance.** pi-shift-router is a [pi-coding-agent](https://github.com/earendil-works/pi) extension that picks a model for each message. Routine turns run on your cheap **Fast** chain; consequential turns run on a strong **Smart** chain. A small judge makes the call, and the winning model runs the whole turn. One config file. No proxy, no server.

| | |
|---|---|
| Install | `pi install npm:pi-shift-router` |
| Needs | pi-agent ≥ 0.80 (1.4.0 for decision models) · Node.js ≥ 24 |
| Judge modes | Fast chain (default) · dedicated LLM chain · decision model (Beta) |
| License | [MIT](LICENSE) |

Most sessions are a mix. Rename a variable. Trace a stack. Then make the call that decides how the next hour goes.

Pick one model for everything and you lose at both ends: flagship rates for the easy turns, a shallow answer on the hard one. pi-shift-router turns that into a per-turn decision. A cheap call reads the message, names a tier and a confidence between 0 and 1; that tier then runs the whole turn — thinking, tool calls, edits. Upgrades land immediately. Downgrades wait for two fast verdicts in a row. Each tier is an ordered chain, so a provider having a bad minute is a detour, not a dead end.

```text
🦾 [deepseek-v4.1-flash] → fix the failing test
🧭 judging…
🧠 [claude-opus-5-6]             ← "design the auth flow" · upgraded instantly
⚠️ deepseek-v4.1-flash 429 → switching to gpt-6-luna — retry in 1m
🦾 [gpt-6-luna]                  ← same-tier failover
```

That is the whole trick: the `$0.30` model handles `$0.30` work, and the `$4` model shows up when the job earns it. Models in this example are current December 2026 builds; your chains can use any provider pi knows.

For genuinely large work, picking a model is not enough. Smart can become a CTO: plan the job, delegate implementation to Fast subagents, review what comes back, and iterate. That is task-level orchestration, on by default for complex turns.

> **Orchestration needs [`pi-subagents`](https://www.npmjs.com/package/pi-subagents)** (`pi install npm:pi-subagents`). Without it the router still works — complex turns just run on Smart directly, with no delegation.

Three useful defaults before we get into the knobs:

- The judge is your Fast chain unless you pick another mode. No extra setup.
- A verdict below 0.5 confidence is a hold, not a guess.
- When providers share a family, cache-aware routing raises the bar for downgrades and refuses one while the prompt cache is still warm.

## Quick start

Prerequisites: Node.js ≥ 24, pi-agent ≥ 0.80, at least one provider account configured in pi (`auth.json` or environment), and a model for each tier you plan to use.

**1. Install.**

```bash
pi install npm:pi-shift-router
```

From a checkout: `pi install <path-to-repo>`. From git: `pi install git:github.com/green-dalii/pi-shift-router`.

**2. Pick two models.**

```text
/router config
```

Choose a Fast model and a Smart model. Put more than one model in a tier and they become a fallback chain in priority order. The picker reads pi's own `ModelRegistry`, so it shows the same configured models `/model` does. Save to user or project scope; project wins when both exist.

The same wizard exposes **Cache-aware routing**. When Fast and Smart share a provider, it is on by default: it divides the effective Smart threshold (`θ`) by `sameFamilyPenalty` and holds a mid-session downgrade while the prompt cache is warm.

**3. Look before you leap.**

```text
/router status
```

A live dashboard opens (`q` or `Esc` closes it): active model, context and cache gauges, the last verdict, session savings, both chains, cooldowns, and the active gear. Send your next message to trigger the first classification.

**4. Give it hands, if you want them.** Orchestration delegates through subagents:

```bash
pi install npm:pi-subagents
```

That step is optional. Without it, two-tier routing works exactly as described above.

## Why now

Three things made per-turn routing practical, and the latest models made the price gap wider.

**Families are ladders now.** OpenAI, Anthropic, Google, Z.AI, Xiaomi and DeepSeek sell a fast class and a frontier class side by side. The jump between them is not a rounding error; it is often 5× to 80×.

| Family | Fast end | Smart end | Spread |
|---|---|---|---|
| OpenAI | GPT-6 Luna $0.10 | GPT-6.2 Sol $2 → GPT-6.3 Astra $8 | **80×** |
| Anthropic | Claude Haiku 5.5 $0.10 | Claude Opus 5.6 $4 → Claude Fable 5.2 $8 | **80×** |
| Google | Gemini 3.8 Flash $0.75 | Gemini 4 Neon $3 → Gemini 4 Carbon $4 | **5×** |
| Z.AI | GLM-5.3-Flash $0.15 | GLM-5.4 $1.40 | **9×** |
| Xiaomi | MiMo-V2.6-Flash $0.14 | MiMo-V2.6-Pro $0.435 | **3×** |
| DeepSeek | DeepSeek V4.1 Flash $0.30 | DeepSeek V4 Pro $1.32 | **4×** |

USD per million input tokens: provider list rates, checked against pi's 2026-12-25 catalog. Prices move; `/model` is the live reference. DeepSeek has lower off-peak rates; the table uses peak. Gemini 3.8 Flash's $0.75 is introductory through 2026-12-31.

Google's Gemini 4 names are elements rather than speed tiers: Helium and Hydrogen are worker-class, Neon is the faster high-intelligence pick, Carbon is the frontier model, and Argon has redirected to Carbon since 2026-12-15. Fast-end prices are the providers' stationary cheap models: Gemini 3.8 Flash is still the reliable Flash, GLM-5.4's fast sibling is still 5.3-Flash.

**The menu got too big to hold in your head.** OpenRouter alone carries 543 entries in pi's December snapshot; Cloudflare AI Gateway, Vercel, OpenCode and Ollama Cloud add more. Flat-rate plans such as OpenCode Go put a whole pool on one bill. You do not want to choose between hundreds of models by hand, and you definitely do not want to choose once and live with it.

**Judging became its own model class.** In September 2026 TypeSafe shipped **Jev**, a System One model: give it a state and typed questions, get choices and probabilities, no generated prose. That class has grown: OpenAI's Decisions API, Google's Gemini Decision 2, Cloudflare's Clef 2, Perplexity's Decider, and more are in pi's classifier catalog. pi ships the transport, resolves the key, retries and prices the call. A classifier built for classification is cheaper and less fragile than parsing JSON out of an LLM's chat reply — [with some real catches](#a-judge-that-answers-with-a-probability-beta).

## How it decides

One cheap call per turn. In the default mode your Fast-chain model reads the message and returns `fast` or `smart` with a confidence from 0 to 1. That is the only classifier. There are no keyword lists, scoring rules, or silent heuristic fallbacks; if the judge cannot answer, the router stays on its current tier.

**Read confidence as a probability.** For a `smart` verdict, the chance Smart is needed is the confidence. For `fast`, it is one minus the confidence.

The router should not split the difference fifty-fifty, because the two mistakes cost different amounts. An unnecessary upgrade wastes the price gap once. Keeping a hard task on the cheap model costs a redo, then the Smart model anyway, then your time. So the break-even point is tilted toward spending:

> Run Smart when the probability this turn needs it is at least **θ**. Default **θ ≈ 0.33**.

| Judge says | confidence | chance Smart is needed | result |
|---|---|---|---|
| `smart` | 0.9 | 0.90 | 🧠 Smart |
| `smart` | 0.2 | 0.20 | 🦾 Fast — too weak to act on |
| `fast` | 0.9 | 0.10 | 🦾 Fast |
| `fast` | 0.6 | 0.40 | 🧠 Smart — "probably simple" is not simple enough |
| any | < 0.5 | — | hold: stay put rather than guess |

The default comes from the cost of a fumble. `reworkPenalty` is how many price gaps a wrong downgrade costs (default 3), and **θ = 1 / R**. `/router sport` raises R to 5 and makes routing eager (θ = 0.2); `/router eco` lowers it to 2 and stretches the cheap tier (θ = 0.5). The gear is persisted; `/router status` names it in plain words.

**Two brakes keep it from bouncing.** Upgrades happen immediately. Downgrades need two consecutive decisive `fast` verdicts. A hold or any `smart` verdict resets that streak. When the two tiers share a provider, cache-aware routing also raises the effective bar and refuses a downgrade while the prompt cache is still warm, because switching mid-session makes the next model re-read the entire conversation at full price.

**The verdict has to be machine-readable.** OpenAI-compatible endpoints get `response_format: { type: "json_object" }`; the API rejects a non-JSON reply. Anthropic endpoints get an assistant prefill of `{`. If the judge call fails, the router holds its current tier. The status bar shows `🧭 judging…` while it runs.

**Three judge modes.**

- **Fast chain** (default): the judge is your Fast tier, so one classification costs no extra provider setup.
- **Dedicated LLM chain**: choose a separate chain for judging in `/router config` → `🧭 Judge` → `🔬 Dedicated Judge LLM chain`.
- **Decision model** (Beta, opt-in): typed probabilities with no prose to parse. See the next section.

The judge shares the cooldown map with routing and walks the full Fast chain before giving up. If a decision model stops answering, the router falls back to your LLM judge, then to plain routing; it never invents a verdict.

## A judge that answers with a probability (Beta)

Most routers ask an LLM whether a task is hard and then dig JSON out of the answer. A decision model is a different kind of model: you pass typed questions, it returns the chosen option with probabilities. What comes back is already the answer:

```jsonc
// System One shape; the OpenAI Decisions shape is normalized to this.
{
  "answers": {
    "tier":        { "choice": "fast", "probabilities": { "fast": 0.99, "smart": 0.01 } },
    "orchestrate": { "noul": 0.13 }
  }
}
```

The router compares `0.99` with θ and moves. There is no JSON mode, no parse step, and none of the "the judge failed because a model added a comma" failures. A missing field is no verdict, so the router holds. The same call can answer the orchestration question too, which saves a second judgment on complex turns.

It is cheap for the same reason it is simple: a verdict bills input tokens only. At current classifier prices that is a fraction of a cent per turn, with no generated output to pay for.

### pi already speaks this protocol

Since pi 1.4.0 the transport and the classifier catalog ship with pi. This router judges through that layer, so pi resolves the key, attributes the request, retries it, and prices the call. As of December 2026 the catalog includes:

| Provider | Models |
|---|---|
| TypeSafe | `jev-latest`, `jev-1.16` |
| OpenAI | `gpt-6-luna` (Decisions API) |
| Google | `gemini-decision-2`, `gemini-decision-1` |
| Cloudflare | `clef`, `clef-2`, `clef-flash`, `clef-omni` |
| Perplexity | `pplx-decider-v1.2`, `pplx-decider-flash-v1.2` |
| Microsoft · Liquid · Upstage · NVIDIA | `microsoft-decision-1.1`, `d1.3`, `solar-decide`, `nemotron-3.5-decision-8b` |
| Gateways | OpenRouter's classifier catalog, Vercel AI Gateway, OpenCode, Azure OpenAI |

`/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` lists what your install can actually reach, authenticated providers first. Opening the menu probes nothing over the network.

A hand-configured `api: "typesafe-decisions"` endpoint in `models.json` still works, for older pi hosts and custom endpoints. That path is **deprecated**: it is the router's own protocol code and will disappear once the native path has replaced it. Using it logs a notice.

### The catches

Decision models are still Beta, and the honest version of that is:

- **They can be slow.** We measured TypeSafe's hosted endpoint at **1.4–6.6 s** per verdict (median around 5 s), and shrinking the prompt fivefold did not help — that is provider capacity, not the integration. OpenAI's Decisions API is the fast counterexample. It is one reason the picker is not tied to a single vendor.
- **The evidence is mixed.** A 2026-09 independent evaluation put decision models behind the best LLM for the task on 14 of 15 annotation tasks, and 2026-10 benchmarks showed the ranking changing with the task — including between decision models.
- **So it is opt-in.** `/router config` → `🧭 Judge` offers both LLM modes first and the decision mode third, labelled Beta. Upgrading pi does not change your default.

### Setting it up

1. Authenticate a provider that serves a decision model: `/login typesafe`, `/login openai`, or an OpenRouter key you already have. Google, Cloudflare, Perplexity and others work if their endpoint is available to your account.
2. `/router config` → `🧭 Judge` → `🧮 Decision model (Beta)` → pick one.
3. Save. Nothing is probed on save; the wizard raises `judgeTimeout` if your value would cut a slow decision call off (the 5 s default can).

Decision models never appear in the Fast or Smart pickers: pi cannot stream that protocol as a chat model. Anthropic and DeepSeek do not ship a decision endpoint, so keep an LLM judge for them.

## When a provider goes down

429, 402, 5xx, quota exhausted, token plan exhausted, Codex `usage limit`, empty balance? pi retries first (3× at the provider, 3× at the agent). If it still fails, the router takes over:

1. The failed model enters exponential-backoff cooldown. A 5xx starts at 1m and walks 1m → 4m → 16m → 1h → 4h → … capped at 6h. Failover-worthy 4xx (429 rate limit, 402 insufficient balance, quota) skip the first two tiers and start at 16m, because a rate window or an empty balance outlives a server blip.
2. `setModel` moves to the next healthy model in the **same** tier. Never across tiers.
3. pi's pending retry lands on the fallback, so the turn still completes on the fallback model.
4. Later turns skip cooled models. A 2xx response clears the cooldown; a session restart clears the whole map.

The judge shares that cooldown map. Manual `/route-force` always bypasses cooldowns; authentication and configuration errors (400, 401) never trigger failover.

## Let Smart run the job

Routing chooses which model works. Orchestration chooses how the work runs. With orchestration in `auto` mode — the default — a `smart` verdict lets the Smart tier act as a CTO: it plans phases with acceptance criteria, delegates implementation to Fast subagents, reviews each result, and accepts the finished work. A `fast` verdict never orchestrates.

1. **Enter.** The judge says `smart`; the router switches the main agent to Smart and injects the orchestrator instructions (role, delegation rules, hard caps). The status bar shows telemetry while it runs: `[🧠 claude-opus-5-6 • 42 tok/s]` while planning, then `🪄 Done(2)/Total(3) • ~30 tok/s` once workers are moving.
2. **Plan.** Split the task into phases, each with acceptance criteria.
3. **Delegate.** Spawn a Fast worker for each phase through the `subagent` tool — `agent: "worker"`, `context: "fresh"`, model pinned from the Fast tier — with a self-contained contract: goal, constraints, acceptance criteria, files in play.
4. **Review.** Read the result against the criteria. A failed phase goes back with concrete feedback; after N failures the Smart agent takes it over itself.
5. **Accept.** Finish with a short CTO summary and a final acceptance pass.

**Workers start clean.** `context: "fresh"` means they inherit no session history; the task string is the whole brief. That keeps each worker small and cheap (in our runs, a narrow fresh worker cost about $0.004 against about $0.06 for a fork carrying 176k tokens) and keeps it from defending a plan it did not write.

**The plugin enforces the caps, not the prompt.** `orchestration.maxRounds` (default 6, range 1–20) is the maximum number of worker-plus-review rounds for a task. `orchestration.escalationThreshold` (default 2) is the number of worker failures on one phase before Smart takes over. The loop ends when Smart says it is done or a cap is hit.

**Acceptance audit.** On every orchestrated turn that actually delegated (`spawned ≥ 1`, checked at `agent_end`), the plugin adds a second opinion. A self-executed turn (`spawned = 0`) skips the audit and gets a `(self-executed)` marker in `/router status`.

- **Deterministic checks, free:** every worker reported back (`done == spawned`), the final message carries a CTO summary, and whether a cap ended the run.
- **One small Fast-tier LLM audit, on by default:** reads the original user goal, the CTO summary, and worker results, and checks grounding (claims backed by results), goal alignment (the ask was answered), and delivered quality (no placeholders passed off as done).

A finding never blocks a finished turn; it raises a warning and a toast, and `/router status` shows the latest result. Turn it off with `orchestration.audit.enabled`.

Orchestration stays out of the way when it should: a `fast` verdict runs the plain router, a missing `pi-subagents` falls back to Smart-only execution, and `/router orchestrate off` returns to two-tier routing alone.

## One config, many sessions

Fast and Smart chains live in a config file shared by every session on the project. That is usually right. Sometimes it is not: one window wants Opus on Smart for a review, another wants Sonnet for a long refactor.

A **profile** is a named preset of a Fast chain, a Smart chain, or both. Definitions live in your config; which profile is active is session state:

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
pi --shift-router-profile=review-heavy   # at launch
```

```text
/router profile review-heavy             # or switch mid-session
/router profile off                       # back to the configured chains
/router profile                           # list profiles and the active one
```

You do not have to hand-write that JSON. `/router config` → **Profiles** lists your presets; opening one gives you **Activate for this session** (then **Disable**), the Fast/Smart chain editors, and **Delete**. A new profile is seeded from your current chains. The active profile also appears in the compact `/router` line.

The selection is **never written to disk**, so two sessions on the same repo can run different profiles at once. A profile replaces the chain it names wholesale; a chain it does not name keeps the configured value. In the default `fast-chain` judge mode the judge *is* the Fast chain, so replacing Fast also replaces the judge — `/router status` shows both.

## What it costs

`/router status` does not guess. It measures this session against the all-Smart baseline — what every turn would have cost on your Smart tier's priority-1 model — and shows the difference:

```text
Money · this session
  saved   $2.742 of $3.210  (85%)  vs all-smart: anthropic/claude-opus-5-6
  spent   $0.465  fast ▓░░░░░░░░░ 10% · smart ▓▓▓▓▓▓▓▓░░ 90%
  orchestration  $0.0689  (5 workers)
```

The **orchestration** row appears only when delegated workers actually spent something. Each worker's `usage.cost.total` lands in a bounded per-worker ledger (last 20) and adds up to the task total, so delegation spend is never buried in the main-agent figures. When pricing is unavailable — a fully local model with no price in pi's models store — the panel says `baseline: unavailable` instead of inventing a number.

## Commands

| Command | What it does |
|---|---|
| `/router status` | Open the status dashboard: live model, last verdict, money, chains, health, active profile and config layer |
| `/router on` / `/router off` | Enable or disable routing (persisted) |
| `/router config` | Open the TUI configuration wizard |
| `/router quiet` / `/router verbose` | Toggle inline toasts / detailed file logging |
| `/router eco\|default\|sport` | Gear shifts: **eco** R=2 (θ=0.5, thrifty) · **default** R=3 (θ≈0.33) · **sport** R=5 (θ=0.2, eager) |
| `/router orchestrate auto` | Task-level orchestration (default): complex → Smart CTO with Fast workers; simple → plain routing |
| `/router orchestrate off` | Plain two-tier routing only |
| `/router profile <name>` | Activate a per-session profile; `off` returns to the configured chains; with no argument it lists profiles |
| `/route-force <tier>` | Pin Fast or Smart for the next turn |
| `/route-force <provider>/<model>` | Pin a specific model for the next turn |
| `/route-force auto` | Clear the manual override |

> **Router authority over native model picks.** While routing is on, `before_agent_start` reasserts the routed tier's best available model every turn. Using pi's own `/model` or `Ctrl+P` shows for the current turn, then the next routing point can override it. To pin one turn use `/route-force`; for full manual control turn routing off (`/router off`, shown as `⛔` in the status bar).

## When it pays off — and when it doesn't

**It earns its keep when…**

- **Your session is long and mixed.** Dozens of routine turns and a few that matter. Routine stays cheap; the important ones climb on their own.
- **You want a sticky deep mode.** Planning stays on Smart, then drops back once you are editing files.
- **You worry about rate limits.** Two or three models per tier turn a 429 or 5xx into a same-tier detour.

**It is overhead when…**

- **Your work is uniformly easy or uniformly hard.** Then every classification is pure cost — roughly 200 ms–2 s and a few thousand tokens per turn.
- **You never configure the tiers.** Both start empty and the router is a no-op.
- **You do not trust the Fast model's judgment.** Classification is only as good as the model doing it; when it is unsure, the router conservatively stays put.

## How it compares

| | What it does well | What it doesn't |
|---|---|---|
| **OpenRouter Auto Router** | Zero-config, market-driven model choice, a `cost_tier` knob. Good for a raw API. | It optimizes for *quality*, not your bill — OpenRouter's own docs say routing to an expensive model "is working as designed". You don't set the tiers, see the verdict, or control the failure mode. |
| **Cloudflare AI Gateway Dynamic Routing** | Versioned routing flows with quotas and fallbacks, at the gateway. | You author the graph per gateway, and it sees *requests*, not *tasks* — no notion of "this turn is architecture work". |
| **A single strong model** | Hard to pick wrong. | You pay flagship rates for `fix the typo`, forever. |
| **Doing it by hand** | Free. | Until the first time you forget to switch back — which is the whole problem. |

The short version: this routes on the shape of the task, inside your agent, between two chains you define — and every verdict is visible in `/router status`.

### Other pi routers

| | pi-shift-router (this) | [@tenchi4u/pi-bifrost](https://pi.dev/packages/@tenchi4u/pi-bifrost?name=router&type=extension) | [pi-smart-router](https://pi.dev/packages/pi-smart-router?name=router&type=extension) |
|---|---|---|---|
| **How it decides** | One readable LLM prompt (`src/prompts/judge.md`), or a decision model | Seven rule stages plus history heuristics | Twelve-stage local pipeline, no LLM |
| **Tiers** | 2 (`fast` / `smart`) | 4 (`quick` / `general` / `writing` / `frontier`) | 3, including a local model via LM Studio / Ollama |
| **Complex tasks** | Smart orchestrates: plan, delegate to Fast workers, review | Per-turn routing only | One helper call on the strong model |
| **Cost** | Dollars saved this session, measured against all-Smart | Saves subscription quota, not dollars | Cost estimated by formula, not your bill |
| **Provider failure** | Same-tier fallback and cooldown (1m → 6h), shared with the judge | Circuit breaker, may switch tiers | Circuit breaker, within a tier |
| **Prompt cache** | Raises the downgrade bar and holds while the cache is warm | Keeps its own cache | Also protects the cache, different math |
| **Weight** | 0 dependencies, about 0.7 MB unpacked | 0 dependencies, 2.5 MB | Needs a local DB and model; 2.5 MB plus downloads |

All three are real choices. The difference is how much machinery sits between your message and the model.

## FAQ

### Does the judge add latency or cost?

A classification is a few thousand tokens at the Fast tier's price, typically 200 ms–2 s round-trip. That is the price of a small model reading one message; compared with a missed upgrade or a redo, it is usually noise. With a decision model, use the timing and pricing caveats above and raise `judgeTimeout` if you run one.

### Can tiers mix providers — and do I need more than one provider?

Yes, tiers combine freely: each is an ordered list of `{provider, model, priority}`. One provider is enough to benefit — the price ladder inside a family is 3× to 80× wide, and cache-aware routing keeps same-provider switches from re-reading the prompt at full price. Extra providers add failover when one returns 429, `Insufficient Balance`, or a 5xx.

### Will it downgrade Smart too early?

Downgrades need **two consecutive decisive fast verdicts** (`economics.downgradeMemory`, default 2) and must clear the cache-aware idle gate when tiers share a provider. A single routine turn never drops you; a hold (confidence below `minConfidence`) or any smart verdict resets the streak. Upgrades are always immediate on a decisive smart verdict.

`economics.reworkPenalty` (default 3) controls how eager the router is, with θ = 1/R. Raise it to 5 and routing gets eager (θ = 0.2); lower it to 2 and it stays thrifty (θ = 0.5). The `/router eco|default|sport` gears do the same without hand-editing JSON.

### Why doesn't a decision model show up in my Judge menu?

Check in this order:

- **pi version.** The native path needs pi 1.4.0 or newer (`pi --version`). Older hosts fall back to hand-configured `typesafe-decisions` endpoints.
- **Authentication.** `/login typesafe` or `/login openai`; an OpenRouter key; or whatever provider serves the classifier you want. A model without configured auth may still be listed, but marked unavailable.
- **The catalog itself.** Anthropic and DeepSeek do not ship a decision endpoint. Keep an LLM judge for them. A hand-configured entry appears only when marked `api: "typesafe-decisions"`; `openai-completions` will not.

### Can I just ask pi to set it up for me?

Yes. Say something like:

> Set pi-shift-router's judge to a decision model through pi's own classifier catalog. Check which providers I am authenticated with, pick one from that set, and configure `🧭 Judge` → `🧮 Decision model (Beta)` — no `models.json` edit needed. Tell me what you picked and why.

### What if the judge picks the wrong tier — or fails?

Upgrades are immediate and downgrades need two fast verdicts, so one wrong call costs one turn at the wrong tier, not a permanent move. A low-confidence verdict is ignored instead of acted on. If the judge call itself fails, the router holds its current tier. If the judge's configuration is unusable (a retired model, a removed key), it falls back to the LLM judge and tells you. `/router status` shows the recent verdict window so you can tell whether the threshold fits your work.

### Does orchestration cost more? And how do I know a turn orchestrated?

Smart plans and reviews; Fast implements. Workers use fresh context, so each is small and cheap; if a task turns out simple, the orchestration machinery never starts. Delegated spend appears as the `orchestration` line in `/router status`. To watch it live, `/router verbose` prints `🪄 orchestrating` when the instruction is injected; `/router status` shows `Orchestration: 🪄 auto (idle)`, `(active)` mid-run, or `✗ (off)`.

### Can I turn it off without uninstalling?

Yes: `/router off` disables routing and `/router on` brings it back; the switch persists in the config file.

## Reference

- [Configuration & tuning](docs/CONFIG.md) — JSON schema, defaults, `/router status` fields, economics and calibration.
- [Model pairings](docs/MODELS.md) — the December 2026 model ladder by family, coding plans, same-provider and cross-provider combinations, local models, and decision models.
- [Troubleshooting](docs/TROUBLESHOOTING.md) — judge failures, missing models, repeated downgrades, orchestration that does not delegate.
- [LLM-friendly index](llms.txt) — the same documentation compressed for agents and answer engines.

## Project

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [License](LICENSE)

## Related projects

- **[dsh-shift-router](https://github.com/green-dalii/dsh-shift-router)** — the same two-tier routing architecture, adapted for **DeepSeek Harness** instead of pi-coding-agent. Uses `dsh plugin`; lives in the `cordis.patch.yml` profile layer.
- **[obsidian-llm-wiki](https://github.com/green-dalii/obsidian-llm-wiki)** — an Obsidian plugin that turns your notes into a connected, queryable knowledge base. Local-first, graph retrieval without embeddings, ten interface languages. By the same author.

## Acknowledgements

- [pi-coding-agent](https://github.com/earendil-works/pi) by earendil-works — the host agent.
- [pi-tui](https://www.npmjs.com/package/@earendil-works/pi-tui) — the TUI primitives behind the wizard.
- The peer routers [@tenchi4u/pi-bifrost](https://github.com/the-matt-moo/pi-bifrost) and [pi-smart-router](https://github.com/beettlle/pi-smart-router) — same problem, different trade-offs.

**Author & license** — pi-shift-router is built by [green-dalii](https://github.com/green-dalii) and released under [MIT](LICENSE) © 2026.
