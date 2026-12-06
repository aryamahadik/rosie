<!-- prettier-ignore-start -->

# Final design, part 5 of 9: G (tests, CI, host), H (usage and cost) and L (today versus new)

## G. Tests, CI and host

### G1. Speed cards

All speed cards are H tier and each is at most 400 production lines. Each changes its pin tests in the same PR (invariant I6).

| Card | Change | Pins changed in the same PR |
|---|---|---|
| F7 Template database | In `db/repo/test-db.ts`, `createTestDatabase()` (around line 253) migrates once into a template, under advisory lock `rosie-test-db-migrate`. Each test file then gets `CREATE DATABASE … TEMPLATE …` instead of a migrate.mjs spawn.<br>- From F7, per-file test databases are rosie_it_f_<8 hex>. Each is held by the session advisory lock 'rosie-it-db:<name>' on one maintenance-database connection until drop().<br>- Templates are rosie_it_tmpl_<16 hex>: the first 16 hex characters of the sha256 of the migration files' names and bytes, read from MIGRATIONS_DIR when that variable is set. A template is cloned only once its pg_database.datistemplate is true.<br>- npm run db:sweep (infra/scripts/db-sweep.mjs, F7) drops rosie_it_f_* databases whose lock it can take, and rosie_it_tmpl_* databases whose hash differs from origin/main's, that are over 24 hours old and have no connection.<br>- `{fresh: true}` opts a file out.<br>- Files tagged `// @serial-db` run in a new `integration-serial` project, one file at a time.<br>- The `integration` project runs files in parallel, with each file's pool capped at 6 connections. | `infra/ci/vitest-timeouts.test.mjs`: the tests "integration runs its files one at a time" and "only the integration project sets fileParallelism" are rewritten for the two projects. The 30 s limits stay |
| F8 Non-durable PostgreSQL | The `infra/docker-compose.yml` command adds `-c fsync=off -c synchronous_commit=off -c full_page_writes=off -c max_connections=300`.<br>CI gets the same settings from `infra/ci/pg-tune.mjs` (ALTER SYSTEM, then restart). Adding that step to both workflows is unverified [I]; if a mode-G trial fails, CI keeps durable settings. | `ci-postgres-service.test.mjs`: the service block stays identical in both files. ci-triggers: the new step goes into both `ci.yml` and `merge-check.yml` |
| F9 Local merge-check | `infra/ci/local-merge-check.mjs`:<br>- sets `VITEST_MAX_WORKERS` to max(3, min(floor(cores / 2), 8)) for local G2 and the baseline; the cap of 8 keeps one run at 48 connections or fewer (8 workers x 6) within G3's budget;<br>- reuses a persistent clone under `scratch/ci/clones/<hash>`, keyed by the rebased head's package-lock.json, cleaned with `git clean -xfd -e node_modules`. A run takes `scratch/ci/clones/<hash>.lock` with its pid (stale-pid check); when a live run holds it, the run uses a fresh mkdtemp clone. `--fresh` always uses a fresh clone (train --baseline passes it);<br>- `--workflow-from-branch` reads merge-check.yml from the branch head, for mode L's second G2 run when a train changes `.github/workflows/`;<br>- writes per-step timings as JSON;<br>- ignores `run-name`.<br>`merge-check.yml` gains `run-name: merge-check ${{ inputs.branch }}`.<br>`infra/build/tool-api-validators.mjs` skips its build when an input-hash stamp matches (today it builds about 5 times per check). | `local-merge-check.test.mjs`: allowed step environment, and the reader accepting `run-name`. `tool-api-validators.test.mjs`: the stamp |
| F10 Shards (mode G only) | merge-check jobs:<br>- static: format, lint, typecheck, contracts, guards<br>- unit 1/2 (`--shard`)<br>- workers<br>- integration 1/3, 2/3, 3/3<br>- scenario plus e2e<br>- scripts<br>- the existing parity ×3<br>- summary (`needs:` all) | ci-triggers test "every run step of ci's job is also a run step of merge-check's merge-check job" becomes "…of some merge-check job". The local-merge-check step lists are kept per job; locally the jobs still run one after another |
| F12 Lints with fix-text messages | `infra/lint/rosie-rules.mjs`:<br>- `rosie/send-through-limit8`<br>- `money-needs-bound-yes`<br>- `no-routine-text`<br>- `no-model-numbers`<br>- `layer-imports`<br>- `no-forbidden-green` (no `.skip`, `.only`, `.todo` or `expect(true)`)<br>`infra/lint/baseline.json` is a ratchet: its counts may only fall.<br>`infra/ci/structure-*.test.mjs` adds: file-size (new files 3,000 lines or fewer; today's large files are listed), notbuilt-has-task, handler-schema, invariants, map-links. | `eslint.config.mjs` wiring. Structure tests run in the existing CI-scripts step |

**Agent-facing output**
- New npm script `test:agent`: `vitest run --reporter=dot --silent`, with the full JSON log written to `scratch/factory/logs/`.
- `factory:check` prints 60 lines or fewer; `factory:gate` prints 40 or fewer.
- `BASH_MAX_OUTPUT_LENGTH=12000`, against today's 30,000.

### G2. Mode G or mode L, decided by a probe

**The probe.** `npm run factory:train -- --probe` is run by the runner, never by an agent. It starts only with no train in flight, and no train is cut while it runs. It pushes `train/probe-actions-<n>` at origin/main and dispatches merge-check.
- If a job starts within 10 minutes and finishes, the mode is **G**.
- Otherwise it is **L**.

The result goes in `ops/factory/mode.json`, and the probe repeats weekly.

| | Mode G | Mode L |
|---|---|---|
| Runs on | GitHub runners, parallel shards (F10) | The host, local merge-check (F9), one train after another |
| Merge-check time [E] | 12-18 minutes on public 4-vCPU runners; slower on private 2-vCPU | 15-25 minutes after F7-F9 |
| Needs | Actions turned on, and minutes | Nothing beyond the host |

**Minutes in mode G.** Public repos get standard runners free. A private repo on the Free plan has about 2,000 minutes a month. The fixed shape needs about 1,400-2,800 minutes for the whole build [R w4 E2]. Any paid minutes are spend, which is an owner decision. The repo is public (verified after the design was written), so mode G costs nothing. The probe still runs, because it is what shows that Actions starts and finishes jobs at all.

**Main CI** (`ci.yml` on push to main) runs on GitHub whenever Actions works. If it does not, the nightly is the cross-check. Mode-L nightly: train.mjs creates train/nightly-<YYYY-MM-DD> (UTC date) at origin/main in the runner's clone, then runs npm run merge-check:local -- train/nightly-<YYYY-MM-DD> --repo <runner clone> from the code folder. It runs only when no train is in flight, and no train is cut until it ends. A red nightly re-runs once on the same sha: a green re-run reverts nothing, a host or runner red raises A-INFRA and never reverts, and any other red raises A-MAINRED, which reverts the newest merged train only when it is the proven cause and otherwise writes one MR-<n> defect-on-main card (part 3, D7).

### G3. The host

| Need | Why |
|---|---|
| Node 22.12 or later, npm 10 or later | package.json `engines` [V] |
| Docker with a native PostGIS 17-3.5 image | The emulated amd64 image crashed 6 times in Nov 23-24 [R] |
| gh CLI signed in with repo write | Already signed in on the host; Phase 0 checks it with `gh auth status` |
| The Claude Code CLI version that S0 proved | Background updates are off (`DISABLE_AUTOUPDATER=1`), and every session start compares `claude --version` with S0's record, re-running S0 on a change (part 6, I4). One subscription account, no API key |
| 12 or more cores; 48-64 GB RAM | 6 builder worktrees running tests, 2 gate clones, local G2, PostgreSQL, and lint's 8 GB heap |
| 250-500 GB SSD | Each worktree with its own node_modules takes about 2-3 GB [E]. node_modules is never symlinked, because 104 files import `@rosie/*` workspaces |
| macOS, always on, wired network | launchd jobs. A Linux host would need the watchdog ported to systemd, which is out of scope |
| PostgreSQL connection budget | (builders running integration + gate slots + 1 G2 + 1 mutation run) x workers x 6 stays under 250 of F8's 300. F7 caps each test file's pool at 6 connections, F9 caps a local G2 or baseline at 8 workers, and wave make's builder count keeps the sum inside the budget (part 2, C4). Test files side by side have already passed PostgreSQL's default of 100 (`vitest.config.ts`) |
| Memory bound | Builders are capped at floor((host.mem_gb - docker.mem_gb) / (2 x max(host.lint_peak_gb, host.tsc_peak_gb))) - 2, at least 1. Phase 0 measures lint's and typecheck's peak memory with `/usr/bin/time -l` and records docker.mem_gb (part 6, Phase 0). It is a cap on the wave, never a wait inside G0 or G1 |
| Bounded disk | The CTO sets Docker Desktop's disk limit (OD-dockerdisk), and phase0.json records it as docker.disk_limit_gb; Phase 0 records host.disk_free_gb and checks the 50 GB floor against that limit. `npm run factory:worktrees -- clean` (card F5c) runs npm run db:sweep and removes rosie_rig_* and mc_* databases and rosie-merge-check-* temp clones over 24 hours old with no live owner, and Stryker's tmp folders while no Stryker process runs |
| Host check | A-HOST (part 4, F6): `npm run factory:preflight -- --host` runs every watchdog tick. Free disk under 50 GB, Docker not running, or rosie-pg not running and healthy opens it at once; memory free under 10 percent opens it on the second failing check in a row. While it is open, no wave, audit step, G2, nightly or baseline starts |

**The host is the CTO's own Mac** (confirmed after the design was written), where the old build ran. It already holds the code folder with `ops/` and `scratch/`, the handover folder, `.dev.vars`, a signed-in gh and Docker. Phase 0 checks Node 22.12 or later and never assumes it. If the Mac has fewer cores or less memory than the table asks, the concurrency cap and builder slots scale down (part 2, C4), and mode G keeps G2 off the Mac.

**What does not qualify.** The owner's M3 Mac with 8 GB and Node 20.17.

**Secrets on the host.** The only secret material is `.dev.vars`, placed by the CTO and already on the host. It is git-ignored, and agents are denied reading it.

## H. Usage and cost

### H1. Unit costs

**Prices per million tokens**

| Model | Input | Output | Cache read | 5-minute cache write |
|---|---|---|---|---|
| Opus 5.5 | $4 | $20 | $0.20 | $5 |
| Sonnet 5.5 | $2 | $10 | $0.10 | $2.50 |
| Haiku 5.5 (prompt 100K or less) | $0.10 | $0.50 | $0.01 | – |

**Builder, using design A's measured shape**

| Item | Volume | Sonnet | Opus |
|---|---|---|---|
| Cache read | 3.2M | $0.32 | $0.64 |
| Cache write | 0.25M | $0.625 | $1.25 |
| Uncached input | 0.05M | $0.10 | $0.20 |
| Output | 80K | $0.80 | $1.60 |
| **Total** | | **$1.85** | **$3.70** |

**Other agents [E]**

| Agent | Cost per run |
|---|---|
| Opus reviewer (1.2M read, 0.08M write, 15K out) | about $0.90 |
| Sonnet reviewer | about $0.45 |
| Security reviewer | about $0.90 |
| Invariant attacker (on about half of H cards) | about $2.80 |
| Runner call | about $0.02 (about $0.05 per card) |

**Shared cost per card, about $1.00 [E]:** lead $0.15, compounder $0.10, planner and critic $0.20, canary $0.08, honesty audit $0.15, re-check $0.35.

### H2. Cost per card by tier

The rework factor is 1.15: a 16% chance of round 2 and 5% of round 3, each round costing about 60% of a first pass [R r1].

| Tier | Calculation | Per card |
|---|---|---|
| L | (1.85 + 0.45 + 0.05) × 1.15 + 1.00 | $3.70 |
| M (90% Sonnet builder) | (1.85 + 0.90 + 0.05) × 1.15 + 1.00 = $4.22 | |
| M (10% Opus builder: ai and action-layer) | (3.70 + 0.90 + 0.05) × 1.15 + 1.00 = $6.35 | |
| M, average | | about $4.43 |
| H | (3.70 + 0.90 + 0.90 + 0.05) × 1.15 + 0.5 × 2.80 + 1.00 | $8.78 |
| **Weighted (40% L, 40% M, 20% H)** | | **about $5.0**, range $4-6 |

### H3. Totals

| Case | Cards | Per card | Cards subtotal | One-time | Total |
|---|---|---|---|---|---|
| P50 | 730 | $5.0 | $3.65K | about $1.15K | **about $4.8K** |
| P80 | 850 | about $5.3 | about $4.5K | $1.3K | **about $6.0K** with the tail |
| Pessimistic | 940 | about $6.0 | about $5.6K | $1.4K | **about $7.0K** |

**One-time costs:** bootstrap cards about $150, S0 about $60-100, audit about $500-700, calibration set about $80, gold seed about $60, in-flight landing about $55, backlog rebuild $0-300 (only if ops is lost).

**Weeks of usage at 100% of weekly capacity C**

| Case | C = $2.0K | C = $2.5K | C = $3.0K |
|---|---|---|---|
| P50 | 2.4 | 1.9 | 1.6 |
| P80 | 3.0 | 2.4 | 2.0 |
| Pessimistic | 3.5 | 2.8 | 2.3 |

C is inferred at $2.0-3.0K a week [R w4]. Under the governor (80%), divide by 0.8.

### H4. The usage governor

**Inputs.** `npm run factory:usage` reads `ops/usage/usage.jsonl`. It holds:
- the `total_cost_usd` of each shift session, which shift.sh takes from the last line of type result in that session's own stream-json file;
- the readings of `/usage`, entered as `npm run factory:usage -- reading <pct> --resets <ISO>` at calibration points, each appended as {ts, source: "reading", pct, resets}.

**The share.** The share is the last reading's pct plus 100 x the cost since that reading / C, where C = 100 x delta cost / delta pct between the last two readings of one week (C = $2.5K until such a pair exists). With no reset time stored, the reset counts as 24 hours after the last reading. `npm run factory:usage -- status` prints the share and its band, 'reading due' once the stored reset has passed with no newer reading, 'no cost lines since <ts>' when an interactive session ran after the last cost line, the agent calls by model from the result files, and the cards merged through build-wave.js counted toward 10, 20 and the 30-card stop.

**Weekly budget.** 0.8 × C. The daily budget is 0.8 × C / 7, about $286 at C = $2.5K.

| Share of the week used | What runs |
|---|---|
| Under 80% | Normal waves |
| 80-85% | Waves shrink to 5 cards |
| 85-97% (A-USAGE) | wave make admits only rebase, culprit and audit-hole cards and replays. An audit step is ready only when the share plus the step's part 4 estimate stays under 97%: (b) $200, (c) and (c2) $250, (e) $25 |
| 97% or more (A-PAUSE) | Nothing: wave make refuses, and PAUSED_UNTIL is set to the reset time; the watchdog already obeys it |

A-USAGE and A-PAUSE are bands printed by factory:usage -- status, never alarms.jsonl lines.

**Calibrating C.** After 10 and after 20 cards, divide the change in measured cost by the change in /usage percentage.

**If S0 shows that `total_cost_usd` leaves out workflow agents:** estimate cost as agent calls × model × the tier averages, until telemetry is wired.

### H5. Kill check after 20 cards

`npm run factory:usage -- calibrate` recalibrates C at 10 cards and runs the kill check only at 20, counting cards merged through build-wave.js. It needs a `/usage` reading under 1 hour old and refuses without one or across a reset; an unattended lead that meets a refusal adds an owner item and carries on. It appends {ts, source: "killcheck", per_card_pct, threshold, pass} to `ops/usage/usage.jsonl`.

**Pass conditions**
- per_card_pct is 0.24 or less (the recommended default, OD-killcheck): the change in `/usage` pct between the reading before the first of the 20 cards and the 20-card reading, divided by the cards merged through build-wave.js in between. That is at least 40% below the old baseline of about 0.31-0.40% of a weekly limit per task (250-320 tasks a week).
- No A-REVIEW and no A-CALIB alarm raised in alarms.jsonl during that window.
- Rework (the round-2 share, as A-REWORK measures it) at or below 30%.

**If it fails,** new waves stop, and the owner picks one of:
1. More Sonnet routing.
2. Fewer review lenses on L cards.
3. The F-b driver.
4. Accept the measured cost.

### H6. Throughput and calendar

**Throughput bounds**
- **Usage:** about 57 cards a day under the governor at C = $2.5K.
- **Merging:** about 180-240 cards a day.
- **Builders:** slots scale with the governor and the ready list, within the concurrency cap (part 2, C4); 6 slots give about 140 a day.

So usage and the dependency order bind, not the machine.

**Planned pace.** 35-45 cards a day.

**P50 calendar, about 5-6 weeks** (revised after the design, which said about 6)

| Week | Work |
|---|---|
| 1 | Days 1-2: the CTO's setup on the host, about a day (Phase 0, the bootstrap cards, the two installers), then S0 and F6. The owner starts the day-1 asks. The audit starts |
| 2 | Audit ends (3-5 days), in-flight landing, speed cards |
| 3-5 | Build |
| 6 | Hardening and lanes waiting on owner items |

**Best case, about 3.5 weeks:** only if the outside items in the day-1 asks (part 6, I2) start on day 1, the usage estimate holds and the kill check passes.

**P80, about 8 weeks:** 850 cards, plus waiting on owner decisions and on J-items.

## L. Today versus new

| Measure | Today | New | Basis |
|---|---|---|---|
| Sessions per task | About 2.9, nearly all Opus | About 4.7: about 1.7 Haiku runner calls (about $0.05 in all) and about 3 Sonnet or Opus | Today: about 2,000 sessions for 692 tasks [R r3]. New: build 1, gate runner 1, reviewer 1, security 0.2, attacker 0.1, fix rounds 0.6, queue and ledger runners 0.6, compounder 0.2 |
| Full-suite runs per task | 4 or more, plus a CI run for the history commit (about 5) | About 0.6: G2 0.4 plus main CI 0.2 | [R r3 section 2.1]. w4 T9 formula: trains of 6 at a 5% break rate give 0.40 runs per card; one main-CI run per train of about 5 |
| Merge-check time | 36-45 minutes; train 342 cut at 45 | 12-18 minutes in mode G; 15-25 in mode L | Trains 341 and 342 [R]. New is an estimate after F7-F10, measured in audit (a) |
| Merge throughput ceiling | About 2-2.4 tasks an hour | About 7.5-10 cards an hour | One check at a time, 1.49 tasks per train [R r3]. 60 / (15-20 minutes × 0.4 runs per card) |
| Cost per task | $9.7-12.6 (API equivalent) | About $5.0 (L $3.7, M $4.4, H $8.8) | w4 E3; H2 |
| Tasks per week of usage | About 250-320 early on; the limit was hit twice | About 500 at 100% of C = $2.5K; about 400 under the governor | Brief's usage calibration; C / $5.0 |
| Weeks of usage for the remaining work | About 2.9-3.7 (730 × $9.7-12.6 / $2.5K), before any slowdown | About 1.9 at P50 (2.4 at C = $2.0K); 2.4 at P80 | H3 |
| Calendar time | About 9-10 weeks at the Nov 17-28 pace of about 77 merges a week | About 5-6 weeks at P50 (about 3.5 in the best case), 8 at P80 | w4 E5; H6 |
| Lead context | One long session absorbing about 2,000 reports | Under 60K tokens per wave session | B; C3 |
| Owner time | Not measured; decisions came late (the Dec 3 launch date passed) | About 1-1.5 hours in week 1, then about 15 minutes a day, plus about a day of CTO setup on the host; the owner sets a new launch date | Part 6, I7 |

<!-- prettier-ignore-end -->
