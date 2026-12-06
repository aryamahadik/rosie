<!-- prettier-ignore-start -->

# Final design, part 8 of 9: M, file specifications (part 2: scripts, CI, docs, plan)

How each file lands, as defined in part 7:
- **(P)**: installed by the master prompt on first run, copied from `.claude/factory/` where the kit holds the file.
- **(B)**: a bootstrap card, merged in bootstrap mode.
- **(G)**: a card through the gates and a runner train.
- **(O)**: an owner or CTO action.

## M3 (continued). Orchestration group: scripts in `infra/factory/`

These rules hold for every script in this group:
- Node ESM, no new dependencies.
- Run only through npm scripts, never as plain `node`.
- JSON on stdout, with the short summary capped as stated.
- Never reads `.env` or `.dev.vars`.
- Each script has a test, `infra/ci/factory-<script>.test.mjs`. Those tests run in the existing CI-scripts step. The pin in ci-triggers stays valid because the step does not change.
- Every factory command that reaches a verdict (ok true or false, a refusal, a failed gate step) prints its JSON and exits 0. It exits non-zero only when the tool itself fails. Applies to F4's gate and check and to the F5a, F5b and F5c commands. part-7 M2.10 tells the runner to return the JSON either way. heartbeat is the one exception: its refusals exit non-zero.

| Spec | File and npm script | Card | Purpose and required behaviour |
|---|---|---|---|
| M3.5 | `wave.mjs`; `factory:wave -- make \| show <W> --sha <s> [--card <id>]` | F5b | Builds a wave from ready, rebase and culprit cards: 10 cards or fewer, May-touch sets that do not overlap, 3 migration cards or fewer, `reason_class` present, briefs 2.5K tokens or fewer, dependencies merged, a canary inserted every 20th card. At 85-97% usage it picks only rebase, culprit and audit-hole cards and replays; it refuses at 97% or more and while A-HOST is open, and prints 'database down' and starts nothing unless rosie-pg is running and healthy. wave make writes three things. ops/waves/<W>.json, with token_fnv per card. ops/waves/<W>/<id>.card.json: id, title, role, tier, lenses, gives, proves_it_with, may_touch, reads, depends_on, defaults_allowed, defaults_forbidden, reason_class, lands. ops/waves/<W>/<id>.brief.md: the A1 brief, whose last line is 'Brief token: <hex>'. make sets each picked card to building; fold returns building cards that did not queue to ready, or to their stuck or need state. npm run factory:wave -- show <W> --sha <s> prints {wave, sha, dir, ids}. npm run factory:wave -- show <W> --sha <s> --card <id> prints {id, role, tier, lenses, gives, proves_it_with, may_touch, round, sha, status, brief_path, token_fnv, check} in under 12,000 characters, where check is the FNV-1a of the other fields' JSON in that order. REPORT gains brief_token, and fnv(brief_token) must equal token_fnv. show never prints brief text. npm run factory:wave -- make --idle writes ops/PAUSED_UNTIL 1 hour ahead (unless it holds a later time) when ROSIE_UNATTENDED=1, and does nothing in an interactive session. `make` also prints `builders` for build-wave.js, the smallest of the bounds in part 2, C4: the card count, the governor's allowance (`factory:usage -- status`; part 5, H4), the concurrency cap minus 4 (minus 1 more with an attack card), the memory bound and the PostgreSQL connection budget (part 5, G3). While `ops/audit/AUDIT.json` says the audit is open, it picks only the cards part 4, F2 allows; L-tier cards with no H path and no audited dependency qualify only while an audit machine run goes |
| M3.6 | `queue.mjs` and `decide.mjs`; `factory:queue -- add <id> --sha <s> --wave <W> --reviews <file> [--hash <h>] \| companion \| list` | F5a | `add` reads the reviews file written under `ops/waves/`. With `--hash`, which build-wave.js always passes, it refuses on a mismatch (FNV-1a), catching a garbled transcription by the runner agent. It re-runs `decide()` from `decide.mjs` on the gate evidence in `ops/evidence/` plus those reviews and, for an attack card (H, with a money, booking, stop or safety lens), the attack-run record `ops/evidence/T-x/<sha>.attacks.json`, and refuses unless that says PASS for that sha. Only then does it copy the verdicts into `ops/verdicts/` (writable by scripts only) and append the card to `ops/queue/queue.jsonl`, the file F2a's runner reads. A test keeps build-wave.js's inline `decide()` identical to `decide.mjs`; decide() matches item ids exactly and returns {pass, unknown: [{review, items}], blocking} (part 3, D3). `--carry <old sha>` takes a rebase's reviews from `ops/verdicts/T-x/<old sha>.json` in place of `--reviews` and `--hash`, only when rangediff says carry (part 3, D5). `companion <id>`, which build-wave.js runs after `add` accepts an attack card, writes `ops/cards/<id>.atk.json`: role qa-eval-engineer, tier H, lenses [], `may_touch` the passing test files of every `task/<id>.atk.*` branch, `depends_on` [<id>], and notes naming each source and requiring '// regression-guard: attack tests for <id>'. The next wave builds it |
| M3.7 | `gate.mjs`; `factory:check` (G0) and `factory:gate` (G1) | F4 | The steps of part 3, D1 and D2, with the pin check (part 3, D6) in step 2. Gate clones live in `scratch/factory/gate-<n>`. Evidence goes to `ops/evidence/`. G0 prints 60 lines or fewer, G1 40 or fewer. G0 writes the stamp file. `factory:gate -- --card <id> --sha <s> --attacks` runs only step 14, the attack run, and writes `ops/evidence/<id>/<s>.attacks.json`; the full gate leaves step 14 out. The gate runs as a detached worker that holds `scratch/factory/gate-<n>/.lock`; every call waits up to 540 s (with `--wait <s>`, s seconds; workflows pass 170 in an interactive session), then prints the GATE JSON, or the same shape with running: true, ok: null and steps: []; a call for a card and sha already running attaches to it, and `--stop` kills the worker's process group and frees its clone (part 3, D2). Step 11 refuses a claim that is not re-runnable (part 3, D2 row 11) |
| M3.8 | `fails-on-main.mjs` (called by the gate) | F4 | Runs each new test file at origin/main in a scratch clone. It must fail, unless the file carries `// regression-guard: <reason>` |
| M3.9 | `train.mjs`; `factory:train -- --auto \| --probe \| --baseline \| status` | F2a | The runner (part 3, D7). Its own clone is `~/.rosie-runner/clone`. Holds a single-instance lock. Branches are `train/batch-N` with N from 348. Renumbers migrations. Dispatches and polls G2 in mode G or L, each call 9 minutes or less; mode-L G2 and the nightly start as part 3, D7 says (`--repo <runner clone>`, spawned detached, output in `ops/trains/`), and a lost run or a host or runner red is re-run once, then raises A-INFRA. `--baseline` and `--probe` start only with no train in flight, and no train is cut while they run; `--baseline` passes `--fresh`. On `--auto` it also serves `ops/audit/requests/a.json` by running `--baseline` (audit (a)), `b.json` (npm run factory:audit -- request b: npm run mutate -- all, then npm run mutate:sql when a migration merged since, detached, writing `b.result.json`) and `recheck.json` (npm run factory:audit -- request recheck, writing `recheck.result.json`). Only `status` is open to agents |
| M3.10 | `merge.mjs` (called by train) | F2b | The four checks before the merge (part 3, D7, with its refusal outcomes; check 3 reads each card's train commit 'Card <id>: <queued sha>'), then `gh pr create` and `gh pr merge --squash --match-head-commit`, then the tree-equality check. Writes the trailer blocks |
| M3.11 | `bisect.mjs` (called by train) | F2c | The invariant check first (an invariant, attack or hard-rule test that failed means A-INVARIANT, no re-run, no merge and `ops/trains/HALTED`); otherwise one flake re-run, then attribution by touched files and imports, then halving into new trains, run one after another in both modes. Innocent cards are re-queued. A host or runner red (part 3, D7) never reaches it, and a rebase-step red with a moved origin_main is cut again, never bisected |
| M3.12 | `revert.mjs`; `factory:revert -- <batch> [--apply]` | F2b | Opens a revert PR whose tree must equal the previous base tree. `--apply` belongs to the runner only |
| M3.13 | `heartbeat.mjs`; `factory:heartbeat -- --init \| --wave W --sleep 540 \| --wait <s> \| --until-merged <id> --sleep 540 \| --release` | F5b | Writes LEAD.lock in the watchdog's format: `pid=` (the heartbeat's nearest `claude` ancestor, found by walking the parent chain; when unattended it must equal `ops/shifts/current.pid`, and with none found the call fails and leaves LEAD.lock alone), `started=`, `heartbeat=`. Each call takes 540 s or less, rewriting the heartbeat every 60 s. Returns early if `ops/waves/W.result.json` exists. Prints 8 lines or fewer: elapsed time, wave counts, open alarms. F5b heartbeat additions. --wait <s> (s at most 540) sleeps, touches no lock, skips the claude-ancestor and current.pid check, and exits 0; it is the only way an agent waits, never a standalone sleep. --until-merged <id> --sleep 540 refreshes LEAD.lock like --wave and returns early, printing 'merged <sha>' when a line matching ^Task: <id>$ is on origin/main, or 'culprit' when ops/cards/<id>.json says culprit. --release removes ops/LEAD.lock and ops/HOLD. --wave exits non-zero and writes nothing when LEAD.lock names another live lead with a heartbeat under 30 minutes old. On done, its last line is the result file's text (2 KB or less). ops/HOLD uses the same pid=, started=, heartbeat= format as LEAD.lock. Only heartbeat --init writes it, only in an interactive session and only once ops/factory/INSTALLED exists. Later interactive heartbeat calls refresh it only if it exists. rosie-watchdog.sh and shift.sh start nothing while HOLD's pid is a live claude and its heartbeat is under 4 hours old |
| M3.14 | `state.mjs`; `factory:state -- fold W \| note "<t>" \| rebuild \| unpause '<words>'`, `factory:alarm -- close <id> "<words>"` | F5b | Generates `ops/STATE.md` (150 lines or fewer). `rebuild` works from the `origin/main` trailers alone. fold reads the result file: for each card it sets status, round and sha, and building cards that did not queue go back to ready, or to their stuck, need or parked state. fold is idempotent per run name plus result-file hash and prints 'already folded' on a repeat; a halted run with no result file folds by its run id. state.mjs fold writes three new lines into ops/STATE.md. 'halted in a row: <n>' counts waves that end halted or with no result file, and any other wave resets it. 'A-MODEL waves in a row: <n>'. 'merges since re-check: <n>' counts from the last RC record, or from the audit exit when there is none. When either 'in a row' count reaches 2, fold raises A-HALT2. fold also raises A-HEDGE from the result file's unknown counts and A-RATE from the reviews files |
| M3.15 | `ledger.mjs`; `factory:ledger -- commit "<m>" \| push` | F5b | Takes the mkdir lock `ops/.ledger.lock`, runs `git -C ops add -A` and `commit`, then `git -C ops push origin ledger` |
| M3.16 | `usage.mjs`; `factory:usage -- reading <pct> --resets <ISO> \| status \| calibrate` | F5b | The governor (part 5, H4). Parses `total_cost_usd` lines appended by shift.sh. A reading stores the reset time `/usage` shows; the share is the last reading plus the cost since, and with no reset time stored the reset counts as 24 hours after the last reading. status prints the share and its band (A-USAGE and A-PAUSE are bands, never alarms.jsonl lines) and 'reading due'. Writes PAUSED_UNTIL at 97%, at the reset time. calibrate runs the kill check only at 20 cards (part 5, H5) |
| M3.17 | `tier.mjs` and `tiers.json`; `factory:tier -- <paths>` | F5a | Glob tiers (part 2, B3). The highest tier wins. tiers.json also names each H glob's B3 area: money, booking, stop, safety, numbers, keys or factory |
| M3.18 | `card.mjs`; `factory:card -- new <file> [--replaces <old>] \| brief <id> \| unpark <id> '<words>' \| lesson` | F5a | Checks card JSON against the schema, the size limits and the default rules (no `size_waiver`). Builds briefs of 2.5K tokens or fewer from `reads`. card new --replaces <old> rewrites depends_on in every card that names <old>. npm run factory:card -- unpark <id> '<words>' sets a parked or need card ready and keeps its round, appends 'Unparked <YYYY-MM-DD>: <words>' to the card's notes, and is refused when ROSIE_UNATTENDED=1. `factory:lesson -- add` checks the LESSON schema |
| M3.19 | `worktrees.mjs`; `factory:worktrees -- clean` | F5c | `git worktree prune`. Removes `.claude/worktrees/*` that are merged (HEAD contained in an origin branch) or idle over 24 hours, only with a plain `git worktree remove`: never -f -f, never `git worktree unlock`, never a directory delete. It skips and reports a locked worktree, skips every worktree while ops/STATE.md lists a run in flight, and never removes one with uncommitted changes, which it reports. A gate clone is stale, and removed, only when no live process holds its lock. F5c's worktrees clean runs npm run db:sweep when package.json has it. It also itself removes rosie_rig_* and mc_* databases and rosie-merge-check-* temp clones that are over 24 hours old with no live owner, and scratch/stryker/<area>/tmp while no Stryker process runs. Its budget is 60 s |
| M3.20 | `rangediff.mjs`; `factory:rangediff -- T-x [--from <sha> --to <sha>]` | F5c | `git range-diff` between the old and new patch sets. Prints the RANGE JSON (part 3, D8): `result`, carry or rereview, and `areas`, the B3 areas (from tiers.json) of the paths that differ. Without `--from` and `--to` it compares a rebase with the branch before it (part 3, D5). With them (a fix round: the previous round's sha and this one's) it compares those two, and `areas` comes from `git diff --name-only <from> <to>`. build-wave.js uses that to decide a re-attack (part 2, C5) |
| M3.21 | `triage.mjs`; `factory:triage -- extract \| render` | F13 | Parses the "Defaults used" and "Open gaps" sections of contract READMEs into `ops/owner/items.jsonl`. `render` builds TRIAGE.md from the classified items |
| M3.22 | `phone-test.mjs`; `factory:phone-test -- plan \| check <n>` | F13 | Audit (f). Reads traces only through `npm run staging:trace`. Checks the safety line arrives within 4 s with the 988/911 fallback, the 18 s ordinary-reply limit, numbers come from slots, nothing after STOP, no secrets in the trace. Refuses to run when `ROSIE_UNATTENDED=1` |
| M3.23 | `sources.mjs`; `sources:copy`, `sources:verify` | F13 | Copies the handover folder, found by lib.mjs handoverDir() (`ROSIE_HANDOVER_DIR` when set, else the default found by walking up from the repo root; the watchdog template passes `ROSIE_HANDOVER_DIR` only when install.sh ran with it set, M3.28), into the git-ignored `sources/`. Verifies against `fixtures/master/SHA256SUMS` and `fixtures/v1/INPUTS.sha256`. Never writes into the handover folder |
| M3.24 | `preflight.mjs`, `init.mjs`; `factory:preflight [--host]`, `factory:init [--refresh-s0]` | F5c | `preflight` reports only "present" or "absent" for `.dev.vars`, the handover folder and `ops/`, and 'database: up' or 'database: down'. `preflight --host` opens and closes A-HOST (part 4, F6) through lib.mjs hostCheck(), which keeps its last result in `ops/factory/host-check.json` for the second-check rule. `init` re-creates a missing ops skeleton from `.claude/factory/ops-skeleton/`, writing only files that are absent: it never deletes or overwrites a file in the old ops repo. The one exception is init --refresh-s0, refused while ops/factory/s0/ARMED exists or when ROSIE_UNATTENDED=1: it rewrites ops/factory/s0/ from .claude/factory/s0/ and prints refreshed when a file changed |
| M3.25 | `report.mjs`; `factory:report -- daily \| recheck \| audit` | F5c | The owner report, generated from ledger data alone: merges, cost, alarms, decisions pending, ETA. No model writes it |
| M3.26 | `audit.mjs`, `calibration.mjs`; `factory:audit -- request a \| request b \| request recheck \| status \| record <step> \| record defer-d \| record defer-f`, `factory:calibration -- list \| show \| stage \| unstage \| score \| add` | F5c | `request a`, `request b` and `request recheck` write the runner's request files (`ops/audit/requests/`); `request a` and `request b` set machine_run. `status` prints each step's state and exit test, 12 lines or fewer, then 'next: <step>': the first ready step in the order (a) with calibration, (c), (e), (b), (d), (c2), (f), never 'next: f' when ROSIE_UNATTENDED=1, and 're-run (a) on <sha>' or 're-run (b) on <sha>' as part 4, F2 says. `record <step> --file <f> --hash <h>` updates `ops/audit/AUDIT.json` from a workflow's record file. A deferral needs the owner's words and the date. Access to the calibration set is by script only: `list` prints ids only, `show` the diff only, `stage` and `unstage` the local branch of one item, `score` the score file, and `add` one new item (part 7, M3.4) |
| M3.27 | `driver.mjs`; `factory:driver` | Only if S0 fails (fallback F-b) | Runs `claude -p` once per card step, with `--model`, `--max-turns`, `--max-budget-usd`, `--permission-prompts none` and `--settings`. Exports `ROSIE_UNATTENDED=1` to every `claude -p` it starts, as shift.sh does (part 6, J2), because the owner-present refusals key on it: the `deploy:staging` deny, `factory:phone-test`, `factory:audit -- record defer-d` and `defer-f`, and `factory:card -- unpark`. Also exports BASH_DEFAULT_TIMEOUT_MS=$((45 * 60000)) BASH_MAX_TIMEOUT_MS=$((240 * 60000)), as shift.sh does. Same ledger. Never `--bare`. Its test puts a stub `claude` first on PATH that records its environment and arguments, and asserts `ROSIE_UNATTENDED=1`, each flag above and no `--bare` |

### M3.28 Watchdog files

**Files:** `infra/watchdog/shift.sh`, `rosie-watchdog.sh`, `com.rosfield.rosie-watchdog.plist`, `install.sh`, `watchdog.test.sh`.

**Group and landing:** orchestration; card F1 (B).

**Changes**
- The plist becomes a template with `@CODE_DIR@`, `@HOME@` and `@PATH@`, which install.sh fills in. Both launchd templates, infra/watchdog/com.rosfield.rosie-watchdog.plist and infra/factory/com.rosfield.rosie-train.plist, keep AbandonProcessGroup true and add ProcessType Interactive. The watchdog template also gains @HANDOVER_DIR@, written as ROSIE_HANDOVER_DIR in EnvironmentVariables only when install.sh runs with that variable set. Tests read the keys with plutil -extract <key> raw on macOS only.
- shift.sh adds `ROSIE_MASTER_PROMPT` and `ROSIE_UNATTENDED=1`, and runs up to 12 sessions while each exits 0 with no pause or stop set. Its message is the shift message of part 6, J2, word for word. Next to the spawn-depth export it adds `export BASH_DEFAULT_TIMEOUT_MS=$((45 * 60000)) BASH_MAX_TIMEOUT_MS=$((240 * 60000))`.
- Session 1 of a shift writes ops/shifts/<stamp>.jsonl and <stamp>.stderr.log and logs 'started shift <stamp>: pid <pid>, output ops/shifts/<stamp>.jsonl'. Session n (2 to 12) writes ops/shifts/<stamp>-s<n>.jsonl and <stamp>-s<n>.stderr.log and logs 'started session <n> of shift <stamp>: pid <pid>, output ops/shifts/<stamp>-s<n>.jsonl'. The usage line takes total_cost_usd from the last line of type result in that session's own file. An early stop logs 'shift stopped: <reason>'.
- rosie-watchdog.sh and shift.sh start nothing while HOLD's pid is a live claude and its heartbeat is under 4 hours old (M3.13). rosie-watchdog.sh runs `npm run factory:preflight -- --host` every tick once package.json has the script (A-HOST).
- `--add-dir` is passed only if the handover folder exists.
- The prompt-file check moves from the handover prompt to the master prompt, `.claude/factory/master-prompt.md`. The kit commits it before the first run, so no `ops/` fallback is needed.
- The old job on the host is unloaded in Phase 0 (part 6, I1 step 0); install.sh loads the new template when S0 asks (master prompt 4.7; never before F1).
- STALE_AFTER stays 1800 and every existing flag stays.

**Fallback F1b** (only on the CTO's approval after S0-1 fails): a shift also counts as alive if its output `.jsonl` grew within 1,800 s.

**Constraint.** The 528-line self-test is extended, never shortened.

### M3.29 `infra/factory/com.rosfield.rosie-train.plist` and `infra/factory/install-train.sh`

**Group and landing:** orchestration; card F2a; installed by the CTO on the host (O).

**Contents**
- StartInterval 600, RunAtLoad, AbandonProcessGroup true and ProcessType Interactive (PLIST_KEYS, M3.28); tests read the keys with `plutil -extract <key> raw` on macOS only.
- Runs `npm run factory:train -- --auto` in the code folder.
- Logs to `ops/trains/runner.log`.
- The installer checks paths the way `install.sh` does.

### M3.30 `package.json` scripts only

**Group and landing:** orchestration; cards F1 to F13.

**Adds**
- `factory:*`, as listed above.
- `test:watchdog` (F1).
- `test:agent`.
- `bundle:check`.
- `sources:copy` and `sources:verify`.
- `mutate`, `mutate:sql`, `mutate:line`.
- `gold:generate` and `eval:smoke`.

**Constraints**
- No change to existing script lines, except `pretest` validators skipping by stamp (M4.6) and `test:integration`, which F7 extends to run the `integration-serial` project after `integration` (M4.2).
- `engines` stays the same.
- No dependency change, except F11's two pinned Stryker devDependencies, installed by the CTO on the host.
- Script lines count as H tier.

## M4. CI group

### M4.1 `db/repo/test-db.ts`

**Card:** F7 (G).

**Changes**
- A template database, made once under advisory lock `rosie-test-db-migrate`. Templates are rosie_it_tmpl_<16 hex>: the first 16 hex characters of the sha256 of the migration files' names and bytes, read from MIGRATIONS_DIR when that variable is set. A template is cloned only once its pg_database.datistemplate is true.
- `CREATE DATABASE … TEMPLATE …` for each file. From F7, per-file test databases are rosie_it_f_<8 hex>. Each is held by the session advisory lock 'rosie-it-db:<name>' on one maintenance-database connection until drop().
- `{fresh: true}` opts a file out.
- Each file's pool is capped at 6.

**Constraint.** drop() drops no database. Before CREATE DATABASE, when more than 300 rosie_it_f_* databases exist, it drops each one whose lock pg_try_advisory_lock takes, with a plain DROP DATABASE. npm run db:sweep (infra/scripts/db-sweep.mjs, F7) drops rosie_it_f_* databases whose lock it can take, and rosie_it_tmpl_* databases whose hash differs from origin/main's, that are over 24 hours old and have no connection; F5c's worktrees clean runs it (M3.19).

### M4.2 `vitest.config.ts` and `infra/ci/vitest-timeouts.test.mjs`

**Card:** F7.

**Changes**
- A new `integration-serial` project, holding the files tagged `// @serial-db`, with `fileParallelism: false`.
- `integration` runs files in parallel.
- The 30 s limits and the `VITEST_MAX_WORKERS` rule are unchanged.

**Constraint.** The pin test is rewritten in the same PR. It still proves 30 s everywhere and serial files where they are tagged.

### M4.3 `infra/docker-compose.yml`, `infra/ci/pg-tune.mjs`, the two workflows, and `infra/ci/ci-postgres-service.test.mjs`

**Card:** F8.

**Changes**
- Non-durable flags and `max_connections=300` locally.
- The same settings in CI through a tuning step in both workflows.

**Constraints**
- The service block stays identical in `ci.yml` and `merge-check.yml`.
- The ci-triggers rule that every ci step appears in merge-check is kept.

### M4.4 `infra/ci/local-merge-check.mjs` and its test

**Card:** F9.

**Changes**
- Steps get `VITEST_MAX_WORKERS` = max(3, min(floor(cores / 2), 8)), for local G2 and the baseline (part 5, G3's connection budget).
- A persistent clone under `scratch/ci/clones/<hash>`, keyed by the rebased head's package-lock.json, reset with `git clean -xfd -e node_modules`. A run takes `scratch/ci/clones/<hash>.lock` with its pid (stale-pid check); when a live run holds it, the run uses a fresh mkdtemp clone. `--fresh` always uses a fresh clone (train --baseline passes it).
- `--workflow-from-branch` reads merge-check.yml from the branch head instead of origin/main, for mode L's second G2 run when a train changes `.github/workflows/` (part 3, D7).
- A JSON timing file.
- `run-name` is accepted.

**Constraints**
- Steps still get no git, GitHub, Cloudflare, npm, database or key variables.
- Ctrl-C behaviour is kept.

### M4.5 `.github/workflows/merge-check.yml` and `infra/ci/ci-triggers.test.mjs`

**Cards:** F9 adds `run-name: merge-check ${{ inputs.branch }}`. F10 (mode G only) adds the shard jobs and the summary.

**Constraints**
- `workflow_dispatch` only.
- The branch regex is unchanged.
- `contents: read`.
- No secrets.
- The ci-triggers wording becomes "a run step of some merge-check job".
- `ci.yml` stays push-to-main only, with exactly one job, `checks`.

### M4.6 `infra/build/tool-api-validators.mjs` and its test

**Card:** F9.

**Change.** Skips the build when a stamp of input hashes, kept outside git in `scratch/`, matches.

**Constraint.** A missing or stale stamp always triggers a rebuild.

### M4.7 `infra/ci/invariant-guard.mjs` (`guard:invariants`) and `.claude/factory/invariants.json`

**Card:** F4.

**Contents.** The list of hard-invariant test files and test names for R1-R6.

**Behaviour.** The guard fails if any listed test disappears, is skipped, or if the count falls.

**Constraint.** Changes to `invariants.json` are H tier and may only add entries.

### M4.8 Lints and structure tests

**Files:** `infra/lint/rosie-rules.mjs`, `infra/lint/baseline.json`, `eslint.config.mjs`, `infra/ci/structure-*.test.mjs`.

**Card:** F12.

**Contents.** The rules of part 5, G1. Each message states the fix, for example: "send through dispatch/limit8/send(); direct adapter sends skip STOP".

**Constraint.** The baseline counts may only fall (ratchet).

### M4.9 Mutation tooling

**Files:** `stryker/{money,booking,stop,safety}.conf.json`, `infra/mutation/mutate-sql.mjs`, `infra/mutation/mutate-line.mjs`, `tests/mutation/EQUIVALENT.md`.

**Card:** F11. The CTO runs the install of the two pinned packages on F11's branch.

**Contents**
- Each config covers its area's files (28, 17, 44 and 13), uses the Vitest runner, and sets `incremental: true` and `thresholds.break` from part 4, F2(b).
- F11's Stryker configs: concurrency max(2, host.perf_cores - 2), read from ops/factory/phase0.json. tempDirName is scratch/stryker/<area>/tmp; the incremental file and reports stay in scratch/stryker/<area>/. cleanTempDir is 'always'. mutate.mjs holds scratch/stryker/.lock, and npm run mutate:line prints busy and exits 3 at once while it is held. Results keep the killed and timeout counts apart, and audit status and the re-check print both.
- `npm run mutate -- <area> --stop` kills a run's process group.
- `mutate-sql` targets EXCLUDE (0008, lines 65 and 67), the capacity CHECK (lines 29-32), and `phones_stop_closes_chat` (0004, lines 56-57). It writes each mutant as edited migration copies under `scratch/mutate-sql/<k>/` and runs the guarding integration files with `MIGRATIONS_DIR` set to that folder; a copy that does not migrate is invalid, never killed. It never connects to a `rosie_it_tmpl_*` database, and it removes the templates its copies made.
- In `EQUIVALENT.md`, each row is signed by the auditor.

### M4.10 `tests/attack/<area>/*.test.ts`

**Landing:** audit (c) and attacker cards (G).

**Constraints**
- Each test states its scenario in its title.
- A test that passes is kept as a regression test.
- These tests count as invariant tests once merged.

### M4.11 Gold-set generator and seed

**Files:** `evals/src/gold/generate.ts`, `evals/gold/seed/j1-*.json`.

**Card:** G-1 (G).

**Contents**
- Items are built from `fixtures/master` steps and bundle lines, carrying their provenance.
- Labels are marked provisional until J-18 and J-19.
- No real customer data (R7).

### M4.12 `tests/scenarios/j1-live-steps.scenario.test.ts`

**Card:** J1-SCN-01 (G).

**Contents.** The 11 live steps, run end to end on bundle v3.1 with test doubles, in the `scenario` project.

## M5. Docs group

| Spec | File | Card | Contents and constraints |
|---|---|---|---|
| M5.1 | `CLAUDE.md` | F14 | The kit commits it with a resume block at the top: only the main interactive session that the owner or the CTO started, when told "resume the build and run its workflows", "resume" or "resume the build" as a plain message (not `/resume`), reads `.claude/factory/master-prompt.md` and follows it; subagents and unattended shifts ignore the block. After only resume or resume the build, the lead asks once before any Workflow call (master-prompt section 3). F14 then makes it a map of 40 lines or fewer, checked by `infra/ci/claude-md.test.mjs` (40 lines or fewer, and the file still begins with the resume block word for word; run by test:ci-scripts): build, test and factory commands; where the rules live; misleading code to watch for; the resume block, the one-command Bash rule and the never-open-keys rule, kept word for word. The kit's copy of the repo text stays exact until then, so F14 is also where the Read-tool line loses its fixed CLI version ("Claude Code 2.1.319 has neither"): it keeps the rule to list a folder with `ls`, and says the host's CLI version is the one recorded in `ops/factory/phase0.json` and checked at every session start (part 9, N2 section 5) |
| M5.2 | `docs/factory/README.md` | F14 | A first version ships with the kit; F14 brings it up to date. How the factory works, with rule ids (R1-R9, I1-I10), the alarms, the owner checklist and the runbook (resume, pause, revert, probe). No secrets |
| M5.3 | `COMMIT_HISTORY.md` | F14 | A frozen header ("frozen at commit 946; trailers and ops ledger replace it"). The file stays, because `phone-scan-exceptions.mjs:215` names it |
| M5.4 | `infra/ci/README.md` | F14 | Modes G and L, the probe, the true visibility once Phase 0 has read it, and the runner as the only merger |
| M5.5 | `docs/adr/<n>-factory-v2.md` | F14 | ADR-021, the decision record for the new factory, for the CTO to ratify. The kit ships the draft at `docs/factory/adr-0021-factory-v2.md`, which says: 'Number provisional: F14 assigns the final number when it moves this record into docs/adr/.' F14 takes the lowest number at or above 0020 that docs/adr/ does not use and ops/DECISIONS.md does not reserve, and uses it in the file name, the title, the docs/adr/README.md row and every link in its may_touch |
| M5.6 | `.worktreeinclude`, `.gitignore` | F13 | Add `sources/` to both. Keep the comment that keys never go in `.worktreeinclude` |

## M6. Plan group: the private ops ledger

| Spec | Path | Lands | Format |
|---|---|---|---|
| M6.1 | `ops/STATE.md` | (P), then by script | Part 3, E3. 150 lines or fewer. The old lead's file is kept as `ops/legacy/STATE-2026-11-28.md` |
| M6.2 | `ops/cards/*.json`, `ops/backlog/backlog.jsonl`, `ops/epics/*.md` | (P) for the F cards, copied from `.claude/factory/bootstrap/`; later by the planner through `factory:card` | Part 2, B4 schema. The old lead's `.md` cards stay beside them |
| M6.3 | `ops/waves/W-NNN.json`, `.result.json`, `.record.json`, `<W>/<card>.card.json`, `<W>/<card>.brief.md`, `<W>/<card>-<sha>.claims.json`, `<W>/<card>-<sha>.reviews.json`; `ops/queue/queue.jsonl`; `ops/trains/batch-N.json`; `ops/evidence/T-x/<sha>.json`; `ops/verdicts/T-x/<sha>.json` | By script; result, record, claims and reviews files by a runner agent | Part 3, D8 schemas; queue lines `{card, sha, wave, tier, migration, queued_at}`. ops/waves/<W>.result.json is {wave, halted, why, cards: [{card, state, round, sha, findings: <count>, unknown: <count>, reviews: <path of that round's ops/waves/<W>/<card>-<sha>.reviews.json>}]}, 2 KB or less, with a null slot named by its card id, written as the workflow's very last call on every exit path |
| M6.4 | `ops/usage/usage.jsonl` | (P), then shift.sh and `factory:usage` | `{ts, source, cost_usd \| pct, shift}` |
| M6.5 | `ops/owner/{DECISIONS-NEEDED.md, TRIAGE.md, items.jsonl, REPORT-<date>.md}` | (P), then by script | Generated, at most 2 pages each. `DECISIONS-NEEDED.md` opens with the day-1 asks (part 6, I2) |
| M6.6 | `ops/audit/AUDIT.json`, `rules-map.json`, `requests/a.json`, `requests/b.json`, `requests/recheck.json` and their `.result.json` files | (P), then `factory:audit` and the train runner | Per step: status, exit test, evidence, deferral (by owner, in chat, with the date) |
| M6.7 | `ops/calibration/` | Built by `calibrate.js` in week 1 | 40 diffs with expected verdicts. Agents denied Read |
| M6.8 | `ops/inflight/replays.json`, `ops/inflight/after-audit.json` | (P) | Part 6, I5: trains R1-R4 with the exact commands and pins; the T-1357 re-card waits in `after-audit.json` until the audit has exited |
| M6.9 | `ops/lessons/LESSONS.jsonl` | Compounder, through `factory:lesson` | LESSON schema |
| M6.10 | `ops/factory/{INSTALLED, phase0.json, mode.json, s0/ARMED, s0/RESULT.json}` | (P) and by script; INSTALLED last | Install record, Phase 0 (with the old ops HEAD and the `claude --version` output), mode G or L, the S0 marker and results (with `cli`, the CLI version S0 proved; part 6, I4). There is no prompt copy here: the prompt is committed at `.claude/factory/master-prompt.md` |
| M6.11 | The old lead's files: `ops/plan/` (00-08, including `03-tasks.md` and `04-dag.json`), `QUESTIONS.md`, `DECISIONS.md`, `BOARD.md`, the `.md` cards in `cards/`, `reviews/`, `releases/`, `shifts/`, `legacy/` | Already on the host (the old lead's private repo) | Kept as they are and never rewritten; read as the source for resuming (part 2, B5; part 3, E1) |

<!-- prettier-ignore-end -->
