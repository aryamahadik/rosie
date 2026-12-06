<!-- prettier-ignore-start -->

# Final design, part 6 of 9: I (bootstrap and resume), J (configuration) and K (risks)

## I. Bootstrap and resume

### I1. Phase 0: the master prompt's first interactive run, owner present, about 15 minutes

The heading's "owner present" means the person at the keyboard: usually the CTO, on the CTO's own Mac (the host). The owner is needed only for owner-present steps. The owner or the CTO types, as a plain message: resume the build and run its workflows. CLAUDE.md:3 accepts resume, resume the build, and this phrase. If only resume or resume the build was typed, the lead asks once, before any Workflow call (an ask listed in master-prompt section 3): 'Shall I run the factory workflows with the Workflow tool whenever the master prompt or first-run.md says to start one? Please answer in your own words.' None of these is `/resume` (part 9, N0).

Each check is one command, and the results go to `ops/factory/phase0.json`. If any check fails, the run stops and names what the person at the keyboard must do.

0. **Old watchdog first.** `tail -n 2 ops/watchdog/watchdog.log` shows when the old watchdog last ran (no log is a result, not a failure). Whatever it shows, the person at the keyboard runs `infra/watchdog/uninstall.sh` once in their own terminal; it unloads the job for the current user and is safe when nothing is loaded. Claude never runs `launchctl`. The watchdog stays unloaded until S0 asks that person to run `infra/watchdog/install.sh` (master prompt 4.7; never before F1). Then `ls -a ops` and `ls -a ops/watchdog` report, by name only, whether `ops/watchdog/STOPPED`, `ops/PAUSED_UNTIL` and `ops/LEAD.lock` exist. Claude only reports them. If `STOPPED` or `PAUSED_UNTIL` is there, the person at the keyboard decides whether to clear it before S0, because the watchdog and every session start obey both (part 9, N2 section 5).
1. **Tool versions.** `node --version` (22.12 or later: check it, never assume it), `npm --version` (10 or later), `docker compose version`, `gh --version`, and `claude --version`, recorded as the CLI version (I4 says how it is held).
2. **GitHub sign-in.** `gh auth status`. gh is already signed in on the host; if it is not, the CTO signs in. Claude never handles the token.
3. **Repo visibility.** `gh repo view --json visibility,defaultBranchRef` records public or private. It was verified public, owned by a user account, after the design was written; Phase 0 still records it.
4. **Actions activity.** `gh run list -L 5` shows whether Actions has run recently.
5. **Main is where the build stopped.** `git fetch origin`, then `git log -1 --format=%H origin/main`. If it prints ef1ab420, go on. If not, origin/main must be a descendant that changes only kit paths: `git log --oneline origin/main..ef1ab420` must print nothing (so ef1ab420 is an ancestor), and `git diff --name-only ef1ab420 origin/main` must list only `CLAUDE.md` and paths under `.claude/factory/` and `docs/factory/`. Committing the kit makes such a descendant. Anything else means someone changed main: stop and ask. (The highest existing train is batch-347 [V], so the runner starts at 348.)
6. **Files present, contents never read.** Before F5c there is no `factory:preflight`, so `ls -a` in the repo root (names only) shows whether `.dev.vars` and `ops/` exist, `ls scratch/text` shows `architecture.txt`, `git -C ops log -1 --format=%H` records the old ops HEAD that the ledger branch starts from (part 3, E1), and `ls -d "<handover path>"` checks the handover folder. The path is `ROSIE_HANDOVER_DIR` if the person at the keyboard set it, otherwise the HANDOVER_DIR default on line 15 of `infra/watchdog/shift.sh`, read with the Read tool (the kit never copies that path). From F5c on, `npm run factory:preflight` does this and reports only present or absent. Nothing ever prints contents. The guard blocks naming a secret file directly.

Phase 0 runs before F3's allow rules exist, so some checks (`node --version`, `npm --version`, `sysctl -n hw.ncpu`, `sysctl -n hw.memsize`, `docker compose version`, `gh --version`, `claude --version`, `gh auth status`, `gh repo view`) raise a permission prompt. The person at the keyboard answers each one; Claude never approves a prompt.

7. **Install and start the database.** `npm ci`, then `npm run db:up`.
8. **Usage baseline.** The person at the keyboard reads `/usage` and the prompt records it.
9. **Host facts.** ops/factory/phase0.json gains: host.perf_cores (sysctl -n hw.perflevel0.physicalcpu); host.disk_free_gb (df -g ., Available column); host.macos (sw_vers -productVersion); host.sleep_ac (pmset -g custom, sleep under AC Power); host.filevault (fdesetup status: on or off); host.lint_peak_gb and host.tsc_peak_gb (/usr/bin/time -l around Phase 0's npm run lint and npm run typecheck, maximum resident set size); docker.mem_gb and docker.cpus (docker info); docker.disk_limit_gb, claude_plan (both typed by the CTO); session_limit (yes or no, from /usage). Names and numbers only, never a secret. Free disk under 100 GB adds an owner item, and the 50 GB floor of A-HOST is checked against the Docker disk limit (part 5, G3).
10. **Sibling projects.** The master prompt touches nothing outside this repo except `ops/`, and it only reads the handover folder. It starts, stops or changes no other project, service or scheduled job on the host, launchd included.

### I2. Installed by the master prompt on first run (outside git, or in git-ignored ops)

The files come from the kit, committed under `.claude/factory/`. The first run copies them with the Read and Write tools (plain `cp` is not allowed), each only where `ls` shows no file yet, so no copy overwrites a file (from F5c on, `npm run factory:init` does the same; its one exception is `--refresh-s0`, below):
- `.claude/factory/ops-skeleton/<path>` to `ops/<path>`;
- `.claude/factory/bootstrap/*.json` to `ops/cards/`;
- `.claude/factory/s0/` to `ops/factory/s0/`.

**Files written with the Write tool**

| File | Contents |
|---|---|
| `ops/STATE.md` | Skeleton. Written after the old `ops/STATE.md` has moved to `ops/legacy/STATE-2026-11-28.md` (below) |
| `ops/factory/INSTALLED` | Version and date. Written last, after F6 merges and S0 passes, so an interrupted first run resumes instead of counting as installed |
| `ops/factory/phase0.json` | Phase 0 results, including the old ops HEAD and the `claude --version` output |
| `ops/usage/usage.jsonl` | Usage readings |
| `ops/audit/AUDIT.json` | Every audit step pending |
| `ops/inflight/replays.json` | I5's plan |
| `ops/cards/F1.json` to `ops/cards/F15.json` | The bootstrap cards, 19 files (F1, F2a, F2b, F2c, F3, F4, F5a, F5b, F5c, F6 to F15), written by `npm run factory:init` from `.claude/factory/bootstrap/` |
| `ops/owner/DECISIONS-NEEDED.md` | Decisions for the owner. It opens with the day-1 asks, in the order of the file's own lead-time estimates: J-13 calendar OAuth apps and Google verification; J-08, J-06 and J-05 production; J-18 and J-19 gold labels and sizing; J-12 Stripe test keys and Connect, J-16 Places key and J-17 geo provider; then J-02 live eval budget and a new launch date (Dec 3 has passed), whose line reads 'Calendar:' in place of 'Lead time:'; then, each asked when it arrives, the grouped triage list (audit (e)), the 60-item gold seed review and a slot for the live phone test (audit (f), with the owner's phone) |
| `ops/factory/s0/` | The S0 workflow and its dummy cards, written by `npm run factory:init` from `.claude/factory/s0/` (`S0.md`, `S0-shift.md`, `s0-wave.js`, `cards/S0-*.json`). Results go to `ops/factory/s0/RESULT.json`. init never overwrites; the one exception is `npm run factory:init -- --refresh-s0`, refused while `ops/factory/s0/ARMED` exists or when ROSIE_UNATTENDED=1, which rewrites `ops/factory/s0/` from `.claude/factory/s0/` and prints refreshed when a file changed (first-run.md 4.7, step 1) |

The master prompt is not installed here. It is committed with the kit at `.claude/factory/master-prompt.md` before the first run, and F1 makes it shift.sh's `ROSIE_MASTER_PROMPT` default, so S0's watchdog shifts read it too.

**Making ops a repo.** On the host, `ops/` is already the old lead's git repo (part 3, E1). The first run never runs `init` there, and never deletes, resets, cleans, stashes or overwrites anything:
1. `git -C ops status --short` lists any uncommitted old files. They stay, and the first ledger commit records them as they are.
2. `git -C ops switch -c ledger` creates the ledger branch from the HEAD that Phase 0 recorded. The old branch stays as it was.
3. Write `ops/legacy/README.md` (one line: the old lead's files, kept for resuming) so that the folder exists, because `git mv` fails without it. Then `git -C ops mv STATE.md legacy/STATE-2026-11-28.md`.
4. Copy and write the files above, all except `ops/factory/INSTALLED`.
5. `git -C ops add -A`, then `git -C ops commit -m "factory install"`.
6. If `git -C ops remote -v` lists an `origin`, run `git -C ops push -u origin ledger`. If not, the CTO creates a private repo; then `git -C ops remote add origin <url>` and `git -C ops push -u origin ledger`.

**If `ops/` is absent** (fallback): write the same files, then `git -C ops init -b ledger`, `git -C ops add -A` and `git -C ops commit -m "factory install"`, add the private remote as in step 6, and have the planner rebuild the backlog from the repo (part 2, B5).

### I3. Bootstrap cards: small, ordered, with their pins in the same PR

**Order.** F1, F2a, F2b, F2c, F4, F5a, F5b and F5c land in bootstrap mode, in that order. F3 then goes last: it is the first card to travel the full path. That path is `factory:gate` (from F4), an Opus review, `factory:queue -- add` (from F5a, which re-runs decide()), and the runner's first train. This order removes a chicken-and-egg problem: the gate and the queue that F3's train needs already exist.

**Bootstrap mode** applies until F3 merges. All bootstrap cards are H tier, Opus-built.
1. The lead uses the Agent tool with the role file, `model: opus` and worktree isolation. Each card branch is cut from the current origin/main, after the previous merge.
2. The existing merge-check runs on the card branch: `npm run merge-check:local -- task/F1`.
3. An Opus reviewer applies the part 3 review instructions. It is given the merge-check result, so a red check costs no review.
4. The pass rule is mechanical, not the lead's opinion. The merge-check is green, and the VERDICT has spec MEETS, quality OK, no P0 or P1 finding, and nothing in `not_run`. If it passes, the lead merges with `gh pr create`, then `gh pr merge --squash --match-head-commit <sha>`. Today's settings allow both. F3 removes the merge command. After each merge, the tree of origin/main must equal the tree of the checked sha (`git log -1 --format=%T` on each); if not, the lead stops and tells the person at the keyboard.
5. **A runner fault on F3's train.** The runner fix card id is RF-<n>. It is written with npm run factory:card -- new to ops/cards/RF-<n>.json and briefed by that file's absolute path. It merges under the bootstrap exception only with the CTO's approval in chat, and only before F3 merges (master-prompt rule 4, first-run 4.6 step 6). Card ids match ^[A-Za-z0-9][A-Za-z0-9.-]*$ and hold no '..': F3, S0F-1, T-1568s, T-1568s.atk, J1-SCN-01 and RF-1 pass; an id with / is refused. After RF-<n> merges, F3 starts no fix round for the runner-caused red: it is re-queued with `npm run factory:queue -- add F3`, with its same short sha and reviews file (OD-runnerfix).

| Card | Scope | Lands |
|---|---|---|
| F1 | Watchdog for any host. The plist becomes a template filled by install.sh. shift.sh reads `ROSIE_MASTER_PROMPT`, defaulting to `.claude/factory/master-prompt.md` (committed with the kit), exports `ROSIE_UNATTENDED=1`, runs up to 12 clean lead sessions in a row, and passes `--add-dir` only if the handover folder exists. The watchdog no longer requires the handover prompt. Updates `watchdog.test.sh` | Bootstrap mode. The CTO runs `infra/watchdog/install.sh` later, when S0 asks (master prompt 4.7; the old job was unloaded in Phase 0) |
| F2a, F2b, F2c | Train runner:<br>- F2a: cut, renumber, G2 dispatch and poll<br>- F2b: `merge.mjs` with its 5 checks, and revert<br>- F2c: attribution and bisection<br>Also: the runner's plist and `install-train.sh`. Tests run on throwaway repos | Bootstrap mode. The CTO then installs the runner on the host |
| F4 | `factory:check` (G0), `factory:gate` (G1), fails-on-main, claim re-run, the evidence writer, `test:agent`, `guard:invariants` with `.claude/factory/invariants.json` | Bootstrap mode |
| F5a | The factory scripts, part 1: `decide.mjs`, queue, card and brief (with sync, unpark and excerpt), tier and lenses with `tiers.json` | Bootstrap mode |
| F5b | Part 2: wave make with the audit filter, heartbeat, state (with alarm close), ledger, usage | Bootstrap mode |
| F5c | Part 3: worktrees, rangediff, preflight, init, report, audit and calibration | Bootstrap mode |
| F3 | Guard and settings hardening (J1), plus guard.test additions | After the eight bootstrap-mode cards, through the full path and the first runner train. **From here on only the runner merges** |
| F6 | The workflows `build-wave.js`, `recheck.js`, `audit.js` and `calibrate.js`. Role files, new and edited. The builder-protocol skill and the builder-stop hook. Not the master prompt: the kit already commits `.claude/factory/master-prompt.md` | Runner, after S0 passes |
| F7-F10 | Speed cards (part 5, G1) | Runner, during the audit |
| F11 | Mutation configs and the SQL mutant tool. The CTO runs the install on the host | Runner |
| F12 | Lints and structure tests | Runner |
| F13 | `sources:copy` and `sources:verify`. `.worktreeinclude` and `.gitignore` gain `sources/`. The machine-path allows are removed | Runner |
| F14 | CLAUDE.md as a map of 40 lines or fewer (it keeps the resume block at the top, word for word, and the one-command rule), checked by `infra/ci/claude-md.test.mjs`; `docs/factory/README.md` (a first version ships with the kit); the frozen-history note; infra/ci/README modes; ADR-021 (a draft ships with the kit; its number is provisional, and F14 assigns the final one when it moves the record into `docs/adr/`) | Runner |
| F15 | Blind canaries: stored planted-defect commits, one in every 20 cards (part 4, F5), tracked only in `ops/calibration/canaries/map.json` | Runner, during the audit |

F8 and F13, and F11 with F7 or F8, share files, so wave make never puts them in one wave; they land one after another.

**When unattended shifts start.** Once INSTALLED exists: F1 to F6 have merged (F2a to F2c and F5a to F5c included), S0's gate has passed, and S0-9b has passed after F6.

### I4. S0: proving the platform before relying on it

**When and how.** S0 runs after F3 (so after F4 and F5a to F5c too, and with F3's `Workflow` allow in place) and before F6. It runs the S0 kit committed under `.claude/factory/s0/`, from the copy `npm run factory:init` made in `ops/factory/s0/`. That run copy and its results (`ops/factory/s0/RESULT.json`) are never committed to the repo. Its dummy cards run one test file each, push only `task/S0-*` branches, and never merge.

**Cost and time.** About $60-100 and 2-3 hours. [E]

| Id | Test | Pass condition |
|---|---|---|
| S0-1 | The real watchdog starts a shift. The lead runs a workflow of 35 minutes or more, looping `factory:heartbeat -- --sleep 540` | No kill. LEAD.lock is never more than 10 minutes old. Completion is detected through the result file. Whether the completion notice arrives mid-turn is recorded |
| S0-2 | Kill the shift mid-run. The next shift restarts the run (a run resumes only in its own session) | The restarted run reports both builds pushed before the stop as existing, same sha, and rebuilds nothing |
| S0-3 | 30 agents and more than 1.5M tokens, headless, with `--permission-prompts none` and a Workflow allow | No denial or stall |
| S0-4 | `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0`: what happens if the turn ends while background work runs | Behaviour recorded. The design never ends a turn while a workflow runs |
| S0-5 | Whether `total_cost_usd` and `--max-budget-usd` count workflow agents | Answer recorded. The governor's input is chosen from it (part 5, H4) |
| S0-6 | Spawn depth 1 | Workflow agents run. An agent's own Agent call is refused |
| S0-7 | Model pins | Each Co-Authored-By line matches its pinned model. Asking for Fable never runs Fable (refused or substituted) |
| S0-8 | Pushes | `git -C ops push origin ledger` passes. A bare `git -C ops push` is blocked. `--force-with-lease` against the deny is recorded only, since the factory never force-pushes |
| S0-9 | Hooks inside workflow agents | The guard denies a forbidden command. builder-stop blocks a finish that has no stamp |
| S0-10 | A failing agent | It returns null. Two nulls halt the run |
| S0-11 | Tools | Whether Grep and Glob tools exist is recorded. `git grep` works under the allow rule |
| S0-9b | After F6, before INSTALLED: builder-stop blocks a finish that has no stamp, first interactively, then inside one unattended shift | A hook refuses the builder's finish in the shift run. Frontmatter hooks of a project subagent run only in a trusted folder, so shifts rely on the trust the CTO accepted (first-run.md Appendix C, step 2); if the hook does not fire there, S0.md section 10's fallback card adds the settings hook |
| After F6 | A dummy gate of 12 minutes, interactively and in a shift | Its JSON comes back through repeated gate calls (part 3, D2), with no Bash call outliving its timeout |

**The gate.** S0-1, -2, -3, -6, -7, -8, -9 and -10 must pass. S0-9b, and the after-F6 gate check, must pass or have a fallback in place before INSTALLED is written. S0-9 also probes the agent_type rule: a workflow agent that runs `npm run factory:alarm -- close A-TEST x` is denied.

**The CLI version S0 proves.** Claude Code behaviour the factory relies on has changed between minor versions (the fork-mode default, resume reruns, usage-limit reruns). So:
- Phase 0 records `claude --version` in `phase0.json`, and S0's record step writes the output of `claude --version` (allowed from F3 on) to `RESULT.json` as `cli`, the version S0 proved.
- F3 turns background updates off for every session that loads the repo settings (`DISABLE_AUTOUPDATER=1`, J1). The CTO also sets it in user settings (Appendix C), so no session on the host updates the shared CLI; the next check still catches a manual update.
- Every session start compares `claude --version` with `cli` (part 9, N2 section 5). A different version stops new waves and audit steps until S0 passes again on it, in full: S0-1, S0-3 and S0-7 cannot be re-tested alone, and the full gate covers S0-9, and S0-2 for restart, with them.

**Fallbacks**
- **If S0-1 fails,** the CTO approves the watchdog change F1b. A shift then counts as alive if its LEAD.lock heartbeat **or** its shift-output file changed within 30 minutes. Re-test. If it still fails:
  - **F-a**, with the CTO's agreement: an interactive lead in a session the CTO leaves open on the host. A workflow there pauses at a usage limit only when the limit resets within 24 hours; a weekly limit can reset later, and then neither the run nor the session waits for it.
  - **F-b**, the owner's choice: `infra/factory/driver.mjs` under launchd. It runs one `claude -p` per card step, pinned with `--model`, `--max-turns` and `--max-budget-usd`, and exports `ROSIE_UNATTENDED=1` to each, as shift.sh does, so every owner-present refusal still holds (part 8, M3.27). It costs about 10-15% more [E].
- **If S0-3 fails,** waves are capped at 5 cards.
- **If S0-7 fails,** each role gets per-model agent files (for example `runtime-engineer-opus.md`).
- **If a shift lead does not call Workflow.** A shift may call the Workflow tool only on the user's own words, which the shift message gives (J2). ops/factory/s0/out/NO-WORKFLOW.md: written by a shift lead that does not call Workflow at S0-shift H1 step 2, holding the reason (300 characters or fewer). The fallback card (S0.md section 10) changes the message in `infra/watchdog/shift.sh`, or makes the `-p` prompt a project skill whose instructions call Workflow, with its test, and S0 runs again; if that fails too, F-a.
- **If S0-9b fails in the shift.** Unless the shift run stopped before its probe (S0.md section 10), the frontmatter hook did not fire in the shift. S0.md section 10 applies: the lead builds the fallback card that adds hooks.SubagentStop to .claude/settings.json, with builder-stop.mjs's agent_type filter, as in S0.md 7.8, step 1, then does 7.8 again from step 2.

### I5. Landing the in-flight work

**What these cards are.** Each is a normal card: G1, review, then a runner train. None has a recorded QA verdict. A builder runs the commands in a worktree in the first wave after F6, one command per call.

**Train R1:** T-1571s, T-1567s and T-1568s. These are contracts and contract tests, with no migration.
```
git fetch origin
git switch -c task/T-1571s origin/task/T-1571
git rebase origin/main
git push origin task/T-1571s
git switch -c task/T-1567s origin/task/T-1567
git rebase --onto origin/main 96c32b36
git push origin task/T-1567s
git switch -c task/T-1568s origin/task/T-1568
git rebase --onto origin/main 1acad480
git push origin task/T-1568s
```
- Each `rebase --onto` drops T-1554's three pre-squash commits; for T-1567 it also drops the clean merge 96c32b36. T-1554 is already on main as d6b6386d.
- Proves-it: `contracts:check`, `guard:contracts`, and the contract project.

**Train R2:** T-1573s, after R1 merges.
- `git switch -c task/T-1573s origin/task/T-1573`, then `git rebase --onto origin/main fe8c449e`.
- Add one pin-only commit: `slice(-13)` ending `"business_setup_claim", "pending_uploads", "page_links_person_step_idx"`.
- Migrations 0041 and 0042 keep their numbers. The runner checks there is no collision.
- H tier, with a security review: `pending_uploads` holds a sealed personal object key.

**Train R3:** T-1574s, after R2.
- `git switch -c task/T-1574s origin/task/T-1574`, then `git rebase --onto origin/main 002906c9`.
- Resolve the pin conflict to `slice(-14)` ending `"business_setup_claim", "pending_uploads", "page_links_person_step_idx", "walk_waits"`.

**Train R4:** T-1556s.
- `git switch -c task/T-1556s origin/task/T-1556`, then `git rebase --onto origin/main bb37a5f7`.
- Proves-it: `npm run bundle:check -- v3.1`. That is a new script in the card's `may_touch`, wrapping `bundles/v3.1/check.mjs`. Also the cut check: a cut is refused if it would give the same bundle id with other bytes.
- If either fails, re-card T-1556 against today's compiler.

**T-1357:** re-carded as an H safety card for today's dispatcher. The old commit ea0c2810 is reference only.

**Ignored:** T-1179, D-000-factory and the docs branches. Their content is already on main.

### I6. The first product cards after the audit

1. **J1-SCN-01:** a scenario test over the 11 live steps: S1-01, -02, -03, -74, -11, -04, -08, -09, -77, -76, -10. It runs on bundle v3.1 with test doubles. Today there are 0 scenario tests.
2. **Meaning search and the planner.** These are enablers. The Nov 23 phone test went silent at S1-09; T-1555 and T-1557 to T-1559 only park the turn.
3. **Then, in dependency order:** the rest of journey 1, the 51 missing contract tests, journey 2, then journeys 3-12. Each journey card adds gold items.

### I7. Owner time and the CTO session

The host is the CTO's Mac (confirmed after the design was written), so the host steps are the CTO's. What the design first listed as owner and CTO blockers (provide the host, sign in to gh, create the ops repo, hand over the documents, `architecture.txt` and `.dev.vars`, confirm the visibility) is already done.

**Owner, about 1-1.5 hours in week 1**
1. Start the day-1 asks in `ops/owner/DECISIONS-NEEDED.md`, in its order (I2): J-13; J-08, J-06 and J-05; J-18 and J-19; J-12, J-16 and J-17; then J-02 and a new launch date, since Dec 3 has passed; then, each asked when it arrives, the grouped triage list, the 60-item gold seed review and a slot for the live phone test with the owner's phone.
2. Turn on branch protection on main (the repo is public): no force push, no deletion, linear history.
3. Decide contract-light and any (d) or (f) deferral. Visibility is known (public), and the probe picks mode G or L.

**Owner, after week 1**
- About 15 minutes a day: the generated report and pending decisions.
- About 20 minutes for the gold seed review.
- About 20 minutes for the phone test, audit (f).

**CTO, setup on the host, about a day; at the keyboard on and off over days 1 and 2, about 2-3 hours hands-on**
1. Nothing to hand over. These are already on the host:
   - the handover folder (`ROSIE_HANDOVER_DIR`, default on line 15 of `infra/watchdog/shift.sh`);
   - the exact `scratch/text/architecture.txt` (revision 5.1), which 8,704 line citations depend on;
   - the ops repo, `ops/`, kept whole (part 3, E1);
   - `.dev.vars`, which never goes through chat.
2. Be at the keyboard for the first run: type, as a plain message, resume the build and run its workflows (not `/resume`; after only resume or resume the build, the lead asks once whether to run the factory workflows, and the CTO answers in their own words); answer Phase 0's permission prompts; run `infra/watchdog/uninstall.sh` once when Phase 0 asks (safe when nothing is loaded); run `infra/factory/install-train.sh` after F2c and `infra/watchdog/install.sh` on day 2, when S0 asks (master prompt 4.7; never before F1); start and stop the S0 shifts as `S0.md` says; run the Stryker install on F11's branch (part 4, F2(b)); give the ledger a private remote if `ops/` has none.
3. Access to GitHub, Cloudflare staging, Neon and Resend is the CTO's own on this Mac. If a staging step fails for access, it becomes an item for the CTO. Keep the owner's phone on the Linq allow-list (`STAGING_LINQ_ALLOWLIST`) for audit (f).
4. Confirm that the three secrets made in place on staging stay as they are.
5. Ratify ADR-021.

The checklist the CTO follows is first-run.md Appendix C: the lead prints it in full, and it holds every CTO step with its exact wording, the user-settings step and the open decisions (OD-...) among them. This section only summarises it.

## J. Configuration

### J1. `.claude/settings.json` (card F3)

**Allow, added**
- `"Workflow"`
- `"Bash(git grep:*)"`
- `"Bash(git range-diff:*)"`
- `"Bash(git rev-parse:*)"`
- `"Bash(git merge-base:*)"`
- `"Bash(git ls-files:*)"`
- `"Bash(gh repo view:*)"`
- `"Bash(claude --version)"`, exactly that command: the session-start version check and S0's record step (I4)

**Allow, kept until F13:** the 3 `cp -R "/Users/<cto>/…"` rules. F13 removes them once `npm run sources:copy` works.

**Ask, added** (a human answers in an interactive session; `--permission-prompts none` denies them in a shift): `"Bash(npm run cf:*)"`, `"Bash(npm run deploy:staging:*)"`, `"Bash(npm run deploy:preview:*)"`, `"Bash(npm run rollback:staging:*)"`, `"Bash(npm run seed:staging:*)"` and `"Bash(bash infra/scripts/cf.sh:*)"`.

**Deny, added**
- GitHub commands:
  - `"Bash(gh pr merge:*)"`
  - `"Bash(gh api:*)"`
  - `"Bash(gh secret:*)"`
  - `"Bash(gh variable:*)"`
  - `"Bash(gh repo edit:*)"`
  - `"Bash(gh workflow enable:*)"`
  - `"Bash(gh workflow disable:*)"`
  - `"Bash(gh run watch:*)"`, moved from allow: no agent waits on a run with it (the runner polls with `gh run view`, part 3, D7)
- Secret and setup scripts:
  - `"Bash(npm run secrets:staging:*)"` and `"Bash(npm run secrets:staging:make:*)"`, the only two secrets scripts (a rule must name an exact package.json script; F3's settings test checks it)
  - `"Bash(npm run hyperdrive:staging:create:*)"`
  - `"Bash(npm run linq:staging:create:*)"`
  - `"Bash(npm run check-tester:token:make:*)"`
- Runner-only modes and pushes:
  - `"Bash(npm run factory:train -- --auto:*)"`
  - `"Bash(npm run factory:train -- --baseline:*)"`
  - `"Bash(npm run factory:train -- --probe:*)"`
  - `"Bash(npm run factory:revert -- --apply:*)"`
  - `"Bash(git push *train/*)"`, whose middle `*` also matches `HEAD:train/` and flags
- Protected paths:
  - `"Read(ops/calibration/**)"`
  - `"Edit(ops/evidence/**)"`
  - `"Edit(ops/verdicts/**)"`
  - `"Edit(sources/**)"`

  These deny rules match paths under each agent's own working directory; from a worktree, the guard protects the main checkout's ops/.

**Deny, kept until F13:** the Edit deny that names the CTO's path (F13 removes it). The guard also blocks writes by folder name and by `ROSIE_HANDOVER_DIR`.

**Also added**
- `"availableModels": ["opus", "sonnet", "haiku"]`
- `"cleanupPeriodDays": 14`, at the top level
- `"env"`, where every value is a JSON string:
  - `CLAUDE_CODE_SUBAGENT_MODEL`: `"sonnet"`
  - `BASH_MAX_OUTPUT_LENGTH`: `"12000"`
  - `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`: 10 on a host with 12 or more cores, else max(3, cores minus 2), from the `Host: <n> cores` line of F3's brief (Phase 0's `host.cores`), written as a string
  - `CLAUDE_CODE_FORK_SUBAGENT`: `"0"`, so an Agent call runs in the foreground
  - `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`: `"1"` (shift.sh exports it too, J2)
  - `DISABLE_AUTOUPDATER`: `"1"`, so the CLI that S0 proved is not replaced in the background (I4)

**Hooks.** The PreToolUse guard keeps its matcher, and its command hook gains `"onFailure": "block"`. The guard fails closed: only stdin that is not valid JSON exits 0; a stdin read error and any error after parsing deny with exit 2. Card F6, not F3, adds the builder-stop hook (part 7, M2.14) under the Stop key of each builder's frontmatter, which Claude Code runs as SubagentStop for a subagent; F6 adds no builder-stop entry to this file. Those hooks run only in a trusted folder: the CTO accepts the trust dialog in the first interactive run, trust is keyed on the repo root and covers .claude/worktrees, and S0-9b proves the hook fires inside a shift. If it does not, S0.md section 10's fallback card adds hooks.SubagentStop = [{hooks: [{type: command, command: node "$CLAUDE_PROJECT_DIR/.claude/hooks/builder-stop.mjs"}]}] to this file, and builder-stop.mjs then exits 0 at once unless input.agent_type is one of the nine builder roles.

**New guard rules in `guard.mjs`.** These are token checks, so spacing and flag order cannot slip past them:
- Deny `gh pr merge`.
- Deny `factory:train` with `--auto`, `--baseline` or `--probe`, and `factory:revert --apply`.
- Deny pushes to `train/*`.
- Deny these `git grep` flags: `--no-index`, `--untracked`, `-O` (or `--open-files-in-pager`), and `-f` pointing at a denied path.
- **Script drift.** Deny running `factory:*`, `merge-check:*`, `deploy:*`, `secrets:*`, `migrate`, `db:*` or `cf` when HEAD's package.json script differs from origin/main's.
- Deny Write and Edit under `<repo>/ops/` from any working directory inside `.claude/worktrees/`.
- Deny Write and Edit on `ops/evidence/**` and `ops/verdicts/**`, and Read of `ops/calibration/**`, from anywhere.
- Deny writes under `sources/`, and `git add sources/`.
- Deny secret put and secret bulk through `cf.sh`, wrangler or `npm run cf`, for everyone. Deny deploy, versions and rollback through them, and `npm run deploy:*`, `rollback:*` and `seed:*`, when `ROSIE_UNATTENDED=1` or the working directory is inside `.claude/worktrees/`.
- From inside `.claude/worktrees/`, deny `factory:queue -- add`, `factory:audit -- record`, `factory:card -- unpark` and `factory:calibration`; from anywhere, deny `factory:calibration` unless `ops/STATE.md` lists a CAL-n or RC-n run in flight.
- From anywhere, deny `npm run factory:alarm`, `factory:audit -- record defer-d` and `defer-f`, `factory:card -- unpark`, `factory:state -- note-close` and `factory:state -- unpause` when the hook input has agent_type or agent_id (any subagent or workflow agent); the lead's own calls carry neither.
- A path counts whether it is relative or absolute, so an absolute path from a worktree to the main checkout's ops/ is caught.
- Deny every `launchctl` command (master prompt rule 6).
- Whenever a secret read is blocked, raise A-SECRET through `infra/factory/lib.mjs` alarm().

### J2. shift.sh environment (card F1)

**Kept**
- `--output-format stream-json --verbose`
- `--permission-mode acceptEdits --permission-prompts none`
- `--settings`
- `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0`
- `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`
- API keys and agent teams unset

**Added**
- `ROSIE_UNATTENDED=1`.
- `--append-system-prompt-file "$ROSIE_MASTER_PROMPT"`, defaulting to `.claude/factory/master-prompt.md`. The kit commits that file before the first run, so there is no fallback path.
- The shift message, word for word: "Continue the Rosie build as its lead. Follow the master prompt. Read ops/STATE.md first. I ask you to run the factory workflows with the Workflow tool each time the master prompt or S0-shift.md says to start one." It has no apostrophe, because shift.sh keeps MESSAGE in single quotes. It is the user's own words asking to run workflows, which the Workflow tool needs.
- Next to the spawn-depth export, and in the S0 F-b driver: `export BASH_DEFAULT_TIMEOUT_MS=$((45 * 60000)) BASH_MAX_TIMEOUT_MS=$((240 * 60000))`. Never in `.claude/settings.json`. No tracked file holds the computed 7-digit values: tests compute them with the same arithmetic.

**Never:** `--bare`, which skips hooks.

### J3. launchd jobs (installed by the CTO)

On the host the CTO runs both installers. The old watchdog job is unloaded first, in Phase 0 (I1 step 0), and stays unloaded until S0 asks for install.sh (never before F1).

Both launchd templates, infra/watchdog/com.rosfield.rosie-watchdog.plist and infra/factory/com.rosfield.rosie-train.plist, keep AbandonProcessGroup true and add ProcessType Interactive. The watchdog template also gains @HANDOVER_DIR@, written as ROSIE_HANDOVER_DIR in EnvironmentVariables only when install.sh runs with that variable set. Tests read the keys with plutil -extract <key> raw on macOS only.

| Job | Interval | Notes |
|---|---|---|
| Watchdog | 900 s | Logic unchanged; plist filled in at install |
| Train runner | 600 s | Runs `npm run factory:train -- --auto`. Single-instance lock; logs to `ops/trains/runner.log` |

## K. Risks

| Risk | Mitigation |
|---|---|
| The S0 liveness test fails | CTO-approved liveness on log growth, then F-a with the CTO's agreement, or F-b, the owner's choice (I4) |
| The weekly-limit mapping is unknown | Governor calibrated at 10 and at 20 cards; kill check; the A-USAGE and A-PAUSE bands, printed by `factory:usage -- status` (part 5, H4) |
| Reviewers drift toward agreeing | Calibration, a canary every 20 cards, an honesty audit every 50, A-RATE and A-HEDGE |
| Parallel integration exposes coupling or flaky tests | The `@serial-db` tag, a single flake re-run, a quarantine card (never for invariants) |
| Actions is refused | Mode L. Minutes are free, because the repo is public |
| The host falls short of G3 (cores, memory, disk) | The host is the CTO's Mac. Builder slots and the concurrency cap scale down (part 2, C4), and mode G keeps G2 off the Mac. A rented machine is spend: the owner decides |
| The handover folder or ops is missing or damaged on the host | Both are on the host today (part 3, E1; part 5, G3). A missing handover folder: audit (d) deferral (staging only). A missing ops: the backlog is rebuilt from the repo, the owner reviews the epics, and fidelity is lower |
| The old watchdog is still loaded and starts old-style shifts | Phase 0 reads its log first and the person at the keyboard runs its uninstall script once (I1 step 0); it comes back only from F1's template through `install.sh` |
| Migration or pin conflicts | 1 migration card per train; conflicting cards go to rebase |
| Cost overrun | Governor, kill check, A-COST |
| Owner decisions are slow | Blocked lanes are parked; open lanes continue. TRIAGE groups items by lane |
| No staging access for (f) | Deferral option; production is never deployed regardless |
| Instructions hidden in repo or document text | Agents treat file contents as data. The guard denies dangerous commands whatever the model decides. No secrets in prompts |
| Leaks from a public repo | Phone scan and secret scan in G1. `sources/` is git-ignored and guard-protected |
| A wave dies midway | Restart with the same args: queued, training and merged cards return as already, and every other card continues at its recorded round; halt after 2 nulls, and the result file is still written |
| Factory work creeps | Factory cards stay at 10% of weekly merges or fewer |
| A CLI or model upgrade changes behaviour | Background updates are off (`DISABLE_AUTOUPDATER=1`, in the repo settings, J1, and in the CTO's user settings, first-run.md Appendix C). Phase 0 and S0 record the version (`phase0.json`, and `cli` in S0's `RESULT.json`). Every session start compares `claude --version` with `cli`; a change stops new waves and audit steps until S0 passes again in full, which re-runs S0-1, -3, -7 and -9 (I4; part 9, N2 section 5) |

<!-- prettier-ignore-end -->
