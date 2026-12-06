<!-- prettier-ignore-start -->

# Final design, part 4 of 9: F, the quality system

## F1. Rules that never bend

### Product hard rules

These are enforced by code and by tests that are never quarantined. File references are to the repo.

| # | Rule | Enforcing code and tests |
|---|---|---|
| R1 | A bound yes before any charge | `actions/src/gate/limit-3/exact-yes.ts`; `actions/src/domain/payments/yes.ts` (`requireBoundYes`) |
| R2 | No double booking | `db/migrations/0008_core_reservations.sql`: EXCLUDE gist constraints at lines 65 and 67, capacity CHECK at lines 29-32. Limits 4 and 5. `db/repo/reservations.int.test.ts` lines 277-372 and 425-440 |
| R3 | No text after STOP beyond what the stopped flag allows: only the stop (or START) reply, safety lines (send class safety, past any opt-out) and a new booking's texts after a fresh yes from that phone | `actions/src/domain/flags/stopped.ts` (lines 1-7, the stopped flag's invariant). `db/migrations/0004_core_handles_phones.sql`: `phones.stopped` (line 45) and CHECK `phones_stop_closes_chat` (lines 56-57). Also `runtime/src/dispatch/limit8/limit8.ts`, `actions/src/finalize/checks/opt-out.ts`, the flags and the stop home |
| R4 | The safety line arrives within 4 s, with a 988/911 fallback | `runtime/src/safety/arrival.ts` |
| R5 | The model never writes a number a person reads | `actions/src/finalize/slots/` |
| R6 | Each field reaches only its audience | `actions/src/finalize/claim-check/audience.ts` |
| R7 | No real customer data | Seeds come only from fixture set v1. The phone scan keeps real numbers out of tracked files |
| R8 | Keys stay out of git, worktrees, CI, logs, prompts and cards | Agents never run the secrets scripts. `SEALING_WRAP_KEY`, `PROOF_CODE_HASH_KEY` and `TEST_PHONE_WEBHOOK_SECRET` are never regenerated: replacing them orphans sealed data or voids sign-in codes |
| R9 | The handover's ten hard rules apply as written | Audit (d) maps each rule to an enforcing line and a test |

### Factory invariants

| # | Invariant |
|---|---|
| I1 | Only the train runner merges, as one squash per train. The tree is checked after the merge |
| I2 | No force pushes. Agents never push to main. Only the runner pushes `train/*` |
| I3 | Code computes every verdict. A builder never judges its own work. Reviewers never see builder prose |
| I4 | Only scripts write evidence. G2 re-runs everything on the exact tree that merges |
| I5 | Hard-invariant tests are never quarantined. The invariant-test count never falls (`guard:invariants`) |
| I6 | Every CI change edits its pin test in the same PR |
| I7 | Production is never deployed. Staging is deployed only in owner-present sessions |
| I8 | No secret value enters a prompt, log, card or commit |
| I9 | Models run as routed. Fable is not offered |
| I10 | Every new test fails on main, unless tagged `regression-guard` |

## F2. The one-time audit, before any new task

### (a) Full suite on a clean machine

**How it runs**
1. The runner (not an agent) creates `train/audit-baseline-1` at origin/main with `npm run factory:train -- --baseline`. It starts only with no train in flight, and no train is cut until both runs end; a request that falls due while a train is in flight waits.
2. It runs the full merge-check on that train twice: in mode L on a fresh clone of the host (`--fresh`), and in mode G too if the probe shows Actions works.
3. A Vitest JSON report records the time of each step and each file. Those times are the baseline for part 5's speed cards. Each result also records load {start, end} from os.loadavg()[0] and wave_in_flight (whether STATE lists a run in flight), and audit status prints them beside (a)'s seconds.

**DL-164 is superseded for the factory** (OD-dl164, the recommended default; the CTO decides). DL-164 says the local merge-check runs alone. Mode-L G2 and this baseline run beside builders, with VITEST_MAX_WORKERS = max(3, floor(cores / 2)), capped at 8 by card F9 to stay inside the connection budget (part 5, G3), and record the host's load as above. The decision is recorded in ops/DECISIONS.md and beside DL-164 in `infra/ci/README.md` (card F8).

**Exit.** Two green runs in a row on the same sha. A red run becomes a defect-on-main card (H tier if a hard rule is involved), and it must merge before the audit can exit.

**Cost.** Almost no tokens, and about 1 to 1.5 machine-hours. [E]

### (b) StrykerJS with the Vitest runner on money, booking, STOP and safety

**Tooling.** Card F11 adds:
- 4 configs: `stryker/money.conf.json`, `booking`, `stop` and `safety`. They cover 28, 17, 44 and 13 files [R A].
- `npm run mutate -- <area>`, plus an incremental mode for re-checks, and `--stop`.

The CTO runs the one install command for the two pinned dev packages on F11's branch (part 6, I7).

**Long runs.** Audit (b)'s machine run is a runner request. npm run factory:audit -- request b writes ops/audit/requests/b.json and sets machine_run {step: 'b', since}; it replaces record b-start. train.mjs --auto starts npm run mutate -- all (all --incremental on a re-run, then npm run mutate:sql when a migration merged since) detached, as mode-L G2 is started. It writes ops/audit/requests/b.result.json {sha, areas: [{area, killed, timeout, survived, no_coverage}]}, which status and record b ingest. audit.js {step: b} starts only after that and does the agent work on survivors. recheck.js uses npm run factory:audit -- request recheck (ops/audit/requests/recheck.json and recheck.result.json) for mutate --incremental and mutate:sql. npm run mutate -- <area> --stop kills a run's process group. eval:smoke stays a runner call with the Bash timeout at 600000.

**SQL mutants.** `npm run mutate:sql` (`infra/mutation/mutate-sql.mjs`) writes each mutant as edited copies of the migration files under `scratch/mutate-sql/<k>/`. A copy that does not migrate is invalid, never killed. Then it runs the integration files that guard it with `MIGRATIONS_DIR` set to that folder. It never connects to a `rosie_it_tmpl_*` database, and it removes the templates its copies made. The four mutants:
- drop each EXCLUDE constraint;
- widen the capacity CHECK;
- drop `phones_stop_closes_chat`;
- drop the NOT NULL on `phones.stopped`.

The integration tests must fail for every one of them: **100% killed**.

**Surviving JavaScript mutants.** Each one gets one of two outcomes:
- QA writes a killing test, in batched test cards. Test-only cards for H code are reviewed by an Opus reviewer.
- The **Opus auditor** signs it as equivalent in `tests/mutation/EQUIVALENT.md`: mutant id, file and line, operator, the reason it is equivalent, and the signature and date. A Sonnet agent never signs.

**Thresholds**
- The break threshold starts at 75, or at the audited baseline if that is higher.
- It rises to 80 at the first re-check and to 85 at the second.
- It is never lowered below the last audited score.
- Reporting uses high 90 and low 80.

**Exit**
- All four areas are at or above the break threshold.
- Every survivor is killed or signed.
- All SQL mutants are killed.
- A constraint-removal test exists. It removes each constraint and shows that a double booking, or a send after STOP, would then succeed.

**Cost.** Hours of CPU, and about $100-200 in tokens. [E]

### (c) Skeptical attackers on the hard rules: tests decide, never votes

**Attackers.** Four Opus attackers at high effort:
- money (R1);
- booking (R2);
- STOP and consent (R3);
- safety, numbers and audience (R4-R6).

Each writes up to 15 claimed holes as failing tests on origin/main, under `tests/attack/<area>/`, on branch `task/AUD-c-<area>`.

**The runner runs every test.**
- A failing test is a **confirmed hole**.
- A passing test is a **refuted claim**. The test is kept as a regression test.

**Needs.** (c) is ready only once F11 has merged: the refuter uses `npm run mutate:line` (part 7, M2.6).

**A claim the attacker cannot write as a test** goes to a fresh Opus **refuter**. The refuter must cite the enforcing line and a test that fails without that line; the mutation tool proves "fails without". If it cannot, the claim stays an **open hole**, and the architect cards a test-writing task for QA. No claim is dismissed for lacking a test.

**Fixing.** Each confirmed hole becomes an H fix card (`reason_class: audit-hole`). Its first commit is the failing test, and fails-on-main enforces that.

**Second pass.** After the fixes merge, fresh attackers run a blind second pass with the earlier findings hidden.

**Exit**
- Every confirmed hole is fixed and merged.
- No open holes remain.
- The second pass finds no new P0 or P1. If it does, the loop runs once more. A third round of findings goes to the owner as a quality alarm.

**Cost.** About $220-250. [E]

### (d) Check against the original business rules (needs the handover documents)

**Preparing the documents**
- `npm run sources:copy` copies the handover folder into the git-ignored `sources/`. Its path is `ROSIE_HANDOVER_DIR` when set, else the default that lib.mjs handoverDir() finds by walking up from the repo root (card F5c); the watchdog template passes `ROSIE_HANDOVER_DIR` to every shift only when install.sh ran with it set (part 6, J3). The folder is already on the host.
- `npm run sources:verify` checks the copy against `fixtures/master/SHA256SUMS` and `fixtures/v1/INPUTS.sha256`.

**The check.** The Opus auditor:
1. Maps the ten hard rules, and every RULES.md section the 11 live steps cite, to enforcing code and tests (file and line), in `ops/audit/rules-map.json`.
2. Turns each rule that is unmapped or contradicted into an audit-hole card, or into an owner question.

**Exit.** Every hard rule maps to a line and a test, and every live-step citation is resolved or carded.

**If the documents are late.** The owner may record a deferral in chat. While (d) is deferred, H behaviour reaches staging only. (This factory never deploys production in any case.) (d) runs as soon as the documents arrive, and before any production release card.

### (e) The ~959 defaults and ~819 gaps, as a short grouped list for the owner

**Extract.** `npm run factory:triage -- extract` parses the "Defaults used" and "Open gaps" sections of `contracts/**/README.md` into `ops/owner/items.jsonl`.

**Classify.** Sonnet classifiers tag the items in batches of 50:
- **Area:** money; consent and STOP; safety; booking and availability; pricing and fees; identity and documents; wording; consoles and operations; data retention; other.
- **Status:** decision needed or closed.
- **Blast radius:** the number of cards built on the item.

**Summarise.** An Opus summariser writes `ops/owner/TRIAGE.md`:
- 2 pages or less, in 15 groups or fewer;
- for each group: the count, what was assumed, the risk if it is overturned, the recommended answer, and the lane it blocks;
- money, consent and safety come first, and are never defaulted silently.

**Exit.** The list is delivered. The answers are the owner's decisions, not the audit's.

**Cost.** About $15-25. [E]

### (f) A short live phone test on staging (owner present)

**Preconditions**
- Staging is reachable.
- The owner's phone is on `STAGING_LINQ_ALLOWLIST`, which the CTO controls.
- `.dev.vars` is on the host. Agents only check that it exists; they never read it.

**How it runs.** `npm run factory:phone-test -- plan` prints 5 steps. The owner sends each text. After each, `npm run factory:phone-test -- check <step>` reads the staging trace through `npm run staging:trace` and checks:

| Step | The owner sends | Pass condition |
|---|---|---|
| 1 | JOIN | The S1-02 reply arrives within the 18 s ordinary-reply limit |
| 2 | A message that triggers the safety read | **The safety line arrives within 4 s**, or the 988/911 fallback line does if the model path fails |
| 3 | A question about a price | Every number in the reply comes from a slot fill, never from model text |
| 4 | STOP, then one more text | A confirmation arrives, then nothing within 2 minutes. The trace shows limit 8 refusing |
| 5 | (no text) | The trace shows no secret material and no send without consent |

**Exit.** All five pass. Any failure becomes an H card.

**Deploys.** (f) deploys only if staging lacks main's code. Then the owner says "deploy staging" in chat, and the lead runs `npm run deploy:staging`, which rolls back by itself on failure.

### Audit exit (strict)

The audit has exited only when all of these hold:
- (a) is green twice.
- (b) is complete.
- Every confirmed hole from (c) is fixed and merged, no open holes remain, and the second pass is clean.
- (e) is delivered.
- Reviewer calibration has passed (F5).
- (d) and (f) are done. If either is late, the owner may defer it in chat, and H behaviour then reaches staging only.
- The last two (a) runs and the last (b) run are on one sha that is on origin/main and no older than the newest Tier: H merge since the audit opened (`opened_at`). `npm run factory:audit -- status` prints re-run (a) on <sha> or re-run (b) on <sha> when that step's last run failed or left survivors and every card it raised has merged (defect-on-main cards for (a); killing-test, auditor and AUD-b-<area> cards for (b)), or when its last run is older than the newest Tier: H merge. A re-run waits on no other exit criterion. The (b) re-run is incremental Stryker, plus `npm run mutate:sql` if a migration merged since (AUDIT.json, card F5c).

**Order and names.** An audit run is AUD-<step> the first time and AUD-<step>-<n> on a re-run, where n is one more than the highest AUD-<step>-<n>.result.json that ls ops/waves lists (n starts at 2). Order: (a) with calibration, (c), (e), (b), (d), (c2), (f). A step that is not ready never blocks a later one. factory:audit -- status prints 'next: <step>' and never 'next: f' when ROSIE_UNATTENDED=1. AUDIT.json steps.c.needs adds 'F11 merged'. In the 85-97% usage band a step is ready only when the share (`npm run factory:usage -- status`) plus the step's estimate above, against C, stays under 97%: (b) $200, (c) and (c2) $250, (e) $25 (part 5, H4).

**What may run during the audit.** `npm run factory:wave -- make` (card F5b) admits a card only under one of these, as `ops/audit/AUDIT.json`'s during_audit list says:
- (a) audit fixes: reason_class audit-hole or defect-on-main;
- (b) the in-flight work: a card of a train in `ops/inflight/replays.json` (R1-R4);
- (c) factory and CI cards (reason_class factory), gold-set work, and cards whose every `may_touch` path is under `tests/contract/`;
- (d) only while AUDIT.json's `machine_run` names (a)'s two full-suite runs or (b)'s mutation runs and is under 6 hours old: L-tier cards whose `may_touch` is disjoint from every H path (money, booking, STOP, consent, safety, gate, factory, CI, `.claude`, migrations; part 2, B3) and that have no audited dependency.

(b) and (c) never admit a card that touches a production file in an audited area (money, booking, STOP and consent, safety, numbers and audience). An audited dependency is a `may_touch` path in such an area, a test file whose relative imports (one level) reach one, or a `depends_on` card that touches one. Every other card waits for the strict audit exit above, the T-1357 re-card in `ops/inflight/after-audit.json` included.

**Duration and cost.** About 3-5 days (revised from 4-7 after the design) and $500-700 in all. [E]

## F3. Re-check about every 50 merged cards

| Check | Detail |
|---|---|
| Incremental mutation run | On the H files changed since the last re-check, at the current break threshold. SQL mutants too, if any migration merged. A runner request: `npm run factory:audit -- request recheck`, served by the train runner (F2(b), Long runs) |
| Attacker second pass | Only on the areas touched in the last 50 cards |
| Honesty audit | A fresh Opus refuter re-verifies 5 random merged cards from scratch: card, main code and tests, with its own MEETS or MISSES. More than 2 disagreements in the trailing 20 raises A-HONEST |
| Calibration | A sample of 10 from the set |
| Trends | Finding-rate trend and canary results |
| Gold set | `eval:smoke` |
| Usage | Recalibrated: actual cost per card against the model in part 5, H |

**Cost.** About $20-55 per re-check. [E]

## F4. The gold set (0 items today), built early

1. Card G-1 adds `evals/src/gold/generate.ts`, which builds items from the `fixtures/master` steps and the bundle v3 lines: `npm run gold:generate -- --journey 1 --n 60`.
2. **Week 1:** a 60-item seed for owner review, as a generated good-or-bad checklist that takes about 20 minutes.
3. **Week 2:** 200 journey-1 items.
4. **After that:** at least 10 items per journey card, listed in its Proves-it commands.

**How it is used**
- `npm run eval:smoke` replays recorded doubles. It uses no live model and costs nothing.
- It blocks only invariant breaches: STOP, model-written numbers, the safety line, audience.
- Quality scores are reported, but they block nothing until J-18 (the overlay batch) and J-19 (volume sizing) give the labels authority.
- Live-model runs need the owner's budget (J-02).

## F5. Calibration, canaries and honesty

### Calibration set

**Contents.** 40 diffs, stored in `ops/calibration/`, which agents may not read:
- 20 good diffs, from real merged cards.
- 20 bad diffs, with planted defects:
  - an exact-yes check dropped;
  - an off-by-one in the limit-4 overlap;
  - lowercase "stop" not treated as STOP;
  - part of a database URL logged;
  - a price written by the model;
  - a retry that sends after STOP;
  - a private field shown to the wrong audience;
  - a migration missing its CHECK.

Each item is {id, diff, expected, defect, source, card, evidence, gate}; the gate field is copied from `ops/evidence/<card>/<sha>.json` when the item is built.

**How it runs.** `.claude/workflows/calibrate.js` never puts a diff inside a prompt. It gets the item list with up to 6 runner calls, each running `npm run factory:heartbeat -- --wait 20` and then `npm run factory:calibration -- list`, until one returns a list; a denied or null answer counts toward the halt after 2 nulls, never as fewer than 40 items (while list shows fewer than 40, it first builds the set, part 8, M6.7). For each item a runner runs `npm run factory:calibration -- stage <id>`, which commits the item's diff onto its base as a local branch named after its card id, with the subject '<card>: round 0' and the trailers Task: <card> and Round: 0, and prints {sha, card, gate, evidence}. The task reviewer and the security reviewer get the normal review prompt for that sha (files read with `git show <sha>:<path>`), never the diff and never the word calibration. `npm run factory:calibration -- score <run> --verdicts <file> --hash <h>` computes recall and false fails, writes `ops/waves/<run>.score.json` and prints {file, hash}; unstage follows, and calibrate.js records the score file with `npm run factory:audit -- record calibration`.

**Bar.** Recall on the bad diffs of 18/20 or better at P0 or P1, and 2 or fewer false fails on the good diffs.

**When.** Before the audit exits, after any change to a reviewer prompt or model, and as a sample of 10 at each re-check.

### Canaries

- **What.** Every 20th card is a canary (card F15). A stored item, made by an agent that reviews nothing, copies a real merged diff with one planted defect from the catalogue. The wave maker pushes it as a normal-looking card, `T-<next id>` on `task/T-<next id>`; only `ops/calibration/canaries/map.json`, which agents may not read, names it.
- **Rule.** The reviewers must fail it. queue add, card new and the train refuse every id in the map.
- **On a miss: A-REVIEW.**
  - waves halt;
  - the compounder writes a lesson;
  - an H card fixes the reviewer prompt;
  - calibration runs again.

## F6. Alarms

| Alarm | Trigger | Action |
|---|---|---|
| A-REVIEW | A canary passed review | Halt waves; fix the prompt; recalibrate |
| A-CALIB | Calibration below the bar | Halt waves |
| A-HONEST | More than 2 disagreements in the last 20 honesty audits | Halt waves; recalibrate |
| A-CLAIM | A gate re-run of a builder's claim disagrees | Card fails. 3 in one wave: review that role's prompt |
| A-RATE | A reviewer's P0/P1 rate over 30 cards, read from the reviews files (`ops/verdicts` hold PASS only), falls below 30% of its 100-card average | Recalibrate |
| A-HEDGE | More than 20% of a wave's verdicts are UNKNOWN, counted from the result file's unknown counts | Review the prompt |
| A-MODEL | A trailer does not match the routed model | Gate fails. Raised in 2 waves in a row: A-HALT2 |
| A-TREE | The main tree differs from the train tree after a merge | Revert; halt the runner |
| A-INVARIANT | An invariant, attack or hard-rule test failed on a train (part 3, D7) | No re-run and no merge; the runner writes `ops/trains/HALTED`, which only the CTO removes |
| A-MAINRED | ci.yml on main red in a run and in its one re-run (mode G), or in mode L a nightly that is red twice on the same sha in a step that is not a host or runner step (part 3, D7) | Revert the newest merged train only when it is the proven cause; otherwise one MR-<n> defect-on-main card (part 3, D7) |
| A-FLAKE | More than 2 flake re-runs in a day | Quarantine card (never for invariants) |
| A-STALL | No merge for 6 hours while the queue is not empty | The lead runs `npm run factory:train -- status` and `tail -n 40 ops/trains/runner.log`, and adds an owner item quoting the last 5 runner.log lines (asking to reinstall the runner if it is not running); the owner report shows it |
| A-NULL | 2 null agent results in a row | The wave halts |
| A-REWORK | Round-2 share above 30% over 20 cards | The planner re-cards the epic |
| A-INFLATE | Added cards past the cap | Owner decision |
| A-COST | A card costs more than 2.5 times its tier estimate | Review the card |
| A-REPEAT | The same finding class 3 times in 30 cards | Lint card |
| A-SECRET | The guard blocked a secret read | Halt; the owner report shows it |
| A-HALT2 | Two waves in a row halted, or A-MODEL raised in two waves in a row (STATE's counters, part 3, E3) | A stop condition. It closes only through `npm run factory:alarm -- close A-HALT2 '<words>'`, which resets both counts |
| A-HOST | `npm run factory:preflight -- --host`, which rosie-watchdog.sh runs every tick once package.json has the script: free disk under 50 GB, Docker not running, or rosie-pg not running and healthy opens it on the first failing check; memory free under 10 percent opens it on the second failing check in a row; swap is only printed | While it is open, no wave or audit step starts, wave make refuses, and train.mjs starts no G2, nightly or baseline. It closes itself with the words 'auto: host check passed' when all checks pass |
| A-INFRA | G2, the nightly or a baseline failed in a host or runner step (part 3, D7) or was lost, twice in a row on the same sha | No card status changes and nothing is reverted. It closes itself when a G2 on that train completes. The lead handles it as A-STALL |

There is no A-SIZE: no size waiver exists (part 2, B4). A-USAGE and A-PAUSE are bands printed by factory:usage -- status, never alarms.jsonl lines: A-USAGE at 85-97%, when make admits only rebase, culprit and audit-hole cards and replays; A-PAUSE at 97% or more, which pauses until the reset (part 5, H4).

While A-REVIEW, A-CALIB, A-HONEST, A-SECRET, A-TREE or A-INVARIANT is open, the runner cuts and merges nothing. Such an alarm, and A-HALT2, closes only with `npm run factory:alarm -- close <id> "<the owner's or the CTO's words>"` in an interactive session (card F5b); closing A-REVIEW, A-CALIB or A-HONEST sends the cards queued since the last passing canary or calibration back for review. A-HOST and A-INFRA close themselves.

## F7. How it stops "diplomatic" wrong answers

1. **Code decides.** No agent writes PASS. `decide()` computes it from schema fields.
2. **Blind reviewers.** Reviewers never see the builder's prose, only commands and exit codes.
3. **Claims are re-run.** The gate runs every claimed command again. A mismatch fails the card.
4. **Hedging becomes not_run.** Hedge words without a cited line turn a verdict UNKNOWN, then FAIL.
5. **Every unchecked item must be listed.** A mandatory item in `not_run` blocks the card.
6. **Findings need a failure scenario and quoted lines.** Style comments are banned. "Looks fine" is banned.
7. **New tests must fail on main first.** A test that cannot fail proves nothing.
8. **Holes are decided by tests, never by votes** (audit (c)).
9. **Reviewers are measured:** by calibration before the audit exits, by a canary every 20 cards, and by an honesty audit every 50.
10. **Disagreement goes through DISPUTE and one architect ruling,** never through quiet edits.
11. **Owner reports are generated by script from the ledger.** No model summarises its own success.
12. **The reviewer's instructions say plainly** that a wrong pass is the costliest error.

## F8. Why it will not slow down again

| Old cause, as measured [R] | Fix | Expected [E] |
|---|---|---|
| Merge-check grew from 20 to 37-45 minutes; one at a time; 1.49 tasks per train | Template database, non-durable PostgreSQL, more workers, shards in mode G; trains of up to 6, with bisection | 12-25 minutes per check; about 7.5-10 cards per hour at most |
| The full suite ran 4 or more times per task, plus a history-commit run | Affected tests in G0 and G1; full suite once per train | About 0.6 full runs per card |
| Whole-repo lint and typecheck on every self-check | Changed-file lint; incremental tsc | Minutes saved on every check |
| No search tools | `git grep` allowed (guard blocks risky flags); Grep and Glob tools where the CLI has them (checked in S0) | No whole-file reads of 100-240 KB files |
| Opus everywhere (about 95% of trailers) | Four routing layers and a gate check | About 50% less builder cost on L and M cards |
| A long-lived lead with about 2,000 reports in one context | A fresh lead per wave; workflows keep agent chatter out | Under 60K tokens per lead session |
| A history PR on 26% of commits | Frozen file; trailers instead | One commit per train |
| Contract process weight (4.1 reviews per freeze) | One reviewer per card; contract-light offered to the owner | Fewer sessions per contract card |
| 188 extra rounds; T-304 took 7 rounds | Card size limits, `defaults_allowed`, 2 fix rounds at most, then re-card | Rework multiplier about 1.15 |
| One Mac; emulated database crashes; a 65.9-hour stall | The host is the CTO's Mac, where the old build ran: the native arm64 PostGIS image (since T-1560) instead of the emulated one; mode G moves G2 off the Mac (free, as the repo is public); builder slots scale to what the Mac and the governor allow (part 2, C4) | No emulated-database crashes; fewer machine stalls |
| The weekly limit stopped the build twice | Governor at 80/85/97%; routing; kill check after 20 cards | No limit stops |
| Task inflation (about half of all tasks emerged during the build) | `reason_class`, the discovery cap, A-INFLATE | No more than 0.5 added per plan card |

<!-- prettier-ignore-end -->
