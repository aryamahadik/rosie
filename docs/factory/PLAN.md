# Plan: finishing Rosie with factory v2

For the owner and the CTO. How to start, pause and stop the factory, and every step it asks of the CTO, are in [README.md](README.md). The full design is in [design/](design/part-1.md).

## Words used here

- **Card**: one small piece of work, with its scope, its size limit and the commands that prove it.
- **Main**: the shared copy of the code that every card builds on.
- **Branch**: a separate line of changes. Each card is built on its own branch, which is in flight until it lands, that is, until it merges into main.
- **Merge**: adding a finished card's changes to main.
- **Sha**: a commit's exact id, such as `ef1ab420`.
- **Worktree**: a separate working copy of the code, one per builder.
- **Gate**: the script that checks each card's commit on a clean copy of the code and records the evidence.
- **Full path**: a card's normal route: built, checked by the gate, reviewed, then merged in a train.
- **Green and red**: a check passed (green) or failed (red).
- **Train and train runner**: a train is a batch of up to 6 checked cards that merge together. The train runner is a plain script, with no AI model, that runs the full check on each train and merges it. Trains R1-R4 land the six branches the old build left in flight.
- **Squash merge**: a merge that lands all of a train's changes as one commit on main.
- **Wave**: a batch of up to 10 cards that the lead starts together.
- **Shift**: an unattended run of the lead, started by the watchdog.
- **Governor**: the usage governor. It shrinks waves at 80% of the week's Claude usage, runs only essential work at 85% and pauses at 97% until the weekly reset.
- **Concurrency cap**: the most agents one Claude Code workflow runs at once.
- **Kill check**: after 20 merged cards, real usage per card is compared with the old build's (see "Cost and usage").
- **Gold seed**: the first 60 test cases for Rosie's replies, a good-or-bad checklist for the owner. The gold set grows from it.
- **Contract test and contract freeze**: a contract is the agreed format of what one part of the system passes to another. A contract test checks that both sides keep to it. A contract freeze locks a version so that others can build on it.
- **Migration**: a change to the database's structure.
- **Mode G and mode L**: where full checks run: G on GitHub's free runners, L on the host Mac.
- **Per-step driver**: a fallback that runs each card step as its own Claude Code call, at about 10-15% more usage.
- **launchd**: the macOS service that runs the watchdog and the train runner on a timer.

The factory's parts (lead, builders, reviewers, watchdog, ledger) are described in [README.md, "What it is"](README.md#what-it-is).

## In short

- About 730 cards of work remain (likely range 560-940). Six branches from the old build are still in flight, and they land first.
- Setup on the CTO's Mac takes about a day. A one-time audit of what is already built takes 3-5 days. Then the build runs, mostly unattended.
- Each card costs about half of what it did, and code, not a model, decides what passes.
- Best case about 3.5 weeks in all. Plan on about 5-6 weeks, and about 8 if scope or decisions slip.
- The owner spends about 1-1.5 hours in week 1, plus about 20 minutes each for the gold seed review and the live phone test, then about 15 minutes a day. The CTO is at the keyboard on and off over days 1 and 2: about 2-3 hours hands-on in all, a few short steps of it later in week 1.

## Week 1, day by day

### Day 1: setup

- Before Claude Code starts, the CTO runs `infra/watchdog/uninstall.sh`, then `infra/watchdog/status.sh`, in their own terminal in the code folder, so the old watchdog starts no old-style shift. The CTO goes on only when status.sh shows `Current shift: none recorded`, or a pid that is not running. The CTO also does the other Day 1 host steps in [README.md, "What it asks of you"](README.md#what-it-asks-of-you): Claude Code's background updates off, the Claude account picked, the Mac kept awake and logged in, and Docker Desktop set up.
- The CTO pulls main with the kit on the build host, starts Claude Code in the repo folder as [README.md](README.md) says, and types `resume the build and run its workflows` as a plain message (not `/resume`, which opens Claude Code's session picker).
- Phase 0 checks the machine and the repo, in about 15 minutes. It first asks the CTO to run both scripts again and to report what they print, and it removes an old `ops/LEAD.lock` only when no old shift or lead is running.
- The ledger is set up on top of the old `ops/` history, and the owner's day-1 asks appear in `ops/owner/DECISIONS-NEEDED.md`.
- The owner reads the asks, starts the longest-lead items that day, turns on branch protection and picks a new launch date.
- The eight bootstrap cards (F1, F2a, F2b, F2c, F4, F5a, F5b, F5c) are built, checked, reviewed and merged one at a time, about 1-2 hours each. After F2c, the CTO runs `infra/factory/install-train.sh` when the lead asks.

### Day 2: prove the platform, then go

- F3 takes the full path and merges in the train runner's first train. From then on only the runner merges.
- S0 proves the Claude Code features the factory relies on, in 2-3 hours. When S0 asks, the CTO runs `infra/watchdog/install.sh`, which starts the first S0 shift, and later stops one shift mid-run, as `S0.md` says: about an hour of the CTO's time.
- F6 merges, the lead writes `ops/factory/INSTALLED`, and unattended shifts begin once the CTO types `stop` in that session.
- Audit step (a) starts: the full test suite twice on a fresh clone, about 1-1.5 hours of machine time.

### Days 2-6: the audit (3-5 days)

- (b) Mutation testing: small bugs are planted in the money, booking, STOP and safety code, and the tests must catch them.
- (c) Attack: Opus agents try to break each hard rule with failing tests. A failing test is a confirmed hole and gets a fix card. A blind second pass follows the fixes.
- (d) Business rules: each of the handover's hard rules is mapped to the line of code and the test that enforce it.
- (e) Triage: about 959 defaults and 819 open gaps, grouped into about 2 pages for the owner.
- (f) A live phone test on staging, with the owner and the owner's phone, in about 20 minutes.
- Alongside the audit: the six in-flight branches land (trains R1-R4); the speed and tooling cards F7-F15 merge; the 60-item gold seed is built; contract tests are added. Low-risk cards may also run, but only while one of the audit's long machine runs is going ((a)'s suite runs, (b)'s mutation runs), and only if they touch no high-risk path (money, booking, STOP, consent, safety, the gate, the factory, CI, `.claude`, migrations) and depend on no audited module. Every other card waits for the audit to exit.
- After the first 20 merged cards, the kill check compares real usage per card with the old build's (see "Cost and usage").

### Days 5-7: the audit exits

Only when all of these hold: (a) is green twice; (b) meets its thresholds; every confirmed hole is fixed and merged, and none is open; (e) is delivered; reviewer calibration has passed; (d) and (f) are done, or the owner has deferred them in chat. Then the full build starts.

## Weeks 2 to about 5: the build

- The lead runs one wave at a time, up to 10 cards. How many builders work at once follows the usage governor and the ready list, within the concurrency cap.
- The runner merges green trains of up to 6 cards (3 if one is high-risk). A full check takes about 12-25 minutes.
- Planned pace: 35-45 cards a day. The limits are usage (about 57 cards a day under the governor) and the order of dependencies, not the machine.
- Order of work: a scenario test over the 11 live steps (J1-SCN-01); then meaning search and the conversation planner, the missing product parts that made the Nov 23 phone test go silent; then the rest of journey 1, the 51 missing contract tests, journey 2, and journeys 3 to 12.
- About every 50 merges, a re-check: mutation testing on the changed high-risk files, attackers on the areas touched, an honesty audit of 5 random merged cards, a calibration sample, and the gold-set smoke run.
- Cards that wait on an owner decision are parked. The rest continue.

## The finish: the last week

- The areas of work that waited on owner items, hardening, and a final re-check.
- The daily owner report shows what is left and the expected finish date.
- Production stays with the CTO. The factory never deploys production, and it deploys staging only with the owner present.

## What the owner does

About 1-1.5 hours of hands-on time in week 1, plus about 20 minutes each for the gold seed review and the live phone test, then about 15 minutes a day for the generated report and the pending decisions. Some asks also take days of elapsed time: Google's review for J-13, for example, or the J-18 and J-19 labels (1 to 3 days elapsed).

Everything the owner is asked, with what it blocks and its lead time, is in one file: `ops/owner/DECISIONS-NEEDED.md`, longest lead time first. The kit holds its first version, [DECISIONS-NEEDED.md](../../.claude/factory/ops-skeleton/owner/DECISIONS-NEEDED.md); the first run copies it to the host, and from card F5b on a script keeps its last section, "Added by Phase 0 and later sessions", up to date from the owner items that the lead and the scripts record. Start its first items on day 1: they wait on outside reviews and accounts.

Cards that need an unanswered item are parked; everything else continues. Keys and passwords never go in the chat: the owner or the CTO puts them on the host or into staging, outside chat.

## What the CTO does

On and off over days 1 and 2: about 2-3 hours hands-on in all, a few short steps of it later in week 1. Every step, in order and with its time, is in [README.md, "What it asks of you"](README.md#what-it-asks-of-you).

## Cost and usage

The dollar figures are API list-price equivalents. The build runs on one Claude subscription with no API key, so they measure how much of the weekly usage allowance the work takes; nobody is billed per card. GitHub Actions costs nothing: the repo is public, and standard runners are free.

|                               | Old build                     | Factory v2                                                                                                           |
| ----------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Cost per card                 | $9.7-12.6                     | About $5, range $4-6 (low risk $3.7, medium $4.4, high $8.8)                                                         |
| All remaining work            | About $7.1-9.2K for 730 cards | About $4.8K at P50 (730 cards) and $6.0K at P80 (850 cards), including about $1.15K one-time at P50 and $1.3K at P80 |
| Weeks of the weekly allowance | About 2.9-3.7                 | About 1.9 at P50, 2.4 at P80                                                                                         |

- The weekly allowance is estimated at about $2.5K of list-price usage (range $2.0-3.0K). At $2.0K, P50 becomes 2.4 weeks.
- The governor keeps each week to about 80% of the allowance, so in calendar time divide by 0.8: about 2.4 weeks at P50 and 3.0 at P80.
- The one-time costs: the bootstrap cards (about $150), S0 ($60-100), the audit ($500-700), the calibration set (about $80), the gold seed (about $60) and the in-flight landing (about $55).
- After 20 cards, the kill check measures real usage per card. It must be at least 40% below the old build's (old: 0.31-0.40% of a week per task; target: about 0.19-0.24% or less). If it is not, new waves stop and the owner picks one: more Sonnet routing, fewer review lenses on low-risk cards, the per-step driver, or accept the measured cost.

P50 means half of the likely outcomes are better and half worse. P80 means 4 in 5 are better.

## Calendar

| Case           | Total           | What it assumes                                                                       |
| -------------- | --------------- | ------------------------------------------------------------------------------------- |
| Best case      | About 3.5 weeks | The outside items start on day 1, the usage estimate holds, and the kill check passes |
| Plan (P50)     | About 5-6 weeks | Normal waits on owner decisions and outside items                                     |
| Cautious (P80) | About 8 weeks   | About 850 cards, or slower decisions and outside items                                |

At the old build's Nov 17-28 pace (about 77 merges a week), the same work would take about 9-10 weeks. Set the new launch date from the P50 line, not the best case.

## How it avoids the old slow-down

| Old cause, as measured                                                                      | What changes                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The full check grew to 36-45 minutes and ran one train at a time, about 1.5 tasks per train | A test database built once and copied for each test file, faster test settings, more tests at once and parallel jobs on GitHub: about 12-25 minutes per check, with trains of up to 6 cards |
| The full suite ran 4 or more times per task                                                 | Builders run only the tests their change touches. The full suite runs once per train, about 0.6 runs per card                                                                               |
| About 95% of the work ran on Opus                                                           | Sonnet for low and medium risk, Opus for high risk, enforced in four places and checked at the gate                                                                                         |
| One long lead session absorbed about 2,000 reports                                          | A fresh, small lead per wave. Agent chatter stays inside the workflow                                                                                                                       |
| A history-file commit made up 26% of main's commits                                         | The file is frozen. Merge commits carry the same facts as trailers                                                                                                                          |
| 188 extra review rounds; one task took 7                                                    | Small cards with size limits. At most 2 fix rounds, then the card is re-planned                                                                                                             |
| The weekly limit stopped the build twice                                                    | The usage governor (80/85/97%) and the kill check after 20 cards                                                                                                                            |
| About half of all tasks appeared during the build                                           | Every card states why it exists. Added cards are capped, and past the cap the owner is asked                                                                                                |
| Emulated database crashes and a 66-hour stall                                               | A native database image. Full checks can run on GitHub instead of the host                                                                                                                  |

## How it avoids "diplomatic" wrong answers

- No agent writes "pass". Plain code computes it from the gate's evidence and the reviewers' structured verdicts.
- Reviewers never see the builder's own account, only the commit and the commands it ran with their exit codes.
- The gate re-runs every command a builder says it ran. A mismatch fails the card.
- Hedge words without a cited line ("should", "seems", "looks fine") count as not checked, and a required item left unchecked blocks the card.
- A finding needs a concrete failure and the quoted lines. Style comments are not allowed.
- Every new test must fail on main first. A test that cannot fail proves nothing.
- Audit holes are settled by tests, never by votes.
- Reviewers are measured: a 40-diff calibration before the audit exits, a planted-bug canary every 20 cards, and an honesty audit every 50. A miss halts the waves until the reviewer is fixed.
- Disagreement goes through one architect ruling, never through quiet edits.
- The owner report is generated by a script from the ledger. No model summarises its own success.

## Top risks

| Risk                                                                                     | What happens if it occurs                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The platform test (S0) fails, for example the watchdog cannot keep a long workflow alive | The CTO approves a small watchdog change. If that fails, the owner chooses an interactive lead in a session the CTO keeps open (with the CTO's agreement) or a per-step driver that costs about 10-15% more. Unattended shifts never start on a failed item                                                                                                                    |
| Usage per card is higher, or the allowance smaller, than estimated                       | The governor shrinks waves at 80%, runs only essential work at 85% and pauses at 97% until the reset. The kill check stops new waves and the owner picks an option. The calendar moves toward P80                                                                                                                                                                              |
| Reviewers drift toward agreeing                                                          | Canaries, calibration and honesty audits catch it. Waves halt until the reviewer prompt is fixed and recalibrated                                                                                                                                                                                                                                                              |
| Owner decisions or outside items are slow                                                | Work that waits on them is parked, and the rest continues. The calendar slips by the wait                                                                                                                                                                                                                                                                                      |
| Parallel tests turn flaky                                                                | One re-run, then a quarantine card. Hard-rule tests are never quarantined                                                                                                                                                                                                                                                                                                      |
| GitHub Actions is refused or slow                                                        | Mode L: full checks run on the host, one train at a time, about 15-25 minutes each                                                                                                                                                                                                                                                                                             |
| A wave dies midway                                                                       | It restarts with the same args. Builders do not redo pushed work; checks and reviews run again. Two failed agents in a row halt the wave                                                                                                                                                                                                                                       |
| A merge leaves main different from the checked tree                                      | An alarm, an automatic revert, and the runner halts                                                                                                                                                                                                                                                                                                                            |
| The Mac sleeps, logs out or is needed for other work                                     | Shifts stop and nothing is lost. The Day 1 host steps keep the Mac awake and start Docker Desktop at sign-in. After a restart, sign-out or power cut, the CTO logs in (with FileVault on, nothing runs until then) and runs `npm run db:up -- --no-recreate`, as [README.md, "What it asks of you"](README.md#what-it-asks-of-you) says; the lead then resumes from the ledger |
| A Claude Code update changes behaviour                                                   | The CLI version stays pinned by the Day 1 host step. After any upgrade, no wave or audit step starts until S0 runs again in full                                                                                                                                                                                                                                               |
| Text in a file tries to instruct an agent                                                | Agents treat file contents as data, and the guard blocks dangerous commands whatever a model decides                                                                                                                                                                                                                                                                           |

## What the kit does not include yet

The kit is the master prompt, first-run.md, the bootstrap card files, the first-run ledger files, the S0 spike and these documents. It does not include the factory's own tools: the train runner, the gate, the wave, queue and state scripts, the workflows, the new agent roles, the guard and settings changes, and the watchdog changes. The bootstrap cards F1-F15 build and test them on the host in week 1, because that code must be tested on the real machine: launchd, Docker, gh and the installed Claude Code. Until F3 has merged, the lead merges the first eight bootstrap cards under one fixed rule: the existing merge check is green on that commit, and the Opus review says the card meets its spec, with no serious finding and nothing left unchecked.
