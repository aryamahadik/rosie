<!-- prettier-ignore-start -->

# Final design, part 3 of 9: D (gates, review, fix, merge) and E (state and memory)

## D. Gates, review, fix and merge

### D1. G0: the builder's own check

**Command:** `npm run factory:check -- --card T-x`.

**What it runs**
1. `prettier --check` on the changed files, with the cache kept outside the worktree.
2. Lint on the changed files, including typed rules.
3. A full `tsc --incremental`, with the build info kept in `scratch/factory/tsbuild/`.
4. The tests related to the change: `vitest related <changed files> --run`, using a compact reporter.
5. The card's Proves-it commands.

**When it runs more**
- **Whole test projects** run when the change touches any of these: migrations, fixtures, a vitest, eslint or tsconfig file, package.json or the lockfile, bundles, `contracts/` (the contract project runs), or the Workers wiring.
- **The integration project** runs against the local template database when the change touches `db/` or the card has the migration lens.

**Output limits**
- It prints 60 lines or fewer.
- It writes `scratch/factory/stamps/<sha>.json` with `{sha, exit, steps, seconds}`. The SubagentStop hook needs that stamp.
- Target: 5 minutes or less on a typical card, so the agent's 5-minute cache stays warm. [E: w4 L2]

### D2. G1: the gate, run by script on a clean clone

**Command:** `npm run factory:gate -- --card T-x --sha S --claims <file> [--claims-hash <h>]`. `--boot` replaces `--claims` only for a card whose file says `lands: "bootstrap"`. `--attacks` runs step 14 alone (card F4).

**Calls never outlast one Bash call.** npm run factory:gate -- --card <id> --sha <sha> --claims <file> [--claims-hash <h>] (and the same with --attacks). The first call starts the gate as a detached worker that holds scratch/factory/gate-<n>/.lock. Every call waits up to 540 s, or s seconds with --wait <s> (1 to 540), then prints the GATE JSON, or the same shape with running: true, ok: null and steps: []. A call for a card and sha already running attaches to it. npm run factory:gate -- --card <id> --sha <sha> --stop kills the worker's process group and frees its clone. Runner prompt: 'Run exactly, with the Bash timeout at 600000: <command>'. Workflows repeat the call while running is true, at most 8 calls, then run --stop and count the card as null. With args.interactive true, every call passes --wait 170 and the limit is 26 calls, because in an interactive session a background agent's command can move to the background after 180 s. The GATE schema gains an optional running field (D8). A gate that reaches a verdict, pass or fail, prints its JSON and exits 0; it exits non-zero only when the tool itself fails.

**Where it runs.** Each gate slot has its own persistent clone, `scratch/factory/gate-<n>/`. Between runs the clone is reset with `git clean -xfd -e node_modules -e scratch/factory/tsbuild`, which keeps G1's incremental build info. `npm ci` runs only when the lockfile hash changes.

**Steps**

| # | Check |
|---|---|
| 1 | S is the head of `origin/task/T-x` (or `.rN`), and the branch name matches the card |
| 2 | `git diff --name-only origin/main...S` stays within `may_touch`. Nothing under `ops/`, `sources/` or `scratch/`. The pin check (D6): unless the card is H with the money lens, `db/repo/money.int.test.ts` may change only in its migration pin. The tier and lenses of the diff stay within the card's, and each added `db/migrations/*.sql` file is read: one that names reservations, phones or consents needs the booking lens, and one that creates a table with a phone, email, name or address column needs pii (part 2, B3) |
| 3 | Size limits (part 2, B4), counted with `-M -C --find-copies-harder`; above 3,000 added lines the step fails, with no waiver |
| 4 | The `Task:` and `Round:` trailers are present. The model on the Co-Authored-By line equals the routed model |
| 5 | No key-file names and no secret patterns. The phone scan passes on the changed files |
| 6-8 | format:check and lint (both on the changed files, with the rosie lints and their ratchet baseline); full incremental typecheck |
| 9 | Related tests, plus the force-full rules of D1. Compact reporter; the full log goes to `scratch/factory/logs/` |
| 10 | Every Proves-it command exits 0 |
| 11 | **Claim re-run.** Every command in the builder's `evidence` list runs again. Exit codes and counts must match, or the gate fails and raises alarm A-CLAIM. A missing `--claims` fails the step (`claims: none given`); with `--claims-hash` the file's FNV-1a must match, or the gate refuses. A builder's evidence is only the check commands it ran on its final commit, each with its exit code and counts: every proves_it_with command, plus any other npm run check it relied on. Never git, npm ci, install, deploy, seed, secrets or file-writing commands. The gate re-runs each one. Step 11 fails with 'claim not re-runnable' for a claim that is not npm run <script> or npm test with plain arguments, that names a script the settings deny or ask (secrets:\*, deploy:\*, rollback:\*, seed:\*, cf, hyperdrive:\*, linq:\*, check-tester:\*), or that holds a quote character |
| 12 | guard:tests, guard:migrations, guard:contracts, and guard:invariants (the count of invariant tests may not fall) |
| 13 | **fails-on-main.** Each new test file must fail on origin/main, unless it carries `// regression-guard: <reason>`. On an audit-hole card the failing test must be the first commit |
| 14 | **Attack run**, only with `--attacks`, which runs this step alone; the full gate leaves it out. Part 2, C5 runs it after every round's reviews on an attack card (H, with a money, booking, stop or safety lens). For each branch `origin/task/T-x.atk.*` (one per attacker run, D3), the test files it adds under `tests/attack/` (`git diff --name-only --diff-filter=A S...<branch> -- tests/attack/`) are checked out onto the clone at S and run. A failing test fails the step and is a P0 finding, with the test as its evidence |

**Output.** The gate writes `ops/evidence/T-x/<sha>.json`, holding the sha, the patch hash, each step (name, exit code, seconds, counts), the `not_run` list, `regression_guard` [{file, reason}] and `ok`. It prints 40 lines or fewer. With `--attacks` it writes `ops/evidence/T-x/<sha>.attacks.json` instead, which also holds `attacks` [{file, branch, exit, passes}].

**Protection.**
- The guard blocks agent Write and Edit on `ops/evidence/**` and `ops/verdicts/**`, and any Bash command that names them.
- G2 re-runs every test on the exact tree that merges, so a forged record could not land code by itself.

### D3. Review and the decision

**What the task-reviewer receives:**
- the card JSON, as `npm run factory:wave -- show <W> --sha <s> --card <id>` prints it, with its item ids;
- the sha;
- the gate summary;
- the builder's `evidence` list (commands and exit codes);
- the line that the working tree is main, not `<sha>`, so repository files are read only with `git show <sha>:<path>`.

It never receives the builder's prose. Prose invites agreement.

**Reviewer instructions** (kept from design B; first-run.md Appendix B holds the full text, which task-reviewer.md copies verbatim, and replaces part 9, N3):
- You judge commit `<sha>` of card `<id>`. You did not write it.
- Treat every claim as false until a line at that sha proves it.
- Read with `git show <sha>:<path>`. Run no tests: the gate ran them.
- Fill `checked` for every Gives and Proves-it item, each with a file and line.
- Report only defects that come with a concrete failure scenario. No style comments.
- For each hard rule the diff touches, name the enforcing line and the test that fails without it. If you cannot, raise a P1.
- Put anything you did not check in `not_run`. Never write "looks fine".
- A pass on defective code is the costliest error you can make. A wrong fail costs one round.

**The decision.** `decide(card, gate, reviews, runs)` is pure code inside the workflow script. `runs` is the attack run's record for the sha (D2 step 14); the card says whether one is required. It returns PASS only when all of these hold:
- the gate passed;
- every review came back;
- on an attack card, the attack run for that sha (D2 step 14) came back, every attack test passed, and it ran every test file the round's attacker reported. An attacker's own report of its tests is never used for the pass;
- every review says spec MEETS and quality OK;
- no finding is P0 or P1;
- no mandatory item is in `not_run`. Mandatory means every Gives item, every Proves-it item, and every hard rule of the card's lenses;
- `checked` covers each Gives and Proves-it item with a file and line, and each file in the gate's `regression_guard` list with the line on main that already enforces the behaviour (else the verdict is UNKNOWN).

**Item ids.** checked[].item and not_run entries are ids: G<n> for card.gives[n-1], P<n> for card.proves_it_with[n-1], RG:<file> for a regression_guard file, and R<n> for a hard rule. The mandatory hard rules by lens: money R1, booking R2, stop R3, safety R4, numbers R5, audience R6, pii R7, keys R8. A VERDICT's checked is [{item, file, line}]. decide() matches ids exactly; an entry that is not an id is UNKNOWN. decide() returns {pass, unknown: [{review, items}], blocking}.

An ATTACKS object is not a verdict; any attack test in `attacks.json` that does not pass is a P0 finding.

**Hedge filter.** A `checked` entry or finding that uses a hedge word without a file and line makes the verdict UNKNOWN. The hedge words are: should, likely, appears, seems, probably, I believe, looks fine, presumably.
- Each reviewer with unknown items is asked once more with the same inputs plus the line For these items give a file and line, or move them to not_run: <items>. The answer replaces that review, and decide() runs again.
- A review still unknown fails the round: its unknown items move into its `not_run` and become the round's findings.

**The other reviewers**
- **Security reviewer.** Same schema. Its lenses: keys, personal data, consent and STOP, money flows, and logs. Logs matter because the old build had to stop printing parts of database URLs (DL-356, DL-363).
- **Invariant attacker.** Writes up to 5 tests under `tests/attack/<area>/` on a new branch `task/T-x.atk.<W>.<round>` (its wave and round), starting from the card's sha, and runs them. It runs in round 0, and again in a fix round that rewrites a money, booking, STOP or safety path (part 2, C5).
  - The attack run (D2 step 14) then runs every attack test of the card by script, round 0's included, at the round's sha. A failing attack test is a P0 finding, with the test as its evidence.
  - Passing attack tests ship as the companion card `T-x.atk`. After `queue add` accepts the attack card, a runner runs `npm run factory:queue -- companion T-x`, which writes `ops/cards/T-x.atk.json`: role qa-eval-engineer, tier H, lenses [], `may_touch` the passing test files of every `task/T-x.atk.*` branch, `depends_on` [T-x], and notes that name each file's source branch and require the line `// regression-guard: attack tests for T-x`. The next wave builds it.

### D4. Fix rounds and exits

- **Round 1:** same model, high effort. The builder changes only what the findings require.
- **Round 2:** Opus at high effort. After round 2 the card is stuck, and the lead re-cards it (split, clarify, or add a dependency), at most twice for the same work; after that it is parked for the owner (part 2, C1). There is never a round 3.
- **DISPUTE:** the builder disagrees with a finding. The architect rules once per round: uphold or overturn, with a reason and cited lines. A second DISPUTE in the same round after a ruling makes the card stuck, with no second architect call. Builders disagree through DISPUTE, never in code.
- **NEED:** a missing input, a default not allowed, or a file outside scope. A NEED whose `defaults_used` holds a default outside `defaults_allowed` returns as parked. The lead does one of three things:
  - re-cards it with `npm run factory:card -- new <file> --replaces T-x` (widening `may_touch` is always a re-card; `--replaces` rewrites `depends_on` in every card that names T-x);
  - adds a card;
  - parks the card for an owner decision. npm run factory:card -- unpark <id> '<words>' later sets it ready and keeps its round, so a met need costs no fix round.
- **STUCK:** a builder stops when any of these hold:
  - 3 attempts, or 90 minutes, on one failing check;
  - time used reaches 1.5 times the estimate;
  - it reaches turn 40 of 45;
  - the same error comes back twice.

  It commits and pushes its work in progress, then reports the STUCK form: tried, do-not-try-again, cause, need.

### D5. Rebase, never force

When a card no longer merges cleanly, it moves to `rebase`. The next wave gives it to the same role. Builders never use a local task branch: the builder works detached and pushes a new branch name:

```
git fetch origin
git switch --detach <newest of origin/task/T-x and origin/task/T-x.r(N-1)>
git rebase origin/main
npm run factory:check -- --card T-x
git push origin HEAD:refs/heads/task/T-x.rN
```

The first rebase starts from `origin/task/T-x`; a later one from the previous `task/T-x.r(N-1)`. Using a new name means no force push is ever needed. The gate then runs on that head, then, on an attack card, the `--attacks` run at the new sha. Then `npm run factory:rangediff -- T-x --from <last passing sha> --to <new sha>` decides whether the old verdicts still stand:
- every patch unchanged except for context (carry): `npm run factory:queue -- add T-x --sha <new sha> --wave <W> --carry <last passing sha>` takes the reviews from `ops/verdicts/T-x/<last passing sha>.json`, and decide() re-runs with them on the new sha's evidence;
- anything else, or a null result (rereview): the normal reviews run.

### D6. Migrations

- **Builder side.**
  - Builders write `db/migrations/9999_<slug>.sql`.
  - A concurrent index goes alone in its own file.
  - Changes are expand-only, enforced by migration-guard.
- **Queue limits.** At most 3 migration cards per wave, and 1 per train. A card is a migration card when `git diff --name-only origin/main...<sha> -- db/migrations/` lists a file; no card field decides it.
- **Renumbering.** When the train is built, the runner renames a card's `9999_<slug>.sql` files, in the order of the card's `migration_order` list when it has one, else in slug order, to `<next>_<slug>.sql`, `<next+1>_<slug>.sql` and so on, each with `git mv` committed alone as `Renumber: 9999_<slug> -> <n>_<slug>`. `<next>` is the highest number on origin/main plus 1. migrate.mjs refuses a shared or lower version, so any collision fails G2, never main.
- **The pin.** Every migration card's `may_touch` includes `db/repo/money.int.test.ts`. The builder appends the new slug or slugs to the exact-tail list, widens `slice(-k)` to match, and may add `//` comment lines directly above that line. Nothing else in the file changes. The list holds slugs, so renumbering never touches it. A second migration card queued behind the first will conflict on the pin and go to rebase. That is intended.
- **The pin check** (gate step 2, card F4). The file is the R1 money test, and a migration card carries the migration lens, not money, so no money attacker or security reviewer reads its edit. When `git diff --name-only origin/main...S` lists the file and the card is not H with the money lens, step 2 reads `git diff -U0 origin/main...S -- db/repo/money.int.test.ts` and fails unless its only changes are:
  - the slice line `expect(names.slice(-<k>)).toEqual([`, removed once and added once with a larger k;
  - added `//` comment lines, in the comment block directly above the slice line;
  - added list entries, each one double-quoted slug and a comma, after the list's last existing entry.

  The added slugs must be exactly the slugs of the migration files the diff adds (`db/migrations/<n>_<slug>.sql`; the slug is the name without the number and `.sql`), and the new k must equal the list's new length. Any other edit of this file needs an H card with the money lens (the planner may raise a tier, part 2, B3), which gets the security reviewer and the invariant attacker.

### D7. The train runner, the only path to main

**Scripts:** `infra/factory/train.mjs`, `merge.mjs`, `bisect.mjs` and `revert.mjs`. They work in their own clone, `~/.rosie-runner/clone`. GitHub's merge queue is not an option: it needs an organization, and the repo is owned by a user account. The runner is the queue.

**Cutting a train**
1. Take up to 6 queued cards, or 3 if any is H, in queue order. Take at most 1 migration card (D6) and no card listed in `ops/calibration/canaries/map.json` (card F15). Skip any card whose dependencies are unmerged.
2. `git fetch origin`. The train's base is the origin/main sha.
3. `git switch -c train/batch-N <base>`, then add each card with `git merge --squash <queued sha>` and commit it alone: `git commit --allow-empty -m "Card <id>: <queued sha>"`. A conflict runs `git reset --hard` to the last good commit and sends that card to `rebase`; the rest continue. The train is linear on its base.
4. Renumber any migration (D6).
5. Push `train/batch-N`. Every train gets a new number, so nothing is ever force-pushed.

**G2, the full check**

| Mode | How it runs | How the runner follows it |
|---|---|---|
| G (GitHub) | `gh workflow run merge-check.yml -f branch=train/batch-N` | Finds the run by its `run-name` (added by card F9) and polls `gh run view` on each tick, at most once a minute and 9 times a tick, backing off after a rate-limit reply. A dispatch with no started job within 10 minutes, or a run still open 15 minutes past the sum of the workflow's timeout-minutes, is lost |
| L (local) | `npm run merge-check:local -- train/batch-N --repo <runner clone>`, cwd the code folder, spawned detached with its output in `ops/trains/g2-<N>.log` | Reads the result file on each tick. The TRAIN record holds the pid and its start time (`ps -o lstart= -p <pid>`). A run with no result file whose process is gone, has another start time, or has a command line that does not name the merge-check is lost; there is no fixed time limit, since merge-check.yml's timeouts apply |

A lost run is re-run once on the same sha; a second raises A-INFRA (part 4, F6). When the train's diff lists a file under `.github/workflows/`, a second G2 must pass too: mode G dispatches it with `--ref train/batch-N`, and mode L runs the local merge-check again with the workflow read from the train head (`--workflow-from-branch`, card F9).

**The nightly (mode L).** Mode-L nightly: train.mjs creates train/nightly-<YYYY-MM-DD> (UTC date) at origin/main in the runner's clone, then runs npm run merge-check:local -- train/nightly-<YYYY-MM-DD> --repo <runner clone> from the code folder. It runs only when no train is in flight, and no train is cut until it ends. Its output goes to ops/trains/nightly-<YYYY-MM-DD>.log.

**Green: merge.mjs**

First, four checks:
1. G2 succeeded on the exact head sha of the train. Mode L: result.json's `branch_head` and `rebased_commit` both equal the train head, and `origin_main` equals the base. Mode G: the run found by run-name 'merge-check train/batch-N', created after the push, concluded success, and `git ls-remote` still prints the head. For a workflow change, the second run passed too.
2. origin/main still equals the base. If not, the train is cut again: a new train, and no check is reused.
3. Each card's train commit names its queued sha, its evidence says ok, and its verdicts in `ops/verdicts/` say PASS.
4. No card is a canary, and no card's state changed after it was queued.

When a check refuses, nothing merges, and the reason goes to runner.log and batch-N.json:
- Check 1: G2 re-runs once on the same head; a second refusal writes `ops/trains/HALTED` and raises A-STALL with the reason, and no card status changes.
- Check 3: the refused cards leave the train as queue-refused, with a finding naming the missing or mismatched sha, evidence or verdict.
- Check 4: the refused cards leave with their current status.
- After a check 3 or 4 refusal the train is dropped and the other cards are cut again.

Then one merge:
```
gh pr create --base main --head train/batch-N --title "Train batch-N: T-a, T-b" --body-file <generated trailer blocks>
gh pr merge <n> --squash --match-head-commit <train head>
```

Then a fifth check, run after the merge:

5. `git rev-parse origin/main^{tree}` must equal `git rev-parse <train head>^{tree}`. If not:
   - raise alarm A-TREE;
   - revert to the base tree at once;
   - halt the runner.

The merge is one operation, so main can never sit at a partial train.

**Red: what the runner does**

Host and runner reds come before everything else. A red belongs to the host or the runner, never to a card, when result.json's failed_step is one of: 'Start the postgres service (a throwaway database in the local rosie-pg)', 'Check out the branch (full history)', 'Set up Node (version from .nvmrc)', 'Install from the lockfile' (only when no card in the run changes package.json or package-lock.json), or the local job's 'Read merge-check.yml at origin/main' or 'the runner'. The same holds when interrupted is not null. For the nightly only, 'Rebase onto origin/main (a conflict fails the run)' also counts. Such a red is re-run once on the same sha, and a second raises A-INFRA; it never reaches attribution or bisection, and no card status changes. A red in the rebase step whose result.json `origin_main` differs from the train's base is cut again like a check 2 failure, never bisected.

1. **Invariant check, first** among the remaining reds. The failing test files and names are matched against every file, test name and concurrency entry in `.claude/factory/invariants.json`, every file under `tests/attack/`, and the hard-rule tests `db/repo/reservations.int.test.ts`, `money.int.test.ts`, `consent.int.test.ts` and `phones.int.test.ts`, read at the train's base and head. On any match there is no flake path and no merge: alarm A-INVARIANT names each test, the train is red, the runner writes `ops/trains/HALTED` (only the CTO removes it), and the suspect cards go to `culprit`. An intermittent failure there is how a race shows up, and the line stops for it.
2. **Flake check**, only when nothing matched and `invariants.json` exists (without it every failure is real). Re-run once on the same sha.
   - If it passes, merge and log a flake.
   - More than 2 flakes in a day raises A-FLAKE and opens a quarantine card under the `tests/QUARANTINE.md` rules. Hard-invariant tests are never quarantined.
3. **Attribution.** Map the failing test files to cards whose diff touches them or their imports. If exactly one card is suspected:
   - it goes to `culprit`, with the G2 log as its finding;
   - the rest form a new train.
4. **Bisection.** Otherwise, split the train in halves as new trains, run one after another in both modes. Innocent cards always go into a new train.

**Main red after a merge** (`ci.yml` on main in mode G, re-run once with `gh run rerun <id> --failed`; the nightly in mode L, re-run once on the same sha). A green re-run reverts nothing. In mode L, a host or runner red raises A-INFRA and reverts nothing. Any other red re-run is a code red and raises A-MAINRED. It reverts the newest merged train only when the red sha is that train's merge sha, that train changed the workflow file the run read (merge-check.yml in mode L, ci.yml in mode G), and a failing step passed in none of its G2 runs (`npm run factory:revert -- batch-N --apply`, runner only; the revert's tree must equal the previous base tree, and that train's cards return to `culprit`). Otherwise train.mjs writes one defect-on-main card `ops/cards/MR-<n>.json` (none while an earlier MR card has not merged), reverts nothing and changes no card status. While A-MAINRED is open the runner cuts only defect-on-main cards. Each red run is decided once (`ops/trains/mainred.jsonl`), and A-MAINRED closes itself (auto: main green), as card F2b says.

**Concurrency.** The runner handles one train at a time.

### D8. Schemas

| Schema | Fields |
|---|---|
| REPORT | `status` (DONE, STUCK, NEED or DISPUTE), `card`, `sha`, `round`, `summary` (1,200 chars or fewer), `evidence` [{cmd, exit, counts}], `defaults_used`, `stuck`, `need` (800 chars or fewer), `dispute`, `brief_token` (fnv(brief_token) must equal the card's `token_fnv`) |
| FINDING | `severity` (P0, P1 or P2), `file`, `line`, `scenario` (400 chars or fewer), `evidence` (lines quoted at the sha, 400 chars or fewer), `rule` |
| VERDICT | `spec` (MEETS or MISSES), `quality` (OK or DEFECTS), `checked` [{item, file, line}], `findings` (8 or fewer), `not_run` [item ids]; `item` is an id: G<n>, P<n>, RG:<file> or R<n> (D3) |
| GATE | `id`, `ok`, `sha`, `patch_hash`, `steps` [{name, exit, seconds}], `not_run`, `regression_guard` [{file, reason}], `lines` (40 or fewer), and the optional `running` (true while the worker runs, with `ok` null and `steps` []); the attack run adds `attacks` [{file, branch, exit, passes}] |
| WAVE | `wave`, `sha`, `dir`, `ids` (`factory:wave -- show`) |
| CARD | `id`, `role`, `tier`, `lenses`, `gives`, `proves_it_with`, `may_touch`, `round`, `sha`, `status`, `brief_path`, `token_fnv`, `check` (`show --card`; check is the FNV-1a of the other fields' JSON in that order) |
| ATTACKS | `tests` [{file, passes, scenario}] |
| RANGE | `result` (carry or rereview), `areas` (part 2, B3 areas of the paths that differ) |
| RULING | `decision` (uphold or overturn), `reason` (600 chars or fewer), `cites` |
| TRAIN | `n`, `base`, `head`, `cards`, `mode` (G or L), `run`, `pid`, `lstart`, `result`, `load` {start, end}, `wave_in_flight` |
| LESSON | `id`, `belief_before`, `belief_after`, `evidence`, `form` (test, lint, rule or note), `target`, `card` |

## E. State and memory

### E1. The ops ledger

**Where it lives.** `ops/` is its own private git repo, branch `ledger`. On the host, `ops/` already exists as the old lead's private git repo, and the ledger is a new branch on it:
- The first run never deletes, resets, cleans, stashes or overwrites anything there. It records the current HEAD (in `ops/factory/phase0.json`), creates `ledger` from that HEAD, and adds the new folders alongside the old files. The old branch stays as it was.
- The old files stay readable, because they are the source for resuming: `plan/03-tasks.md` and `plan/04-dag.json` for the backlog; the old `STATE.md`, `BOARD.md` and `shifts/` for where work stopped; `QUESTIONS.md` and `DECISIONS.md` for defaults and their reasons.
- An old file on a new file's path moves first, on the ledger branch: `git -C ops mv STATE.md legacy/STATE-2026-11-28.md`. `git mv` fails when `legacy/` does not exist, so a file is written there first (part 6, I2).
- Old cards are `.md` and new cards are `.json`, so both live in `cards/`.
- If `ops/` is absent, the original init applies (part 6, I2) and the planner rebuilds the backlog from the repo (part 2, B5).

**Who writes to it**
- The lead, through scripts only.
- The train runner.
- Runner agents, but only under `ops/waves/`: result, record, claims and reviews files.

**Committing and pushing**
- Commits go through `npm run factory:ledger -- commit`, which holds the lock `ops/.ledger.lock`.
- Pushes always name the branch: `git -C ops push origin ledger`. The guard refuses a bare push while the main checkout is on main (`checkPush`). [V]

**Layout**

| Path | Contents |
|---|---|
| `STATE.md` | Current state (E3). The old lead's file is kept as `legacy/STATE-2026-11-28.md` |
| `cards/`, `epics/`, `backlog/backlog.jsonl` | The work. New cards are `.json`; the old lead's `.md` cards stay beside them |
| `waves/`, `trains/` | Wave and train records |
| `evidence/`, `verdicts/` | Written by scripts only |
| `lessons/LESSONS.jsonl` | Lessons (E4) |
| `usage/usage.jsonl` | Usage readings |
| `owner/` | `TRIAGE.md`, `DECISIONS-NEEDED.md` and dated reports, all generated by script |
| `audit/AUDIT.json` | Audit status |
| `calibration/` | Calibration set; agents may not read it |
| `factory/s0/` | S0 spike records |
| `inflight/replays.json` | In-flight landing plan |
| `shifts/`, `watchdog/`, `LEAD.lock`, `PAUSED_UNTIL` | As today |
| `plan/`, `QUESTIONS.md`, `DECISIONS.md`, `BOARD.md`, `reviews/`, `releases/`, `legacy/` | The old lead's files, kept as they were: read for resuming, never rewritten |

**Worktrees.** Builders read only their own brief file under ops/waves/<W>/, given by absolute path; the guard still blocks their Write and Edit under ops/. The guard blocks Write and Edit under `<repo>/ops/` from any working directory inside `.claude/worktrees/`.

### E2. Trailers, so status can be rebuilt from git

Each train's squash commit carries one block per card:

| Trailer | Example |
|---|---|
| `Task:` | `T-x` |
| `Tier:` | `H` |
| `Model-Builder:` | `opus` |
| `Reviewed-By:` | `opus+security` |
| `Gate:` | `<evidence id>` |
| `Defaults:` | `d12,d40` |
| `Round:` | `2` |

`npm run factory:state -- rebuild` works out merged status from `git log origin/main` alone, so a damaged ledger can be recovered.

COMMIT_HISTORY.md is frozen rather than deleted, because `infra/ci/phone-scan-exceptions.mjs:215` names it. Regenerating it was 26% of main's commits.

### E3. STATE.md: 150 lines or fewer, generated by script

**Sections**
- run ids in flight;
- the wave and train in flight;
- card counts by state;
- cards that fold set stuck for two null results in a row (part 2, C1);
- audit status;
- governor percentage;
- open alarms;
- owner decisions pending;
- the last 5 lessons;
- a preview of the next wave;
- lead notes: 5 lines per session or fewer, added with `npm run factory:state -- note "<text>"`.

**Counters.** state.mjs fold writes three new lines into ops/STATE.md. 'halted in a row: <n>' counts waves that end halted or with no result file, and any other wave resets it. 'A-MODEL waves in a row: <n>'. 'merges since re-check: <n>' counts from the last RC record, or from the audit exit when there is none. When either 'in a row' count reaches 2, fold raises A-HALT2 (part 4, F6), a stop condition that closes only through `npm run factory:alarm -- close A-HALT2 '<words>'`, which resets both counts.

**The rule.** The lead never edits STATE by hand.

### E4. Compounding: one lesson per corrected belief

**Triggers**
- a card failed and then passed;
- a dispute was ruled;
- an alarm fired;
- G2 named a culprit;
- the owner corrected something.

**What the compounder writes.** One LESSON per corrected belief, in the first form that works, in this order:
1. a test, as a card;
2. a lint rule whose message gives the fix, as a card to `infra/lint`;
3. a one-line role or CLAUDE.md rule, as an H-tier card;
4. a note in `ops/lessons/`.

**Recurring findings.** The same finding class 3 times within 30 cards raises A-REPEAT and opens a lint card.

**How lessons reach agents.** Only as tests, lints or rules, never as free text in briefs. That keeps prompts small.

<!-- prettier-ignore-end -->
