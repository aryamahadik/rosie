# ADR-021: Factory v2, the agent factory that finishes the build

- Status: proposed, for the CTO to ratify
- Number provisional: F14 assigns the final number when it moves this record into docs/adr/.
- Date: 2026-12-05
- Owner: architect, once card F14 moves this record into `docs/adr/` and lists it in `docs/adr/README.md`. Decides: the CTO.
- Design: `docs/factory/design/part-1.md` to `part-9.md`, vetted by three independent judges. Plan, cost and calendar: `docs/factory/PLAN.md`.

When the CTO rules, the status becomes "accepted", with when and where, or a new record supersedes this one. Nothing built on it is rewritten (`docs/adr/README.md`).

## Context

- The build stopped on 2026-11-28 with main at `ef1ab420`, after `train/batch-347`. About 730 cards remain (range 560-940), and six branches were in flight.
- The old factory slowed down, and its checks could be talked past. Measured causes (design part 4, F8; part 5, L):
  - the merge check grew from 20 to 36-45 minutes and ran one train at a time, about 1.5 tasks per train;
  - the full suite ran 4 or more times per task;
  - about 95% of builders ran on Opus, although Sonnet was declared;
  - one long-lived lead absorbed about 2,000 agent reports;
  - a history-file commit made up 26% of main's commits;
  - 188 extra review rounds, and one task took 7;
  - the weekly usage limit stopped the build twice;
  - about half of all tasks appeared during the build.
- Verdicts were written by models that read the builder's own account, which invites agreement: "diplomatic" passes.
- Constraints: one Claude subscription and no API key; a public repository owned by a user account, so branch protection is available and GitHub's merge queue is not; the build host is the CTO's Mac; one plain command per Bash call (`CLAUDE.md`); no agent ever handles a secret value.
- ADR-011 and ADR-012 describe a private repository in which the lead merges after `merge-check.yml`. The repository is public (DL-436; checked 2026-12-05).

## Decision

Adopt factory v2: design B as the base, with grafts from designs A and C, each fixing a named weakness (design part 1, A1 and A2).

1. **Lead.** An Opus session follows `.claude/factory/master-prompt.md`; unattended, a fresh one runs each wave. It coordinates and writes no product code. A person starts it by typing `resume the build and run its workflows` as a plain message (not `/resume`); after install, the watchdog starts unattended shifts.
2. **Cards.** JSON cards with a scope lock (`may_touch`), size limits, a stated reason and the defaults they may use. Any other default is a question, never applied silently.
3. **Waves.** Each wave is one Claude Code workflow, restarted with the same args if its session ends. Builders work in worktrees, and their chatter stays out of the lead's context.
4. **Models.** Routed by risk tier: Sonnet for low and medium risk; Opus for high risk and for the action-layer, ai and architect roles; Haiku for script calls. Pinned per call, set in role files and settings, and checked by the gate against the commit trailer.
5. **Checks.** The builder's own check (G0); a script gate on a clean clone that writes the evidence (G1); the full suite once per train (G2). New tests must fail on main first, and the gate re-runs every command a builder claims.
6. **Judgement.** Blind reviewers read the commit by sha, cite a line for every claim and list what they did not check. Plain code, `decide()`, computes pass or fail. A security reviewer and invariant attackers join on money, booking, STOP and safety cards.
7. **Merging.** A model-free train runner under launchd is the only merger: up to 6 cards per train, one squash merge with `--match-head-commit`, the main tree compared with the train tree after the merge, and bisection or revert when a check is red. Agents are denied `gh pr merge`.
8. **Ledger.** `ops/` stays a private git repository. The new branch `ledger` starts from the old lead's HEAD and keeps its files. Each train's commit carries trailers, so status can be rebuilt from git alone.
9. **Quality first.** A one-time audit with a strict exit (design part 4, F2) runs before feature work. Re-checks follow about every 50 merges. Reviewer calibration, a planted-defect canary every 20 cards, honesty audits and alarms can halt waves.
10. **Usage.** A governor at 80, 85 and 97% of the weekly allowance, and a kill check after 20 cards.
11. **Bootstrap.** The factory's own tools land as 19 small high-risk cards (F1, F2a-F2c, F3, F4, F5a-F5c, F6-F15), built and tested on the host. F1, F2a-F2c, F4 and F5a-F5c merge under a fixed bootstrap rule; F3 is the first card through the full path; the S0 spike proves the platform before F6 and before any unattended shift.
12. **CI mode.** A probe chooses mode G (GitHub runners, free for this public repository) or mode L (the host).

## Consequences

- Cost per card falls from $9.7-12.6 to about $5 (range $4-6). The remaining work needs about 1.9 weeks of the weekly allowance at P50, 2.4 at P80. Calendar: about 5-6 weeks at P50, 8 at P80, about 3.5 at best.
- Quality rules are enforced by code and tests, not by agent judgement. The price is more sessions per card (about 4.7 against 2.9), most of them cheap.
- Feature work waits 3-5 days for the audit. Alongside it run the audit's fix cards, factory and CI cards, the in-flight replays, gold-set cards and contract tests. Low-risk cards that touch no high-risk path and depend on no audited module may run too, but only while one of the audit's long machine runs is going.
- A one-time cost of about $1.15K: bootstrap, S0, the audit, the calibration set, the gold seed and the in-flight landing.
- A new launchd job, the train runner, and new high-risk code (`infra/factory/`, `.claude/workflows/`) that must itself pass the gates. The CTO's Mac must stay on, awake and logged in.
- The factory depends on Claude Code workflows. Claude Code runs one only when a person's own words ask for it, so the typed start phrase and the shift message both ask for the workflows. S0 tests these assumptions first. If the liveness test fails, the fallbacks are an interactive lead or a per-step driver that costs about 10-15% more.
- `.claude/settings.json` gains a Workflow allow and denies for merging, `gh api`, the secrets scripts and the runner-only modes (card F3). The rules that name the CTO's machine path are replaced by `npm run sources:copy` and the guard's folder check.
- Branch protection on main can be turned on: no force push, no deletion, linear history. Required reviews and required status checks stay off, because the runner opens and merges its own pull requests and no check runs on pull requests.
- If ratified, this record supersedes in part ADR-011 ("the lead starts merge-check" becomes "the runner starts it") and ADR-012 ("only the lead merges" becomes "only the train runner merges"; the repository is now public, and main can have branch protection: no force push, no deletion, linear history). The rest of both records stands.

## Alternatives not chosen

- **Averaging the three designs.** Each graft fixes a named weakness instead.
- **Keeping the old factory with tweaks.** Its measured causes of slow-down (one check at a time, Opus everywhere, a long-lived lead) would remain.
- **Re-scoping the remaining work.** The owner asked to finish it; cutting scope is the owner's decision.
- **One large bootstrap pull request, or cherry-pick and rebase merges.** They merge trees that no check ran.
- **Merging inside an agent workflow, or by the lead.** The lead would wait hours, and a model would hold the merge. The model-free runner replaces both.
- **GitHub's merge queue.** Not available for a repository owned by a user account.
- **A third fix round on Opus.** After 2 rounds a card is re-planned, so a 7-round loop cannot recur.
- **Five plan critics, contract-freeze panels, and reviewer panels on every card.** One calibrated plan critic; attackers only where money, booking, STOP or safety is at stake; contract-light is offered to the owner as a decision.
- **Closing audit holes by agreement.** A test decides each claimed hole, or it stays open.
- **A self-hosted Actions runner on the host.** Workflow code would run on the machine that holds `.dev.vars` (ADR-011).

## Sources

- `docs/factory/design/part-1.md` (A, A5), `part-2.md` (B, C), `part-3.md` (D, E), `part-4.md` (F), `part-5.md` (G, H, L) and `part-6.md` (I, J, K).
- `docs/factory/PLAN.md` and `docs/factory/README.md`.
- Repository facts read on 2026-12-05 at `ef1ab420` (design part 1, section 0).
- ADR-011, ADR-012; DL-436.
