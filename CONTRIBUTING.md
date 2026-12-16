# Contributing to pi-shift-router

Thanks for taking a look. Bug reports, documentation fixes and code all help.

This is a small, opinionated project. The short version: prefer simple over clever, delete
before you add, and put tests behind anything that changes routing.

Participation is covered by the [Code of Conduct](CODE_OF_CONDUCT.md). Security issues do
not go in the issue tracker — see [SECURITY.md](SECURITY.md).

## Opening an issue

Use the issue forms. They ask for what a maintainer would otherwise have to ask you for.

- **Bug report** — version (the top line of `/router status`), `pi --version`, Node
  version, OS, steps to reproduce, and what you expected to happen. `~/.pi/agent/logs/shift-router.log`
  helps when verbose logging is on (`/router verbose`). Redact API keys first.
- **Feature request** — start with the problem, not only the proposed solution. Small,
  focused requests get accepted faster.

Check [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) first. It already covers the common
failures: judge parse errors, missing models, failover, and orchestration that never
delegates.

## Development setup

Node.js **≥ 24** is required (`engines.node` in `package.json`); CI runs on Node 24.

```bash
git clone https://github.com/green-dalii/pi-shift-router.git
cd pi-shift-router
npm ci
npm run typecheck
npm test
```

## Where things live

| Path | Role |
|---|---|
| `src/index.ts` | The only entry point. Registers the pi lifecycle hooks and slash commands. |
| `src/router.ts` | The routing decision: EV rule, sliding window, model switch. |
| `src/judge.ts` | LLM judge: prompt, JSON/decision parsing, fallbacks. |
| `src/decision.ts` | Decision-model transport and per-protocol timeout floors. |
| `src/tier.ts` | Tier validation, model lookup, display formatting. |
| `src/failover.ts` | Error signatures, exponential-backoff cooldowns, same-tier fallback. |
| `src/orchestrate.ts` | Task-level orchestration state, prompts, worker accounting. |
| `src/audit.ts` | Post-turn acceptance audit (deterministic checks + LLM pass). |
| `src/profiles.ts` | Per-session profile lookup and selection helpers. |
| `src/config.ts` | Config load/save for user + project layers, migration, resolution. |
| `src/commands.ts` | `/router`, `/route-force`, and the config wizard. |
| `src/model-source.ts` | Reads pi's model registry; `models-store.json` is the fallback. |
| `src/stats.ts` | Cost telemetry and the all-smart savings baseline. |
| `src/status-bar.ts` | The footer badge shown while a turn is judged or run. |
| `src/log.ts` | Router log writer (`PI_SHIFT_ROUTER_LOG` overrides the path). |
| `src/provider-attribution.ts` | Session and provider attribution for our own outbound calls. |
| `src/tui/` | TUI components: model picker, chain editor, status panel. |
| `src/types.ts` | Types plus `DEFAULT_CONFIG` — the single source for defaults. |

`src/index.ts` registers the pi hooks: `model_select`, `session_start`,
`before_agent_start`, `tool_call`, `tool_result`, `message_start`, `message_end`,
`turn_end`, `agent_end`, `agent_settled`, and `after_provider_response`. If you add one,
keep the routing logic in `router.ts` — hooks only wire things together.

**Dependency rule:** imports point one way — `index.ts` is the entry, the routing engine
(`router.ts`, `judge.ts`, `tier.ts`, `failover.ts`, `orchestrate.ts`, …) sits below it,
then `config.ts`, then `types.ts`. No circular imports. `src/tui/` contains leaf UI code.
See [SPEC.md](SPEC.md) for the full design contract.

## Running the checks

CI runs these, in this order:

```bash
npm run typecheck        # tsc --noEmit, strict
npm run build            # tsc + copy src/prompts to dist/
npm run test             # vitest, one shot
npm run test:coverage    # thresholds on src/router.ts and src/failover.ts
npm run pack:check       # publish-state rules (files list, host deps, engines)
npm run check:isolated   # pack → isolated install → native load of every dist module
```

`test:coverage` enforces ≥90% lines/functions/statements and ≥85% branches on
`src/router.ts` and `src/failover.ts`. A change without a failing-then-passing test is
incomplete for the core routing, EV-decision, audit and config logic.

Useful commands while iterating:

| Script | What it does |
|--------|--------------|
| `npm run test:watch` | vitest watch mode |
| `npm run clean` | Remove `node_modules/` and `dist/` |
| `npm run prepublishOnly` | The full gate that runs before publish |

The routing engine has unit tests in `tests/router.test.ts`; the EV decision, failover,
cache-aware routing and confidence window have their own files
(`router-ev.test.ts`, `failover-turn.test.ts`, `cache-aware.test.ts`,
`confidence-window.test.ts`). Start there when you change behaviour.

## Local install (test it in pi)

The npm package is the canonical install. For local iteration against your checkout, use
pi's path install:

```bash
pi remove pi-shift-router          # avoid a duplicate plugin
pi install .                       # from the repo root; or pi install <path-to-repo>
```

After changing `src/`, rebuild and restart pi — extensions load at startup:

```bash
npm run build
```

Confirm that the runtime actually loads this checkout: the startup banner
`[ShiftRouter] vX.Y.Z loaded` must show the version in this `package.json`, and
`~/.pi/agent/settings.json` → `packages` should hold the repo path, not `npm:pi-shift-router`.
If the `packages` entry says `npm:pi-shift-router`, your changes are not running in pi at
all. `pi list` is the quick check.

## Commit and PR conventions

- Branch names: `feat/…`, `fix/…`, `docs/…`, `chore/…`, `chore/release-vX.Y.Z`,
  `hotfix/vX.Y.Z`.
- Subjects use a module prefix: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`.
- One concern per commit. A feature, a behaviour change, a migration fix and its docs are
  separate commits if a reviewer can read them separately. Fixups inside one concern are
  amended, not piled on.
- One logical change per PR. Link the issue — `Closes #N` / `Refs #N` — and say what
  changed, why, and how you tested it. Note any breaking change or follow-up work.
- Behaviour changes start in `SPEC.md`. If the change touches philosophy, architecture or
  a user-facing contract, update the spec first.

## Before you open a PR

- [ ] The local gates above pass, in order.
- [ ] CI is green (`gh pr checks`).
- [ ] The docs the change touches are updated: README / README.zh-CN / docs/CONFIG(.zh-CN) /
      docs/MODELS(.zh-CN) / docs/TROUBLESHOOTING(.zh-CN) / SPEC / CHANGELOG.
- [ ] The README head metadata (`latest`, `last-updated`) is updated if this is a release change.
- [ ] You ran the built tree in a real pi session after `npm run build`.

## License and sign-off

Contributions are licensed under the [MIT license](LICENSE). Add a `Signed-off-by:` line
to your commits with `git commit -s`. By signing off you confirm you wrote the change or
have the right to submit it under this license — the
[Developer Certificate of Origin](https://developercertificate.org/).

## Releasing (maintainers)

A release is a PR plus a GitHub Release. Do not `npm publish` from a laptop, and do not
push to `main` directly — branch protection requires a PR.

1. Branch from an up-to-date `main` after the feature PR has merged:
   `git checkout main && git pull origin main && git checkout -b chore/release-vX.Y.Z`.
2. Bump `package.json` (`npm version patch --no-git-tag-version`, or edit it by hand). The
   new version is the next one above the published npm version.
3. Add the CHANGELOG top entry (`## [X.Y.Z] - YYYY-MM-DD — <summary>`) and update the head
   metadata in both READMEs: `latest: vX.Y.Z`, `last-updated: YYYY-MM`.
4. Run the local gates, open the PR, and wait for review and a green CI.
5. After the merge, tag the merge commit and create a GitHub Release for it:

   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z — <summary>" && git push origin vX.Y.Z
   gh release create vX.Y.Z --notes-file <(sed -n '/^## \[X.Y.Z\]/,/^## \[/p' CHANGELOG.md)
   ```

   Publishing the Release triggers `.github/workflows/publish.yml`: `npm publish --access
   public --provenance` through npm Trusted Publishing (OIDC). There is no `NPM_TOKEN`
   and no OTP.

6. Verify: `npm view pi-shift-router version --registry=https://registry.npmjs.org/`
   reports the new version.
