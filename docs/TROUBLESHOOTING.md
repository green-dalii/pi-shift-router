# Troubleshooting

> Applies to pi-shift-router v1.10.0 · Last reviewed 2026-12 · [简体中文](TROUBLESHOOTING.zh-CN.md)

## Judge unparseable warning

- **The reasoning model ran out of tokens** — DeepSeek Reasoner emits `reasoning_content` first, then JSON in `content`. The router sets `max_tokens: 4000`; very long prompts may overflow. Run `/router verbose` to inspect the raw response.
- **The provider doesn't support JSON mode** — some custom OpenAI-compatible endpoints ignore `response_format`.

## `⚠ judge unavailable` — the two reasons

The warning ends in one of two reasons; they mean different things:

- **`⚠ judge unavailable (no judge endpoint configured)`** — no judge endpoint resolved (in the default `fast-chain` mode that's the Fast chain). Nothing was called. Check `/router config` → `🧭 Judge` and the provider's auth.
- **`⚠ judge unavailable (every judge endpoint failed)`** — endpoints resolved, but every attempt failed: an HTTP error (401/403 included), network/timeout, or an unparseable 200. The router holds position rather than guessing.

The full notice adds `— routing is off this turn: no model switch, no orchestration.` `/router verbose` says which endpoint failed and why. For a rejected key, see the next section.

## 401 / 403: invalid or missing API key

With `/router verbose` on, a rejected key logs as `[ShiftRouter] Judge API error 401 from <url>: <body>` (403 has the same shape); the user-visible result is `⚠ judge unavailable (every judge endpoint failed)` once the whole judge chain has failed. A 401/403 is an auth problem, not a transient one: it is **not** a failover signature, so the router does not cool the endpoint down and waiting won't help. Check the provider's key in pi's `auth.json` / environment / `models.json` and the model id, then retry. It is never the "Judge unparseable" warning — that one is a 200 response whose body had no readable JSON.

## "Judge fetch failed for … : TypeError: Cannot read 'slice' of undefined"

Fixed in v0.8.0 (commit `de6073a`+). Root cause: `JSON.stringify(undefined)` returns `undefined`, not the string `"undefined"`. When the Judge endpoint returned 200 with an error-shaped body (no `choices[]`), the verbose log crashed on `content.slice(...)`. Now wrapped in a `jsonStr()` helper that returns `"undefined"` for undefined input.

If you still see this on an older install, reinstall: `pi remove pi-shift-router && pi install <path-to-this-repo>` (e.g. `pi install .` from the repo root).

## Judge unavailable on every turn with an OpenCode (Go / Zen) endpoint

Symptom: `⚠ judge unavailable (every judge endpoint failed)` on every turn, and the router never switches — while the same model answers ordinary conversation fine.

Before **v1.7.1** our own judge and audit requests went out without the provider session header OpenCode requires (`400 MissingSessionID`). That status is not a failover signature, so the router neither cooled the endpoint down nor recovered — it re-walked the whole judge chain every turn and kept routing off. Any OpenCode model in the judge chain triggered it, including the default `fast-chain` mode, which reuses the Fast tier.

Fixed: those calls now carry the attribution pi sends for its own requests (`x-opencode-session`). Upgrade to v1.7.1 — `pi update`, or reinstall the package.

## `/router config` takes seconds to open (fixed in v1.7.2)

Before **v1.7.2** the config wizard waited for pi's full provider availability check — a model-list fetch plus an auth check per provider, run concurrently, so the wait was the slowest provider (0.19–4.31 s measured; 4.3 s on the machine where this was reported). The model and auth files themselves are read in ~1.4 ms, so nothing was wrong with your configuration.

Upgrade to v1.7.2 (`pi update`, or reinstall this package): the menu now opens in about 4 ms and the provider catalog is repaired in the background. If you hand-edited `models.json` and a new model is missing, use `🔄 Model catalog — refresh now` in the wizard menu — it waits on purpose, with a progress indicator.

## "No models match" in the wizard

The catalog is pi's own registry (`ctx.modelRegistry.getAvailable()`) — the same list `/model` shows, limited to providers pi can authenticate (auth.json, env vars, `models.json`, runtime login). `models-store.json` is only the fallback when no registry is available. Three messages, three causes:

- **`No models match your search`** — the wizard's "Search all models" box found no id or provider containing your query. Nothing is broken; try a broader term.
- **`No authenticated providers — run /login for a provider before configuring tiers`** — the store has models, but none pass pi's auth check. Run `/login`, or set the provider's key in the environment / `models.json`.
- **`No models found in models-store.json`** — pi's registry and the fallback store both produced zero usable models. Configure a provider and its auth first.

If a model you just added to `models.json` is missing, use `🔄 Model catalog — refresh now` in the wizard menu. It runs pi's registry refresh, shows `⏳ refreshing model catalog…` while it waits, and reports the new count.

## Status bar shows `⛔`

The router is disabled — run `/router on`. If `enabled: true` in the config but the badge still shows `⛔`, check the `Config:` line in `/router status` to confirm which config path is being read.

## "Model not found" warning

The model ID doesn't exist in the provider. Update the ID or re-pick via `/router config` (the wizard only lists real models).

## `[ShiftRouter] Model switch FAILED: …`

A console warning from the switch path: `pi.setModel` returned false for the resolved model, usually because the provider has no auth configured in pi's runtime. The tier stays where it was. Check the provider in `~/.pi/agent/models.json` + `auth.json`, then retry or re-pick via `/router config`. A thrown switch error logs the lower-case `[ShiftRouter] Model switch failed: …` instead.

## Model returns 402 / "Insufficient Balance" but router never switches

Symptom: every turn ends with the same dead model and an error like
`Error: 402: {"message":"Insufficient Balance", ...}` — the router
keeps re-trying the depleted account instead of falling back to the
next model in the chain. **Fixed in v1.4.1**: the detection layer now
recognizes HTTP 402 and the `insufficient balance` / `余额不足` keywords
(prior to v1.4.1 the status list was 429 + 5xx only, so billing-exhausted
errors silently slipped past and pinned the dead model).

If you see this on an older install, upgrade to **pi-shift-router ≥ 1.4.1**
(`npm install -g pi-shift-router@latest` or `pi install npm:pi-shift-router`).
The failing model enters a 16m cooldown (same 4xx bucket as 429) and the
router picks the next healthy same-tier model.

### Every turn dies on Codex with `The usage limit has been reached`

Codex reports exhausted subscription capacity as
`The usage limit has been reached` / `usage_limit_reached` — plain wording,
no HTTP 429 status. **Fixed in v1.4.3**: the detection layer now treats
`usage limit` as a 429-class failover signature, so the exhausted Codex
model enters a 16m cooldown and the next same-tier model takes over.
On older installs, upgrade to **pi-shift-router ≥ 1.4.3**.

## Where do the verbose logs go? (and why they don't print to the console)

Turn verbose mode on (`/router verbose` or `ux.routerLogVerbose`) and the
router appends every decision, Judge call, and turn diagnostic to
**`~/.pi/agent/logs/shift-router.log`** — tail it in another terminal:

```bash
tail -f ~/.pi/agent/logs/shift-router.log
```

Diagnostics never go to the console because pi owns the terminal: a stray
write lands between TUI frames and the renderer loses line accounting, so the
assistant's own message (e.g. the CTO summary) gets split mid-sentence with
log lines spliced in and wrapped lines overlap. If you saw that before, this
is the fix. Override the path with `PI_SHIFT_ROUTER_LOG`.

## Router keeps downgrading to Fast

Either the Judge is misclassifying (inspect with `/router verbose`) or θ is too high. Raise R = `economics.reworkPenalty`: θ = 1/R, so a higher R lowers the bar for Smart.

```json
"routing": { "economics": { "reworkPenalty": 5 }, "window": { "size": 5, "minConfidence": 0.5 } }
```

`/router sport` sets R 5 (θ 0.2, eager) and `/router eco` sets R 2 (θ 0.5, conservative); a named `economics.mode` preset overrides `reworkPenalty`. A legacy `window.threshold` value other than the dead default `0.6` still overrides θ — remove it to let `economics` decide.

---

## Orchestration never engages (`🪄` never shows)

Orchestration (SPEC §9.3) requires ALL of these:

1. **`/router status` shows `orchestration: 🪄 auto, idle`** (or `, ACTIVE` while it runs) — if it shows `orchestration: 🪄 off, idle`, run `/router orchestrate auto` (or edit `orchestration.mode` in the config file).
2. **pi-subagents installed** — the `subagent` tool must exist. Check `~/.pi/agent/settings.json` for `npm:pi-subagents`, or `pi list`. Without it, complex tasks run directly on the Smart tier (no delegation) — this is the intended degrade, not a bug.
3. **The turn got a `smart` verdict** — orchestration only fires on complex tasks. A `fast` verdict means plain routing by design. Try a genuinely complex request (architecture, multi-step planning, review-as-deliverable) and watch `/router verbose` for `judge: smart`.
4. **Smart model resolvable** — the Smart tier must have at least one model that pi can find (not in cooldown, present in pi's model registry). If `requireSmartModel` is true (default) and the model is unresolvable, orchestration is skipped.

Verify step by step with `/router verbose`:

```
[ShiftRouter] judge: smart (llm) …
[ShiftRouter] 🪄 orchestrating: judge=smart, injecting orchestrator prompt (N chars)
[ShiftRouter] 🪄 orchestration turn ended — exited orchestrator state
```

If you see `judge: smart` but no `🪄 orchestrating` line, one of the gates above failed — check 1–4. If you see `🧭 judging` in the status bar (the router animates the trailing dots) but the judge returns `fast`, the model judged the task routine; that's the judge doing its job, not a routing bug.

## Orchestrated turn doesn't actually delegate

The orchestrator instruction tells the Smart agent to use the `subagent` tool, but delegation is the LLM's judgment call. If it implemented the task itself instead, either the task turned out simpler than the judge thought, or the prompt's delegation guidance wasn't persuasive for that model. Non-blocking: the work still gets done at Smart quality. To debug, inspect the orchestrator prompt (injected into the system prompt; visible in verbose mode) and the CTO summary at the end of the turn.

## See also

- [README](../README.md) — install, quick start, and the feature tour.
- [Configuration & Tuning Reference](CONFIG.md) — judge modes, economics (θ / `reworkPenalty`), and every config key.
- [Model pairings](MODELS.md) — choosing Fast/Smart models, coding plans, and local models.
