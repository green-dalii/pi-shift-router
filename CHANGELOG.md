# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Renamed from `pi-slim-router` to `pi-shift-router` in v0.4.0.** Earlier versions
> (0.1.0 – 0.3.1) were developed under the `pi-slim-router` working name and never
> published to npm. The plugin was first published to npm as `pi-shift-router` at v0.4.0.

> **Publication notes.** v0.7.0 and v0.8.0 never reached npm; they are kept as
> unpublished development snapshots. v0.4.1 was published without a git tag
> (commit `43b8688`). Dates are npm publish dates; the never-published
> 0.1.0–0.3.1 entries use the git commit that set their version, and the two
> unpublished snapshots use the commit that recorded them. Compare links use
> the previous available tag; entries with no usable preceding tag link to
> their commit.

## [Unreleased]

### Changed

- **Documentation truth pass.** Corrected release dates from the npm and git records, marked 0.7.0 and 0.8.0 as unpublished development snapshots, added compare/link references, and normalized changelog section names and ordering. No code changes.

## [1.10.0] - 2026-11-25 — Per-session profiles

### Added

- **Per-session tier-chain profiles.** A named preset holds its own Fast/Smart model
  chains; picking one applies it to the current session only. `pi --shift-router-profile=<name>`
  selects one at launch, `/router profile <name>` inside a session, and `/router profile off`
  returns to the configured chains.
- **Profiles in the config wizard.** `/router config` → **📋 Profiles** lists the presets;
  a new one starts from your current chains, and each profile's own menu edits its Fast/Smart
  chains with the same editor the tiers use.
- **Enable and disable from the wizard.** A profile's menu toggles it for the session — the
  same path `/router profile` uses, so the wizard never owns the selection.
- **The active profile in sight.** `/router` shows it in the compact status line, and
  `/router status` discloses the Judge coupling — in `fast-chain` mode the Judge *is* the
  Fast chain, so replacing Fast replaces the Judge.

### Changed

- **The config layer is split.** The base config (what is on disk) and the effective config
  (base plus the active profile) are now separate. Only the base config is ever mutated or
  saved, so a profile-adjusted config cannot reach disk — the guarantee is structural, not
  a convention.
- **The profiles menu is navigation; a profile's own menu is action.** Every action lives
  in one place: a toggle row that says what picking it will do, the two chain editors, and
  a delete that asks first.

### Fixed

- **A profile named `off` can no longer shadow the command.** `/router profile off` clears
  the session's selection, so the wizard refuses that name.
- **Deleting the active profile clears the selection** instead of leaving the session
  pointing at a preset that no longer exists.
- **A model whose name contains "Clear" is no longer mistaken for the clear-chain option**,
  which used to empty the chain instead of picking that model.
- **One row per meaning in the menus.** No two rows of one menu open with the same icon —
  guarded by a test, not a convention.

## [1.9.0] - 2026-11-14 — Orchestration you can trust and tune

### Added

- **`/router config` → 🪄 Orchestration.** Mode (auto/off), max rounds (1–20), escalation
  threshold (1–6) and the acceptance-audit toggle, all editable in the wizard; the two
  numbers used to exist only in the JSON file. The main menu shows the current budget
  (`auto, 6 rounds, audit on`).
- **Delegation telemetry you can act on.** `/router status` reports dispatches still in
  flight, and a background launch is logged as a receipt instead of being counted as a
  finished worker.
- **Background completions are ingested.** pi-subagents reports an async child through a
  `subagent-notify` message; the router now settles that dispatch (done, failure streak,
  spend) instead of ignoring the real result.

### Changed

- **Round budget: default 3 → 6, range 1–20.** A round is one worker **plus the review that
  inspects it** — a `reviewer` no longer consumes a round of its own. **3** came from v1.0.0
  (2026-08-13), chosen before delegation worked; the first real task (four modules,
  worker → reviewer → worker) exhausted it before its closing review.
- **Legacy configs migrate.** A config still carrying the v1.0.0 default `3` is raised to `6`
  on load (one log line). Any other value is left alone — a wizard save persists the whole
  merged snapshot, so `3` in the file was usually a default, not a decision.
- The orchestrator prompt runs workers and reviewers **in the foreground** (`async: false`),
  names a fresh `reviewer` per phase, and no longer suggests `runs.all` (a workflow-script-only
  API) or the "if it's actually simple, just do it yourself" escape hatch.

### Fixed

- **A launch receipt was scored as a completed worker.** pi-subagents runs children in the
  background by default, so the tool result is often `Async: worker [id] … detached`; the
  router recorded `done`, success and `$0.0000`, which made 152 of 157 orchestrated turns
  report no delegation and 4 of the 5 that did report a zero cost.
- **Management calls consumed rounds and were blocked by the cap.** `status` / `list` /
  `models` / `resume` are no longer counted, so a capped orchestrator can still inspect its
  own runs (a `resume` was previously rejected).
- **Orchestration gated on the running tier, not the verdict.** 43 of 164 logged orchestration
  turns read `judge=fast`; the gate now uses the Judge's verdict, with an explicit
  `orchestrate: true` as the only override.
- **The closing review could be refused.** With rounds counted per call, a two-phase plan
  filled a three-round budget (worker, reviewer, worker) and the final reviewer was blocked;
  the acceptance audit then reported "ended at hard cap" over a run that passed.
- The audit treats a still-running worker as **deferred, not missing**, and does not demand a
  CTO summary while one is in flight.

## [1.8.0] - 2026-10-24 — Decision judges run on pi's classifier layer

### Added

- **Decision-model judges now run through pi's own classifier layer.** On pi ≥ 1.4.0 the judge
  chain resolves against pi's catalog — 53 decision models across TypeSafe (Jev), OpenAI
  (`gpt-6-luna` Decisions, also via Azure), Cloudflare (Clef/Clef-flash), Perplexity (Decider),
  Microsoft, Liquid, Upstage, Baseten, Inception, Respan and more — and is judged with
  `registry.classify()`, so credentials, request attribution, retries and pricing are handled by
  pi. `/router config` → 🧭 Judge → 🧮 Decision model — no `models.json` entry needed.
- The wizard lists pi's decision models first and marks hand-configured decision endpoints as
  deprecated. Opening the menu performs **no network or auth probe**.

### Changed

- Judge mode labels drop the vendor name: `🧮 Jev (Beta)` is now `🧮 Decision model (Beta)`, and a
  chosen-but-unusable decision judge reports "decision model unavailable — LLM judge active".

### Deprecated

- **Hand-configured `api: "typesafe-decisions"` endpoints.** They still work (older pi hosts,
  custom endpoints), log a one-time notice, and will be removed once the native path has fully
  displaced them.

### Fixed

- **The judge's `orchestrate` answer reached no one.** It has been parsed since v1.1.0 and the
  prompt requires it on smart turns, but the verdict never carried it — every path silently used
  the tier default instead of the judge's own answer.
- **System One calls to the official TypeSafe host no longer 404.** pi 1.4.0 flattens the model's
  catalog base URL (`https://api.typesafe.ai/v1/` → the provider root), so pi-native judgement hit
  `/systemone`; the adapter restores the `/v1` prefix for that one host until pi corrects it.
- Classifier error statuses are extracted from both of pi's error shapes
  (`"… returned 429"` and `"… error (402): {…}"`), so rate-limit and billing-exhausted endpoints
  cool down exactly like the HTTP path does.

## [1.7.2] - 2026-10-15 — Config wizard opens instantly

### Added

- **`🔄 Model catalog — refresh now`** in the wizard menu, for the case where you
  just hand-edited `models.json` and want the catalog re-checked immediately.
  It waits on purpose and shows a progress indicator — the wait became a
  deliberate action instead of an invisible tax.

### Fixed

- **`/router config` no longer stalls for seconds before its menu appears.**
  The wizard awaited pi's `ModelRegistry.refresh()`, which is not a disk read:
  pi runs a model-list fetch plus one auth check per provider, concurrently, so
  the wait was the slowest provider — **4.3 s** on the machine where this was
  reported (0.19–4.31 s across providers). The model and auth files are still
  re-read the moment the wizard opens (~1.4 ms, which is what makes `/login`
  and `/logout` visible); the provider catalog is now repaired in the
  background, bounded to 10 s. Time to menu drops from **4302 ms to 4.3 ms**.
- The pickers read the catalog when they open rather than once at startup, so a
  background result that lands while you are still in the menu is already in
  effect when a tier editor opens.

## [1.7.1] - 2026-10-15 — Session-aware provider calls, zero runtime dependencies

### Changed

- The packaging gates enforce the host contract rather than one package name:
  host-provided packages may not appear in `dependencies`, every declared peer
  must be one the host provides, and no dynamic import may reach a module that
  imports a host bundle.

### Fixed

- **The Judge works with OpenCode Go / Zen.** Our own judge and audit requests
  went out without the provider session header OpenCode requires, so the gateway
  answered `400 MissingSessionID` — and because that 400 is not a failover
  signature, the router never cooled the endpoint down or recovered: every turn
  ended with `⚠ judge unavailable (every judge endpoint failed)` and routing
  stayed off for the whole session. This hit the default `fast-chain` mode too
  (it reuses the Fast tier), i.e. anyone following `docs/MODELS.md`, which
  recommends OpenCode Go and Zen. Calls now carry the same attribution pi sends
  (`x-opencode-session` + `x-opencode-client`, only for OpenCode providers or the
  exact `opencode.ai` host, and only with a real session id). Diagnosed in #48 by
  @freewu32.
- **pi 1.0.0 no longer warns about this extension.** `@earendil-works/pi-tui` was
  declared as a runtime dependency while being a bundle the host already
  provides — pi flags that as a duplicate-module hazard. It is now a
  `peerDependency` (`*`) only, and the lazy import that made our own copy
  load-bearing is static, so the install pulls **no** runtime dependencies.

## [1.7.0] - 2026-09-23 — A judge that answers with a number

### Added

- **Pluggable Judge modes (v1.7.0).** `/router config` → `🧭 Judge` now offers
  three modes instead of one implicit one, stored at `routing.judge.mode`:
  `fast-chain` (the legacy behaviour and still the default — reuse the Fast
  tier chain), `custom` (a dedicated Judge LLM chain you edit like a tier,
  `routing.judge.models`), and `decision` (a *decision model* — TypeSafe Jev /
  System One class — configured the same way). All three are additive: no
  existing config changes meaning, and the default path is byte-identical.
- **Jev, a judge that answers with a calibrated probability instead of prose
  (Beta, opt-in).** The decision-model adapter speaks TypeSafe's `/v1/systemone`
  protocol natively: one `choice` question for the tier, one `noul` question for
  orchestration, both in a single request. The response's
  `probabilities[tier]` is what θ eats, so there is no JSON-parsing step and no
  malformed-reply failure class; a decision verdict is also billed on input only
  (~$0.0001/call measured). Jev is labelled **Beta**, listed *third* in the menu,
  and never enabled by default — a September 2026 independent study found
  decision models trailing the best LLM on 14 of 15 annotation tasks, and
  provider capacity is still ramping (measured 1.4–6.6 s/verdict, median ~5 s;
  payload-size-independent, so it is supply-side, not integration). New
  `DECISION_API_TYPE = "typesafe-decisions"` marker, `buildDecisionRequestBody()`,
  `parseDecisionResponse()`, `resolvedModelOf()`, `chatCapableModels()`, and
  `resolveJudgeEndpoints()` in `src/config.ts`. Decision endpoints are filtered
  out of the Fast/Smart pickers, since pi cannot stream that protocol as a chat
  model.
- **Judge availability ladder — never stall, never guess (v1.7.0).** Judge
  resolution is now a single ordered list built per call: the configured judge
  chain, then the LLM judge, then *no routing at all*. It covers both a rotted
  config (no authenticated endpoint, retired model, removed key) and call-time
  failures (429, 5xx, timeout) in the same turn, for **every** mode — a 429 on
  rung 1 falls through to the LLM judge immediately instead of holding. Rung 3
  behaves "as if the plugin were not installed": no model switch, orchestration
  cleared, the session-start model restored (unless `/route-force` is active),
  and one notice per session. Deterministic and unit-tested
  (`planNoJudge()` in `src/router.ts`).
- **Pin-free observability for `jev-latest`.** A decision response reports the
  resolved model id (`jev-latest` → `jev-1.13.0` measurable), so the router
  records it and logs a "version moved" line when it changes. A pinned build
  fails the worst way (vendor retires it → the judge holds forever), so the alias
  is the default and its movements are made visible instead; pinning stays
  available for byte-identical reproducibility.

### Changed

- **Backward compatibility for pre-v1.7.0 configs is now explicit
  (`normalizeJudgeMode()`).** A config with no `routing.judge` merges the default
  `fast-chain` and behaves exactly as before. A config with `judge.models` but no
  `mode` — which the old deep-merge would have **silently discarded** — now
  migrates to `custom`, with a log line. An unknown mode falls back to
  `fast-chain` and logs. The wizard applies the same normalization, so what the
  menu displays cannot disagree with what routing does.
- **Three new FAQ entries on Jev setup** — where to get the key, how to wire
  `~/.pi/agent/models.json`, the "let pi configure it for you" prompt, and a
  three-step troubleshooting checklist for when the Jev row is missing from the
  Judge menu.

- **Both READMEs rewritten to be readable rather than thorough (v1.7.0).** The Jev
  section now opens with what the model actually returns — a probability — instead of
  explaining the protocol; the internal reasoning about model aliases and thresholds
  moved to SPEC/MEMORY where it belongs. Removed the duplicated beta explanation
  (three copies), the self-congratulatory checks in the router comparison table, and
  the slogan-style headings. A CJK-aware link check also fixed two dead anchors per
  README (the nav, hero and "How it works" links all pointed at a heading that never
  existed). EN 554 → 489 lines, zh 519 → 413.
- **The save-time network probe is gone.** Selecting a decision judge used to
  fire an HTTP probe that blocked the config UI for ~1 s (reported as "the
  Config screen vanishes for a second on Judge save"). It proved only that the
  endpoint worked at that instant; local validation (route resolves + API marker
  present) plus the runtime ladder give the same answer where it is actually
  true — at call time. Decision mode still floors `judgeTimeout` at 15 s, and the
  wizard now says so instead of failing silently.
- **Judge-failure semantics are documented in one place.** SPEC §4.6 previously
  described the pre-ladder behaviour ("the user is not interrupted"); it now
  states the two real mechanisms and links to them. SPEC also lost its
  "Future Direction" section for three already-delivered features, a stale
  "open design decisions" block, and ~155 lines of duplication overall.

### Fixed

- **A configured LLM Judge is now part of the fallback for every mode**, not only
  for `fast-chain`. Previously `custom`/`decision` resolution returned the
  primary endpoints only, so an unresolvable dedicated judge meant *no* judge.
- **Verbose logs no longer corrupt the TUI frame** in the Judge paths (the
  diagnostics continue to go to `~/.pi/agent/logs/shift-router.log`, never
  stdout).

## [1.6.0] - 2026-09-18 — Pi model-registry alignment

### Changed

- **The wizard, Judge resolution and cost telemetry now use pi's own model
  registry as the catalog source.** `/router config` opens with the same
  set of models `/model` shows — configured/auth'd providers only — instead
  of re-deriving from `~/.pi/agent/models-store.json` with a local auth
  heuristic. Credentials resolved by pi (env vars, `models.json` commands,
  runtime login, OAuth) are now visible to the wizard; a model that pi
  knows about but the store never contained can finally be selected.
  Measured drift before this change: store 5 providers / 413 models vs
  pi's catalog 39 / 1354, with 13 openrouter + 2 deepseek models existing
  only in pi's copy and `opencode-go` (23 models) wrongly dropped by the
  local auth check. The store path remains as a fallback for headless
  contexts. New `src/model-source.ts`; SPEC §5.4 rewritten, §7.6 / §8.5 /
  §9.1 updated.

- **Internal:** The two remaining verbose `console.warn` calls in `config.ts` (Judge
  endpoint fallbacks) now go to the router log file — same TUI-frame
  class as v1.5.1.

## [1.5.1] - 2026-09-18 — Verbose logs to a file; wizard emoji fix

### Changed

- Docs: `docs/CONFIG.md` / `docs/TROUBLESHOOTING.md` (both languages)
  document where verbose logs go and why they never print to the console;
  the wizard's verbose row names the file. ROADMAP's "verbose logs to file"
  TBD is closed.

### Fixed

- **Verbose logging no longer corrupts the TUI.** With `ux.routerLogVerbose`
  on, diagnostics were written to stdout/stderr; each stray write landed
  between pi's TUI frames, so the renderer's line accounting drifted and the
  assistant's own message (e.g. the CTO summary) rendered split mid-sentence
  with log lines spliced in and wrapped lines overlapping. All verbose
  diagnostics (decisions, Judge calls, turn internals, audit lines) now
  append to **`~/.pi/agent/logs/shift-router.log`** via `src/log.ts`.
  The startup banner stays on stdout (it is the documented stale-build
  check) and the "both tiers share the same model" hint is unchanged.
  `PI_SHIFT_ROUTER_LOG` overrides the log path.
- **Wizard: Cache-aware menu label no longer looks glued to its text.**
  `🛡` carried a hidden VS16 and, more importantly, renders narrower than
  the other menu emojis — replaced with `🔒` (same semantics: lock the
  cache), which has a stable two-column advance.

## [1.5.0] - 2026-09-17 — Per-worker cost attribution

### Added

- **Per-worker cost attribution**: orchestrated workers now get a bounded
  spend ledger (cap 20, oldest dropped) fed by `usage.cost.total`,
  output tokens, and wall time from the tool result; the `/router status`
  dashboard Money section shows `orchestration $X (N workers)` when workers
  have spent anything this task. Ledger resets per orchestration task.

### Changed

- ROADMAP catch-up: Released table now lists v1.0.0–v1.4.3; wizard menus
  match by position/exact label instead of substring (`includes(key)`
  mis-hit when one model id prefixes another, e.g. kimi/k2 vs kimi/k2-turbo).

## [1.4.3] - 2026-09-08 — Codex usage-limit failover + housekeeping

### Changed

- Dead-code cleanup: 5 status formatters orphaned by the v1.4.2 dashboard
  rewrite removed (`formatWindow`, `tierEntries`, `formatTierList`,
  `effectiveThetaEffNote`, `effectiveThetaDisplay`) + 2 dead imports.
- Flake hardening: the judge abort test's real-timer window widened
  100ms → 2000ms (cold-start headroom; no semantic change).

### Fixed

- **Failover now triggers on Codex usage-limit exhaustion**: `The usage limit
  has been reached` / `usage_limit_reached` (plain wording, no HTTP status)
  is recognized as a 429-class signature — the exhausted Codex model gets a
  16m cooldown and the next same-tier model takes over (+3 test assertions).

## [1.4.2] - 2026-09-05 — Judge-outage hold, retry-aware audit, TPS smoothing

### Added

- **`/router status` is now a themed TUI dashboard** (q / Esc closes) with
  per-model gauges — context-window usage and cache hit rate — inline
  cooldowns on the chains, a live-entry marker, per-model pricing, a
  dual-color spend bar, and a plain-language "how routing decides" section
  (theta is expressed as a Smart-confidence bar, not math).
- **`/router status` and `/router config` now show WHICH config layer is
  authoritative** — `project (<path>)` when a project-side
  `.pi/pi-shift-router.json` exists (with a note when the user layer is
  merged underneath), `user (<path>)` otherwise, or `defaults` when no
  config file exists (previously the status line showed the project path
  even when no file existed — it is merely the default write target).
  Layering semantics unchanged: defaults ← user ← project deep-merge,
  project wins on conflict.

### Changed

- **TPS display is now the MEDIAN of the sliding window, not the last sample.**
  A single artifact reading (late `message_start` / clock noise) used to spike
  the indicator ~10× above the honest rate ("should be ~40 tok/s, sometimes
  jumps to hundreds"). The median is spike-proof while still tracking genuine
  rate changes within the 5-sample window. Applies to the plain tier badge
  and to the orchestration label (worker median; the "avg" suffix is dropped
  from the label since the median is no longer an average). `tokensPerSecond`
  also discards `elapsed < 50ms` (`MIN_STREAM_ELAPSED_MS`) — "2000 tokens in
  40ms" is start-time misalignment, not a real rate.
- **agent_end throughput fallback guard is turn-scoped, not session-scoped**
  (Bug A). The old guard `recentSpeeds.length > 0` read a window that persists
  across turns, so after the first successful primary recording anywhere in the
  session the fallback was permanently disabled — providers with broken
  `message_start` timing (e.g. MiniMax) lost the TPS indicator for the rest
  of the session. `recordTurnThroughputFallback` now takes an explicit
  `primaryRecordedThisTurn` flag.

- **Status bar syncs the ACTUAL session model** (Bug B). `RouterState` started
  as a guess (tier `"fast"`, model null); pi's session default never emits
  `model_select`, so the badge could show a model that was never running
  (e.g. `[🦾 MiniMax-M3?]` while `glm-5.3-flash` actually ran). `session_start`
  now syncs `ctx.model`, and `message_end` syncs the streaming message's
  `provider` / `modelId` — both display-only, no `setModel` (session_start
  stays observe-only per SPEC contract).

- **Contract:** Status-bar orchestration label: dropped the "avg" suffix (median now).
  Old-contract assertions moved in `tests/orchestrate.test.ts` and
  `tests/status-bar.test.ts` (one each).

### Fixed

- **Judge unavailability is now a HOLD, not a fabricated fast verdict.** Previously,
  when every judge endpoint failed, `classify()` returned `{tier:"fast", source:"fallback"}`
  with no confidence; `processRoute` defaulted the missing confidence to 1.0
  → `pSmart = 0` → a decisive fast verdict was written into the window, and
  two consecutive judge outages silently downgraded a smart session to fast.
  Now `source === "fallback"` forces a hold entry — "When the Judge is
  unavailable, hold position — never guess." (AGENTS / SPEC §2.3).

- **Orchestration exit + audit now defer on a retryable error tail** (B1). pi
  emits `agent_end` before its auto-retry continuation when a turn fails with
  a provider error, and the extension-facing event carries no `willRetry` flag
  (the `willRetry` only goes to in-process listeners — verified in pi's
  `agent-session.js`). The old code exited and audited the truncated transcript,
  false-flagging "no CTO summary" on what was really a retry, and left the retry
  continuation without worker accounting, caps, or a final audit. Now: failover-
  signature error tail → label freezes to a static Done/Total, the failover
  block cools the dead model so the retry lands on the fallback, and the real
  end (healthy tail) runs the normal audit + exit. A leaked state on permanent
  failure is cleaned by the `before_agent_start` sweep.

- **Audit LLM pass is cooldown-aware** (B4). `callAuditLLM` pinned
  `endpoints[0]` unconditionally — re-burning an endpoint the same turn had
  just cooled (e.g. the fast primary 429'd), eating the full `timeoutMs` each
  orchestrated turn before returning null. `auditOrchestration` now takes an
  injected `isCool` predicate, filters cooled endpoints before invoking the
  LLM pass, and skips the pass entirely when the whole chain is cooled
  (deterministic checks already ran).

- **Explicit tier requests are now honored** ("使用Smart档" / "use the smart
  tier"). Root cause of the reported "explicit Smart request stayed on M3":
  the judge's torn verdict (conf < minConfidence) hit the hold window, strict
  takeover pinned the fast model, and the orchestration gate — reading the RAW
  verdict instead of the decision — injected the CTO prompt anyway ("CTO loop
  on the fast model"). Three changes: `RouteDecision` now carries
  `decisionTier` (post-EV, post-hold) and `shouldOrchestrate` gates on it —
  one signal for both the model switch and the CTO prompt; the judge prompt
  requires confidence ≥ 0.9 on explicit tier/gear/orchestration requests
  (obeying an explicit instruction is a certainty, not a hedge) and escalates
  them before torn-task signals; and the `EXPLICIT_ORCH_RE` keyword hard-gate
  is **removed entirely** (it was a keyword classifier — SPEC violation — and
  its confidence-less tier mutation was the decoupling's origin). Explicit
  intent is now judged, never regex-matched.

## [1.4.1] - 2026-08-30 — Failover on 402 Insufficient Balance; hero refresh

### Changed

- Refreshed hero illustration.

### Fixed

- **Failover now recognizes 402 / "Insufficient Balance".** Previously, a model
  returning HTTP 402 (e.g. OpenRouter-style `Error: 402: {"message":"Insufficient Balance",…}`)
  or the Chinese variant `余额不足` was silently pinned — every turn re-tried the
  dead account while the router kept selecting it. `detectFailoverError` now
  matches 402 in the HTTP status regex and adds `insufficient balance` / `余额不足`
  to the keyword signatures. 402 inherits the same 4xx 16m-start backoff as 429
  via `code.startsWith('4')` in `markModelFailed` (no backoff change).

## [1.4.0] - 2026-08-29 — EV economics routing, gear presets, doc-aware judge

### Added

- **Expected-cost routing.** The Judge's confidence is read as `pSmart` (a `smart`
  verdict → `c`; a `fast` verdict → `1−c`) and the turn runs smart iff
  `pSmart ≥ θ = 1/reworkPenalty`. Below `minConfidence` the router holds;
  upgrades are immediate, downgrades need `downgradeMemory` consecutive
decisive fast turns. The bar is model-price-independent: θ cancels the price
delta, so the rule only cares how badly a fumble hurts.
- **Gear presets as top-level commands** — `/router eco` (R=2, θ=0.5),
  `/router default` (R=3, θ≈0.33), `/router sport` (R=5, θ=0.2) — persisted
  and tab-completable (the old `/router mode <x>` form is removed).
- **Doc-aware Judge.** Document handling (read/check/update/format/translate/
  cross-doc consistency) and tedious/bulk batches classify as `fast` unless
  the work actually sets direction (new design doc, review that drives rework).
- **Status bar upgrades:** 🪄 only while delegation is in flight, `?` when the
  running model is unconfirmed, and per-turn throughput recorded before cost
  telemetry with an agent-end timestamp fallback + repaint.

### Changed

- **Strict model authority.** When a decision switches tier, the tier's best
  model is enforced even if both tiers currently resolve to the same model.
- **Audit domain.** LLM acceptance audit + violation reporting run only for
  delegated turns (spawned ≥ 1); self-executed turns are fully exempt.
- **Smooth legacy migration.** `window.threshold: 0.6` and
  `cacheAware.sameFamilyThreshold: 0.9` (the old defaults) are dead — only
  non-default values act as overrides, surfaced with ⚠ in `/router status`.
- `default` replaces the `standard` mode name; `/router stats` removed (use
  `/router status`, which now shows mode / R / θ → effective θ).

### Fixed

- `/router on|off|quiet|verbose|orchestrate` mutated memory only — the change
  was lost on the next disk reload. Commands now persist via `saveConfig`.
- Status bar could freeze on the last orchestration frame after an interrupted
  turn; leaked orchestration state is swept at the next turn start.
- Throughput missing on the fast tier: speed is computed before cost telemetry
  and a timestamp fallback covers missing `message_start` timing.
- Model-switch failures were silent: `pi.setModel` returning `false` (provider
  auth not configured) now warns and the bar falls back with a `?` marker.

## [1.3.1] - 2026-08-29 — pi-tui runtime dependency + release gates

### Added

- **Release gates to prevent this regression class.**
  - `tests/pack-isolation.test.ts` — every runtime import in `dist/` must be covered by
    `dependencies` (static, runs in `npm test`).
  - `scripts/check-isolated-load.mjs` (`npm run check:isolated`) — packs the tarball,
    installs it into a clean tree with pi's exact install flags, then natively imports
    every dist module. Wired into CI.
  - `pack-check` enforces that allowlisted host bundles (pi-tui) live in BOTH
    `dependencies` and `peerDependencies`.

### Fixed

- **`Cannot find package '@earendil-works/pi-tui'` on npm-installed builds.**
  pi installs the extension subtree with `--omit=peer --config.auto-install-peers=false`,
  so a peerDependencies-only declaration was never installed there and the compiled
  `dist/tui/*` lazy imports failed at runtime. `@earendil-works/pi-tui` is now a real
  `dependencies` entry (kept in peerDependencies for the host contract), restoring the
  v0.4.0–v0.8.2 packaging pattern.

## [1.3.0] - 2026-08-28 — Orchestration acceptance audit + prompt overhaul

### Added

- **Post-turn acceptance audit (safety net under the CTO's review).** After
  every orchestrated turn (`agent_end`) the plugin verifies the loop actually
  closed: deterministic checks always run (every spawned worker reported back;
  the final message carries a **CTO summary**; whether the run ended at a hard
  cap), and an optional small fast-tier **LLM audit** (`orchestration.audit.enabled`, default on) checks three dimensions against the **captured user goal**
  + worker results: **grounding** (acceptance claim backed by results), **goal
  alignment** (delivered work addresses the request), and **delivered quality**
  (no placeholder/empty/aborted results passed off as done). Findings never
  block the finished turn — they surface via `console.warn` + toast and
  `/router status` → `Last audit`. New `src/audit.ts` + `src/prompts/auditor.md`.
- **Explicit orchestration intent now wins end-to-end (no new command).** The
  Judge prompt and a local hard gate treat explicit asks to orchestrate
  (`编排` / `orchestrat*` / delegate / parallel research) as forcing
  `smart + orchestrate:true` — an explicit "use orchestration" request is no
  longer blocked by a `fast` verdict.
- **`/router status` shows the last audit** (`Last audit: ✓ clean / ⛔ N issue(s) (LLM: flag)`).

### Changed

- **Judge prompt restructured (first-principles rewrite).** Clear role
  boundary (tier = who does the work; orchestrate = how a smart turn runs),
  all four output fields **required** (`tier` / `confidence` / `reason` /
  `orchestrate`), priority-ordered decision signals, and a few-shot table —
  with the keyword-list style removed so the LLM generalizes instead of
  pattern-matching.
- **Orchestrator prompt compressed ~52%** (4.3k → 2.1k chars) with zero logic
  loss: Loop → Tool → Task contract → Review (convergence protocol) → Hard
  caps → Tier config → Output.
- **Status bar worker label is now explicit**: `🪄 Done(X)/Total(Y)` (was
  `X/Y workers`) — completed vs started subagent tool-calls, no ambiguous
  ratio.
- **README ×2**: comparison table now covers `@tenchi4u/pi-bifrost` and
  `pi-smart-router` (replaces `pi-model-router`), written to recommend this
  plugin while staying factual; Pi Agent badge links to the pi.dev package
  page; new Acceptance audit section.

- **Tests:** 369 tests pass (16 files; +24 since v1.2.0 — audit deterministics, verdict
  parser, goal threading, prompt-structure and status-bar updates).

## [1.2.0] - 2026-08-28 — Orchestration hardening + stale-model cleanup

### Added

- **Review-loop convergence protocol.** `orchestrator.md` now requires a
  structured `## Failure report` (what/where/acceptance test) on every
  re-delegation; re-sending identical feedback is forbidden and triggers a
  takeover. The `FALLBACK_ORCHESTRATOR_PROMPT` was kept in sync.
- **Tier-editor `(unavailable)` badge.** `/router config` → Fast/Smart chain
  editor now flags each `provider/model` that is missing from the catalog
  or lacks auth (via `isModelUnavailable`) as muted
  `provider/model (unavailable)` plus a `(unavailable) = not in catalog or
  no auth` hint. Picker candidates remain filtered to authenticated
  providers.
- **Startup model coverage:** `ROADMAP` Phase 2 row + SPEC Risks updated to
  document the convergence + hard-cap enforcement.

### Changed

- **Tests:** 346 tests pass (15 files); new failover case for `unsupported_model`.

### Fixed

- **Stale Judge chain after `/router config` re-wire.** `onConfigChanged`
  kept the old cached `pi-shift-router.json`, so the Judge kept calling
  a deprecated `commandcode/stealth/ox-alpha` (\`unsupported_model\`) even
  after the user re-saved a healthy chain. Now the callback clears the
  `_config` cache and reloads from disk before resolving `fastEndpoints`.
- **Ghost models after `/logout`.** The wizard refreshed the model
  catalog but never the `auth.json` credential cache, so a provider
  removed by `/logout` kept showing its models. Now both caches are
  invalidated and the flattened list is filtered via
  `isProviderAuthenticated` (credential in `auth.json` OR inline
  `apiKey` after `expandEnv`); an empty authenticated list shows a
  `No authenticated providers — run /login` warning.
- **`unsupported_model` is now failover-worthy.** `detectFailoverError`
  (and `judgeFailureCode` body-first pass) recognizes
  `unsupported_model` / `model_not_found` / `not supported` so both the
  Judge (next fast chain model) and runtime (`planTurnFailover`) cool the
  dead endpoint instead of hammering it every turn.
- **`/router config` log spam with verbose OFF.** `loadConfig`
  validation `Config warnings` and `resolveFastEndpoints` fallback
  `Judge: …` warnings now gate behind `routerLogVerbose` (earlier fix
  only gated the primary `Judge endpoints` line); non-verbose
  `/router config` is silent. Intentional `Model not found` /
  `switch failed` warnings remain visible — they only fire on a real
  routing attempt, not on every config round-trip.

## [1.1.1] - 2026-08-26 — Logging & status-bar display fixes

### Added

- **Startup version banner** — `init()` now logs `[ShiftRouter] vX.Y.Z loaded` (version read from `package.json` relative to `dist/`). Makes stale builds detectable at a glance.
- **AGENTS.md mandatory pre-e2e checklist** — documents the build-before-e2e rule the agent must follow.

### Changed

- **Tests:** 338 tests pass (15 files; +3 since v1.1.0).

### Fixed

- **"Judge endpoints" log leaked in non-verbose mode** — `resolveFastEndpoints` (`src/config.ts`) unconditionally printed `[ShiftRouter] Judge endpoints: ...` on every init and every `onConfigChanged` trigger. Now gated behind `config?.ux?.routerLogVerbose`.
- **Verbose 70+ line history dump spammed every turn** — the full-session messages dump in `agent_end` ran on every verbose turn. Now gated on `if (plan)` so it only dumps when an actual failure/failover occurred.
- **Status bar didn't follow native model switches** (`/model` / `Ctrl+P`) — only router-driven switches updated the badge. Now listens to pi's `model_select` event (docs-recommended for status bars) via pure helper `syncSessionModel()`. Tier re-inferred from membership — display-only, zero routing impact.
- **Failover exhaustion was invisible when `inlineToast` disabled** — exhausted same-tier candidates left pi retrying the same dead endpoint with no visible warning. Now `console.warn`s unconditionally when a failover is detected but `no healthy <tier>-tier candidate` exists. Cross-tier switching stays disabled by principle.

## [1.1.0] - 2026-08-26 — Orchestration actually works now; full status-bar telemetry

### Added

- **Judge `orchestrate` signal** (#7) — optional `"orchestrate": true|false` decouples complexity (which tier) from scale/decomposability (whether to delegate). Absent = tier default; explicit veto/go supported.
- **Full status-bar telemetry matrix** (#8, #9):
  - Planning phase keeps the live badge + throughput: `[🧠 deepseek] • 42 tok/s 🪄…`
  - Workers phase shows completion count + average per-worker throughput: `🪄 2/5 workers • ~30 tok/s avg` (average across completed workers — stable under concurrency, not latest-single)
  - `/router off` keeps telemetry: `⛔ • 55 tok/s` instead of bare `⛔`
- **Per-worker throughput measurement** (#9) — spawn wall-clock paired back via `toolCallId` on `tool_result`; readings live in `orchestration.workerSpeeds` (auto-reset with the task).

### Changed

- **Tests:** 335 tests pass (15 files; +30 since v1.0.1).

### Fixed

- **Orchestrator prompt never reached the LLM in v1.0.x** (#7) — the `(event as any).systemPrompt = ...` mutation was dead code: pi reads the handler *return value* (`handlerResult.systemPrompt`). Injection now uses the return-value contract, deferred to end-of-handler so model switching still runs on orchestration turns.
- **Subagent detection was always false in v1.0.x** (#7) — dot-access on pi's internal `Extension.tools` Map never resolves; now uses `pi.getAllTools()` / `pi.getActiveTools()` with try/catch fallback.
- **Status bar stuck on "🪄 orchestrating…"** (#6) — four-layer hardening: manualOverride entry guard; unconditional orchestration cleanup in `agent_end` (before early returns); try/catch error containment around the post-Judge section; defensive reset on `session_start`.

## [1.0.1] - 2026-08-22 — Custom-provider support, branch protection policy, expandEnv fix

### Added

- **Custom providers via `~/.pi/agent/models.json`** (#1) — merge user-supplied providers over the built-in catalog with env-expandable inline `apiKey`. Built-in models survive; same-id custom models replace per pi semantics. Provider-level fields (`baseUrl`, `api`, `apiKey`) supported; custom models are upserted by `id`. Backward-compatible: a missing or empty `models.json` is non-fatal.
- **Branch protection workflow documented** (#3) — `AGENTS.md` now describes the 7-step standard flow for any change (branch off `main`, commit, push, open PR, wait for review, squash-merge, verify), plus five edge cases (hotfixes, version bumps, tag pushes, working-tree-only fixes, reverts) and the rationale for layering Hard Stop on top of GitHub-enforced branch protection.

### Changed

- **SPEC.md §5.4** — documented `apiKey` resolution order (auth.json → inline apiKey → skip), `baseUrl` fallback chain (modelInfo → provEntry → `""`), cheapest-fallback eligibility (custom providers with env-set apiKey ARE eligible; `defaultModel` is NOT consulted), and the `_modelsStore` cache-invalidation limitation (editing `models.json` requires a pi restart).
- **Hard Stop rule extended** (#3) — `gh pr create` and `gh pr merge` now require explicit user approval, on par with `git push` and `npm publish`.

- **Tests:** 320 tests pass (15 files; +15 since v1.0.0).
- No breaking changes; default behavior for existing configs is unchanged.

### Fixed

- **`expandEnv` regex silently consumed `$<digit>` patterns** (#4) — a user pasting an API key with literal `$1`, `$5`, or `$KEY_SUFFIX`-style substrings lost those characters silently; the provider then got a truncated key with no router-side error pointing to the cause. Tightened the regex to require a letter or underscore prefix (`[A-Za-z_]\w*`, POSIX env-var convention). `$1` and `$5` are now preserved literally. Letter-prefixed `$VAR` patterns are still expanded by design (the `$$` escape is recommended for literal substrings). 13 new `expandEnv` test cases document both the fix and the remaining known limitation.
- **Orchestration never triggered in v1.0.0** — the `(event as any).systemPrompt = ...` mutation was dead code (pi only reads `handlerResult.systemPrompt`); `pi.tools?.subagent` was always undefined (pi.tools is an internal Map on Extension, not ExtensionAPI). Switched to `pi.getAllTools()` / `pi.getActiveTools()` with try/catch fallback, plus a Judge `orchestrate` signal that decouples complexity from scale. Shipped pre-v1.0.1 (commit `eac87b0`) but not yet released; will land in v1.1.0 with the verbose-logging work.
- **`/router config` showed a stale model list** — `_modelsStore` was cached for the lifetime of the pi session, so the picker kept showing a startup snapshot even after the user added or removed providers in `~/.pi/agent/models.json` (or after pi-agent updated `models-store.json`). The wizard now calls `invalidateModelsStoreCache()` at entry, forcing a fresh re-read of both files. `invalidateConfigCache()` also clears `_modelsStore` defensively (any config-save signal implies possible catalog changes). `loadModelsStore()` accepts optional path overrides for testing. 4 new tests cover the cached-vs-fresh paths.
- **Status bar stuck on "🪄 orchestrating…"** — after an orchestration turn ended (agent_end) or after `/router orchestrate off`, the status bar continued to show the orchestration label until the next event that refreshed it (next turn, message_end). The `agent_end` handler now calls `updateBar()` after `exitOrchestration`; `/router orchestrate off` now calls `updateStatus()` after `resetOrchestration`. Extracted `formatStatusBarLabel(cfg, s)` as a pure helper for direct testing. 6 new tests cover the lifecycle transitions.

## [1.0.0] - 2026-08-13 — Task-level orchestration: the CTO delegates to Fast subagents

### Added

- **Task-level orchestration (SPEC §9.3).** Complex tasks (Judge `smart` verdict) now escalate from *turn-level* routing to *task-level* execution: the Smart tier runs as a CTO that plans the work, delegates implementation to Fast engineer subagents (via the `subagent` tool, `context: "fresh"`, model pinned from the Fast tier chain), reviews each result, iterates with concrete feedback, and does a final acceptance pass. Simple tasks (`fast` verdict) never orchestrate — they stay on the plain router, byte-for-byte unchanged.
- **Orchestrator instruction** (`src/prompts/orchestrator.md`): injected into the Smart agent's system prompt when an orchestrated turn begins, with the current Fast/Smart tier chains rendered in (cooldown-filtered, priority-ordered). Includes the worker task-contract principles (goal / constraints / acceptance criteria / out-of-scope; reference-don't-paste; signal density; executable acceptance; per-phase boundaries).
- **Hard-control state machine.** The plugin owns the caps independent of the Smart agent's judgment: `orchestration.maxRounds` (default 3) and `orchestration.escalationThreshold` (default 2 — after N worker failures on a phase, Smart takes over that phase itself). The loop stops when either the Smart agent says done or a cap is hit.
- **`/router orchestrate auto|off` command.** `auto` (default) = Judge-driven: simple tasks stay on the plain router, complex tasks orchestrate. `off` = plain two-tier routing only (one-command opt-out; `on` kept as a legacy alias mapping to `auto`). Status bar / logs use `🪄` to distinguish orchestration from the judge's `🧭` compass.
- **Backward compatibility contract** (SPEC §9.3): orchestration ships on by default, but existing behavior is preserved — simple tasks never orchestrate, and missing `pi-subagents` degrades to today's smart-tier run (no crash, no deadlock). All `orchestration.*` config fields are optional with defaults; existing configs parse unchanged.
- **Prerequisite documented:** advanced orchestration requires the `pi-subagents` extension; without it the router keeps working as base two-tier routing.

### Changed

- **README×2, SPEC, ROADMAP, TROUBLESHOOTING×2** — comprehensive task-level orchestration documentation: how an orchestrated turn runs, fresh-context worker rationale (verified ~$0.004 narrow task vs ~$0.06 inherited 176k-token fork; thinking stays enabled vs forced-off in fork mode), hard caps, when orchestration doesn't engage, and a four-gate troubleshooting checklist for "orchestration never engages".
- **package.json `pi.image`** — hero image added for the pi package gallery (PNG/JPEG/WebP public URL).

### Removed

- None (orchestration is additive; default behavior for existing configs is unchanged).

## [0.10.0] - 2026-08-12 — Cache-aware routing, judge reason, coverage reporting

### Added

- **Cache-aware routing (default on).** When Fast and Smart tiers share the same provider family, the judge threshold auto-raises from 0.6 to 0.9 so borderline prompts stay on the warm-cache model instead of churning providers; downgrades to a different family are suppressed while the prompt cache is warm (default 5 min idle boundary, configurable). Upgrades are always instant; cross-family setups are untouched. Pure-logic helpers (`shareProviderFamily`, `effectiveThreshold`, `downgradeAllowedAt`) with zero heuristics; `RouterState.lastActivityAt` tracks cache warmth from `message_end`. 20 new tests.
- **Judge `reason` field.** The judge prompt now emits a short `reason` phrase naming the deciding signal; parsed with a 120-char cap and `reason`/`why` aliases, shown in verbose logs and `/router status`. Debug/observation only — never read by the routing algorithm.
- **Coverage reporting.** `@vitest/coverage-v8` + `test:coverage` script; CI runs `vitest --coverage` with thresholds ≥90% lines/functions/statements and ≥85% branches on `src/router.ts` + `src/failover.ts`.
- **Working-spinner fix for TUI stdout pollution.** All judge diagnostics (`Judge fetch failed`, API errors, unparseable responses, LLM-unavailable) are now gated behind `routerLogVerbose` — previously they wrote to stdout even with verbose off, interleaving with pi's TUI frame render and leaving the spinner stuck on screen. `before_agent_start` also restores pi's `workingVisible` flag after the defensive `agent_end` clear, so every turn still shows the spinner normally.

### Changed

- **`/router config` UX fixes.** Cache-aware toggle was unreachable because its emoji prefix collided with the Smart editor match — menu matching refactored to stable text keywords (`Cache-aware > Fast > Smart > UX > Save`) with regression tests; decorative `---` items removed from all panels (pi-tui `SelectList` has no separator concept and treated them as cancel). Cache-aware wizard copy rewritten user-facing (no internal SPEC cross-references). `/router status` now shows cache-aware state (`same-family threshold 0.9, warm-cache guarded`).
- **`judge.md` refined + compressed.** Review-task row added (small well-defined flaw with a routine fix → fast; review as deliverable → smart), with guardrails: security review never downgraded, user explicit intent wins, decision question prompts critical thinking. Prompt compressed from 7509 → 5822 chars (below the pre-reasoning baseline) with all 100 functional phrases verified preserved.
- **Verbose log cleanup.** Single `judge: tier conf=N reason=X window=[..]` line; removed duplicate `Judge → tier` and dead `Judge raw: undefined` debug.

### Removed

- **`---` menu separators** (unsupported by pi-tui `SelectList`; selecting one exited the wizard silently).

### Fixed

- **Menu-matching emoji collision.** `🧠 Cache-aware routing` matched the Smart editor first, silently making the cache-aware config unreachable. Now matched by text keyword `Cache-aware`.

## [0.9.1] - 2026-08-10 — Slogan philosophy unified across docs and judge prompt

### Changed

- **Slogan philosophy pinned down.** Both READMEs now open with a single tagline: *"It's a CTO for the work that matters, an engineer for the workload"* (EN) / *"重要的事它是CTO，跑量的活它是工程师"* (ZH). All body copy — hero alt text, leads, "How it works", "When it pays off" — was rewritten to use the same vocabulary (`important work` / `重要的事` instead of `matters` / `consequential` / `judgment call`), removing the ambiguous scope-shrinking phrasing.
- **Role terminology unified: Programmer → Engineer.** SPEC, AGENTS, `src/types.ts` comments, the `/router config` menu, and the judge prompt now all name the fast tier "engineer" (`engineer mode`), matching the slogan. The smart tier is consistently "CTO" across the same files.
- **CTO role description sharpened in SPEC.** Smart = CTO now explicitly covers direction-setting, course correction, result review, security audit, and hard problems done personally — "high-stakes turns don't get dropped" — instead of the narrower "complex-work driver".
- **`judge.md` audited against the philosophy.** Fast tier described as the cheap, fast, reliable engineer; smart tier as judgment driver that sets direction, corrects course, reviews results, and takes on hard problems itself. Two new signal rows: course correction (wrong approach / reversal) and code review of already-done work. "Complex work" → "important work". Prompt tests updated (`engineer mode` assertion).
- **Project website + See also sections.** README TOC now leads with the project site (🌐) and all 7 TOC items are emoji-prefixed; a new "See also" / "关联项目" section links `obsidian-llm-wiki` (same author). `package.json` `homepage` points at the project site.

### Removed

- **`PLAN.md` deleted as redundant.** Its phase history, file structure, and roadmap were fully superseded by ROADMAP.md + CHANGELOG.md + SPEC.md; its "next step" (npm publish) was already done as of v0.9.0, and the doc had no remaining references.

## [0.9.0] - 2026-08-08 — Cost telemetry, smart-tier savings baseline, cooldown rescale

### Added

- **Cost telemetry — deep view.** `/router stats` now exposes per-tier spend (USD + token counts) and a hypothetical savings baseline. Each `message_end` attributes tokens + `usage.cost.total` to the active tier (`state.currentTier` at the time of the message). The baseline answers "what would this session have cost if every turn ran on your configured Smart-tier model (priority 1)?" — the natural no-router setup — and reports the difference as the savings figure. When pricing is missing for every model used (e.g. fully-local session with no `models-store.json` pricing), the baseline shows `unavailable` instead of a misleading number. New `getModelPricing()` helper in `src/config.ts`; new `computeCostTelemetry()` / `formatUsd()` / `judgeModelDisplay()` in `src/stats.ts`. `src/index.ts` now accumulates `state.tierUsage` and `state.callLog` on every assistant message; `/router config` reset clears them too. SPEC §9.1 documents the data source and baseline definition. 13 new tests in `tests/cost-telemetry.test.ts` covering attribution, smart-tier baseline (with cache tokens), fallback when pricing is missing, and `formatStats` rendering.

### Changed

- **Cooldown backoff rescaled for hour-scale rate windows.** `markModelFailed` now uses multiplier 4 (`BASE * 4^(attempts-1)`) and caps at **6 hours** instead of 30 minutes: 1m → 4m → 16m → 1h4m → 4h16m → 6h. The old 30m cap caused repeated 429 re-hits across hour-long coding-plan rate windows (e.g. M3 quota). Escalation persists across natural expiry — a thawed model that fails again continues from the previous `attempts` tier rather than resetting (verified by new test). `clearModelCooldown` still fully clears on 2xx recovery. **4xx vs 5xx split**: failover-worthy 4xx (429/quota — client-side limits) now skips the first two tiers and starts at 16m via `COOLDOWN_START_ATTEMPTS_4XX`; 5xx keeps the 1m start. SPEC §8.5.2 and README updated.
- **`/router status` reorganized for readability.** Output is now grouped into `Tiers / Session / Stats / Detail / Config` sections: human-friendly turns/upgrades/downgrades summary at the top, raw window/counts moved to a bottom `Detail` section for power users, and the configured tier chains shown first. `formatStats` gains a `Judge: 🧭 <fast-tier chain>` line and drops its duplicate cooldown block (now shown once under Session).

## [0.8.3] - 2026-08-08 — Judge cooldown sharing, packaging, README restructure

### Changed

- **Judge status-bar icon: `⚖` → `🧭`** — the previous scales glyph (U+2696, BMP) rendered as a small monochrome line drawing in most terminals, visually inconsistent with `🦾` and `🧠` (both SMP color emoji). The compass (U+1F9ED, SMP) is a single-codepoint emoji that renders at the same weight as the tier icons across all modern terminals, and semantically fits the judge's job: "decide which direction (tier) this turn goes." Affected: `src/index.ts`, `README.md`, `README.zh-CN.md`, `SPEC.md` §3 ASCII diagram + §7.2. Historical CHANGELOG entries and the SPEC §10 v0.3.1 row intentionally retained the old glyph to preserve an accurate record of past releases (Keep a Changelog convention).
- **README restructured into a landing page + `docs/` split** — `README.md` and `README.zh-CN.md` rewritten as concise landing pages (one-story opening, honest trade-offs, three-line competitor comparison, four-question FAQ). Reference material moved into `docs/CONFIG.md`, `docs/MODELS.md`, `docs/TROUBLESHOOTING.md` (and `.zh-CN.md` variants). SEO/GEO pass: definitional lead sentence ("is a two-tier model router" / "是 pi-coding-agent 的两档模型路由器") so the core entity lands in the first 100 words; FAQ items promoted to `###` headings for question/answer extraction; `last-updated` and `search-intents` (with competitor + use-case queries) added to the metadata comment blocks. `package.json` `files` array now includes `docs/`, `assets/` and `README.md` so npm pages resolve relative image + doc links.
- **`@earendil-works/pi-tui` moved to `peerDependencies`** — previously listed in `dependencies`, which contradicted pi's official packaging rules (`packages.md` L171) and the project's own "zero runtime dependencies" claim (npm was actually installing a separate copy of pi-tui alongside the host's bundled one). Now declared as `peerDependencies: { "@earendil-works/pi-tui": "*" }` (host-provided, not bundled) and kept in `devDependencies: ^0.81.1` for local builds/typechecking. The "zero runtime dependencies" claim is now literally true again. `package-lock.json` synced.
- **`keywords` extended (16 → 20)** — added `model-switching`, `agent-routing`, `auto-router`, `cost-optimization` (npm keyword cap is 20).
- **`publishConfig.registry` added** — `"https://registry.npmjs.org/"` so accidental `npm publish` without `--registry` still targets the public registry; the existing release-flow `--registry` flag remains as the primary guard.

### Fixed

- **Judge no longer wastes 429 calls on a known-broken fast model.** Before this change, the Judge walked the fast-tier chain in priority order on every `before_agent_start`, but only `agent_end` (a full turn failure) wrote into `state.modelCooldowns`. So if the fast-tier's first model was rate-limited, every Judge invocation re-hit it — burning a 429 call before falling back to the next model. If the Judge happened to pick `smart` that turn, the model stayed uncooled indefinitely and the 429-then-retry pattern repeated forever. Now `classify()` surfaces the failover signature (HTTP 429/5xx, body containing `rate_limit` / `quota` / `rate_limit_error`) via a new `onFailure` callback, and `index.ts` wires it to `markModelFailed`. Network errors, timeouts, 401/403 auth errors, and unparseable responses still do **not** cool down — they are not failover signatures and would over-block the turn path (SPEC §8.5.3). Affected files: `src/judge.ts`, `src/index.ts`, `SPEC.md` §4.6 + §8.5.2(5). 7 new tests in `tests/judge-fallback.test.ts`.

## [0.8.2] - 2026-08-06 — Docs + Judge prompt clarity

### Changed

- **Smart tier is a role that drives the whole turn, not a judge.** The previous wording in `README.md`, `README.zh-CN.md`, `SPEC.md`, and `src/prompts/judge.md` implied that the smart tier "judges" or "sets direction before execution happens", which is misleading. In reality (see `processRoute` in `src/router.ts` and `SPEC.md` § 2.1), the LLM Judge is a small one-shot classification call in `before_agent_start`; the chosen tier then drives the **entire** agent run — all thinking, all tool calls, all message content. The smart model is not a judge that signs off; it is the model that actually does the complex work when the CTO role is chosen.
  - `README.md` / `README.zh-CN.md` TL;DR, What it does, and the role table
  - `SPEC.md` § 1 Core Value + § 2.2 Tiers table
  - `src/prompts/judge.md` opening paragraph, tier definitions, and Examples table
  - `AGENTS.md` Architecture Principle "Two tiers, not three" updated to reflect the role-not-judgment framing

- **Added "Recommended Model Pairings" section** to `README.md` and `README.zh-CN.md` — four patterns (token-plan bundles / local by VRAM / same-provider tier ladder / cross-provider pairing) that help users pick concrete fast / smart combos without prescribing provider-specific JSON. All model IDs verified against HuggingFace's `safetensors` total weight size + `models.dev` release dates on 2026-08.
- **Generalized absolute install paths** — replaced three hard-coded `/Users/greener/project/slimrouter` references in `README.md`, `README.zh-CN.md`, and `CONTRIBUTING.md` with the portable form `pi install <path-to-this-repo>`.
- **Added Hard-Stop rule to `AGENTS.md`** — the agent must NOT run `git push` or `npm publish` without explicit user approval in the same turn. "Commit" is local and reversible; "push" and "publish" are public and irreversible. The change came from a regression where the agent pushed without confirmation.

## [0.8.1] - 2026-08-05 — Judge crash fix

### Fixed

- **Judge "Cannot read 'slice' of undefined" crash** — when an LLM endpoint returns HTTP 200 with an error-shaped body (no `choices[]`, which some OpenAI-compatible providers do for 429/5xx), `JSON.stringify(undefined)` returned the actual `undefined` value, which then crashed `content.slice(...)` in the verbose log. Wrapped all `.slice()` calls in a `jsonStr()` helper that returns the literal string `"undefined"` for `undefined` input. Regression tests added for "200 + error body" and "200 + empty choices" scenarios.
- **README badges restored** — TypeScript + Pi Agent badges removed in the earlier SEO pass are back. They signal language stack and that this is a pi-coding-agent extension.

## [0.8.0] - 2026-08-03 (unpublished development snapshot) — Token throughput + `/router stats` + Tuning Guide

### Added

- **Status bar shows tokens/sec** — when a message finishes streaming, the footer displays `[🧠 kimi-k3 • 23 tok/s]` based on `usage.output / elapsed_ms`. Hooked via `message_start` (records stream start timestamp) + `message_end` (computes throughput, pushes into a 5-sample sliding window).
- **`/router stats`** — new command showing:
  - window size + confidence distribution (high/mid/low/none buckets)
  - cumulative `↑upgrade` / `↓downgrade` counts
  - cumulative output tokens + current / average tokens-per-second
  - active cooldowns with remaining time
- **New pure module `src/stats.ts`** — `computeStats(state, config, now?)` for testable snapshots; `formatStats(state, config)` for the command output.
- **`RouterState` extended** with `totalOutputTokens`, `recentSpeeds`, `streamingStartTime`, `upgradeCount`, `downgradeCount`. Backwards-compatible defaults (zero).
- **Pure helpers in `src/failover.ts`**: `tokensPerSecond(output, elapsedMs)`, `recordSpeed(speeds, tps)` + `SPEED_WINDOW_SIZE = 5`. Unit-tested.
- **`formatTierDisplayWithSpeed(tier, modelId, tps)`** in `src/tier.ts` — drops the suffix when speed is 0.
- **Tuning Guide section** in both READMEs: workload-to-recommendation table, knob-by-knob explanation, sample `/router stats` reading guide.
- **14 new tests** (188 → 202): stats snapshot, confidence bucketing, speed helpers, status-bar formatting.

### Changed

- `processRoute` now increments `state.upgradeCount` / `state.downgradeCount` on tier transitions (for stats).
- `/router` autocomplete now includes `stats`.

### Fixed

- **Judge "Cannot read 'slice' of undefined" crash** — when an LLM endpoint returns HTTP 200 but with an error-shaped body (no `choices[]`, some custom OpenAI-compatible endpoints do this for 429/5xx), `JSON.stringify(undefined)` returned the actual `undefined` value, which then crashed `content.slice(...)` in the verbose log. Wrapped all `.slice()` calls in a `jsonStr()` helper that returns the literal string `"undefined"` for `undefined` input. Regression test added.

---

## [0.7.0] - 2026-08-03 (unpublished development snapshot) — Confidence-weighted sliding window

### Added

- **Confidence-weighted sliding window** — Judge now emits `{"tier":"...","confidence":0.0-1.0}` instead of just the tier. Entries whose confidence is below `routing.window.minConfidence` (default `0.5`) are ignored by the downgrade gate. The downgrade ratio is the **sum of confidences for fast entries / count of considered entries**, so a single low-confidence vote can't nudge the gate either way.
- **New config field** `routing.window.minConfidence` (default `0.5`). Entries below this threshold are skipped entirely. Set to `0` to restore pure-count behavior.
- **`JudgeResult.confidence?: number`** and **`WindowEntry.confidence?: number`** propagate confidence from the Judge through the window.
- **Judge prompt** now explicitly requests a `confidence` field with the rationale ("higher = clearer signal, low means mixed signals"). The strict `must appear on its own with no extra prose` wording is preserved.
- **12 new tests** (176 → 188): confidence parsing, weighted downgrade, low-confidence skip, threshold gating, default 1.0 for legacy entries, window-size cap interaction with confidence.

### Changed

- `routing.window.minConfidence` added to `DEFAULT_CONFIG.routing.window`.
- `analyzeDowngrade` now exported (was internal) for direct unit testing.
- `parseResponse` returns `ParsedJudgeResponse` (`{tier, confidence?}`) instead of bare `Tier`.

---

## [0.6.0] - 2026-08-01 — Runtime failover (exponential backoff)

### Added

- **Runtime failover** (SPEC §8.5): when a model fails mid-turn with a
  transient provider error, the router takes over after pi's own retries
  give up.
  - `agent_end` hook inspects the transcript for a failover signature
    (429 / 5xx / `rate limit` / `quota` / `rate_limit_error` /
    `insufficient_quota` / `Token Plan` / `用量上限`), marks the model
    into exponential-backoff cooldown (1m, 2m, 4m, … capped at 30m),
    and immediately calls `setModel` to the next healthy model **in the
    same tier** — pi's pending retry then continues with the fallback.
  - Cooldown-aware selection in `before_agent_start` (`processRoute` and
    first-turn resolution) skips models in cooldown.
  - `after_provider_response` hook clears a model's cooldown on a 2xx
    response (immediate recovery).
  - **Judge uses the full fast-tier chain** — `resolveFastEndpoints()`
    resolves every fast model (priority order) and `classify()` walks it:
    a 429/5xx/timeout on the primary fast model falls back to the next
    one instead of giving up. The Judge shares the same cooldown map, so
    a model that fails the Judge is also skipped by routing.
  - `detectFailoverError` is signature-matching only (not a routing
    decision) — auth/config errors (400/401) never trigger failover.
  - `/route-force` (manual override) always bypasses cooldowns.
  - Toast notification on failover
    (`⚠️ M3 unavailable (429), switching to deepseek-v4-flash — retry in 1m`);
    `/router status` lists active cooldowns (`⏳ minimax/MiniMax-M3 — retry in 3m12s`).
  - New `src/failover.ts` module (pure functions, unit-tested):
    `markModelFailed`, `isModelInCooldown`, `clearModelCooldown`,
    `remainingCooldownMs`, `detectFailoverError`, `findFailoverModel`,
    `planTurnFailover`, `findTierForModel`.
- **56 new tests** (114 → 176): cooldown state machine, error signatures,
  same-tier fallback selection, turn-failure detection, cooldown-aware
  routing, manual-override bypass, tier reverse-lookup, Judge fast-chain
  fallback (429/5xx/timeout/unparseable), `resolveFastEndpoints` chain
  resolution.
- **`vitest.config.ts`**: sandbox-compatible worker pool (single-thread
  `threads`) + explicit `css: false`; added a valid empty `postcss.config.js`
  so vite stops searching parent directories.

### Changed

- `RouterState` gains `modelCooldowns: Map<string, CooldownEntry>`.
- `findBestModelForTier()` accepts an optional `isCooldown` predicate.
- `processRoute()` accepts an optional `now` parameter (testability).

## [0.5.0] - 2026-08-01 — Multi-model fallback chain editor

### Added

- **Multi-model per tier with a hotkey-driven chain editor (TUI)** —
  `/router config <tier>` now opens a new in-TUI editor instead of single-model pick.
  - `a` add (opens the existing type-to-filter model picker)
  - `x` remove current
  - `K` / `J` swap current with previous / next (vim-style)
  - `d` save, `Esc` cancel
  - `↑↓` navigate, type-to-filter for adding
  - Schema already supported `models: ModelRef[]`; this surfaces the capability.
  - Non-TUI mode (non-interactive sessions) keeps the previous provider-grouped flow.
- **21 new tests** on chain-editor operations (59 → 80 total): add, remove,
  move-up, move-down, reassign-priorities, plus immutability and edge cases.

### Changed

- **License: Apache 2.0 → MIT** (more permissive for downstream use).
- **README.md + README.zh-CN.md:**
  - Tagline rewritten for SEO/GEO keywords (Pi coding agent, LLM judge,
    multi-model fallback, zero runtime deps).
  - JSON config example now shows multi-model per tier (priority array).
  - New **Fallback chains** subsection explaining chain semantics + hotkeys.
  - Module Map updated with `tui/fallback-chain-editor.ts`.
  - Roadmap updated: v0.4.0 / v0.4.1 marked shipped; v0.5.0 added.
- "How It Compares" table: removed `~$0.0006/call` pricing claim (kept neutral
  "a few thousand tokens per call") to comply with pricing-sensitivity guidelines.
- Chinese README: comparison-table "路由维度" column corrected from "复杂度"
  to "心智模式" (was inconsistent with the English version).
- Chinese README `命令` table: added `/route-force <provider>/<model>` variant.
- `scripts/pack-check.mjs`: dropped unused `typeImportPatterns` (LSP hint).

### Fixed

- **Judge prompt now respects user explicit intent about model quality.**
  When the user asks for "use the strongest model", "think carefully",
  "最强大模型", "仔细想想", or any equivalent phrasing in any language,
  the Judge classifies the turn as `smart` regardless of whether the
  underlying task is execution-heavy. Conversely, explicit asks for speed
  ("just give me a quick answer", "别想太多") route to `fast`. The prompt
  now lists four classification signals (task content, user intent,
  stakes/reversibility, ambiguity) with explicit conflict-resolution
  priority. This is implemented at the prompt level (LLM-as-classifier),
  not via regex/keyword matching, to keep the LLM as the sole classifier.
- **Chain editor reorder hotkey silently failed on many terminals.**
  The first attempt matched `data === "K"` (uppercase Shift+k), which only
  worked when the terminal emitted Shift+k as a literal `"K"`. The second
  attempt used the ANSI Shift+↑/↓ escape sequences (`\x1b[1;2A` /
  `\x1b[1;2B`), but macOS Terminal.app and several other terminals send
  the *same* sequence for Shift+↑ and plain ↑, so reorder still did not
  fire. Root cause: any modifier+arrow chord (Shift/Alt/Ctrl+arrow) is
  not portable across terminals. **Final fix: reorder now uses plain
  `J` / `K` keys** (vim-style: `k` = up, `j` = down) — no Shift needed,
  identical on every terminal, case-insensitive (`j`/`J`/`k`/`K` all
  work). Shift+↑↓ escape sequences are still accepted as a best-effort
  fallback where the terminal supports them. The J/K check runs before
  navigation (pi-tui's vim-mode may also bind j/k to select-up/down).
  Single-letter keys display uppercase (TUI convention) while remaining
  case-insensitive at the input layer.
- README's **Local install** section rewritten to avoid the
  `.pi/extensions/<name>.ts` symlink pattern — the original guidance caused
  duplicate plugin instances (`router:1` + `router:2`) when developing from a
  project directory that already contained the local bridge file alongside the
  npm-installed copy. New flow uses `pi install <path>` for dev iteration.
- Added README section **Releasing a new version** documenting the publish flow
  (npm version bump → prepublishOnly → publish → tag → push).

## [0.4.1] - 2026-07-27

### Added

- **`pack:check` script** (`scripts/pack-check.mjs`) — a publish-state validator
  that catches the same class of bug above automatically. Checks: host packages
  are not in `dependencies`, compiled output contains no runtime value-imports of
  host packages, required files (README / LICENSE / CHANGELOG / dist/index.js /
  dist/prompts/judge.md) exist and are matched by `files`, `pi.extensions` paths
  resolve on disk, `engines.node` is declared. Wired into `prepublishOnly` and CI.

### Fixed

- **`/router config` failed with `Cannot find package '@earendil-works/pi-coding-agent'`**
  when installed via `pi install npm:pi-shift-router` (the canonical install path).
  Three coupled mistakes caused the runtime failure:
  1. `@earendil-works/pi-coding-agent` was declared as `peerDependencies` (npm does
     not auto-install peer deps in pi's isolated extensions subtree).
  2. `src/tui/model-picker.ts` used a value-import for `getSelectListTheme`, so
     TypeScript compiled it into the runtime JS.
  3. Local development masked the bug because the `.pi/extensions/` bridge loads
     extensions through pi-agent's own loader, which has access to its host deps.
  Fix:
  - Move `@earendil-works/pi-coding-agent` from `peerDependencies` to `devDependencies`
    (runtime does not need it; only types do via `import type`).
  - Switch all pi-coding-agent imports to `import type`.
  - Reimplement `getSelectListTheme` locally using the `Theme` instance that
    `ctx.ui.custom()` injects as a factory parameter.

## [0.4.0] - 2026-07-26

### Added

- **Comprehensive unit test suite** (47 new tests): tier management, config validation,
  judge JSON parser. Total 59 tests covering the core algorithm and edge cases.
- **GitHub Actions CI** on Node 24 (matrix extensible). Runs typecheck, test, build,
  and a smoke check that `dist/` and `dist/prompts/judge.md` exist.
- **Chinese README** (`README.zh-CN.md`) with bilingual language navigation.
- **Troubleshooting section** in README: common Judge parse errors, missing models,
  aggressive downgrade threshold.

### Changed

- **Documentation overhaul**: AGENTS.md, PLAN.md, SPEC.md, README.md all rewritten
  in idiomatic English (was previously mixed Chinese/English). Adds TOC, Prerequisites,
  Install, Demo, Roadmap, Acknowledgements.
- **Project rename**: `pi-slim-router` → `pi-shift-router` (npm name, GitHub repo,
  internal identifiers, all references). The rename reflects the project's core
  "shift gears between execution and judgment" mental model.
- **Install instructions** updated to `pi install npm:pi-shift-router` (the actual
  pi package manager command), with link to pi's packages docs.
- **Pricing claims removed**: README no longer cites specific per-call cost numbers
  (varies by provider/time). Now uses qualitative "a few thousand tokens at your
  Fast-tier pricing".
- **Author attribution**: explicit credit to green-dalii in README.
- **`@earendil-works/pi-tui` moved from devDependencies to dependencies** because
  it is a runtime import (`src/tui/model-picker.ts`).

### Removed

- `typebox` from peerDependencies (was never used).
- Outdated references to three-tier architecture and heuristic Judge from docs.

## [0.3.1] - 2026-07-25

### Added

- **`routerLogVerbose` UX flag** — prints router decisions, judge calls, window state
  to console for advanced users. Toggle via `/router verbose`, `/router config` → UX
  settings, or directly in JSON.
- **Transient `⚖ judging…` status badge** — shown during the Judge API call so the
  user sees the router is working instead of a silent delay between message send and
  first response token. Restored via `try/finally`.

### Changed

- **Judge prompt asks for JSON**: `{"tier":"fast"}` or `{"tier":"smart"}`.
- **API-level JSON constraints** (hard, not just prompt):
  - OpenAI-compatible (DeepSeek, OpenAI): `response_format: { type: "json_object" }`.
  - Anthropic: assistant prefill `{"` to force JSON-start output.
- **`max_tokens: 200 → 4000`** to leave room for CoT reasoning on DeepSeek Reasoner-class
  models (whose `reasoning_content` is bounded by `max_tokens`).
- **`parseResponse` three-layer fallback**: JSON parse → loose JSON → bare keyword.
  Falls back from `content` to `reasoning_content` for CoT models.

### Fixed

- DeepSeek V4 Flash responses were returning `content:""` with `finish_reason:"length"`
  because `max_tokens:10` was too small for chain-of-thought. Now reliably returns
  valid JSON.

## [0.3.0] - 2026-07-25

### Added

- Proper CTO/Programmer framing throughout documentation — README, SPEC, AGENTS.

### Changed

- **Breaking:** **Three tiers → Two tiers**: `light`/`medium`/`flagship` → `fast` (🦾 programmer) / `smart` (🧠 CTO).
  Classification dimension changed from **task topic** (QA vs coding vs design) to **mental mode**
  (execution vs judgment). See SPEC §2.2 for the new framing.

- **Breaking:** **`session_start` no longer calls `pi.setModel()`** — the router is now read-only at session start.
  It respects whatever model the user has configured in pi. Model switching only happens during
  `before_agent_start` when the routing decision demands it.

- **Breaking:** **Config format flattened**: removed `judge.provider`/`judge.model`/`judge.timeout` (Judge always
  uses Fast tier's model). Removed `routing.upgrade` / `routing.downgrade.flagship` / `routing.downgrade.medium`
  / `routing.downgrade.maxWindowSize`. Replaced with `routing.window: { size, threshold }` and
  `routing.judgeTimeout`.

- **Breaking:** `resolveJudgeEndpoint()` → `resolveFastEndpoint()`. Judge model = Fast tier's model.

- **Tests:** Rewrote all 12 tests for two-tier: upgrade (fast→smart), downgrade (smart→fast with window),
  stay, window cap, manual override, judge fallback.
- **Tests:** Removed three-tier-specific tests (multi-step downgrades, cross-tier upgrade window cleanup).

### Removed

- `classifyHeuristic()` — no more regex/keyword fallback. LLM Judge is the sole classifier.
  On failure, simply holds position (fast tier, no switch).
- `UpgradeConfig`, `DowngradeConfig`, `DowngradeTierConfig`, `JudgeConfig` interfaces.
- Light/Medium/Flagship tier references from all source files, config files, and tests.

## [0.2.0] - 2026-07-24

### Added

- **TUI model picker** (`src/tui/model-picker.ts`) matching pi's native `/model` UX: real-time fuzzy filtering, sliding 10-item viewport, scroll indicator, arrow keys / Enter / Esc. Built on `@earendil-works/pi-tui`'s `Container` + `Input` + `fuzzyFilter` primitives, following the same pattern as pi's `ModelSelectorComponent`.
- Provider-first wizard flow: pick provider → enter the new picker.
- Selected model (●) and judge model (⚖) indicators in the picker.

### Changed

- Wizard model selection now uses the TUI picker in interactive mode; non-TUI modes fall back to a flat list via `ctx.ui.select()`.
- Replaced `ctx.ui.textInput()` (does not exist) with `ctx.ui.input()`.
- Internal: `pickModel` now consumes the TUI picker factory; the legacy letter-index and pagination-button flows are removed.

- **Dependencies:** `devDependencies`: added `@earendil-works/pi-tui@^0.81.0` for type definitions and local builds. At runtime the package is resolved through the host pi-coding-agent installation.

## [0.1.0] - 2026-07-22

### Added

- Initial release of Slim Router for pi-agent.
- Three-tier routing architecture: Flagship (🧠), Medium (🦾), Lightweight (⚡).
- Two-stage judge: LLM classification with heuristic fallback.
- Sliding window trend detection for upgrade/downgrade decisions.
- Interactive configuration wizard (`/router config`) with model selection.
- `/router` commands: on, off, status, quiet, config.
- `/route-force` command for manual model override.
- Status bar integration showing current tier and model.
- Automatic judge endpoint resolution from Light tier model.
- All tiers start empty — zero interference with pi default behavior.

### Changed

- License: MIT → Apache 2.0.
- Project documentation: README, CONTRIBUTING, SPEC, CHANGELOG.

### Removed

- Auto-assignment of models by price on first launch.
- Separate `/route-config` command (merged into `/router config`).
- Separate Judge model configuration (always uses Light tier's model).
- Multi-select model picker (replaced with single-select radio).

[Unreleased]: https://github.com/green-dalii/pi-shift-router/compare/v1.10.0...HEAD
[1.10.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.7.2...v1.8.0
[1.7.2]: https://github.com/green-dalii/pi-shift-router/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.4.3...v1.5.0
[1.4.3]: https://github.com/green-dalii/pi-shift-router/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/green-dalii/pi-shift-router/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/green-dalii/pi-shift-router/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/green-dalii/pi-shift-router/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/green-dalii/pi-shift-router/compare/v0.10.0...v1.0.0
[0.10.0]: https://github.com/green-dalii/pi-shift-router/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/green-dalii/pi-shift-router/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/green-dalii/pi-shift-router/compare/v0.8.3...v0.9.0
[0.8.3]: https://github.com/green-dalii/pi-shift-router/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/green-dalii/pi-shift-router/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/green-dalii/pi-shift-router/compare/v0.6.0...v0.8.1
[0.8.0]: https://github.com/green-dalii/pi-shift-router/commit/de6073a
[0.7.0]: https://github.com/green-dalii/pi-shift-router/commit/de6073a
[0.6.0]: https://github.com/green-dalii/pi-shift-router/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/green-dalii/pi-shift-router/compare/v0.4.0...v0.5.0
[0.4.1]: https://github.com/green-dalii/pi-shift-router/commit/43b8688
[0.4.0]: https://github.com/green-dalii/pi-shift-router/commit/ff15ff2
[0.3.1]: https://github.com/green-dalii/pi-shift-router/commit/8e8b02e
[0.3.0]: https://github.com/green-dalii/pi-shift-router/commit/fcc27f7
[0.2.0]: https://github.com/green-dalii/pi-shift-router/commit/fb00b03
[0.1.0]: https://github.com/green-dalii/pi-shift-router/commit/6f2f8f8
