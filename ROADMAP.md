# Roadmap

> Applies to pi-shift-router v1.10.0 · Last reviewed 2026-12 · [README](README.md)

Release history and planned work for **pi-shift-router**.

## Released

| Version | Highlights | Status |
|---------|-----------|--------|
| v0.1.0 | Core engine + LLM Judge | ✅ |
| v0.2.0 | TUI model picker + wizard | ✅ |
| v0.3.0 | Two-tier redesign (CTO / Programmer) | ✅ |
| v0.3.1 | Judge JSON-mode + judging indicator + verbose log | ✅ |
| v0.4.0 | First npm publish (international docs + i18n + CI) | ✅ |
| v0.4.1 | Runtime `Cannot find package` fix + `pack:check` guard | ✅ |
| v0.5.0 | Multi-model fallback chain editor | ✅ |
| v0.6.0 | Runtime failover (exponential backoff, same-tier) | ✅ |
| v0.7.0 | Confidence-weighted sliding window | Unpublished development snapshot |
| v0.8.0 | Token throughput + `/router stats` + Tuning Guide | Unpublished development snapshot |
| v0.8.1 | Judge crash fix + README badges restored | ✅ |
| v0.8.2 | Docs + Judge prompt clarity (role-not-judgment framing) | ✅ |
| v0.8.3 | Judge cooldown sharing + README restructure + packaging | ✅ |
| v0.9.0 | Cost telemetry + `/router status` restructure + cooldown rescale (4xx/5xx split) | ✅ |
| v0.9.1 | Slogan philosophy + CTO/Engineer terminology unification | ✅ |
| v0.10.0 | Cache-aware routing (same-family threshold + warm-cache guard) + coverage reporting | ✅ |
| v1.0.0 | Task-level orchestration: Smart CTO delegates to Fast subagents | ✅ |
| v1.0.1 | Custom-provider support, expandEnv fix | ✅ |
| v1.1.0 | Orchestration works end-to-end; full status-bar telemetry | ✅ |
| v1.1.1 | Logging & status-bar display fixes | ✅ |
| v1.2.0 | Orchestration hardening: hard caps, convergence protocol, stale-model cleanup | ✅ |
| v1.3.0 | Orchestration acceptance audit + prompt overhaul | ✅ |
| v1.3.1 | pi-tui runtime dependency + release gates | ✅ |
| v1.4.0 | EV economics routing, gear presets, doc-aware judge | ✅ |
| v1.4.1 | Failover on 402 Insufficient Balance / 余额不足 | ✅ |
| v1.4.2 | Judge-outage hold, retry-aware audit, TPS smoothing, status dashboard | ✅ |
| v1.4.3 | Codex usage-limit failover + housekeeping | ✅ |
| v1.5.0 | Per-worker cost attribution (`orchestration $X (N workers)`) | ✅ |
| v1.5.1 | Verbose logs to a file; wizard emoji consistency | ✅ |
| v1.6.0 | Pi model-registry alignment (wizard / Judge / telemetry read pi's registry) | ✅ |
| v1.7.0 | Judge modes: fast-chain / dedicated chain / decision model | ✅ |
| v1.7.1 | Session-aware provider calls; zero runtime dependencies | ✅ |
| v1.7.2 | Config wizard opens instantly (lazy catalog, background refresh) | ✅ |
| v1.8.0 | Decision judges run on pi's classifier layer (53 models, deprecated fallback) | ✅ |
| v1.9.0 | Orchestration accounting fix (dispatch vs completion), budget 3 → 6, wizard Orchestration panel | ✅ |
| v1.10.0 | Per-session tier-chain profiles | ✅ |

> v0.1.0–v0.3.1 predate the npm package and were never published; v0.4.1 was
> published without a git tag. v0.7.0 and v0.8.0 are unpublished development
> snapshots. See [CHANGELOG.md](CHANGELOG.md) for the publication and dating notes.

## Planned

**Priority order:** effort control **static pins** (SPEC §9.5) → routing asymmetry (§2.3) → config-layer switch (§5) → Phase 3 breadth. Orchestration correctness (#57/#58) shipped in v1.9.0 and per-session profiles (#65) shipped in v1.10.0; both are out of the pending order. Orchestration was prioritized because it ships on by default and its accounting was wrong: a background launch receipt was scored as a completed worker, so 152 of 157 orchestrated turns reported no delegation and 4 of the 5 that did reported `$0.0000`. Effort control ships without touching θ: it is additive and opt-in; its **dynamic** half was shelved by G3. The routing-asymmetry revision must **not** be folded into either — θ stays untouched until real confidence data exists. Per-session profiles and the config-layer switch were planned as **one work item** (the whole-snapshot write was the profiles feature's only technical blocker); they were separated once the base/effective-config split made the invariant structural — the profile path has no write call at all, so a session's chains can no longer reach any file. The layer switch stays, as a pure hygiene item for ordinary settings.

| Feature | Version | Notes |
|---------|---------|-------|
| **Orchestration correctness — dispatch vs completion, async ingestion, prompt** | v1.9.0 ✅ shipped ([#57](https://github.com/green-dalii/pi-shift-router/issues/57), [#58](https://github.com/green-dalii/pi-shift-router/issues/58)) | SPEC §9.3. A launch receipt is no longer a completed worker; `subagent-notify` settles background runs; management calls stop consuming rounds; the gate reads the verdict; the prompt runs workers/reviewers in the foreground. A round is one worker + its review (a `reviewer` does not open one), the default budget moves 3 → 6, and `/router config` → 🪄 Orchestration exposes mode / rounds / escalation / audit. |
| **Judge modes: fast-chain / dedicated LLM / decision model** | v1.7.0 ✅ shipped | SPEC §8. Additive: the LLM judge is retained. `routing.judge.mode` with `fast-chain` (default), `custom`, `decision`. |
| **Effort control (thinking level)** — static pins only; dynamic step shelved by G3 | next | SPEC §9.5. Pin any supported level per tier (`off`…`max`), opt-in, off by default. Zero θ/cache change. Evidence: MEMORY 2026-09-23 and 2026-09-25 (G3). Tracking: [#43](https://github.com/green-dalii/pi-shift-router/issues/43). Sub-plan below. |
| Routing asymmetry (§2.3) — directional θ, fast-band removal, hold semantics, cache gate | after effort | The upgrade-eager / downgrade-sticky fix: today any decisive `smart` verdict upgrades (θ always < minConfidence) while downgrades need conf > 0.78 **and** 2 consecutive verdicts **and** a 5-minute cache gate. Re-derive thresholds from measured confidence data. |
| **Per-session profiles** (§9.6) | v1.10.0 ✅ done | Named presets (`profiles` in the user config) + a per-session selection (`pi --shift-router-profile=<name>`, `/router profile <name>`) that replaces the tier chains for this session only, never written to disk. Tracking: [#65](https://github.com/green-dalii/pi-shift-router/issues/65). The invariant is enforced **structurally**: the extension keeps two configs — the on-disk base and the effective one — and only the base ever reaches `saveConfig` (which writes the whole merged snapshot). |
| Config-layer switch (§5) — pick the layer the wizard edits, patch writes | next | Layer picker + provenance badges + override warning; write only changed keys so the other layer is never polluted (today `saveConfig` writes the whole merged snapshot, so project values leak into the user file). **No longer blocks the profiles feature** — the profile path has no write call at all, and the base/effective split keeps a session's chains out of every file. This is now a pure hygiene item: it fixes the pre-existing cross-layer leak for ordinary settings. |
| Examples directory | ongoing | Sample configs (frontend / ML / cross-provider cost-saving) for documentation. |
| Pi model-registry alignment | v1.6.0 ✅ done | The wizard/Judge/telemetry now read pi's own model registry (`ctx.modelRegistry.getAvailable()` / `find()` / `getProviderAuthStatus()` / `getApiKeyForProvider()`) instead of re-deriving a catalog from `models-store.json`. Fixes the picker showing a different, smaller list than `/model` (measured drift: 5 providers/413 models vs 39/1354; env-var and `models_json_command` credentials were invisible). Store paths remain as fallback. `src/model-source.ts`. |
| Cost attribution (per-worker) | v1.5.0 ✅ done | Bounded per-worker ledger (`recordWorkerSpend`, cap 20) + task-spend accumulation; `/router status` Money section shows `orchestration $X (N workers)`. Aggregate spend was already in the status bar since v1.1. |
| Context discipline | TBD | Orchestrator digests between phases (reuse compaction ideas); worker tasks self-contained. Gather real-usage data first. |
| §9.2 warm-cache interplay | TBD | Main agent stays Smart across orchestration turns → cache invalidation; decide whether cacheAware should be orchestration-aware. Gather usage data first. |
| Parallel worker fanout | Phase 3 | Specialized workers (frontend / backend / tests) from the Fast chain; independent phases fan out via `runs.all` with `worktree: true` isolation. |
| Cross-turn orchestration lifecycle | Phase 3 | `orchestration.active` session state; main model stays Smart across turns while active. MVP is single-turn. |
| Tool-result classification | TBD | SPEC §9: classify tool calls (long shell output may indicate debugging, not a question). |
| ~~Verbose logs to file~~ | ✅ done | `routerLogVerbose` now appends to `~/.pi/agent/logs/shift-router.log` via `src/log.ts` instead of stdout. stdout writes interleaved with pi's TUI frames and split assistant text mid-sentence (reported 2026-09-17 with a CTO summary). pi ships no logging channel, so a file is the sink; `PI_SHIFT_ROUTER_LOG` overrides the path. |
| Coverage reporting | ✅ done | `vitest --coverage` in CI (v8 provider, thresholds ≥90% lines/functions/statements, ≥85% branches on `src/router.ts` + `src/failover.ts`). Current: router 100% / failover 95.5%. |

### Per-session profiles — implementation sub-plan (SPEC §9.6, [#65](https://github.com/green-dalii/pi-shift-router/issues/65))

**Goal.** A named preset (a Fast chain and/or a Smart chain) that can be selected **per
session**, so two sessions on the same project can run different model chains without
either rewriting a shared config file.

**Design in one line.** A profile is a *definition* (persistent, in the user config);
the *selection* is session state (`RouterState`), never written to disk. Contract:
SPEC §9.6. Decision log: MEMORY 2026-11-15.

**Status: shipped in v1.10.0** (PR [#66](https://github.com/green-dalii/pi-shift-router/pull/66)).
Phases A–C are done: the types, the single merge point, the base/effective split, the launch
flag, the command, the wizard surface, and the live-host e2e. Phase D remains **optional** —
the issue author has not answered open question [1], and the defaults stand.

**Open questions (defaults in brackets).** [1] "Multiple sessions" = separate pi windows
[the issue says "on the same project"] or `/new` in one window [then the phase-2
persistence below becomes required, not optional]? [2] Profile chain replaces or appends
to the base chain [replaces]? [3] Profile definitions in the user file only, or also
project scope [user file only — a profile is a personal preference]? The issue reply
asked [1]; the defaults stand until answered.

**Phase A — core.**

- [x] **① Types** (`types.ts`). `SessionProfile { fast?: ModelRef[]; smart?: ModelRef[] }`;
      `ShiftRouterConfig.profiles?: Record<string, SessionProfile>` (no `profiles` key in
      `DEFAULT_CONFIG` — absent means "none defined"); `RouterState.activeProfile:
      string | null` (session state, **not** module scope — gotcha G1 below).
- [x] **② The one merge point** (`config.ts`). `applyProfile(base, name): ShiftRouterConfig`
      — pure, never mutates `base`; null/unknown name → base unchanged; `fast`/`smart`
      **replace** the tier chain wholesale; an omitted tier keeps the base chain.
      Lives in `config.ts` (config resolution; the one-way dependency rule holds).
- [x] **③ Effective vs base config** (`index.ts`). Keep **two** variables: `baseConfig`
      (as loaded from disk) and `config` (effective = `applyProfile(base, activeProfile)`).
      `init()` and the `onConfigChanged` reload both recompute the effective config, and
      a profile **survives a config reload**. A profile switch re-resolves the judge
      endpoints (`resolveFastEndpoints` reads `config.tiers.fast.models` — gotcha G3).
- [x] **④ The launch flag** (`index.ts`). `pi.registerFlag("shift-router-profile", {
      type: "string" })`, read via `pi.getFlag`. Verified against pi 1.6.0:
      `dist/cli/args.js` puts `--name=value` in `unknownFlags`;
      `dist/core/agent-session-services.js:8` `applyExtensionFlagValues` injects it;
      `dist/core/extensions/loader.js:306` `getFlag` reads it. pi re-applies flag values
      on **every** session start, so the flag is a process-level default like
      `pi --model` (gotcha G4). An unregistered flag makes pi reject the option (G5).
- [x] **⑤ The command** (`commands.ts`). `/router profile` (list + active), `/router profile
      <name>` (select), `/router profile off` (clear). An unknown name notifies and changes
      **nothing**. The wizard edits and saves the **base** config; the router runs on the
      effective one — the invariant that keeps a session's chains out of the user's global
      file (G2). A wizard *row* is optional; the command is the required surface.
- [x] **⑥ Tests** (TDD, red first) — `tests/profiles.test.ts`: replace-not-append; omitted
      fields keep the base; base is not mutated; unknown name is a no-op; the profile's
      model is what `findBestModelForTier` / `findTierForModel` see; `/route-force` still
      outranks the profile; `/router smart` resolves from the profile's chain; **selecting
      a profile writes nothing to either config file**; the wizard's save writes the base;
      `session_start` clears the selection on `startup`/`new`; a fresh `RouterState` has
      `activeProfile: null` (guards G1).

**Phase B — surface.** `/router status` shows the active profile (and, in `fast-chain`
mode, that the Judge followed the Fast chain). `docs/CONFIG.md` ×2 and `README.md` ×2 are
already written (schema, usage, command table) and need a post-implementation accuracy pass.

**Phase C — e2e (live host, no mocks).** Build; **verify the runtime install source**
(`~/.pi/agent/settings.json` → `packages` must point at this working copy, not
`npm:pi-shift-router`, or the change is invisible); restart; `/router profile` lists;
select; `/router status` shows it; a **second** pi window on the same project shows no
profile and can select a different one without disturbing the first; byte-compare both
config files afterwards.

**Phase D (optional) — session-branch persistence.** Restore the selection across
`/resume` using pi's own per-session extension-state mechanism: `pi.appendEntry(
customType, data)` writes a `custom` entry to the session branch, read back via
`ctx.sessionManager.getBranch()` — the pattern pi's virtual-model router uses
(`pi.virtual-model-state`). Applies only when `session_start`'s reason is `resume`/`fork`.
**Only build this if open question [1] resolves to "one window".**

**Gotchas (verified, not assumed).** (G1) The merged config lives in a **module-level**
cache (`config.ts:624`) and that module instance **survives** `/new` and `/resume` — pi
reuses the cached extension factory when the cwd is unchanged. Session state must live in
`RouterState`. (G2) `saveConfig` writes the **whole merged snapshot**, so a project-layer
value lands in the user file (probe-confirmed) — the effective config must never reach it.
(G3) The Judge reuses the Fast chain in `fast-chain` mode, so a profile that replaces Fast
also changes the Judge. (G4) pi re-applies extension flag values on every session start.
(G5) An unregistered flag makes pi reject the option. (G6) `/route-force` is cleared at
the end of the turn and stays a one-turn override above the profile.

### Judge modes — implementation sub-plan (SPEC §8, v1.7.0)

**Goal.** Keep the current LLM judge exactly as it is; add two more ways to run it — a dedicated Judge LLM chain, and a decision-model protocol (Jev and future System One-class models). Selecting a decision model must be done **inside the wizard** and must be validated before it is saved.

**Config (types.ts).**
```jsonc
"routing": {
  "judge": {
    "mode": "fast-chain",        // "fast-chain" (default) | "custom" | "decision"
    "models": [ { "provider": "…", "model": "…", "priority": 1 } ]   // used by custom + decision
  }
}
```
One `models` list; `mode` only selects the source. Absent `judge` ⇒ `fast-chain` ⇒ byte-identical to today.

- [x] **Phase A — config + resolver.** `routing.judge` schema + defaults; `resolveJudgeEndpoints()` selects `tiers.fast.models` (fast-chain) or `judge.models` (custom/decision); cheapest-model fallback applies to `fast-chain` only — a dedicated/decision chain with no resolvable endpoint **holds** instead of silently running an arbitrary model.
- [x] **Phase B — protocol adapter.** New `apiType: "typesafe-decisions"`: `POST {baseUrl}/v1/systemone`, body `{model, state, questions:{tier:{type:"choice",instructions,criteria:{fast,smart}}, orchestrate:{type:"noul",instructions,criteria:{true,false}}}}`; response mapping `tier = answers.tier.choice`, `confidence = answers.tier.probabilities[tier]` (tolerate a bare top-level map and a `confidence` field), `orchestrate = answers.orchestrate.noul >= 0.5`, no `reason`. Failures ⇒ hold; the existing chain failover/cooldown machinery is protocol-agnostic and needs no change.
- [x] **Phase C — wizard.** New `🧭 Judge` row → sub-menu: `🦾 Reuse Fast tier chain (default)` / `🔬 Dedicated Judge models…` / `🧮 Decision model (Jev-style)…`（`●` 标记当前模式）. The latter two reuse `createChainEditor`. Candidates come from pi's registry (v1.6.0 alignment); the decision path filters to decision-capable endpoints, and **if none exist** it opens a dismissible setup screen (why + the exact `api` value + where to put it, not a vanishing toast) and returns without writing. On selection, validate locally (route resolves + `api: "typesafe-decisions"` marker present) — no network call at save time; the save-time probe was removed in v1.7.0 because it blocked the config UI and only proved the endpoint worked at that instant.
- [x] **Phase D — validation & tests.** Request-shape fixtures; Choice/Noul mapping incl. envelope tolerance; probability→confidence; Noul boundaries (0.49/0.5/0.51); malformed/missing answers ⇒ hold; back-compat (no `judge` key ⇒ fast-chain); resolver tests; decision-candidate filter + probe helper tests.
- [x] **Phase E — docs.** SPEC §8 (protocol), §5.2 (schema), §2.3 (confidence semantics note: native probabilities when mode=decision), §6 (wizard); docs/CONFIG ×2 + MODELS ×2; README ×2 + command table; CHANGELOG; MEMORY.md entry.

**Risks / open items.** Response envelope must be confirmed against a live key (parse tolerantly meanwhile); gateway routes (OpenRouter / Vercel / Cloudflare) may differ — treat `baseUrl` as configurable; Jev's Chinese quality on our prompts is unmeasured → the retained LLM judge is the fallback; early access via TypeSafe console, so the probe must fail gracefully with an actionable message.

### Effort control — implementation sub-plan (SPEC §9.5, proposed v1.8.0)

**Goal.** Give the user a per-tier effort **pin** that extends a tier's useful reach
(and lets the dominated levels be avoided), without touching tier routing, θ, or the
cache-aware gate. Contract lives in SPEC §9.5; the measured basis (Artificial Analysis
chart plus the G3 verdict histogram) lives in MEMORY — neither is repeated here.

**Outcome so far:** G1 settled, **G3 ran and killed the dynamic half**, G2 still open and
now only relevant to the shelved design. Phase 1 is unaffected by all three.

**Gates — measurement before any implementation.**

- [x] **G1 — cache safety. Settled.** Changing the level without changing the model does
      not invalidate the prompt cache (thinking is a request-level parameter, not part of
      the cached prefix). Code path agrees; recorded as settled so nobody re-litigates it.
- [ ] **G2 — cost curve.** Cost per task for the same model at each level, from the
      optional-level set we can measure: does raising effort buy enough, and — the
      counter-intuitive half — does *lowering* it raise task cost (more turns, more
      rework)? Needed for the crossover guard's enforcement and for ever letting `low`
      exist. Uses per-model price data we already have plus observed output tokens.
- [x] **G3 — marginal-band calibration. Ran 2026-09-25; the dynamic half does not ship
      as specified.** Zero new code: histogrammed the `pSmart` values in the router log
      (123 verdicts). `pSmart` is bimodal — 68% of verdicts sit in 0.8–0.9 and almost
      nothing lands near θ (1 verdict at 0.3, 2 at 0.4). At θ = 0.33 a band of 0.15 moves
      4.9% of turns and 0.25 moves 14.6% (the sharpness contract caps the band at 0.25);
      **`↓` never fires at all**, because a smart verdict is always confident. The rate is
      also gear-dependent — 3.3% under `eco`, **24.4% under `sport`** for the same band.
      Numbers and caveats: SPEC §9.5. Consequence: Phase 2 below is shelved, Phase 1
      proceeds, and a future dynamic trigger must come from the Judge as a first-class
      field (the decision model can carry the question in the same request).

**Phase 1 — static only (no Judge change). The planned half.** Ordered by dependency;
the only genuinely risky item is the funnel, and the only open semantic is the manual
override in `④`.

- [ ] **⓪ Fix SPEC §5.2 first.** The schema of record still lists `band` and `dynamic`,
      which belong to the shelved design. Phase 1 must not ship dead config, so §5.2 is
      reduced to `enabled` + `static` before any code lands (the shelved fields stay in
      §9.5 as design-of-record).
- [ ] **① Schema + normalization** (`types.ts`, `config.ts`, S). `EffortConfig { enabled:
      boolean; static?: { fast?: ThinkingLevel; smart?: ThinkingLevel } }`;
      `DEFAULT_CONFIG.routing.effort = { enabled: false }`; the 7-value union redeclared
      locally (pi does not re-export `ThinkingLevel`, and `pi-ai` is not an allowed
      runtime dependency); `normalizeEffort()` mirroring `normalizeJudgeMode()`
      (`config.ts:457`) — unknown level dropped + logged, `enabled: true` with no pin
      logged as a no-op.
- [ ] **② Capability-aware ladder** (new `src/effort.ts`, S). `supportedThinkingLevels(model)`
      replicating pi's rule (`pi-ai/models.js:554`): no `reasoning` ⇒ `["off"]`; a
      `thinkingLevelMap` entry of `null` removes a level; `xhigh`/`max` require an explicit
      entry. `applyPin(pin, model)` uses a supported level or does nothing + logs — never
      the nearest-guess.
- [ ] **③ The funnel** (`router.ts:334`, `index.ts`, M — **the risk concentrates here**).
      One `applyModelAndEffort()` over the four `setModel` sites (`index.ts:283` session
      restore, `index.ts:471` → `applyModelSwitch` → `router.ts:355`, `index.ts:743`
      failover), because `setModel()` re-derives the level from pi's own defaults
      (`agent-session.js:1800`) and a pin that is not re-applied after a switch is lost
      at random. Applies only after a tier has been selected; `enabled: false` ⇒ zero
      `setThinkingLevel` calls (asserted with a spy).
- [ ] **④ Decide the manual-override semantics** (S, **open**). If the user runs
      `/thinking low` mid-session, does the pin win next turn? Proposed: yes, following the
      strict-takeover precedent (SPEC §2.4 — the router owns model selection while enabled,
      `/model` applies to the current turn), with one log line, and `/router off` as the
      escape hatch. Needs a decision before ③ lands.
- [ ] **⑤ Wizard + status surface** (`commands.ts`, `status-bar.ts`, `tui/status-panel.ts`,
      M). Main-menu matching is **keyword**-based (`matchMenuChoice`, `commands.ts:245`),
      not index-based, so a new `⚙️ Effort — <summary>` row does not cascade. Sub-menu:
      master toggle (`toggleRow`/`TOGGLE_LEGEND`, `commands.ts:119`) + per-tier level
      picker listing only levels that tier's models actually support. Status: append to the
      existing badge (`[🧠 model • high • 23 tok/s]`, no new glyph) **only when a pin is
      active**; `/router status` gains an Effort line (pins + supported ladder).
- [ ] **⑥ Tests** (M, alongside ①–⑤): parse/migration/defaults; ladder holes and
      unsupported pins; funnel coverage for tier switch / failover / session restore;
      byte-identical when disabled; menu matching + summary strings.
- [ ] **⑦ Release mechanics** (at release time): SPEC §8 status row, CHANGELOG, README
      (user-visible config + status display, and it must state that the dynamic half is
      **not** implemented), minor version bump.

**Phase 2 — boundary step (Judge-driven). SHELVED by G3 — not planned, kept for the
record.** It is revived only when the Judge reports the margin itself and that signal is
shown to predict required effort; a band on a self-reported confidence is not that signal.
The steps below describe the shelved design so it is not re-derived.


- [ ] Band evaluation in `before_agent_start`: marginal fast ⇒ up, marginal smart ⇒ down,
      hold/non-marginal ⇒ baseline. One notch, never more; directions per tier as the
      SPEC table says; fast never steps down.
- [ ] Cost-crossover guard wired to G2's per-level estimates; abandoned adjustments logged.
- [ ] Effort distribution telemetry (per task + per session) with the sharpness contract,
      report-only.
- [ ] Tests: band edges (exactly θ, just inside/outside), ladder ends (no-op), model
      without `reasoning` (no-op + one log), user `/thinking max` respected, failover keeps
      the intent, abort/restore path.

**Phase 3 — economics (only after G2; moot while the dynamic half is shelved).**
- [ ] Decide whether the crossover guard becomes enforced-by-default, and whether the
      savings figure gains an effort dimension. θ and `minConfidence` are not touched by
      this feature at any phase.

**Independent slice (can land first, no new config surface required).**
- [ ] Replace the hardcoded worker effort (`defaultThinkingSuffix()` returning `"high"`,
      `src/orchestrate.ts:103`) with a per-phase value, keeping `high` as the default so
      current behaviour is preserved. Orchestration is where the token spend is largest, so
      this is the best ratio of savings to risk in the whole feature.

**Acceptance for the planned half.** With `effort.enabled: false` (the default) the suite
is unchanged and a byte-identical config produces byte-identical behaviour; with it
enabled, the pin is applied after every model switch (the `setModel` funnel), respects the
model's supported ladder, falls back to no-intervention with one log line when the level
is unsupported, and never crosses tiers.

### Task-level orchestration — implementation sub-plan (SPEC §9.3)

**Phase 0 — Spike (no code):**
- [x] Confirm `subagent` tool per-run `model` override works with `provider/model-id` refs from the tier config (e.g. `minimax-cn/MiniMax-M3`). **Verified 2026-08-13**: `runs.run({ agent: "worker", model: "minimax-cn/MiniMax-M3" })` → `attemptedModels: ["minimax-cn/MiniMax-M3:off"]` — override wins over inherited parent model. Key finding: without the override, worker inherits the *parent session's current* model (which is Smart mid-orchestration) → **Tier injection is mandatory**, not optional.
- [x] Worker end-to-end: fork spawns, tools run (ls), result + `usage.cost` ($0.069, 163k in) returned — §9.1 telemetry attribution feasible.
- [x] **Thinking control (user-flagged + verified)**: with `context: "fork"`, any model using the anthropic-messages API (e.g. MiniMax-M3 via `api.minimaxi.com/anthropic`) is **force-forced to `thinking: off`** by pi-subagents' safety sanitizer (`forkedChildRequiresThinkingOff`, fork-context.ts:61-71) — run params cannot override it. **Fix: spawn workers with `context: "fresh"`** → thinking override honored (`minimax-cn/MiniMax-M3:high` verified) AND context shrinks 176k→8.3k tokens (cost $0.064→$0.004, 3× faster). Fresh-context narrow workers are the right shape for Fast-tier execution.
- [x] Manually run `/review-loop` with a real task; verify worker/reviewer model behavior against the Fast/Smart tiers (worker override + reviewer Smart pin). **Verified 2026-08-13**: worker created `/tmp/pi-router-review-loop-test.md` with the exact task contract (goal/constraints/acceptance), reviewer verified each criterion read-only and reported PASS; both ran `minimax-cn/MiniMax-M3:high` (fresh + override + thinking honored); repo tree untouched (git status clean). The implement→review→synthesize loop works end-to-end with per-run model injection.
- [x] Verify cooldown-state rendering (tier chain with current cooldowns filtered) can be expressed in the orchestrator prompt. **Verified 2026-08-13**: `renderTierChain` skips cooled models and reports "all models in cooldown" when nothing is usable; `buildOrchestratorPrompt` injects the filtered chain (unit-tested in `tests/orchestrate.test.ts`).

**Phase 1 — Orchestration entry (plugin):** ✅ implemented (local commit, pending user e2e)
- [x] Judge verdict `complex` → switch main agent to Smart model (existing `applyModelSwitch` path) + inject orchestrator instruction.
- [x] Orchestrator instruction template (`src/prompts/orchestrator.md`): "you are the CTO — plan, delegate to `worker` subagents (Fast tier chain with priority/cooldown filtered), review with `reviewer` (Smart tier), loop until clean (cap N), take over yourself if a worker fails ≥N times, final acceptance pass".
- [x] Tier injection: render `config.tiers.fast` / `config.tiers.smart` (healthy-only, priority order) into the instruction; per-run `model` override guidance.
- [x] **Worker task-prompt design principles** (SPEC §9.3): task-contract structure (goal/constraints/acceptance/out-of-scope), reference-don't-paste for large files, signal density, executable acceptance criteria, per-phase boundaries, budget-aware self-check. These shape the orchestrator template's delegation guidance.
- [x] **Hard-control state machine** (plugin code): `currentPhase`, `attempts`, `maxRounds` cap, escalation threshold N, elapsed/cost budget — the loop stops when code says stop, not just when Smart says so.
- [x] Simple tasks unchanged (fast direct run — degraded default).
- [x] `/router orchestrate auto|off` toggle; default **auto** (v1.0.0 feature on by default; one-command opt-out). `auto` = Judge-driven: simple tasks stay on the plain router, complex tasks orchestrate (requires pi-subagents; without it degrades to today's smart run). Status bar `🪄` indicator.
- [x] Abort semantics: user message / `/router orchestrate off` mid-loop cancels and resets.
- [x] **Backward-compat tests** (SPEC §9.3 contract): orchestration-off byte-identical behavior; simple task never orchestrates; config without `orchestration.*` parses unchanged; pi-subagents missing → prompt injection skipped, smart-tier run proceeds; abort mid-loop → clean reset; existing features (failover/telemetry/cache-aware) unaffected.

**Phase 2 — Loop hardening:**
- [x] **Review-loop convergence (v1.2.0)**: only-blocking-issues rule + **convergence protocol** — every re-delegation must carry a structured failure report (what failed / where / acceptance test to re-run); repeating the same feedback triggers takeover instead of re-delegation. Prompt: `src/prompts/orchestrator.md` + fallback.
- [x] **Escalation threshold N (v1.2.0, plugin-enforced)**: `recordWorkerOutcome(state, config, ok)` consumes a round per subagent result and advances the consecutive-failure streak; at N the phase escalates. `tool_call` blocks new spawns via `{ block: true }` once `capHit()` fires — the caps are hard, not prompt-side suggestions. Status bar shows `⛔cap` when hit.
- [x] **Acceptance audit (v1.3.0, safety-net review)**: post-turn audit in `agent_end` — deterministic checks always run (workers all reported back, CTO-summary present, hard-cap flag) + optional small fast-tier LLM audit (`src/prompts/auditor.md`) that verifies the acceptance claim is grounded in worker results. Findings surface via warn/toast + `/router status` → `Last audit`; never blocks the finished turn. Files: `src/audit.ts`, `src/prompts/auditor.md`; config `orchestration.audit.*` (default on).
- [x] **Cost attribution (v1.5.0)**: subagent `usage` from the tool result routed into §9.1 telemetry — `recordWorkerSpend` keeps a bounded per-worker ledger (cap 20) and the `/router status` Money section shows `orchestration $X (N workers)`. Aggregate spend had been in the status bar since v1.1.
- [ ] Context discipline: orchestrator digests between phases (reuse compaction ideas); worker tasks self-contained.
- [ ] Interplay with §9.2 warm-cache guard for main-agent switches.

**Phase 3 — Breadth:**
- [ ] Multiple specialized workers (frontend / backend / tests) derived from the Fast chain; parallel fanout via `runs.all` for independent phases.
- [ ] Worktree isolation (`worktree: true`) for parallel writers.
- [ ] **Cross-turn orchestration lifecycle**: `orchestration.active` session state (set on complex entry, cleared on sentinel completion / budget cap / abort) — main model stays Smart across turns while active; resumes auto routing after exit. (MVP is single-turn: plan+delegate+review+accept inside one Smart turn; cross-turn is this extension.)
- [ ] Examples directory entry (orchestration config + orchestrator prompt).

**Design decisions recorded in SPEC §9.3 (Open design decisions):** entry trigger (auto vs confirm), worker mapping, review loop style, escalation threshold, default auto (settled), §9.2 interplay. **Hard/soft control split + backward-compatibility contract** (§9.3): plugin owns caps/budget/abort, Smart owns plan/review/accept; orchestration default auto (one-command opt-out), simple tasks never orchestrate, missing pi-subagents degrades to today's smart run.

> **Revived (was withdrawn in v0.8.x).** The old objection was that tier
> classification already encodes prompt complexity, so a *static* per-tier thinking rule
> (and adaptive thinking in general) rarely saved more than it complicated —
> true then, and still true for the shape proposed back then. The design in
> SPEC §9.5 is a different thing: a static per-tier **pin** plus a per-turn step that
> fires **only inside the Judge's marginal band**, i.e. precisely where tier
> classification does *not* resolve complexity, in the tier that the band points at,
> capped at one notch. Neither the old static shape nor the "smart tier is already
> gated" objection covers that region. Default off, so nothing changes unless asked.
>
> **Multilingual Judge prompt/input work** was dropped on ROI grounds — LLMs are multilingual; generating zh / ja / es / fr versions of `judge.md` solves a problem that doesn't exist.

**Follow-ups (v1.7.x), from the live measurement (MEMORY 2026-09-18):**

- [ ] **Decision-mode latency re-measurement (beta capacity).** Live calls returned
      in 1.4–6.6 s (median ~5 s) because of provider-side capacity during Jev's
      public beta — a 5x smaller payload was no faster, so this is not payload or
      integration overhead. Re-measure as capacity comes online; when it drops, lower
      the wizard's 15 s `judgeTimeout` floor and 20 s probe timeout with it. If
      seconds persist, position decision mode as batch/background-only.
- [ ] **Threshold re-derivation for calibrated probabilities** (the v1.8.0
      routing-asymmetry work). Decision mode returns a calibrated distribution, not
      an LLM `confidence`; θ and `minConfidence` are still on the LLM scale.

## Explicitly excluded (by design)

These are deliberate non-goals, kept consistent with the `## Philosophy` section of [AGENTS.md](AGENTS.md):

- **3-tier routing** — execution vs judgment is the only meaningful axis (SPEC v0.3.0).
- **Keyword/custom rules** — would violate "LLM Judge is the sole classifier" principle.
- **USD budget cap** — pi-shift-router is a routing layer, not a billing layer.
- **Heuristic Judge fallback** — the LLM Judge either returns or holds position; no keyword/length heuristics substitute.
- **Cross-session persistent routing state** — `session_start` is read-only by design. A session may *select* a named profile (SPEC §9.6, a static, user-defined tier-chain preset); the selection and the one-turn override are session-scoped. What is excluded is *learned* state — judge history, cooldowns, accumulated statistics — crossing session boundaries. (The clause previously read "Cross-session persistent state … profile state stays session-scoped", which excluded the very thing [#65](https://github.com/green-dalii/pi-shift-router/issues/65) asks for; it was reworded once "profile" acquired a concrete shape: a preset definition is persistent, a *selection* is session state.)
- **Local ML / ONNX inference** — a different design space; `pi-smart-router` already occupies it.
- **Runtime npm dependencies** — would violate "zero runtime deps" principle.

## See also

- [README.md](README.md) — user-facing docs
- [CHANGELOG.md](CHANGELOG.md) — per-version change log
- [SPEC.md](SPEC.md) — full design contract
- [AGENTS.md](AGENTS.md) — development principles
