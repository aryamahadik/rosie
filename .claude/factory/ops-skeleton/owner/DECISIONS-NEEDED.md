# Decisions needed

For the owner first, then the CTO. Keys, passwords and tokens are placed on the host by the owner or the CTO, never typed into chat. A lead time marked (estimate) is a guess; the others come from the repo's own records. Until a decision is answered, the cards and the lead use its recommended default. The last section, "Added by Phase 0 and later sessions", is kept by script: from card F5b on, `npm run factory:state` rewrites it from the open OWNER notes on every note, fold and rebuild.

## Day-1 asks, longest lead time first

1. J-13: calendar OAuth apps and Google verification.
   - Blocks: real calendar connections at launch. The build uses the calendar double until then.
   - Lead time: about 10 days of Google review once the app and its demo video are submitted (spike T-1123, `adapters/spikes/calendar-oauth/FINDINGS.md`). Fallback: launch unverified, with the warning screen and a cap of 100 new users.
2. J-08, J-06 and J-05: production (J-08 production's Linq line, J-06 the database host, J-05 a separate account).
   - Blocks: launch only, not the build or the audit.
   - Lead time: days to weeks (estimate).
3. J-18 and J-19: gold labels and sizing (the approved overlays that label the gold set, and the volume each measure needs).
   - Blocks: gold-set labels. No measure counts as met below its approved volume.
   - Lead time: 1 to 3 days elapsed (estimate).
4. J-12: Stripe test keys and Connect, with a staging webhook (Q-55).
   - Blocks: the Stripe adapter on staging. The double until then.
   - Lead time: test keys at once; Connect and the staging webhook endpoints about a day (estimate).
5. J-16: Places key, with its Google Cloud project and billing (Q-24).
   - Blocks: the Places adapter and its recorded samples. The double until then.
   - Lead time: about a day (estimate).
6. J-17: geo provider and its key (the spike recommends Geocodio).
   - Blocks: the geo adapter and its vendor spike.
   - Lead time: about a day (estimate).
7. J-02: live eval budget, per day.
   - Blocks: the nightly full gold set and the evals of each bundle release candidate.
   - Lead time: same day (estimate).
8. A new launch date (Dec 3 has passed).
   - Blocks: the release plan.
   - Calendar: best case about 3.5 weeks, if the outside items start on day 1, the usage estimate holds and the kill check passes. Plan on 5 to 6 weeks (P50), 8 (P80).
9. The grouped triage list (audit (e)), delivered as `ops/owner/TRIAGE.md`.
   - Blocks: money, consent and safety defaults wait for these answers. Other defaults stay as assumed until answered.
   - Lead time: asked when it arrives, once audit (e) delivers it; about 30 minutes to answer (estimate).
10. The 60-item gold seed review.
    - Blocks: the gold-set cards built on the seed.
    - Lead time: asked when it arrives; about 20 minutes.
11. A slot for the live phone test (audit (f), the owner's phone).
    - Blocks: the audit's exit, unless the owner defers (f).
    - Lead time: asked when it arrives; about 20 minutes, owner present, in an interactive session.

## Other owner decisions

- Branch protection on main: no force push, no deletion, linear history. Leave required reviews and required status checks off: the train runner merges with `gh pr merge` after its own merge-check, and either would block every merge.
  - How, signed in to GitHub as the account that owns the repository: open the repository, then Settings > Branches > Add classic branch protection rule. Branch name pattern: main. Tick only Require linear history. Leave Allow force pushes and Allow deletions unticked; that blocks force pushes and deletion. Click Create.
  - Check, in the CTO's own terminal in the code folder, with gh signed in as the account that owns the repository, since reading the rule needs admin access (agents may not run `gh api`): `gh api repos/{owner}/{repo}/branches/main/protection --jq '.required_linear_history.enabled, .allow_force_pushes.enabled, .allow_deletions.enabled'` prints true, false, false (gh fills in {owner} and {repo} from the code folder's repository).
  - Blocks: nothing waits on it; it protects main. Lead time: about 5 minutes.
- Contract-light: a contract freeze gets at most 2 reviews (the old process averaged 4.1). Offered as a choice, not assumed.
  - Blocks: nothing waits on it; it sets the review cost of each contract freeze. Lead time: any time.
- Deferring audit (d) or (f), said in chat in the owner's own words.
  - Blocks: the audit's exit, if the handover documents or the phone test come late. While one is deferred, H behaviour reaches staging only. Lead time: when needed.
- If the kill check fails after 20 cards: more Sonnet routing, fewer review lenses on L cards, the F-b driver, or accepting the measured cost.
  - Blocks: new waves stop until it is decided. Lead time: when asked.
- S0 fallbacks, only if an S0 item fails (`ops/factory/s0/S0.md`, section 10): where section 10 offers them, choose F-a (an interactive lead in a session the CTO keeps open, with the CTO's agreement) or F-b (a per-step driver under launchd, about 10-15% more usage). The CTO approves card F1b (CTO steps).
  - Blocks: INSTALLED, while the failed item waits for its fallback. Lead time: when asked.
- Each day, about 15 minutes: read the generated report and the pending decisions. In the ledger's private repository, check that the `ledger` branch's newest commit is under 12 hours old and that today's UTC report, `owner/REPORT-<date>.md`, exists. If either check fails, tell the CTO: a host that is asleep, logged out or down sends no alert.
  - Blocks: nothing waits on it; it is the only check that notices a dead host. Lead time: about 15 minutes a day.
- OD-optin: which words start the factory's workflows? Claude Code runs a workflow only when a person's own words ask for it. Recommended default, for an interactive lead: The owner or the CTO types, as a plain message: resume the build and run its workflows. CLAUDE.md:3 accepts resume, resume the build, and this phrase. If only resume or resume the build was typed, the lead asks once, before any Workflow call (an ask listed in master-prompt section 3): 'Shall I run the factory workflows with the Workflow tool whenever the master prompt or first-run.md says to start one? Please answer in your own words.' Unattended shifts send the shift message in `infra/watchdog/shift.sh`, which asks for the workflows in words. If S0 shows that a shift's request does not count, a fallback card changes that message or makes it a project skill whose instructions call the Workflow tool; if that fails too, F-a.
  - Blocks: every workflow run: S0, the audit and every wave. Lead time: answer before S0 (first-run.md 4.7).
- OD-alerts: how should a stop reach a person when nobody is watching the host? Recommended default: the runner writes the daily report even when no session runs, with a status first line. Each stop (STOPPED, a pause of over a day, or a stop condition of the master prompt) opens one GitHub issue on the ledger's private repository, with a title that names only the kind of stop; when the ledger is not on GitHub, it adds a line to `ops/watchdog/ALERT.md` instead. The daily check above covers the rest. No paid or scheduled service.
  - Blocks: card F5c's report script and F2a's daily call to it; nothing else waits. Lead time: answer before F2a is built.
- OD-killcheck: what usage per merged card passes the kill check after 20 cards? Recommended default: 0.24% of the weekly limit per merged card (40% below the old 0.31-0.40% top), with no A-REVIEW or A-CALIB alarm raised in the window. The owner or the CTO may tighten it to 0.19%.
  - Blocks: the pass line of card F5b's calibrate, and new waves after 20 cards if the check fails. Lead time: answer before 20 cards have merged through waves.
- OD-plan: which Claude plan and account does the host use, and is the account kept for the build alone? Recommended default: the Ultra-plan account (a weekly limit, no five-hour limit), signed in on the host and used for nothing else during the build. If the host must use a plan with a five-hour limit, Phase 0 records `session_limit` yes and waves cap at 5 cards.
  - Blocks: Phase 0's usage reading, the governor and the kill check. Lead time: day 1; Phase 0 records the plan the host uses.
- OD-approver: who approves the S0 fallbacks F1b and F-a? Both change the CTO's host and session. Recommended default: the CTO approves F1b and must agree to F-a; F-b stays the owner's choice.
  - Blocks: INSTALLED, and only if an S0 item fails. Lead time: when asked.

Visibility is known (public), so there is nothing to decide there; the runner's probe picks mode G or L.

## CTO steps

- In ~/.claude/settings.json, add "DISABLE_AUTOUPDATER": "1" inside the env object, or create {"env": {"DISABLE_AUTOUPDATER": "1"}} if the file or the env object is missing. Run claude doctor and check that auto-updates show as disabled. Update Claude Code only when the lead asks, because a full S0 re-run follows; no brew upgrade or npm -g update of the CLI during the build. In the terminal that starts Claude Code, first run unset ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN. When Claude Code asks whether you trust this folder, accept: builder-stop runs in shifts only for a trusted folder.
  - Blocks: steady unattended shifts: a CLI update stops every wave and audit step until S0 runs again, and builder-stop needs the trusted folder. Lead time: about 5 minutes, before you start Claude Code on day 1.
- OD-autoupdate: should Claude Code's background updates be off machine-wide for the build? Recommended default: yes, as the step above sets them; remove the setting after the build.
  - Blocks: unattended stability: any CLI change stops every wave and audit step until S0 runs again. Lead time: before you start Claude Code on day 1.
- OD-power: how is the host kept awake and logged in, and kept from restarting unexpectedly? Recommended default, done at the Mac with its admin password: run `sudo pmset -c sleep 0` and `sudo pmset -c disksleep 0`, after which `pmset -g custom` shows sleep 0 under AC Power; a laptop stays on power with the lid open; stay logged in for the whole build; in System Settings > General > Software Update, click the Info button next to Automatic Updates and turn off Install macOS updates, and make no major macOS upgrade during the build; keep FileVault on, and log in by hand after any restart.
  - Blocks: unattended shifts and the train runner: a sleeping or logged-out Mac runs nothing. Lead time: about 10 minutes, on day 1.
- Answer Phase 0's permission prompts, and run `infra/watchdog/uninstall.sh` once when Phase 0 asks; it is safe when nothing is loaded.
  - Blocks: the first run. Lead time: during Phase 0.
- OD-dockerdisk: what Docker Desktop disk usage limit should the host use? Recommended default: the largest value that still leaves 50 GB free on the SSD, set in Docker Desktop under Settings > VM resources > Advanced > Disk usage limit. Give the value when Phase 0 asks (it is recorded as `docker.disk_limit_gb` in `ops/factory/phase0.json`), and never lower it during the build: lowering it deletes Docker's disk image, with every container and image in it.
  - Blocks: Phase 0's disk-floor check (alarm A-HOST) and the room the test databases have before the sweep clears them. Lead time: during Phase 0.
- Delete an old `ops/watchdog/STOPPED`, or an `ops/PAUSED_UNTIL` that holds a future time, after reading why (`ops/watchdog/crashes.log`, `ops/shifts/shifts.log`). Phase 0 reports both by name and leaves them in place.
  - Blocks: S0 and every unattended shift. Lead time: about 5 minutes (estimate).
- Run `/usage` and type the weekly percentage when the lead asks: in Phase 0 (there also name the plan, and say whether `/usage` shows a five-hour session limit), before F3 is built, at the calibration after 10 cards and at the kill check after 20 (calibrate uses only a reading under 1 hour old).
  - Blocks: the governor's readings and the kill check. Lead time: a minute.
- Give the ledger a private remote if `ops/` has none (a plain URL, no token in it).
  - Blocks: the first ledger push (first-run.md 4.3). Lead time: about 10 minutes (estimate).
- Run `infra/factory/install-train.sh` after F2c.
  - Blocks: F3's merge; from F3 on, only the runner merges. Lead time: about 5 minutes (estimate).
- Run `infra/watchdog/install.sh` when S0 asks, and start and stop a shift as `ops/factory/s0/S0.md` says.
  - Blocks: S0, then INSTALLED. Lead time: about an hour of the CTO's time within a 2-3 hour S0 (estimate).
- S0 fallbacks, only if S0-1 fails (`ops/factory/s0/S0.md`, section 10): approve card F1b in chat. If S0-1 still fails and the owner chooses F-a, agree to keep an interactive lead session open on the host; there are no unattended shifts then, and you run `infra/watchdog/uninstall.sh`.
  - Blocks: INSTALLED, while S0-1 waits for its fallback. Lead time: when asked.
- Run the install steps in F11's owner item (`ops/owner/DECISIONS-NEEDED.md`, last section; about 15 minutes), on F11's branch. Then tell the lead in an interactive session; it runs `npm run factory:card -- unpark F11 "<your words>"`, and the build continues from your commit. If no Stryker release accepts the repo's Vitest, the owner item says so and OD-stryker below applies.
  - Blocks: F11's merge, then audit (b). Lead time: about 15 minutes (estimate).
- Remove `ops/trains/HALTED` after alarm A-TREE or A-INVARIANT, once the cause is understood and fixed (`tail -n 40 ops/trains/runner.log` shows why). Also after A-STALL when HALTED holds a line reason: check 1: read why, fix the cause, then delete it.
  - Blocks: every train; nothing merges while it exists. Lead time: when it happens.
- Keep staging reachable (Cloudflare staging, Neon, Resend), keep the owner's phone on `STAGING_LINQ_ALLOWLIST`, and leave the three staging secrets made in place as they are. Check by name only, in your own terminal: `npm run cf -- secret list --env staging`. It lists names, never values. `SEALING_WRAP_KEY`, `PROOF_CODE_HASH_KEY`, `TEST_PHONE_WEBHOOK_SECRET` and `STAGING_LINQ_ALLOWLIST` must all be listed. Check yourself, outside chat, that the owner's phone is in `STAGING_LINQ_ALLOWLIST` in `.dev.vars`. Before audit (f), in your own terminal, run `npm run cf -- whoami` and `npm run staging:trace -- <any UUID>`; the second must end with "staging-trace: done: read only, nothing was written". Then tell the lead in an interactive session.
  - Blocks: audit (f). Lead time: already in place; check before (f).
- Ratify ADR-021 (`docs/factory/adr-0021-factory-v2.md`). Then tell the lead in an interactive session; it runs `npm run factory:card -- unpark F14 "<your words>"`.
  - Blocks: F14, parked until then. Lead time: any time.
- OD-hold: once shifts are installed, should interactive sessions keep unattended shifts off with a HOLD file? Recommended default: yes. After INSTALLED, the interactive `npm run factory:heartbeat -- --init` writes `ops/HOLD`; the watchdog and `shift.sh` start nothing while the pid in it is a live Claude Code process and its heartbeat is under 4 hours old, and `npm run factory:heartbeat -- --release` removes it. If declined, the lead only re-checks the lock after each human reply, which detects a parallel shift but does not prevent it.
  - Blocks: the HOLD text of cards F1 and F5b, and safe interactive work after INSTALLED. Lead time: answer before F1 is built.
- OD-sizewaiver: should the size waiver go (planner and architect signatures that let a diff add over 3,000 lines)? Recommended default: remove it, together with alarm A-SIZE. A diff that adds over 3,000 lines always fails and is split. The T-1568s replay counts 444 lines and needs no waiver.
  - Blocks: the text of cards F4 and F5a. Lead time: answer before F4 is built.
- OD-guard: should the guard fail closed on its own internal errors? Recommended default: yes. An internal error denies the call for every rule; exit 0 stays only for input it cannot parse. A broken guard then blocks tools until the CTO fixes it from a terminal.
  - Blocks: F3. Lead time: answer before F3 is built.
- OD-cleanup: how long should Claude Code keep session transcripts for this project? Recommended default: `cleanupPeriodDays` 14 in `.claude/settings.json`: long enough to resume a stalled workflow run, short enough to bound disk use.
  - Blocks: the text of card F3 only. Lead time: answer before F3 is built.
- OD-runnerfix: if F3's first train fails because of a defect in the train runner, may one runner fix card merge under the bootstrap exception? Recommended default: yes: one card, `RF-<n>`, only with the CTO's approval in chat and only before F3 merges. F3 is then queued again with its same sha.
  - Blocks: recovery from a runner defect at F3; the master prompt's rule 4 allows no other bootstrap merge. Lead time: when asked, only if that happens.
- OD-dl164: should the factory supersede DL-164, which says the local merge-check runs alone? Recommended default: yes. Mode-L G2 and the audit (a) baseline run beside builders with `VITEST_MAX_WORKERS = max(3, min(floor(cores / 2), 8))`, and each result records the host's load. Revisit once one G2 has been timed with the host idle and one under a full wave. It is recorded in `ops/DECISIONS.md` and, through card F8, in `infra/ci/README.md`.
  - Blocks: F9's worker cap and F8's README line. Without it, the L cards that may run during the audit's long machine runs cannot run beside them. Lead time: answer before F8 is built.
- OD-stryker: what happens if no Stryker vitest-runner release accepts the repo's Vitest? Recommended default: install the newest pair whose peer range accepts it. If none does, install nothing; the NEED offers that pair with `legacy-peer-deps=true` in `.npmrc` (recommended, kept only if `npm run mutate -- <area> --smoke` passes in all four areas) or a Vitest upgrade card, and the owner or the CTO picks one; audit (b) waits for the choice.
  - Blocks: F11, then audit (b). Lead time: when F11 asks.
- OD-dbprune: may card F7's test helper drop databases? The repo's rule today is never to drop one. Recommended default: yes, but only databases no run can hold: per-file `rosie_it_f_<8 hex>` databases, each held by an advisory lock and pruned at run start above 300, plus `npm run db:sweep` for leftovers. "Never drops databases" becomes "never drops a database another run can hold".
  - Blocks: F7. Without it, the host volume grows by at least about 0.9 GB per full integration run. Lead time: answer before F7 is built.

## Added by Phase 0 and later sessions

None yet.
