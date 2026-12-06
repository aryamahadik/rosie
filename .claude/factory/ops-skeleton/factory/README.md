# ops/factory

The factory's own install records. Scripts and the first run write them; nobody edits them by hand.

| File          | Written by                                                        | What it says                                                                                                                               |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `phase0.json` | The first run, at the end of Phase 0 (first-run.md 4.1)           | Phase 0's results. Its presence is 4.1's skip test, so the first-run copies never overwrite it and `npm run factory:init` never creates it |
| `mode.json`   | `npm run factory:train -- --probe`, run by the train runner       | Mode G (GitHub Actions) or L (local), and when to probe again                                                                              |
| `s0/`         | `npm run factory:init` (first-run.md 4.6, step 0); then S0's runs | The S0 platform test: `S0.md`, `S0-shift.md`, `s0-wave.js`, its dummy cards, `ARMED` and `RESULT.json`                                     |
| `INSTALLED`   | The first run, last (first-run.md 4.9)                            | One line: "factory v2, kit 1, installed <output of date -u>"                                                                               |

## What INSTALLED means

INSTALLED is written last, and only when all of these hold:

- F1, F2a, F2b, F2c, F4, F5a, F5b and F5c have merged in bootstrap mode, the lead merging each one, and `npm run factory:card -- sync` has marked them merged.
- F3 has merged through the train runner's first train, after the CTO installed the runner.
- S0's gate items (S0-1, S0-2, S0-3, S0-6, S0-7, S0-8, S0-9 and S0-10) have passed, or each failed one has its fallback in place.
- F6 has merged through the runner.
- S0-9b has passed or has its accept line, and every fallback card recorded as built after F6, before INSTALLED has merged (first-run.md 4.9, step 0).

Before INSTALLED exists, every session is in the first run (master prompt, section 4). An interactive session resumes it where it stopped, since each step has a skip test. An unattended shift runs only S0's headless items, or parks: it writes `ops/PAUSED_UNTIL` and `ops/owner/NEEDS-FIRST-RUN.md`, and the first run clears both.

Once INSTALLED exists, every session starts at section 5, and unattended shifts build waves once the interactive session releases its lock.

The master prompt and first-run.md are not kept here: both are committed in the code repo, at `.claude/factory/master-prompt.md` and `.claude/factory/first-run.md`, and shift.sh reads the master prompt from there (card F1).
