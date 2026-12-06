# STATE

The skeleton from the factory kit (kit 1), copied by the first run. From card F5b on, `npm run factory:state` writes this file (fold, note and rebuild) in 150 lines or fewer, and nobody edits it by hand. The old lead's file is kept as `legacy/STATE-2026-11-28.md`.

## Install

Not installed: `factory/INSTALLED` does not exist yet. The first run happens in an interactive session (type resume); until it ends, an unattended shift only runs S0's headless items or parks (master prompt, section 4).

## Runs in flight

None.

## Wave and train in flight

None. The next train is `train/batch-348`; `train/batch-347` was the last, merged at main ef1ab420.

## Cards

Cards: 19 in the kit (`.claude/factory/bootstrap/`); `npm run factory:init` copies them to `cards/` after F5c (first-run.md 4.6, step 0). Ready: 18. Parked: 1, F14, until the CTO ratifies ADR-021. The cards the lead merges itself keep status ready until `npm run factory:card -- sync` marks them merged (first-run.md 4.6, step 0). The old lead's `.md` cards stay beside them and are not counted here.

Bootstrap order (first-run.md, 4.5 to 4.8):

1. F1, then F2a, F2b and F2c, then F4, then F5a, F5b and F5c: bootstrap mode, the lead merges. The CTO installs the train runner after F2c.
2. F3: the first card on the full path, merged by the runner's first train. From then on only the runner merges.
3. S0, then F6, then `factory/INSTALLED`.
4. F7 to F15, through the runner, during the audit.

## Audit

Not started. Every step is pending in `audit/AUDIT.json`. After F5c, `npm run factory:audit -- status` is the only source of audit status.

## Governor

No usage reading yet. Phase 0 asks for one; readings go to `usage/usage.jsonl`.

## Open alarms

None.

## Owner decisions pending

See `owner/DECISIONS-NEEDED.md`, longest lead time first.

## Last 5 lessons

None.

## Next wave preview

Starting with the first wave after F6, in the order `inflight/replays.json` gives, the in-flight work lands: train R1 (T-1571s, T-1567s, T-1568s), then R2 (T-1573s), then R3 (T-1574s); R4 (T-1556s) does not wait. The T-1357 re-card waits in `inflight/after-audit.json` until the audit has exited.

## Where the old build stopped

- main is ef1ab420 (2026-11-28), the last of the four PRs that train 347 merged (#965 to #968). Nothing merged after it.
- The newest migration is 0040 business_setup_claim. The pin in `db/repo/money.int.test.ts` (line 777) is `slice(-11)`.
- Six branches were in flight; `inflight/replays.json` lands them.
- Where work stopped, in the old lead's words: `legacy/STATE-2026-11-28.md`, `BOARD.md` and `shifts/`. The old backlog: `plan/03-tasks.md` with `plan/04-dag.json`.

## Lead notes

None.
