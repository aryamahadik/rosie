<!-- prettier-ignore-start -->

# Final design, part 7 of 9: M, file specifications (part 1: prompt, agents, workflows)

## How to read each entry

**Each entry gives:**
- the exact path;
- the writer group;
- how it lands;
- its purpose;
- the required contents;
- its constraints.

**How a file lands**
- **(P)**: installed by the master prompt on its first run, outside git or in the git-ignored ops repo. Files that start from the kit are copied from `.claude/factory/` (`bootstrap/`, `ops-skeleton/`, `s0/`), and no copy overwrites a file (part 6, I2).
- **(B)**: a bootstrap card merged in bootstrap mode (part 6, I3).
- **(G)**: a card through the gates and a runner train.
- **(O)**: an action the owner or the CTO takes.

**Rules that apply to every repo file**
- H tier for anything under `.claude/**`, `infra/**` or `.github/**`.
- Each file changes in a card of 400 production lines or fewer.
- Pin tests change in the same PR.
- No secret value, no person's name, and no new machine path: use `ROSIE_HANDOVER_DIR`, repo-relative paths and `$HOME`. Write `/Users/<cto>/…` if a path must be shown.
- No run of 7 or more digits and nothing shaped like a phone number: the phone scan (`infra/ci/phone-scan.mjs`) reads every tracked file.
- Agents use only allowlisted, one-command calls, as `CLAUDE.md` requires.

## M1. Prompt group

### M1.1 `.claude/factory/master-prompt.md`

**Group and landing:** prompt. Committed with the kit before the first run. The owner or the CTO types, as a plain message: resume the build and run its workflows. CLAUDE.md:3 accepts resume, resume the build, and this phrase. If only resume or resume the build was typed, the lead asks once, before any Workflow call (an ask listed in master-prompt section 3): 'Shall I run the factory workflows with the Workflow tool whenever the master prompt or first-run.md says to start one? Please answer in your own words.' None of these is `/resume`, and the block at the top of `CLAUDE.md` sends the main interactive session here. Later changes go through cards (G, H tier); F6 does not create it.

**Purpose.** The lead's instructions. shift.sh appends it as the system prompt of every unattended session (F1 makes it the `ROSIE_MASTER_PROMPT` default).

**Contents.** Part 9 in full:
- the hard rules, verbatim;
- mode detection;
- first-run install (Phase 0, the copies from `.claude/factory/`, the ledger branch on the existing ops repo);
- the audit gate;
- the wave loop;
- the heartbeat discipline;
- the stop conditions;
- the report rule.

**Constraints**
- About 9K tokens or fewer.
- It names only npm scripts and allowlisted commands.
- It never asks for secret values.
- It never deploys production.
- It touches nothing outside this repo except `ops/`.

### M1.2 `ops/factory/s0/S0.md`, `ops/factory/s0/S0-shift.md`, `ops/factory/s0/s0-wave.js`, `ops/factory/s0/cards/*.json`

**Group and landing:** prompt. Committed with the kit at `.claude/factory/s0/` (`S0.md`, `S0-shift.md`, `s0-wave.js`, `cards/S0-*.json`); `npm run factory:init` writes it to the `ops/factory/s0/` paths above (first-run.md 4.6, step 0).

**Purpose.** The S0 spike (part 6, I4).

**Contents**
- The tests S0-1 to S0-11, with their pass conditions.
- A workflow of 30 or more agents. Its dummy cards each run `npm run test:agent -- <one file>` and push `task/S0-<n>`. A sleeper agent keeps the run going for 35 minutes or more.
- Results go to `ops/factory/s0/RESULT.json`, including `cli`: the `claude --version` output S0 ran under, written by its record step (part 6, I4).
- The marker file `ops/factory/s0/ARMED` lets a watchdog shift run the headless items S0-1 and S0-2 before the factory is installed (part 9, section 4). S0.md tells the person at the keyboard (the CTO) how to start a shift and how to stop one mid-run for S0-2.

**Constraints**
- The run copy under `ops/factory/s0/` and its results are never committed to the repo; only the kit source under `.claude/factory/s0/` is.
- Never merges anything.
- Deletes its `task/S0-*` branches at the end with `git push origin --delete task/S0-<n>`. That form is allowed, and the guard passes task refspecs.

## M2. Agents group: role files, skills, hooks, settings

### M2.1 The 9 builder role files

**Path.** `.claude/agents/{action-layer,ai,database,frontend,integrations,playbook,release,runtime}-engineer.md` and `.claude/agents/architect.md`.

**Group and landing:** agents; edited through F6 (G).

**Purpose.** Builders do exactly one card round each.

**Frontmatter**

| Field | Value |
|---|---|
| `tools` | Read, Write, Edit, Glob, Grep, Bash |
| `model` | sonnet; opus for action-layer, ai and architect |
| `maxTurns` | 45 |
| `isolation` | worktree |
| `skills` | builder-protocol and stuck-report; plus migration (database), contract-change (architect), run-evals (ai) |
| `hooks` | Under the Stop key (Claude Code runs a subagent's Stop hook as SubagentStop): `node "$CLAUDE_PROJECT_DIR/.claude/hooks/builder-stop.mjs"` |

**Body: 120 lines or fewer**
- Owned paths.
- "Any default not in defaults_allowed is a NEED."
- "On a fix round change only what the findings require."
- "Disagree through DISPUTE, never in code."
- "Evidence is only the check commands you ran on your final commit, each with its exit code and counts" (the full rule is in the builder-protocol skill, M2.12).
- Report as REPORT JSON.

**Constraints**
- The 49-53 template lines repeated in today's files move into the builder-protocol skill.
- References to sections of the handover build prompt, which agents cannot read, are replaced by `docs/factory/README.md` rule ids.
- release-engineer.md says: "Never deploy, roll back or seed staging; the lead does it when the owner asks."
- The hard rules R1-R8 are copied word for word from `docs/factory/README.md`, "Rules that never bend"; a pin test in `infra/ci/factory-decide-sync.test.mjs` checks that each role file's R3 text equals the README's.

### M2.2 `.claude/agents/qa-eval-engineer.md`

**Group and landing:** agents; edited through F6.

**Changes**
- Gains Write and Edit.
- Writes tests only: `tests/**` except `tests/mutation/**`, `**/*.test.ts`, `evals/gold/**`.
- Never gives verdicts.
- Model Sonnet; Opus for H code.
- Max turns 45.

**Constraint.** The gate's scope check enforces its `may_touch`.

### M2.3 `.claude/agents/task-reviewer.md`

**Group and landing:** agents; new, through F6.

**Purpose.** The blind spec and quality review of one sha.

**Frontmatter**

| Field | Value |
|---|---|
| `tools` | Read, Glob, Grep, Bash |
| `model` | opus (pinned per call: sonnet on L) |
| `maxTurns` | 25 |
| isolation | none |

**Body**
- first-run.md Appendix B, verbatim (part 9, N3 is replaced by it); `infra/ci/factory-decide-sync.test.mjs` compares task-reviewer.md's reviewer paragraph with Appendix B's.
- The VERDICT schema, with the item ids that `checked` and `not_run` use: G<n> for card.gives[n-1], P<n> for card.proves_it_with[n-1], RG:<file> for a regression_guard file, and R<n> for a hard rule (part 3, D3).
- A checklist for each of B4's 12 lenses, keys and pii included, 3-5 lines each, naming the enforcing files of R1-R6.
- The line that the working tree is main, not <sha>, so repository files are read only with `git show <sha>:<path>`.

**Allowed commands:** `git show <sha>:<path>`, `git diff <base>...<sha>`, `git grep <pattern> <sha>`.

**Constraints**
- Runs no tests.
- Never edits.
- Never receives the builder's summary.

### M2.4 `.claude/agents/security-reviewer.md`

**Group and landing:** agents; edited through F6.

**Changes**
- Drops worktree isolation and reads by sha.
- Lenses: keys, personal data, consent and STOP, money flows, logs (no partial secrets, as in DL-356 and DL-363).
- Uses the VERDICT schema and the same "evidence or not_run" rule as the task reviewer.
- Max turns 25.

### M2.5 `.claude/agents/invariant-attacker.md`

**Group and landing:** agents; new, through F6.

**Purpose.** Break R1-R6 with tests.

**Frontmatter:** opus, high effort, max turns 40, worktree isolation.

**Body**
- The hard rules, with their enforcing files.
- Method: one failing test per claimed hole, under `tests/attack/<area>/`, on a new branch `task/<id>.atk.<W>.<round>` (the wave and round of the sha it attacks; part 2, C5) or `task/AUD-c-<area>`. Its own pass or fail claims never decide a card: the attack run (part 3, D2 step 14) runs its tests.
- At most 5 tests per card, and 15 per audit area.
- Uses the ATTACKS schema.

**Constraint.** The gate rejects any file outside `tests/attack/**` on attack branches.

### M2.6 `.claude/agents/refuter.md`

**Group and landing:** agents; new, through F6.

**Purpose.** Decide claims that have no test, and run the honesty audits.

**Frontmatter:** opus, read-only, max turns 25.

**Body**
- "Refute only by citing the enforcing line and a test that fails without it. Prove the failure with `npm run mutate:line -- <file>:<line> --tests <files>`."
- How mutate:line works (card F11): a fixed scratch clone at `scratch/mutation/line/`, reset, then `git checkout --detach <sha>` (default origin/main). It runs the named tests once unmutated first (a failure prints invalid), removes the one line, runs them again, and prints killed, survived or invalid. While its lock or Stryker's is held it prints busy and exits 3 at once; the refuter retries once.
- "Otherwise answer `cannot_refute`."
- For an honesty audit: judge the merged card from scratch, giving MEETS or MISSES with cited lines.

### M2.7 `.claude/agents/auditor.md`

**Group and landing:** agents; new, through F6.

**Purpose**
- Audit (b): sign equivalent mutants.
- Audit (d): map the business rules.

**Frontmatter:** opus, high effort, max turns 40.

**Constraints**
- Writes only through its own card (`tests/mutation/EQUIVALENT.md`, `ops/audit/rules-map.json`).
- Every entry carries a reason and the auditor's signature.
- A Sonnet agent may never sign.

### M2.8 `.claude/agents/planner.md` and `.claude/agents/plan-critic.md`

**Group and landing:** agents; new, through F6.

**Planner**
- Opus, high effort.
- Turns epics into cards (part 2, B4) through `npm run factory:card -- new <json-file>`. The script validates the fields, the size limits and `reason_class`.
- Its body holds first-run.md Appendix E, verbatim: its inputs in order, and where the old build stopped.

**Plan-critic**
- Opus, medium effort, read-only.
- Covers five lenses at once: coverage, dependencies, loop risk, parallelism, tests.
- Reports blocking items only, in 2 rounds at most.

**Constraint.** The planner may not lower a tier.

### M2.9 `.claude/agents/compounder.md`

**Group and landing:** agents; new, through F6.

**Frontmatter:** Sonnet, medium effort, max turns 20.

**Body**
- The LESSON schema.
- Forms in priority order: test, lint, rule, note.
- Writes with `npm run factory:lesson -- add <json-file>`.
- Opens a lint card when the same finding class appears 3 times in 30 cards.

### M2.10 `.claude/agents/factory-runner.md`

**Group and landing:** agents; new, through F6.

**Frontmatter**

| Field | Value |
|---|---|
| `model` | haiku |
| effort | low |
| `maxTurns` | 6 |
| `omitClaudeMd` | true |
| `tools` | Bash, Write |

**Body**
- "Run exactly the one command you are given. Return its JSON output unchanged."
- "Pass the Bash timeout your prompt names; never return while your command runs."
- "Return the JSON the command printed, whatever its exit code. Only if it printed none, return {error, exit, last_lines}." Every factory command that reaches a verdict prints its JSON and exits 0 (part 8, rules list), so a refusal or a failed gate step comes back as JSON.
- "Write only the file you are told to write, under ops/waves/."

### M2.11 `.claude/agents/critic-{coverage,dependencies,loop-risk,parallelism,tests}.md`

**Group and landing:** agents; removed through F6, moved to `docs/factory/retired/`. The plan-critic replaces them.

### M2.12 `.claude/skills/builder-protocol/SKILL.md`

**Group and landing:** agents; new, through F6.

**Steps.** Builders never use a local task branch: they never create, switch to or push a local `task/<id>` branch, and work detached.
1. `git fetch origin`.
2. Check this card's branch head on origin. A pushed round counts as DONE only when its head has no Status: trailer and its checks exit 0: report it and stop. A head whose Round: is at or above the round asked and that carries a Status: trailer is continued from that head (step 3 then detaches there). A head with no Round: trailer is a human commit, built on as it is.
3. `git switch --detach origin/task/T-x` when step 2 found a head to continue from or a human commit; otherwise `git switch --detach origin/main` (round 0) or `git switch --detach origin/task/T-x` (fix round).
4. `npm ci --prefer-offline`.
5. Work only inside `may_touch`.
6. `npm run factory:check -- --card T-x`.
7. Builder commit subject: '<id>: round <n>', with trailers Task: <id>, Round: <n> and a Co-Authored-By line naming the builder's model. Interim pushes add Status: PARTIAL; stops add Status: STUCK, NEED or DISPUTE.
8. `git push origin HEAD:refs/heads/task/T-x`.
9. Return the REPORT, with `brief_token` copied from the brief's last line.

**Evidence.** A builder's evidence is only the check commands it ran on its final commit, each with its exit code and counts: every proves_it_with command, plus any other npm run check it relied on. Never git, npm ci, install, deploy, seed, secrets or file-writing commands. The gate re-runs each one. Step 11 fails with 'claim not re-runnable' for a claim that is not npm run <script> or npm test with plain arguments, that names a script the settings deny or ask (secrets:\*, deploy:\*, rollback:\*, seed:\*, cf, hyperdrive:\*, linq:\*, check-tester:\*), or that holds a quote character.

**Also covers**
- Rebase (part 3, D5): detach at the newest of `origin/task/T-x` and `origin/task/T-x.r(N-1)`, `git rebase origin/main`, `npm run factory:check -- --card T-x`, then `git push origin HEAD:refs/heads/task/T-x.rN`. A pin test checks that SKILL.md holds no 'git switch -c' and no 'git switch task/'.
- The migration pin rule (part 3, D6).
- The stop rules.
- The one-command rule.

### M2.13 Skill edits

**Group and landing:** agents; edited through F6.

| File | Change |
|---|---|
| `.claude/skills/task-card/SKILL.md` | The JSON card fields, replacing build-prompt section 10 |
| `.claude/skills/stuck-report/SKILL.md` | The JSON STUCK form |
| `.claude/skills/migration/SKILL.md` | "The train runner renumbers 9999 files"; the pin-only edit; at most 1 migration card per train |

### M2.14 `.claude/hooks/builder-stop.mjs`

**Group and landing:** agents; new, through F6.

**Event.** SubagentStop (a Stop or SubagentStop event; `hook_event_name` either).

**Exits 2 with a reason when:**
- the worktree has uncommitted changes;
- HEAD has no `Task:` trailer;
- HEAD is not on origin under the card's branch (`task/<id>` or `task/<id>.r<N>`), the card id being read from HEAD's `Task:` trailer, since a detached HEAD has no branch name;
- no `scratch/factory/stamps/<HEAD>.json` with exit 0 exists.

**Trust.** F6 declares builder-stop under the Stop key of each builder's frontmatter, which Claude Code runs as SubagentStop for that subagent; F6 adds no builder-stop entry to .claude/settings.json. Frontmatter hooks of a project subagent run only in a trusted folder. The CTO accepts the trust dialog in the first interactive run (first-run.md Appendix C, step 2); trust is keyed on the repo root and covers .claude/worktrees, and the permissions page (code.claude.com, "What runs before you trust a folder") limits its -p column to a folder never trusted. The sub-agents page says a -p session does not count as trusted, so S0-9b settles it on the host: it must pass with in_shift true on a 7.8 run. If the hook does not fire in the shift, S0.md section 10's fallback card adds hooks.SubagentStop = [{hooks: [{type: command, command: node "$CLAUDE_PROJECT_DIR/.claude/hooks/builder-stop.mjs"}]}] to .claude/settings.json and makes builder-stop.mjs exit 0 at once unless input.agent_type is one of the nine builder roles (M2.1), because SubagentStop also fires for every other agent and for Claude Code's internal agents, whose agent_type can be empty. infra/ci/factory-builder-stop.test.mjs covers what card F6 lists, including each builder file's frontmatter declaring the hook under Stop.

**Exception.** If the last assistant message in the transcript is a STUCK, NEED or DISPUTE report, the hook allows the stop.

**Constraints**
- One `node` start per call.
- It never reads keys.
- After the block cap (8) the agent may end. The gate still catches the problem.

### M2.15 `.claude/hooks/guard.mjs` and `infra/ci/guard.test.mjs`

**Group and landing:** agents; edited through F3. F3 is the last bootstrap-period card and the first to go through gate, review, queue and a runner train (part 6, I3).

**Purpose.** Adds every rule in part 6, J1, using token checks.

**Constraints**
- Keeps today's rules unchanged: secrets, environment dumps, handover writes, pushes to main, force pushes only to `task/*`, production deploys, `gh workflow run` limited to merge-check, the fork block.
- Fails closed, and its header says so: only stdin that is not valid JSON exits 0; a stdin read error and any error after parsing (stdin 'null' included) deny with exit 2. The settings hook sets `"onFailure": "block"` (part 6, J1).
- Every new rule gets allow and deny cases in `guard.test.mjs`.

### M2.16 `.claude/settings.json`

**Group and landing:** agents; edited through F3, and through an S0 fallback card for hooks.SubagentStop only if S0-9b fails in a shift (M2.14).

**Contents.** Exactly the changes in part 6, J1.

**Constraints**
- It stays valid against the schema.
- The deny list stays a superset of today's, minus the one Edit deny that named a machine path.
- `Agent(fork)` stays denied.
- `defaultMode` stays acceptEdits.
- `disableBypassPermissionsMode` stays "disable".

## M3. Orchestration group, part 1: workflows

**All four workflows end the same way.** Every workflow that records a step writes what it records to `ops/waves/<name>.record.json` (for calibrate.js, the score file that score writes), records it with `--file <that file> --hash <its FNV-1a>`, and finishes every other step, unstage included. Only then does a runner write `ops/waves/<name>.result.json`, as the workflow's very last call on every exit path; that file ends the lead's heartbeat loop. Workflows never fold; the lead folds at 7.8. A try/catch around the script body sends every exit through that last write, and every `agent()` goes through one `call()` wrapper that logs the first 160 characters of a throw and returns null, so throws count toward the halt after 2 nulls. The names are W-NNN for waves, RC-n for re-checks, AUD-<step> for audit steps (AUD-<step>-<n> on a re-run, M3.3), and CAL-n for calibration.

### M3.1 `.claude/workflows/build-wave.js`

**Group and landing:** orchestration; new, through F6.

**Purpose.** One wave (part 2, C5).

**Required**
- The `meta` block.
- Every `agent()` call pinned with `model` and `effort`, and checked against a schema.
- `isolation: 'worktree'` for builders and attackers only.
- Semaphores for `args.builders` builders (set per wave by `factory:wave -- make` from the governor, the ready list, memory and the connection budget; part 2, C4), 2 gates and 1 attacker (attackers run under their own semaphore of 1).
- `decide()` as pure code, with the hedge filter; on unknown, the one re-ask of part 3, D3.
- On an attack card, the attack run at the end of every round, and a fresh attacker in a fix round that rewrites a money, booking, STOP or safety path (part 2, C5).
- Gate calls looped as part 3, D2 says: repeated while running is true, at most 8 calls, then `--stop` and a null.
- A halt after 2 nulls, a throw counting as a null through the `call()` wrapper.
- Idempotent re-entry: queued, training and merged cards return as already, and every other card starts at its recorded round.
- The result file: ops/waves/<W>.result.json is {wave, halted, why, cards: [{card, state, round, sha, findings: <count>, unknown: <count>, reviews: <path of that round's ops/waves/<W>/<card>-<sha>.reviews.json>}]}, 2 KB or less, with a null slot named by its card id. A runner writes it as the workflow's very last call on every exit path, after every record and unstage step. Workflows never fold; the lead folds at 7.8. fold is idempotent per run name plus result-file hash and prints 'already folded' on a repeat. A halted run with no result file folds by its run id.
- A return value of 2 KB or less.

**Constraints**
- No `Date.now` or `Math.random`.
- No file access: runner agents do all input and output.
- No merging.
- Usually about 60 agent calls or fewer per wave.

### M3.2 `.claude/workflows/recheck.js`

**Group and landing:** orchestration; new, through F6.

**Phases**
1. Runner: `npm run factory:audit -- request recheck` (`ops/audit/requests/recheck.json`), which the train runner serves with `npm run mutate -- all --incremental` and `npm run mutate:sql`. The workflow then waits with runner calls of `npm run factory:heartbeat -- --wait 540` until `ls ops/audit/requests` lists `recheck.result.json` (at most 16 calls, then null).
2. Attackers on the areas touched in the last 50 cards.
3. Five refuters run the honesty audit.
4. Calibration sample of 10.
5. Runner: `npm run eval:smoke`, with the Bash timeout at 600000.
6. Runner: `npm run factory:report -- recheck`.
7. A runner writes the record file with 'Write exactly this text' and runs `npm run factory:audit -- record recheck --file <that file> --hash <fnv(text)>`; then the result file, last.

**Constraint.** Alarms are raised by the scripts, never by the agents.

### M3.3 `.claude/workflows/audit.js`

**Group and landing:** orchestration; new, through F6.

**Arguments.** `{step: "b"|"c"|"c2"|"d"|"e", name}`. Step (a) needs no agents: `npm run factory:audit -- request a` asks the runner (M3.9, M3.26). (b)'s machine run is a runner request too (`npm run factory:audit -- request b`); audit.js `{step: b}` starts only after `ops/audit/requests/b.result.json` exists and does the agent work on the survivors.

**Names.** An audit run is AUD-<step> the first time and AUD-<step>-<n> on a re-run, where n is one more than the highest AUD-<step>-<n>.result.json that ls ops/waves lists (n starts at 2). audit.js accepts ^AUD-<step>(-[2-9]|-[1-9][0-9]+)?$ for its own step and fails loudly on anything else.

**Purpose.** Each step runs its phases as part 4, F2 describes them. Results are written to `ops/waves/<name>.record.json` and recorded with `npm run factory:audit -- record <step> --file <that file> --hash <h>`.

**Constraints**
- (c) never closes a claim by vote.
- (f) has no workflow: it stays interactive in the master prompt (section 6), owner present.

### M3.4 `.claude/workflows/calibrate.js`

**Group and landing:** orchestration; new, through F6.

**Purpose.** Run the 40-diff calibration.

**Steps**
1. It gets the item list with up to 6 runner calls, each running `npm run factory:heartbeat -- --wait 20` and then `npm run factory:calibration -- list`, until one returns a list; never a standalone sleep. A denied or null answer counts toward the halt after 2 nulls, never as fewer than 40 items.
2. While list shows fewer than 40 items, it first builds the set (part 8, M6.7): an agent that reviews nothing in that run plants one defect from part 4, F5's list in each bad diff, and a runner stores each item, {id, diff, expected, defect, source, card, evidence, gate}, with `npm run factory:calibration -- add <file>`. The gate field is copied from `ops/evidence/<card>/<sha>.json`. No diff ever goes inside a prompt.
3. For each item a runner runs `npm run factory:calibration -- stage <id>`, which commits the item's diff onto its base as a local branch named after its card id, with the subject '<card>: round 0' and the trailers Task: <card> and Round: 0, and prints {sha, card, gate, evidence}.
4. Reviewers get the normal review prompt for that sha (the card, the sha, the gate summary and evidence list from stage; files read with `git show <sha>:<path>`), never the diff text and never the word calibration.
5. `npm run factory:calibration -- score <run> --verdicts <file> --hash <h>` computes recall and false fails from the stored expected values, writes `ops/waves/<run>.score.json`, prints {file, hash} and raises A-CALIB below the bar; `unstage <id>` follows. A runner then runs `npm run factory:audit -- record calibration --file <the score file> --hash <the hash score printed>`, and the result file comes last.

**Constraint.** Reviewers are never told that the diff is a calibration item.

<!-- prettier-ignore-end -->
