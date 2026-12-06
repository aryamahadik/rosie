<!-- prettier-ignore-start -->

# Final design, part 2 of 9: B (agents, models, tiers) and C (the loop end to end)

## B. Agents, models and tiers

### B1. Roster

Effort and model are set on each call, not chosen by the agent. Retired: the 5 `critic-*` roles, which move to `docs/factory/retired/`.

| Role | File | Model by tier (L / M / H) | Effort | Max turns | Write access | Isolation | Runs when |
|---|---|---|---|---|---|---|---|
| lead | main session, run by the master prompt | Opus | high | n/a | ops via scripts | main checkout | one session per wave |
| 8 builders: action-layer, ai, database, frontend, integrations, playbook, release, runtime | existing files, trimmed | Sonnet / Sonnet / Opus; action-layer and ai always Opus | medium; fix round 1 high on the same model; fix round 2 Opus high | 45 | yes | worktree | every card |
| architect | existing, trimmed | Opus | high | 45 | contracts, ADRs | worktree | contract cards; one ruling per dispute |
| qa-eval-engineer | existing; writes tests, never gives verdicts | Sonnet / Sonnet / Opus | medium | 45 | yes (now has Write and Edit) | worktree | test cards; killing tests for surviving mutants; contract tests |
| task-reviewer | new | Sonnet / Opus / Opus | medium; high on H | 25 | none (Bash limited to `git show`, `git diff`, `git grep`) | none: reads by sha | every card, every round |
| security-reviewer | existing, edited | Opus | high | 25 | none | none | H cards touching money, consent, STOP, keys or personal data |
| invariant-attacker | new | Opus | high | 40 | `tests/attack/**` only | worktree | H cards in money, booking, STOP or safety: round 0, and a fix round that rewrites one of those areas (C5); audit (c); re-checks |
| refuter | new | Opus | high | 25 | none | none | audit (c) claims without a test; honesty-audit re-checks |
| auditor | new | Opus | high | 40 | `tests/mutation/EQUIVALENT.md` via its card | worktree | audit (b) equivalent mutants; audit (d) business rules |
| planner | new | Opus | high | 40 | `ops/epics`, `ops/cards` | none | when fewer than 2 waves of cards are ready |
| plan-critic | new; replaces the 5 critics | Opus | medium | 25 | none | none | once per new epic |
| compounder | new | Sonnet | medium | 20 | `ops/lessons` | none | after a failed card later passes, a dispute ruling, or an alarm |
| factory-runner | new | Haiku | low | 6 | `ops/waves/*.result.json` only | none; `omitClaudeMd` | every script call inside a workflow |

### B2. How the routing is enforced (the old build declared Sonnet and ran Opus)

Four layers set the model; a fifth step checks it:

1. **Per-call pins.** The workflow scripts pin `model` and `effort` on every `agent()` call. This setting takes precedence over all others. [R]
2. **Frontmatter.** Each role file names its `model`.
3. **Fallback.** `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` in the settings `env` catches any call left unpinned.
4. **Allowed list.** `availableModels: ["opus","sonnet","haiku"]` keeps Fable out. (68 old commits carried a Fable trailer at twice Opus's price.)
5. **Check.** G1 reads the Co-Authored-By model line that Claude Code itself writes on the builder's commit, and compares it with the model the wave record routed:
   - A mismatch fails the gate and raises alarm A-MODEL.
   - Spawn depth stays at 1: the settings `env` (card F3) sets `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` to the string `"1"`, and shift.sh exports it too.

### B3. Tiers

`infra/factory/tier.mjs` reads `infra/factory/tiers.json`. A card's tier is the highest tier among its May-touch paths. The planner may raise a tier, never lower it.

**H tier, by area:**

| Area | Paths |
|---|---|
| Money | `actions/src/gate/limit-3/`, `actions/src/domain/payments/`, `actions/src/effects/stripe/`, `actions/src/homes/money/`, the Stripe adapter |
| Booking | `actions/src/gate/limit-4/`, `limit-5/`, `actions/src/domain/reservations/`, `db/repo/reservations.ts`; migrations touching reservation, phone or consent tables |
| STOP and consent | `runtime/src/dispatch/limit8/`, `runtime/src/guard/`, `runtime/src/turn/keywords.ts`, `actions/src/homes/stop/`, `actions/src/homes/contact/`, `actions/src/domain/flags/`, `actions/src/domain/messages-consent/`, `actions/src/finalize/checks/opt-out.ts` |
| Safety | `runtime/src/safety/`, `ai/src/safety/` |
| Numbers a person reads, and audience | `actions/src/finalize/slots/`, `actions/src/finalize/claim-check/` |
| Keys and personal data | secret scripts in `infra/scripts/`, sealing code, migrations that create personal-data tables |
| Factory and CI | `.claude/**`, `.github/**`, `infra/ci/**`, `infra/factory/**`, `infra/watchdog/**`, `tests/QUARANTINE.md`, package.json script lines, `vitest.config.ts`, `eslint.config.mjs` |
| Enforcement assets | every file in `.claude/factory/invariants.json`; `db/repo/reservations.int.test.ts`, `money.int.test.ts`, `consent.int.test.ts` and `phones.int.test.ts`; `tests/attack/**`, `tests/mutation/**`, `stryker/**`, `infra/mutation/**`, `fixtures/**`; `infra/scripts/cf.sh`, `deploy-*.sh`, `rollback-*.sh`, `seed-*.sh`, `make-staging-secrets.sh` and `put-staging-secrets.sh` |

**M tier:** other production source (actions, runtime, ai, db, adapters, compiler, web data paths), `contracts/`, and other migrations.

**L tier:** only the listed L paths: tests and docs outside H paths, web presentation, eval data. An unlisted path is M, never L.

Each H glob in `tiers.json` names its area, and lens globs give the lenses (card F5a has the list). `card new`, `card check` and `wave make` refuse a card whose declared tier is below the computed tier of its `may_touch`, or whose lenses miss a computed lens; gate step 2 does the same for the actual diff.

**Migration content.** Gate step 2 also reads each `db/migrations/*.sql` file the diff adds. One that names reservations, phones or consents (a whole word, outside `--` comments) requires the booking lens. One that creates a table with a column named phone, email, name or address, or ending in `_phone`, `_email`, `_name` or `_address`, requires pii. The planner declares these lenses at card time (card F5a).

**Expected mix:** 40% L, 40% M, 20% H (design B's estimate). In the old ledger, 83.6% of tasks touched one area.

### B4. The card

Each card is a JSON file, `ops/cards/T-xxxx.json`. JSON is used because models rewrite it less freely than Markdown. [R]

**Fields**

| Field | Contents |
|---|---|
| `id`, `title`, `epic`, `role`, `tier` | Identity and routing |
| `lenses` | Chosen from: money, booking, stop, safety, numbers, audience, contract, migration, parity, ui, keys, pii |
| `reads` | Paths, and source sections in `sources/`. A `<path>#<id>` entry names a heading or the first cell of a table row; `npm run factory:card -- excerpt` prints just that part |
| `gives` | 8 bullets or fewer |
| `proves_it_with` | 6 npm or git commands or fewer |
| `may_touch` | Globs |
| `depends_on` | Cards this one needs |
| `defaults_allowed`, `defaults_forbidden` | Default ids |
| `register` | Contract versions used |
| `reason_class` | One of: plan, audit-hole, review-P0/P1, dependency-gap, owner-decision, defect-on-main, lesson, factory |
| `estimate_h` | Estimate in hours. There is no size waiver: `card check` refuses a `size_waiver` other than null |
| `status`, `round`, `branch`, `sha`, `evidence`, `verdicts` | Progress and records |
| Extras | `lands`, `notes`, `do_not_try_again`, `requires_mode` and `migration_order` (the order in which the runner numbers the card's new migrations, part 3, D6) |

**Size**
- At most 400 production lines and 1,500 added lines in total.
- From 1,500 to 3,000 lines the gate warns.
- Above 3,000 added lines the gate fails, with no waiver: the card is split.
- Lines are counted with rename and copy detection: `git diff --numstat -M -C --find-copies-harder origin/main...<sha>` (card F4).
- The brief (card plus source excerpts) stays at 2.5K tokens or fewer. `npm run factory:card -- brief` builds it.

**Defaults**
- Any default not in `defaults_allowed` is a NEED. It is never applied silently.
- A default from the money, consent or safety groups enters `defaults_allowed` only after an owner decision.

### B5. Backlog and scope

**Sources**, in order:
1. The old lead's ops plan, already on the host in `ops/plan/` (`03-tasks.md`, `04-dag.json`, `05-deployments.md`), imported as cards. Where work stopped comes from the old `STATE.md` (kept as `ops/legacy/STATE-2026-11-28.md`), `ops/BOARD.md` and `ops/shifts/`; defaults and their reasons come from `ops/QUESTIONS.md` and `ops/DECISIONS.md`. These old files are read, never rewritten (part 3, E1).
2. If `ops/` is absent or its plan is unreadable, a rebuild from the repo by the planner and the plan-critic. Inputs [R]:
   - the 177 steps in `fixtures/master`;
   - 31 unmerged stub task ids;
   - about 205 named but unmerged ids;
   - 51 missing contract tests;
   - ADR-0019's 13 cards;
   - the empty web routes.

**Scope:** P50 730 cards, P80 850, range 560-940.

**Inflation control**
- `reason_class` is mandatory on every card.
- Discovered cards are capped at 0.5 per merged plan card, and at 80 in total, before the owner is asked.
- Factory cards are capped at 10% of each week's merges (alarm A-INFLATE).
- At the old build's ratio, the same scope would have grown to about 1,100 cards.

## C. The loop

### C1. Card states

**Main path:** draft, ready, building, gated, reviewed, queued, training, merged.

**Side states:** fix-1, fix-2, stuck, need, dispute, rebase, culprit, parked (waiting on an owner decision), deferred.

**Who sets them.** `wave make` sets each picked card to building. `npm run factory:state -- fold` reads the wave's result file and sets each card's state, round and sha: building cards that did not queue go back to ready, or to their stuck, need or parked state. A card whose result is null in a wave that did not halt gets a strike; at its second strike in a row fold sets it stuck ('no agent result twice') instead of ready, so it is re-carded, not built a third time (a halted wave gives no strikes; A-HALT2 covers repeated halts). fold is idempotent per run name plus result-file hash and prints 'already folded' on a repeat. npm run factory:card -- unpark <id> '<words>' sets a parked or need card ready and keeps its round. The next build continues that round from the branch head; a head with no Round: trailer is a human commit and is built on as it is. So a met need costs no fix round. card new --replaces <old> rewrites depends_on in every card that names <old>. It refuses a third re-card of the same work (two 'Replaced by' notes back); that card is parked for the owner instead.

### C2. A wave is one workflow run

`npm run factory:wave -- make` picks up to 10 ready, rebase and culprit cards whose dependencies are merged (at 85-97% usage only rebase, culprit and audit-hole cards and replays; part 5, H4) and writes `ops/waves/W-NNN.json` with the origin/main sha and the builder slot count (C4), plus each card's `<id>.card.json` and `<id>.brief.md` under `ops/waves/W-NNN/` (part 8, M3.5). It refuses a wave when:
- two cards' May-touch sets overlap;
- the wave holds more than 3 migration cards;
- a card lacks `reason_class`;
- a brief exceeds 2.5K tokens;
- a dependency is unmerged;
- a card's role does not fit its tier.

It also inserts a planted-defect canary every 20th card.

The workflow `.claude/workflows/build-wave.js` has four phases: Load, Build, Learn, Ledger. It never merges: queued cards wait for the train runner (part 3, D7).

### C3. The lead's session

In headless mode, one session runs one wave. This keeps the lead small and stops context bloat.

1. Take the lock first: `npm run factory:heartbeat -- --init` writes LEAD.lock with the pid from `ops/shifts/current.pid`, the start time and the heartbeat. If another live lead holds it, end without touching the lock. Only then touch the checkout, the worktrees or STATE: `git fetch origin`, `git rebase origin/main`, then `npm run factory:worktrees -- clean`.
2. Read `ops/STATE.md` (150 lines or fewer). Stop at once if any of these hold:
   - `PAUSED_UNTIL` is in the future;
   - `ops/watchdog/STOPPED` exists;
   - the governor reads 97% or more;
   - `claude --version` differs from the `cli` that S0 recorded: S0 runs again first (part 6, I4).
3. If STATE records an unfinished run id, restart it with the same script and args, noting restarts <old id>: a run resumes only inside the session that started it, and every shift starts a fresh session. build-wave.js returns queued, training and merged cards as already and continues every other card at its recorded round, so no pushed round is rebuilt or re-reviewed.
4. Until the audit has met its exit criteria, run the next audit step instead (part 4, F2). While an audit step's long machine run goes, a wave may still run, holding only the cards F2 allows during the audit ("What may run during the audit").
5. Otherwise run one wave:
   - Make the wave and start the workflow; put the run id in STATE.
   - Loop `npm run factory:heartbeat -- --wave W-NNN --sleep 540`, with the Bash timeout at 600000. Each call takes 9 minutes or less, rewrites LEAD.lock, prints 8 lines or fewer, and returns early when `ops/waves/W-NNN.result.json` exists. The lead never relies on the completion notice arriving mid-turn. It never ends its turn while a workflow runs, because an ended turn lets the heartbeat go stale.
   - Read the result (2 KB or less).
   - Handle stuck, need and parked cards: re-card with `npm run factory:card -- new <file> --replaces <id>` (widening `may_touch` is always a re-card), split, or park. Work already re-carded twice is parked for the owner (card new refuses a third re-card).
   - Every 50 merges, run the re-check workflow (part 4, F3).
6. Close: `npm run factory:state -- fold W-NNN` (the lead folds; workflows never do), then the ledger save, then `npm run factory:worktrees -- clean`. Unattended: `rm ops/LEAD.lock`, then exit 0; shift.sh starts the next session at once, up to 12 per launch, unless a pause is set. Interactive: back to step 1 unless the human said stop; at stop, `npm run factory:heartbeat -- --release`, which removes LEAD.lock and HOLD.

**Interactive mode** runs the same steps continuously. Before each wave or audit step, the lead prints one line: the clock-time ETA and the share of weekly usage the step should use. Then it starts without waiting.

### C4. Concurrency and workflow size

**Concurrency:** `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS=10` on a host with 12 or more cores (without it, the cap is min(16, CPUs minus 2)). Inside the script there are 2 gate slots, 1 attacker slot and a builder semaphore of `args.builders`; reviewers use the rest. Builder slots are not a fixed 6. `npm run factory:wave -- make` prints `builders` for each wave, the smallest of:
- the wave's card count;
- what the usage governor allows (part 5, H4): 10 under 80%, 5 at 80-85%;
- the concurrency cap minus the 2 gate slots and 2 reviewer slots (6 at a cap of 10), and minus 1 more when the wave holds an attack card, since attackers run in their own slot (at least 1);
- 2 when the host has under 48 GB of memory;
- the memory bound, floor((host.mem_gb - docker.mem_gb) / (2 x max(host.lint_peak_gb, host.tsc_peak_gb))) - 2, at least 1, when `ops/factory/phase0.json` holds those values (part 5, G3);
- the PostgreSQL connection budget: the most for which (builders running integration + gate slots + 1 G2 + 1 mutation run) x workers x 6 stays under 250 of F8's 300, workers being each run's test worker count (part 5, G3).

**Size of a 10-card wave:**
- about 10 builders, 25 runner calls, 10-14 reviewers, 1-2 attackers, plus fix rounds;
- about 50-60 agent calls and 3-6M tokens in all.

That is over the 25-agent and 1.5M-token warning, so S0-3 must prove that a headless run with `--permission-prompts none` accepts it. The limit of 1,000 calls per run leaves ample room.

### C5. build-wave.js: the shape the agents must implement

```js
export const meta = { name: 'build-wave', description: 'Build, gate, review and fix one wave of ready cards; queue the passes',
  whenToUse: 'Started by the lead with args {wave, sha, builders, gates}',
  phases: [{ title: 'Load' }, { title: 'Build' }, { title: 'Learn' }, { title: 'Ledger' }] }
const RUN = { agentType: 'factory-runner', model: 'haiku', effort: 'low' }
const OPUS_ROLES = new Set(['action-layer-engineer', 'ai-engineer', 'architect'])
const SEC = new Set(['money', 'stop', 'audience', 'keys', 'pii'])       // security reviewer lenses
const ATTACK = new Set(['money', 'booking', 'stop', 'safety'])          // invariant attacker lenses, and the B3 areas a re-attack watches
const buildModel = (c, round) => (round === 2 || c.tier === 'H' || OPUS_ROLES.has(c.role)) ? 'opus' : 'sonnet'
const reviewModel = (c) => c.tier === 'L' ? 'sonnet' : 'opus'
function slots(n) { let free = n; const waiting = []
  return async (fn) => { if (free > 0) free--; else await new Promise(r => waiting.push(r))
    try { return await fn() } finally { const next = waiting.shift(); if (next) next(); else free++ } } }
const buildSlot = slots(args.builders), gateSlot = slots(args.gates), attackSlot = slots(1)   // attackers run in their own slot of 1
let nulls = 0; const note = r => { nulls = r === null ? nulls + 1 : 0; return r }; const halted = () => nulls >= 2
const calls = {}   // agent calls by model, for the result file
async function call(prompt, opts) { calls[opts.model] = (calls[opts.model] || 0) + 1   // every agent() goes through call()
  try { return await agent(prompt, opts) } catch (e) { log(String(e).slice(0, 160)); return null } }   // a throw is a null, so it counts toward the halt
const fnv = s => { let h = 0x811c9dc5; for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), (1 << 24) + 0x193) >>> 0; return h.toString(16) }   // FNV-1a; hex constants keep long digit runs out of the phone scan
const run = cmd => `Run exactly, with the Bash timeout at 600000: ${cmd}`   // the runner returns the JSON the command printed, whatever its exit code (part 7, M2.10)
const write = (f, text) => call(`Write exactly this text to ${f}: ${text}\nThen return {"ok": true}.`, { ...RUN, schema: OK })
async function gateRun(cmd, stop) {   // GATE (part 3, D2): each call waits up to 540 s; a call for a card and sha already running attaches to it
  const c = args.interactive ? `${cmd} --wait 170` : cmd, n = args.interactive ? 26 : 8   // interactive: a command can move to the background after 180 s
  for (let i = 0; i < n; i++) { const g = await gateSlot(() => call(run(c), { ...RUN, schema: GATE }))
    if (!g || !g.running) return note(g) }
  await call(run(stop), { ...RUN, schema: OK }); return note(null) }   // still running after n calls: --stop, and the card counts as null
let wave = null, results = [], why = null
try {
phase('Load')
wave = note(await call(run(`npm run factory:wave -- show ${args.wave} --sha ${args.sha}`), { ...RUN, schema: WAVE }))   // {wave, sha, dir, ids}
if (!wave || wave.sha !== args.sha) throw new Error('load')
phase('Build')
results = await pipeline(wave.ids, async (id) => {
  const c = note(await call(run(`npm run factory:wave -- show ${args.wave} --sha ${args.sha} --card ${id}`), { ...RUN, schema: CARD }))
  const { check, ...fields } = c ?? {}
  if (!c || check !== fnv(JSON.stringify(fields))) { if (c) note(null); return { card: id, state: 'null' } }   // a check mismatch counts as null
  if (['queued', 'training', 'merged'].includes(c.status)) return { card: id, state: 'already', round: c.round, sha: c.sha }
  const atkCard = c.tier === 'H' && c.lenses.some(l => ATTACK.has(l))   // gets attackers and the attack run (part 3, D2 step 14)
  let findings = [], ruling = null, rulingRound = -1, prev = c.sha, last = { card: id, state: 'stuck' }
  const first = c.status === 'culprit' ? (c.round ?? 0) + 1 : (c.round ?? 0)   // a culprit card runs its next fix round with the finding stored on the card (in its brief)
  for (let round = first; round <= 2 && !halted(); round++) {   // a restart continues at the recorded round
    const rep = note(await buildSlot(() => call(builderPrompt(c, round, findings, ruling),   // names the round, the branch, the absolute c.brief_path, the findings and the ruling
      { agentType: c.role, model: buildModel(c, round), effort: round ? 'high' : 'medium', isolation: 'worktree', schema: REPORT, label: `${c.id} r${round}` })))
    if (!rep) return { card: c.id, state: 'null', round }
    if (fnv(rep.brief_token ?? '') !== c.token_fnv) { findings = [{ severity: 'P0', scenario: 'brief_token does not match the brief' }]; continue }   // the round fails
    if (rep.status === 'DISPUTE') { if (rulingRound === round) return { card: c.id, state: 'stuck', round }   // one architect ruling per round
      ruling = note(await call(disputePrompt(c, rep), { agentType: 'architect', model: 'opus', effort: 'high', schema: RULING }))
      if (!ruling) return { card: c.id, state: 'null', round }; rulingRound = round; round--; continue }   // then rebuild or re-review in the same round
    if (rep.status === 'NEED' && rep.defaults_used?.some(d => !c.defaults_allowed.includes(d))) return { card: c.id, state: 'parked', round }
    if (rep.status !== 'DONE') return { card: c.id, state: rep.status.toLowerCase(), round }
    const cl = JSON.stringify(rep.evidence), cf = `ops/waves/${args.wave}/${c.id}-${rep.sha}.claims.json`
    const gcmd = `npm run factory:gate -- --card ${c.id} --sha ${rep.sha} --claims ${cf} --claims-hash ${fnv(cl)}`, stop = `npm run factory:gate -- --card ${c.id} --sha ${rep.sha} --stop`
    const gate = note(await write(cf, cl)) && await gateRun(gcmd, stop)
    if (!gate) return { card: c.id, state: 'null', round, sha: rep.sha }
    const attackRun = () => gateRun(`${gcmd} --attacks`, stop)   // every attack test so far, round 0's included, at this sha
    if (c.status === 'rebase' && gate.ok) {   // part 3, D5: the builder rebased onto origin/main and pushed task/<id>.r<N>
      if (atkCard) await attackRun()
      const rr = note(await call(run(`npm run factory:rangediff -- ${c.id} --from ${c.sha} --to ${rep.sha}`), { ...RUN, schema: RANGE }))
      if (rr && rr.result === 'carry') { const q = note(await call(run(`npm run factory:queue -- add ${c.id} --sha ${rep.sha} --wave ${args.wave} --carry ${c.sha}`), { ...RUN, schema: OK }))
        return { card: c.id, state: q && q.ok ? 'queued' : 'queue-refused', round, sha: rep.sha } } }   // rereview or null: the normal reviews below
    const rd = atkCard && round > 0 ? note(await call(run(`npm run factory:rangediff -- ${c.id} --from ${prev} --to ${rep.sha}`), { ...RUN, schema: RANGE })) : null
    const attack = atkCard && (round === 0 || !rd || (rd.result === 'rereview' && rd.areas.some(a => ATTACK.has(a))))   // a null rangediff attacks again
    // the review, security and attack prompts paste the card JSON from show --card, list its item ids (G<n>, P<n>, RG:<file>, R<n>),
    // and say that the working tree is main, not <sha>: repository files are read only with git show <sha>:<path>
    const specs = [[reviewPrompt(c, rep.sha, gate, ruling), { agentType: 'task-reviewer', model: reviewModel(c), effort: c.tier === 'H' ? 'high' : 'medium', schema: VERDICT }],
      ...(c.tier === 'H' && c.lenses.some(l => SEC.has(l)) ? [[securityPrompt(c, rep.sha), { agentType: 'security-reviewer', model: 'opus', effort: 'high', schema: VERDICT }]] : [])]
    const reviews = gate.ok ? (await parallel([...specs.map(([p, o]) => () => call(p, o)),
      ...(attack ? [() => attackSlot(() => call(attackPrompt(c, rep.sha, `task/${c.id}.atk.${args.wave}.${round}`), { agentType: 'invariant-attacker', model: 'opus', effort: 'high', isolation: 'worktree', schema: ATTACKS }))] : [])
    ])).map(note) : []   // no reviews when the gate failed
    const runs = atkCard && gate.ok ? await attackRun() : undefined   // the attack run follows every round's reviews on an attack card
    let d = decide(c, gate, reviews, runs)   // pure code, part 3 D3: {pass, unknown: [{review, items}], blocking}; a null review, or on an attack card a null or failing attack run, is a FAIL
    if (d.unknown.length) { for (const u of d.unknown)   // each such reviewer is asked once more, with the same inputs
        reviews[u.review] = note(await call(`${specs[u.review][0]}\nFor these items give a file and line, or move them to not_run: ${u.items.join(', ')}`, specs[u.review][1]))
      d = decide(c, gate, reviews, runs) }   // a review still unknown fails the round: its unknown items move into its not_run and become the round's findings
    const rv = JSON.stringify(reviews), f = `ops/waves/${args.wave}/${c.id}-${rep.sha}.reviews.json`
    if (!note(await write(f, rv))) return { card: c.id, state: 'null', round, sha: rep.sha }   // every round, none when the gate failed
    last = { card: c.id, round, sha: rep.sha, findings: d.blocking.length, unknown: d.unknown.reduce((n, u) => n + u.items.length, 0), reviews: f }
    if (d.pass) { const q = note(await call(run(`npm run factory:queue -- add ${c.id} --sha ${rep.sha} --wave ${args.wave} --reviews ${f} --hash ${fnv(rv)}`), { ...RUN, schema: OK }))
      if (!q || !q.ok) return { ...last, state: 'queue-refused' }   // queue.mjs re-runs decide() and checks the hash
      if (atkCard) note(await call(run(`npm run factory:queue -- companion ${c.id}`), { ...RUN, schema: OK }))   // passing attack tests become card <id>.atk
      return { ...last, state: 'queued' } }
    prev = rep.sha; findings = d.blocking
  }
  return { ...last, state: halted() ? 'halted' : 'stuck' }   // never a round 3
})
phase('Learn')   // one compounder call with the cards that failed and then passed, or had a ruling (part 3, E4)
} catch (e) { why = String(e).slice(0, 160) }
phase('Ledger')   // every exit path comes here, the Load halt included; workflows never fold: the lead folds (master prompt 7.8)
const res = JSON.stringify({ wave: args.wave, halted: halted() || why !== null, why, calls,
  cards: (wave?.ids ?? []).map((id, i) => results[i] ?? { card: id, state: 'null' }) })   // RESULT_FILE, 2 KB or less; a null slot is named by its card id
await write(`ops/waves/${args.wave}.result.json`, res)   // the very last call, after every record and unstage step
return res
```

**Rules the script relies on**
- **Idempotent restarts.** build-wave.js returns state 'already' for a queued, training or merged card and starts every other card at its recorded round (`c.round`, with `prev = c.sha`), and the builder prompt names that round. A builder first checks its card's branch head on origin. A pushed round counts as DONE only when its head has no Status: trailer and its checks exit 0. A head whose Round: is at or above the round asked and that carries a Status: trailer is continued from that head, with that round's findings reloaded from its reviews file, or the card goes stuck. A head with no Round: trailer is a human commit, built on as it is. Nothing is rebuilt from origin/main, so a restart never duplicates a push or re-reviews a queued card.
- **Halt.** After 2 null results in a row the wave halts, and the lead reads why. A throw inside `agent()` is a null too (`call()` logs its first 160 characters), and every exit, the Load halt included, still writes the result file as the last call.
- **Long commands.** No command sits in one Bash call: the gate is re-entrant and each call waits up to 540 s, or 170 s in an interactive session (GATE, part 3, D2). Every factory command that reaches a verdict prints its JSON and exits 0 (part 8, rules list).
- **The attack run ends every round of an attack card** (H, with a money, booking, stop or safety lens): `factory:gate -- --attacks` (part 3, D2 step 14) runs the tests of every attacker run so far, round 0's included, against that round's sha. decide() takes attack results from it, never from the attacker's own report.
- **Re-attack.** In rounds 1 and 2 a fresh attacker also runs, on its own branch `task/T-x.atk.<W>.<round>`, when `npm run factory:rangediff -- T-x --from <previous round's sha> --to <this sha>` prints rereview and lists a money, booking, stop or safety area. A null rangediff result counts as yes.
- **Attack tests that pass** become a tests-only companion card. After `queue add` accepts an attack card, a runner runs `npm run factory:queue -- companion T-x`, which writes `ops/cards/T-x.atk.json` (role qa-eval-engineer, tier H, `depends_on` [T-x]) from the passing test files of every `task/T-x.atk.*` branch. The next wave builds it.
- **Failing attack tests** become P0 findings for the next fix round.

### C6. The train runner, outside the agents

**Schedule.** launchd runs `npm run factory:train -- --auto` every 10 minutes. It is a deterministic script and uses no model tokens.

**Each run:**
1. Take the lock and read the queue.
2. Poll the in-flight train's G2, in calls of 9 minutes or less.
3. Then do one of:
   - merge a green train;
   - handle a red one;
   - cut the next train.

Trains are the only path to main. Part 3, D7 gives the rules.

<!-- prettier-ignore-end -->
