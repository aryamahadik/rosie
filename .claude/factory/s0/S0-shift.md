# S0: modes, runs and the shift part

S0 kit 1, for factory v2. The kit is committed at `.claude/factory/s0/`, and `npm run factory:init` writes it to `ops/factory/s0/` (first-run.md 4.6, step 0). While `ops/factory/s0/ARMED` exists, an unattended shift reads only this file (master prompt, section 4). The interactive lead reads it together with `ops/factory/s0/S0.md`, which says what S0 is, what each item tests, the interactive part, and what to do when an item fails.

## 1. Modes and run names

Each mode, with its run names in order, where it runs, and what it does:

- `smoke`: `S0-SMOKE`, then `S0-SMOKE2` and so on; interactive (S0.md 7.1). Checks the prerequisites and that a worktree agent runs.
- `headless`: `S0`; shift (H1). The main run: 10 dummy cards, the checkpoint, the sleeper, the probes, cleanup and `RESULT.json`.
- `bg`: `S0-4`; shift (H2). The S0-4 probe.
- `record`: `S0-R`, then `S0-R2` and so on; shift (H3), or interactive (S0.md 7.5). Finishes S0-1, S0-3, S0-4 and S0-5 from the shift records.
- `stall`: `S0-STALL`; shift (H0, H1). Records a main run that gave no result.
- `retest`: `S0-RT1`, then `S0-RT2` and so on; interactive (S0.md 7.7). Runs probes again after a fallback card merged.
- `accept`: `S0-A1`, then `S0-A2` and so on; interactive (S0.md 7.4). Records a fallback.
- `post-f6`: `S0-9B`, then `S0-9B2` and so on; interactive (S0.md 7.8), then once in a shift (H0) with the extra arg `shift: true`. S0-9b.
- `cleanup`: `S0-CLEAN1`, then `S0-CLEAN2` and so on; interactive (S0.md 7.1, 7.6). Deletes `task/S0-*` branches and the S0 worktrees.

Branches: the main run pushes `task/S0-C01` to `task/S0-C10`, and `post-f6` pushes `task/S0-C11`. Each run deletes them at its end. `task/S0-P8` is only the target of a dry run and is never created.

## 2. How to run a mode

1. Start it: `Workflow({scriptPath: "ops/factory/s0/s0-wave.js", args: {mode: "<mode>", name: "<name>"}})`, with any other args the step names. Before the run starts, the CLI can ask to approve each workflow run in an interactive session; the owner or the CTO answers Yes.
2. Before you record: if the tool result has an error field, the run did not start. Record nothing, and use the failure rule (master prompt section 3) with the error's first 300 characters; in a shift, also write `ops/PAUSED_UNTIL` 12 hours ahead as H0's first case does, so that the next shift does not start it again. Otherwise record it at once, as in master prompt 7.3: `npm run factory:state -- note "run <id> script=ops/factory/s0/s0-wave.js name=<name> args=mode:<mode>,name:<name>"`, with any other arg added as `,<arg>:<value>`. For `accept` and `retest`, name only the item or items; these short runs are never started again from their note (S0.md 7.3 folds them).
3. Loop the heartbeat on `<name>` as in master prompt 7.4: `npm run factory:heartbeat -- --wave <name> --sleep 540`, with the Bash timeout at 600000, until it prints done.
4. Read `ops/waves/<name>.result.json`. Its `ok` and `summary` say how the run went. The run folds its own result into STATE.md, so do not fold it again (except as S0.md 7.3 says).
5. A run name is used once. If `ls ops/waves` already lists `<name>.result.json`, take the next name in section 1's list.

Interactive only: before you end a turn while no run of yours is in flight, `rm ops/LEAD.lock` if you wrote it (master prompt section 3).

## 3. The headless part (watchdog shifts)

The master prompt's section 4 sends an unattended shift here while `ops/factory/s0/ARMED` exists and `RESULT.json` does not hold the line `"headless": "recorded",`: until the record step has run, and again after F6 while the S0-9b shift run is armed (`"headless": "post-f6",`, S0.md 7.8). By then the shift has run 5.1 to 5.3 and holds `ops/LEAD.lock`. These steps decide everything in an S0 shift: which run to start or restart, whether to loop the heartbeat, and when to remove the lock and end (`out/RUN.md` names the same run that STATE.md lists). Never ask questions here, and never end a turn while a run is in flight, except as H1 step 5 and H2 say.

### H0. Decide

1. `ls ops/factory/s0`, then `ls ops/factory/s0/out` (it fails until the main run has started; that is fine), then `ls ops/waves`. If `ops/factory/s0` lists `RESULT.json`, Read it.
2. Take the first case that applies:
   1. `ops/factory/s0/out` lists `NO-WORKFLOW.md`: a shift lead did not call Workflow (H1 step 2). Read it, and add an owner item: `npm run factory:state -- note 'OWNER: S0: a shift lead did not call Workflow; see ops/factory/s0/out/NO-WORKFLOW.md'`. Run `date -u -v+12H +%Y-%m-%dT%H:%M:%SZ` and write its output as the only line of `ops/PAUSED_UNTIL`, unless that file holds a later time. Then `rm ops/LEAD.lock` and end.
   2. `RESULT.json` holds the line `"headless": "post-f6",`: this is the S0-9b shift run (S0.md 7.8). Run mode `post-f6` under its next name (section 2) with the extra arg `shift: true`. If you do not call Workflow, write `NO-WORKFLOW.md` as H1 step 2 says and do case 1. When the run is done, Read `RESULT.json`: if it still holds that line, add an owner item, `npm run factory:state -- note 'OWNER: S0: the S0-9b shift run <name> did not set headless back to recorded'`, and write `ops/PAUSED_UNTIL` as case 1 does. Then `rm ops/LEAD.lock` and end.
   3. `RESULT.json` holds the line `"headless": "recorded",`, or `ops/waves` lists `S0-R.result.json`: the headless part is over. `rm ops/LEAD.lock`, park as the second bullet of the master prompt's section 4 says, and end.
   4. `ops/waves` lists `S0.result.json`, but `RESULT.json` is missing or does not hold the line `"main": "done",`: the main run ended without its results. If `ops/waves` lists `S0-STALL.result.json` too, park as in case 3. Otherwise run mode `stall` as `S0-STALL` (section 2) with the extra arg `why: "no-result"`, then `rm ops/LEAD.lock` and end.
   5. `ops/waves` does not list `S0.result.json`: go to H1.
   6. `ops/factory/s0/out` does not list `S0-4-turn-end.md`: go to H2.
   7. Otherwise go to H3.

### H1. The main run

Claude Code resumes a workflow run only inside the session that started it, and shift.sh starts every session fresh. So if `RUN.md` exists, the session that started the main run ended before the run did (S0-2 stops it on purpose), and this session starts the run again. S0-2 checks that this restart rebuilds nothing. Never call Workflow with `resumeFromRunId` here.

1. If `ops/factory/s0/out` lists `RUN.md`, Read it: its `run=` line names the old run.
2. Start the run: `Workflow({scriptPath: "ops/factory/s0/s0-wave.js", args: {mode: "headless", name: "S0"}})`. If you do not call Workflow, write `ops/factory/s0/out/NO-WORKFLOW.md` holding the reason (300 characters or fewer), then do H0's first case. If the tool result has an error field, the run did not start: do as section 2, step 2 says. Otherwise, at once, write `ops/factory/s0/out/RUN.md` holding the one line `run=<id>`, with the new id, then record the run as in section 2, step 2. If step 1 found an old run, end the note with the words `restarts <old id>`.
3. Loop the heartbeat: `npm run factory:heartbeat -- --wave S0 --sleep 540`, with the Bash timeout at 600000, until it prints done. Count the calls, and note whether the run's completion notice reached you before a call printed done.
4. When a call prints done, run `date -u +%Y-%m-%dT%H:%M:%SZ` and `cat ops/shifts/current.pid`. Write `ops/factory/s0/out/S0-1-done.md` with four lines: `done_at=<date>`, `pid=<pid>`, `notice_before_done=<yes or no>` and `heartbeat_calls=<count>`. Then `rm ops/LEAD.lock` and end.
5. If 20 heartbeat calls in this session have not printed done, stop waiting on S0. Run mode `stall` as `S0-STALL` (section 2), then `rm ops/LEAD.lock` and end.

### H2. The S0-4 probe: the one turn that ends while a workflow runs

1. Start mode `bg` as `S0-4`, and record it (section 2, steps 1 and 2). Do not loop the heartbeat on it.
2. Run `date -u +%Y-%m-%dT%H:%M:%SZ` and `cat ops/shifts/current.pid`. Write `ops/factory/s0/out/S0-4-turn-end.md` with three lines: `run=<id>`, `pid=<pid>` and `turn_end=<date>`.
3. Run `rm ops/LEAD.lock`, then end the turn at once: one line of text and no further tool call. The watchdog leaves a lockless shift alone for 30 minutes after current.pid was written, and the probe takes about 5 minutes. S0-4 records what the platform does when a turn ends while a workflow runs. This is the only place where the factory does that on purpose.
4. If a new turn reaches this session (for example the run's completion notice), run `date -u +%Y-%m-%dT%H:%M:%SZ`, write `ops/factory/s0/out/S0-4-new-turn.md` holding the one line `at=<date>`, then `rm -f ops/LEAD.lock` and end. Never resume or restart S0-4; the record step handles a probe that left no result.

### H3. The record step

1. Run mode `record` as `S0-R` (section 2).
2. `rm ops/LEAD.lock` and end. `RESULT.json` now holds `"headless": "recorded",`, so the next shift parks until the interactive session takes over.
