<!-- prettier-ignore-start -->

# Final design, part 1 of 9: guide, checked facts, A (decision) and the fix register

**How to read this.** The tags [V] verified, [R] research, [E] estimate, [I] inferred and [S0] are defined under Marks below. Bracketed references such as "r1 §2", "[R w4 E2]" or "w4 E3" point to research notes that are not in the repo: treat them as background, not as files to open. Where a reference and the spec text differ, the spec text is authoritative. Headings and section ids (A1, B4, D7, F2(c), I3, M3.6, N2 and so on) are stable; other kit files cite them.

**Facts confirmed after the design was written.** They override the original text where the two conflicted, and the parts below already carry them:

| # | Fact | Applied in |
|---|---|---|
| 1 | The kit is committed to the repo. The master prompt is canonical at `.claude/factory/master-prompt.md` from the start: F1 makes it shift.sh's `ROSIE_MASTER_PROMPT` default, and F6 no longer creates it. The bootstrap cards, the first-run ops files and the S0 kit live under `.claude/factory/` (`bootstrap/`, `ops-skeleton/`, `s0/`); the first run copies them into `ops/`, and no copy overwrites a file | I2, I3, I4, J2, M1.1, M1.2, M3.28, M6.10, N0, N1 |
| 2 | The build host is the CTO's own Mac, where the old build ran. It already holds the handover folder (`ROSIE_HANDOVER_DIR`, default on line 15 of `infra/watchdog/shift.sh`), the code folder with `ops/` and `scratch/` (including `scratch/text/architecture.txt` revision 5.1), `.dev.vars`, a signed-in gh and Docker. Node 22.12 or later is checked, never assumed | F2(d), F8, G3, I1, I7, K, M3.23, N6 |
| 3 | `ops/` already exists on the host as the old lead's private git repo. The first run never deletes or overwrites it: it records its HEAD, creates the `ledger` branch from that HEAD and adds the new folders alongside. An old file on a new file's path moves to `ops/legacy/` first (`STATE.md` becomes `ops/legacy/STATE-2026-11-28.md`). The old files stay readable as the source for resuming. If `ops/` is absent, the original init applies and the backlog is rebuilt from the repo | B5, E1, I2, M3.24, M6, N2 section 4, N5 |
| 4 | The owner or the CTO types, as a plain message: resume the build and run its workflows. CLAUDE.md:3 accepts resume, resume the build, and this phrase. If only resume or resume the build was typed, the lead asks once, before any Workflow call (an ask listed in master-prompt section 3): 'Shall I run the factory workflows with the Workflow tool whenever the master prompt or first-run.md says to start one? Please answer in your own words.' None of these is `/resume` (Claude Code's built-in `/resume` opens the session picker). The block at the top of `CLAUDE.md` sends the main interactive session to the master prompt; subagents ignore it | I1, I7, M1.1, M5.1, N0, N6 |
| 5 | The old watchdog (`com.rosfield.rosie-watchdog`) may still be loaded in launchd. Phase 0 reads its log first and asks the person at the keyboard to run its uninstall script once (safe when nothing is loaded). Claude never changes launchd. The watchdog stays unloaded until S0 asks for its install script (master prompt 4.7; never before F1) | 0, I1, I3, J3, K, M3.28, N2 section 4, N6 |
| 6 | Committing the kit changes main. Phase 0 accepts origin/main at ef1ab420, or a descendant whose changes from ef1ab420 are only kit paths (`CLAUDE.md`, `.claude/factory/...`, `docs/factory/...`) | 0, I1, N2 section 4, N5 |
| 7 | The repo is public and owned by a user account. Standard GitHub-hosted runners are free, so mode G costs nothing; the probe still runs. GitHub's merge queue is not available (it needs an organization). Branch protection on main is available, and the owner turns it on | A4, D7, G2, I7, K, N6 |
| 8 | CTO setup takes about a day, and the audit about 3-5 days. During the audit's long machine runs, builders may also take L-tier cards that touch no H path and depend on no audited module. Builder slots scale with the usage governor and the ready list, within the workflow concurrency cap. The day-1 owner asks go to `ops/owner/DECISIONS-NEEDED.md`, longest lead time first. Calendar: best case about 3.5 weeks; plan on about 5-6 weeks (P50), 8 (P80) | C3, C4, F2, F8, H6, I2, I7, L, M3.1, M3.5, N2 sections 6-7 |
| 9 | Roles. The owner makes product decisions (the J-items). The CTO holds the build host, production access and ADR ratification, and is usually the person at the keyboard. Owner-present steps (the live phone test with the owner's phone, staging deploys) need the owner | I1, I3, I4, I7, M1.2, M3.29, M3.30, N2 section 4, N6 |

**What this is.** The final design for finishing the booking-assistant build with Claude Code agents: one master prompt plus the files it relies on. It resumes the build where it stopped on 2026-11-28, runs the one-time audit first, then runs the build loop.

**Reading order**

| Part | Holds |
|---|---|
| 1 | Checked facts; A, the decision; the fix register (every judge flaw, its fix, where) |
| 2 | B, agents, models and tiers; C, the loop end to end |
| 3 | D, gates, review, fix and merge; E, state and memory |
| 4 | F, the quality system: hard rules, audit (a)-(f), re-check, gold set, calibration, alarms, anti-diplomacy, why it will not slow down |
| 5 | G, tests, CI and host; H, usage and cost; L, today versus new |
| 6 | I, bootstrap and resume; J, configuration; K, risks |
| 7-8 | M, file specifications |
| 9 | N, the master prompt |

**Marks**
- [V]: checked read-only in the repo clone on 2026-12-05.
- [R]: from the research reports.
- [E]: an estimate; its basis is given where it is used.
- [I]: inferred, not yet checked.
- [S0]: assumed until the S0 spike proves it (part 6, I4). Nothing marked [S0] is relied on unattended before then.

## 0. Repo facts the design depends on [V]

| Fact | Source | Consequence |
|---|---|---|
| main is ef1ab420. The last train, `train/batch-347`, landed 2026-11-28 | git | New trains start at `train/batch-348`. Committing the kit makes main a descendant of ef1ab420 that differs only in kit paths, which Phase 0 accepts (I1 step 5) |
| settings.json has 40 allow and 33 deny rules. Allowed: `gh pr:*`. Denied: `Bash(git push --force:*)`, `Bash(git push -f:*)` and `Agent(fork)`. There is no `Workflow` allow. Four rules name the CTO's machine path: 3 `cp -R` allows and 1 Edit deny | `.claude/settings.json` | Add a Workflow allow, deny `gh pr merge`, replace the machine paths |
| `checkPush` blocks a bare `git push` while the checkout is on main. Force pushes are allowed only to `task/*`. `gh workflow run` is limited to merge-check. No rule covers `gh pr merge`. A malformed input lets the action through | `.claude/hooks/guard.mjs` lines 201-222, 432-470, 553-582 | Ops pushes must name the branch (`git -C ops push origin ledger`). Train branches are never force-pushed. Add a merge deny |
| launchd runs the watchdog every 900 s. A heartbeat older than 1,800 s is stale. Three crashes in 2 hours write STOPPED. The watchdog refuses to start if the handover build-prompt file is missing | `infra/watchdog/rosie-watchdog.sh` | The lead must rewrite LEAD.lock at least every 30 minutes. The shift must stop depending on the handover prompt. The host has the handover folder, so an old watchdog still loaded there would start old-style shifts: Phase 0 checks it first (I1 step 0) |
| shift.sh runs `claude -p` with `--settings`, `--permission-mode acceptEdits`, `--permission-prompts none`, `--output-format stream-json` and `--verbose`. It sets `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` and `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`, unsets API keys, defaults HANDOVER_DIR to the CTO's path, and writes PAUSED_UNTIL from LIMIT_RE | `infra/watchdog/shift.sh` | Keep every flag. Add `ROSIE_MASTER_PROMPT` and `ROSIE_UNATTENDED=1` |
| install.sh refuses unless the plist's WorkingDirectory equals the checkout. The plist names the CTO's folder in 6 lines | `infra/watchdog/install.sh` lines 25-30 | The plist becomes a template, filled in at install time |
| engines: node ^22.12.0, npm 10 or later. `.nvmrc` says 22. No `check:bundle`, `check:fast` or `factory:*` script exists. `secrets:staging:make` does exist | `package.json` | Wrap every new tool as an npm script. Deny the secrets scripts to agents |
| CLAUDE.md requires one plain command per Bash call: no pipes, redirection, `$(...)` or loops | `CLAUDE.md` | Each agent step is a single allowed command |
| Builders write `db/migrations/9999_<slug>.sql` and "the lead renumbers it at merge". An index on an existing table is built concurrently, alone in its file | `.claude/skills/migration/SKILL.md` | The train runner renumbers. At most 1 migration card per train |
| A test pins the exact last 11 migration names, ending `business_setup_claim` (0040) | `db/repo/money.int.test.ts:777` | Every migration card carries a pin-only edit, and the gate's pin check holds it to the pin's lines (part 3, D6) |
| T-1567's commit fe8c449e has the merge 96c32b36 as its parent. That merge's parents are 1acad480 (T-1554 round 2) and cef0c4ff (main). `git show --remerge-diff 96c32b36` shows no hand-resolved conflicts | git | Replay with `git rebase --onto origin/main 96c32b36` |
| T-1573 (663cfbea) adds 0041 pending_uploads and 0042 page_links_person_step_idx (concurrent, alone in its file), with no pin edit. T-1574 (1b94bc6f) adds 0043 walk_waits and sets the pin to `slice(-12)` ending business_setup_claim, walk_waits | git | Reconcile the pin (part 6, I5) |
| Pin tests (5 of 50 files):<br>- ci-triggers: push to main only, no pull_request, "every run step of ci's job is also a run step of merge-check's merge-check job", no job removed<br>- vitest-timeouts: 30 s limits; integration `fileParallelism: false` and only there; workers = `VITEST_MAX_WORKERS`, else 3<br>- local-merge-check: the merge-check job's step list<br>- ci-postgres-service<br>- guard.test | `infra/ci/*.test.mjs` | Every CI change edits its pin test in the same PR |
| merge-check accepts only `^(task\|train)/[A-Za-z0-9._-]+…$` | `merge-check.yml` | All branch names here fit |
| 16 role files. Builders: `isolation: worktree`, `maxTurns: 60`. QA has no Write or Edit | `.claude/agents` | A trimmed roster (part 2) |

## A. Decision

### A1. Base: design B, kept whole

All three judges ranked B first. B fits the owner's order of priorities:
- **Quality.**
  - The pass or fail decision is computed by code from schema-checked evidence.
  - Anything the reviewer could not check is listed as `not_run`, and an unchecked mandatory item blocks a pass.
  - One blind reviewer gives two verdicts (spec, quality) and must cite a line for every claim.
  - Cards have a scope lock and hard size limits.
- **Tokens.**
  - Each wave is one Claude Code workflow, restarted with the same args if its session ends, so builder chatter never reaches the lead's context.
  - The lead is a fresh, small Opus session per wave (STATE of 150 lines or fewer; under 60K tokens).
  - Per-call model pins route L and M cards to Sonnet.
- **Time.**
  - The build, gate and review pipeline runs in parallel.
  - Builders run affected checks only. The full suite runs once per train.

**Kept unchanged from B:**
- The card fields and states.
- Builder stop rules.
- Idempotent builders.
- A halt after 2 null agent results.
- The architect's single ruling on a dispute.
- `npm run factory:*` wrappers.
- Run ids kept in STATE.
- The S0 spike with fallbacks F-a and F-b.
- Phase 0 checks.

### A2. Grafts: each one fixes a named weakness of B

| Graft | From | Replaces or fixes |
|---|---|---|
| Model-free train runner under launchd every 10 minutes. Only it merges | A | Merging inside an agent workflow; a lead that waits for hours |
| Ops ledger on a private repo, branch `ledger`; trailers on every merge commit | A, C | Git-ignored ops that worktrees cannot see; history regeneration (245 commits) |
| A's builder cost shape and kill check after 20 cards | A | B's builder cost, which was about 40% too low |
| Template database, non-durable PostgreSQL, and pin tests in the same PR | A | 36-45 minute serial merge-check |
| Fine-grained guard rules (git grep flags, script drift, ops writes from worktrees) | A | Search ban; agents editing scripts and then running them |
| `BASH_MAX_OUTPUT_LENGTH=12000`; branch protection where the plan allows it | A | 30K-character logs; unprotected main |
| Usage governor (80/85/97%), layered routing, fails-on-main, hedge filter, honesty audit, planted-bug canaries | C | The two limit stops; Opus everywhere; diplomatic passes |
| Invariant attackers on money, booking, STOP and safety cards only | C | Reviewer panels on every card |
| Recurring finding becomes a lint whose message gives the fix (ratchet baseline) | C | Paying for the same review comment again and again |
| Probe dispatch on `train/probe-actions` to choose mode G (GitHub) or L (local) | C | Not knowing whether Actions runs at all (DL-165, DL-186) |
| `.worktreeinclude` copies the git-ignored `sources/` (handover copy) | C | Builders citing documents they cannot read |

### A3. Rejected, with reasons

- **Averaging the three designs.** The task forbids it. Every graft above is a discrete mechanism with an owner priority behind it.
- **C's re-scope of the remaining work.** The owner asked to finish the roughly 700 tasks. Cutting scope is the owner's call, and no report supports it.
- **C's single bootstrap PR, cherry-pick or rebase merges, and "rest merges".** They merge trees no check ran (part 3, D7).
- **A's per-card round 3 on Opus xhigh.** After 2 fix rounds a card is re-carded. A 7-round loop like T-304's cannot recur.
- **Five plan critics and contract-freeze review panels.** One calibrated plan critic replaces the critics. Contract-light (at most 2 freeze reviews) is offered to the owner as a decision, not assumed.

### A4. Five conflicts this design settles

1. **Safety deadline.** The safety line must arrive within 4 s, with a 988/911 fallback (`runtime/src/safety/arrival.ts`). The 18 s p95 figure is the canary limit for ordinary replies only.
2. **Declared Sonnet, actual Opus.** About 95% of the old builders ran on Opus. Routing is now enforced in four layers (part 2, B2), and a wrong model fails the gate.
3. **Repo visibility.** infra/ci/README says public (DL-436). ADRs 0011 and 0012 say private. Phase 0 reads the truth with `gh repo view --json visibility`:
   - Public: free 4-vCPU runners and branch protection are available, the phone scan stays mandatory, and handover documents never enter git.
   - Private: mode L, and the guard plus the runner are the only merge controls.
   - Verified after the design was written: the repo is public and owned by a user account. The public case applies, and mode G costs nothing. GitHub's merge queue is not available (it needs an organization), so the train runner stays the only queue. Phase 0 still records visibility.
4. **Merge-check on the Mac versus GitHub.** Measured by probe, not assumed (part 5, G2).
5. **Contract weight versus parallel safety.** Frozen versions stay. Review count is the owner's decision.

## A5. Fix register: every judge flaw, and where it is fixed

### Quality judge

| Flaw | Fix | Where |
|---|---|---|
| A's train has no migration renumbering | The runner renumbers each `9999_*.sql` to the next free number in a rename-only commit before G2. At most 1 migration card per train, at most 3 per wave. migrate.mjs refuses a shared or lower version, so a collision fails G2, never main | D6 |
| A's audit (f) uses 18 s for the safety line | Audit (f) requires the safety line within 4 s, with the 988/911 fallback. 18 s applies only to ordinary replies | F2(f) |
| B's audit (c) lets skeptics vote holes away; its exit needs only "triaged" | A test on origin/main decides every claimed hole: failing means confirmed, passing means refuted (and kept as a regression test). A claim with no test goes to a refuter, who must cite the enforcing line and a test that fails without it. If it cannot, the hole stays open and becomes a test card. Nothing is closed by vote. Exit: every confirmed hole fixed and merged, no open holes, and a blind second pass finds nothing new at P0 or P1 | F2(c) |
| B lets Sonnet decide equivalent mutants and breaks at baseline-2 | An Opus auditor signs each equivalent mutant with a reason in `tests/mutation/EQUIVALENT.md`. Every other survivor gets a killing test. The break threshold rises 75, then 80, then 85, and never drops below the audited baseline. SQL mutants must all be killed | F2(b) |
| B reviews CI and factory code at M tier | H tier covers `.claude/**`, `.github/**`, `infra/ci/**`, `infra/factory/**`, `infra/watchdog/**`, `tests/QUARANTINE.md` and package.json script lines | B3 |
| B keeps gate evidence in agent-writable `scratch/` | Only gate.mjs writes evidence, to `ops/evidence/`. Each record holds the sha and patch hash. The guard denies agent Write and Edit there, and any Bash command naming that path. G2 re-runs everything anyway | D2 |
| C merges trees no check ran | One squash merge per train, with `--match-head-commit`. Precondition: origin/main equals the train's base. Afterwards the main tree must equal the train tree; if not, alarm A-TREE and revert. One operation, so no partial state | D7 |
| C rewrites the gates in one giant bootstrap PR | 19 small F-cards (F1, F2a-F2c, F3, F4, F5a-F5c, F6-F15), each 400 production lines or fewer, each with its pin tests in the same PR, each reviewed at H tier | I3 |
| New: agents can run `gh pr merge` | A settings deny and a guard rule. Only the train runner (launchd, not an agent) merges | J1 |
| New: the money.int.test.ts pin | Trains R2 and R3 carry the pin edits. Every later migration card does the same | I5, D6 |
| New: a migration card edits the R1 money test with no money lens, so nothing checked the rest of its edit | The pin check in gate step 2: unless the card is H with the money lens, that file may change only in the slice line, new comment lines above it and new slugs that match the migration files the diff adds | D2, D6 |
| New: attackers ran only in round 0, so a fix round's rewrite of a money, booking, STOP or safety path went unattacked | Every round of an attack card ends with the attack run (gate step 14), which runs all its attack tests, round 0's included, at that round's sha. A fix round that rewrites one of those areas also gets a fresh attacker (rangediff rereview with an attack area) | C5, D2, D3 |
| New: plain `node` calls are not allowlisted | Every tool is an npm script: `factory:*`, `bundle:check`, `sources:copy` | M |
| New: host needs | Node 22.12 or later (checked in Phase 0, never assumed), 12 or more cores, 48-64 GB RAM. The host is the CTO's Mac; with fewer cores, builder slots scale down (C4) | G3 |

### Tokens judge

| Flaw | Fix | Where |
|---|---|---|
| B's builder (35 turns, 2.1M in, $1.13) is about 40% too lean | A's builder shape: 3.2M cache read, 0.25M write, 0.05M uncached, 80K out. About $1.85 on Sonnet, $3.70 on Opus | H1 |
| Plan total | P50 about $4.8K, P80 about $6.0K. 1.9 weeks of usage at $2.5K a week (2.4 at $2.0K). About 5-6 calendar weeks at P50, 8 at P80, and about 3.5 in the best case (revised after the design; H6) | H3, H6, L |
| Grafts named | Governor, fails-on-main, hedge filter, honesty audit, planted bugs, layered routing, attackers only where needed, findings turned into lints (from C). Kill check, model-free runner, branch protection, pins in the same PR, `BASH_MAX_OUTPUT_LENGTH=12000` (from A) | A2 |
| Extend S0 | S0 also proves: more than 25 agents and more than 1.5M tokens under `--permission-prompts none`; what a background-wait ceiling of 0 does; whether `--max-budget-usd` and `total_cost_usd` count workflow agents. Spawn depth stays 1 | I4 (S0-3 to S0-6) |

### Delivery judge

| Flaw | Fix | Where |
|---|---|---|
| A bare `git -C ops push` is refused by the guard | Always `git -C ops push origin ledger`. Verified in `checkPush`: a refspec that does not name main passes | E1 |
| Keep the ceiling 0 and stream-json | Kept in shift.sh | J2 |
| Multi-hour waits hit the 30-minute heartbeat kill | The lead never waits passively. It loops `npm run factory:heartbeat -- --wave W-NNN --sleep 540`. Each call takes 9 minutes or less, rewrites LEAD.lock, prints at most 8 lines, and returns early when the wave's result file appears. S0-1 proves this for more than 30 minutes under the real watchdog. Fallbacks: a CTO-approved watchdog liveness check on shift-log growth, then F-a with the CTO's agreement, or F-b, the owner's choice | C3, I4 |
| No worktree cleanup | `npm run factory:worktrees -- clean` at every session start and end. The train runner prunes its own clones | M |
| `--force-with-lease` against the settings deny | The factory never force-pushes. A rebase pushes a new branch, `task/T-x.rN`. S0-8 still records whether the deny matches, for the record | D5, I4 |
| T-1567's extra commits | Verified: the merge is 96c32b36, and cef0c4ff is its main-side parent. The replay drops both, and T-1554's three commits | I5 |
| Grafts named | A's launchd runner, ledger branch and in-flight replays. B's S0, run id in STATE, idempotent builders, halt after 2 nulls, `factory:*` scripts, G2 polls of 9 minutes or less, Phase 0. C's trailer state, `.worktreeinclude`, probe, governor, fails-on-main | A2, C, D, I |
| Owner time | About 1-1.5 hours in week 1, about 15 minutes a day for decisions, and about a day of CTO setup on the host (revised after the design) | I7 |
| New: the F-b driver did not set `ROSIE_UNATTENDED=1`, so the owner-present refusals would be off under it | driver.mjs exports it to every `claude -p`; its test checks the environment with a stub `claude` | I4, M3.27 |
| New: a silent CLI update could void what S0 proved | Background updates off (`DISABLE_AUTOUPDATER=1`); Phase 0 and S0 record the version; every session start compares `claude --version` with S0's `cli` and re-runs S0 in full on a change | I1, I4, J1, K, N2 section 5 |

<!-- prettier-ignore-end -->
