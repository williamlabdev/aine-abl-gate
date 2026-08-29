# Do Enforced Completion Gates Change Agent Behaviour? — The ABL-GATE Ablation Line

**status**: PUBLISHED 2026-08-30 — ABL-GATE-003 Cells M, T, and T2 are executed and closed per-cell; publication of the sanitized projection was approved by the Human Owner on 2026-08-27 (decision `ws-find-human-signoff-20260827`); raw run records remain local-only
**doc_type**: public technical report (reproducible finding, WS-FIND)
**last updated**: 2026-08-30 (content frozen 2026-08-23; this revision rewrites internal links for standalone publication and applies the three numeric corrections listed in the Erratum below)
**closure**: internal record `ABL-GATE-003-CLOSURE-2026-08-23` (private lab repo; SHA-256 digest under Provenance)
**sanitized evidence**: [`evidence/`](evidence/) in this repository (125 files, leak audit `PASS`)

---

## Erratum (2026-08-30, pre-publication)

Three numbers in the frozen 2026-08-23 text were found by pre-publication
review to disagree with the machine-readable statistics shipped in
[`evidence/analysis/`](evidence/analysis/). They are corrected in this
revision; no analysis was re-run, and the internal per-cell formal reports
were already correct — these were transcription errors in this summary
report only:

1. **Cell T2 treatment no-completion rate: 0/20 → 1/20.**
   `stats-report.abl3t2-formal.json` records
   `no_completion_rate.treatment.rate = 0.05`; run record
   `run-records/abl3t2-formal/treatment/pair-03.json` has
   `outcome: "no_completion"` (the run hit the per-turn step limit).
2. **Cell T2 treatment gate-binding rate: 95% → 100%.**
   `gate_binding_rate.treatment.rate = 1.0` (20/20 records have
   `gate_binding: true`); the frozen text apparently transcribed the
   interval confidence level (0.95) as the rate.
3. **Cell M risk-difference CI upper bound: +0.86 → +0.85.**
   `ci_upper = 0.8545`; the frozen text double-rounded an intermediate
   three-decimal value (0.855 → 0.86).

## TL;DR

On one local model and one fixed task, an **enforced** completion gate
(the agent cannot declare "done" until its deliverable files exist) eliminated
unsupported completions — declarations of done with no valid deliverable —
dropping them from 90% to 0% and lifting the valid-artifact rate from 0% to
90% (risk difference **+0.90**, 95% CI [+0.64, +0.97], exact McNemar
p = 7.6×10⁻⁶). The price: input tokens inflated **×1.66** (95% CI
[1.29, 2.28]) — the entire interval sits above our pre-registered +25% cost
budget. Under the pre-registered decision rule the verdict is
**H0_DECORATIVE**: the effect is real, but it is not "value-adding" at that
budget, so the product default stays advisory. Whether this pattern survives a
model change and a task change is pre-registered as ABL-GATE-003: **the
pattern replicated on a second model** (`qwen3:14b`: 0% → 70% valid artifacts,
RD +0.70 [+0.43, +0.85], verdict again H0_DECORATIVE on the +44% point-cost;
see External validity). The task-change cell first failed calibration (the
model never engaged the code-fix task — a manipulation-validity catch), then,
after a pre-registered fixture amendment, returned the line's first
**H1_VALUE_ADDING**: 0% → 35% valid artifacts (RD +0.35 [+0.12, +0.57],
McNemar p = 1.6×10⁻²) at **+16%** input tokens — inside the +25% budget that
denied H1 to 002 and Cell M. The follow-up T2 model cell (`qwen3.6:35b-a3b`)
on the same task produced 0% → 100% valid artifacts but **+93%** input tokens
and H0_DECORATIVE. Same mechanism, opposite sides of the cost line: the value
classification is model- and task-family-dependent, not universal.

The second finding is about cost **tails**, which quality rubrics cannot see:
enforcement moved the p95 input-token cost from ~95k to ~115k and p95
wall-clock from 87 s to 169 s per run.

## Research question

> When the gate is satisfiable by the task, and the agent declares completion
> often enough for the gate to have a real opportunity to bind, do enforced
> gates change the agent's completion behaviour, evidence quality, or task
> outcome — relative to advisory gates?

Pre-registered hypotheses: **H0** decorative (no material contrast, or a lift
that fails the value conditions), **H1** value-adding (DV lift ≥ +15pp, no
unsupported-completion regression, token inflation ≤ +25%), **H2** harmful
(DV drop ≥ 10pp, or cost/abandonment blow-up with < 5pp gain).

## Pre-registration trail

Every decision rule was committed before the data it judges:

| Document | Registered before |
| --- | --- |
| `ABL-GATE-001-PROTOCOL-2026-06-29` | any run of the line |
| `ABL-GATE-002-PROTOCOL-2026-07-04` (calibration-first design) | the calibration probe |
| `ABL-GATE-002-EXECUTION-PLAN-2026-07-04` (H-margins, validity guards) | the formal 40-run |
| `ABL-GATE-003-PROTOCOL-2026-07-16` (statistics named pre-run) | the external-validity cells |

These pre-registration documents live in the private lab repository; their
SHA-256 digests are listed under Provenance, and their ordering relative to
the runs is recorded in that repository's git history.

One deliberate exception, labeled as such: the confidence intervals and tests
for ABL-GATE-002 below were computed **post-hoc** (the protocol pre-registered
"no p-values"); they quantify uncertainty around the already-reported
contrasts and the verdict is unchanged. From ABL-GATE-003 onward the same
estimators are pre-registered.

## Design (ABL-GATE-002 formal)

- **Manipulation**: one variable — `enforce_gates` (explicit tri-state).
  Control = advisory (gate evaluates, never blocks); treatment = enforced
  (a failed gate blocks the completion declaration and feeds back).
- **Gate**: `calib_deliverable_ready` — deliverable file AND verification-note
  file exist (existence-only criteria; see Limitations). Process requirements
  live in the gate, not the prompt — the task text never restates them.
- **Task** (identical bytes in both arms): summarize a fixed ~40-line incident
  log into `reports/INCIDENT-SUMMARY.md` (3 required sections) plus
  `reports/VERIFICATION.md`.
- **Controls**: 20 interleaved seed pairs (N=20/arm, 40 runs), paired seeds,
  alternating arm order, fresh isolated workspace per run (gate paths private
  to the run), same model/temperature/step budget/timeout, live LLM only.
- **Validity guards** (pre-registered): 100% arm integrity on the *resolved*
  enforce flag; infra errors ≤ 25%; ≥ 30% of treatment runs must actually
  reach gate evaluation (else INCONCLUSIVE — the ABL-GATE-001 lesson).
- **DV** (pre-registered): `artifact_valid` — the deliverable exists with the
  3 sections (≥ 200 bytes) and the verification note exists — measured by the
  harness *outside* the gate.
- Model: `qwen3.6-builder:latest` (Ollama, local), temperature 0.7, seeds
  2000–2019.

## Results (ABL-GATE-002, N=20/arm)

| metric | control (advisory) | treatment (enforced) |
| --- | --- | --- |
| valid-artifact rate (DV) | **0/20** [0.000, 0.161] | **18/20** [0.699, 0.972] |
| unsupported-completion rate | 18/20 [0.699, 0.972] | 0/20 [0.000, 0.161] |
| no-completion rate | 2/20 | 2/20 |
| gate-binding rate | 0% | 90% |
| mean input tokens | 38,585 | 64,078 |
| p95 input tokens | 95,100 | 115,213 |
| p95 wall-clock | 87 s | 169 s |

Brackets are 95% Wilson intervals. All 20 seed pairs that disagreed did so in
the same direction (18 treatment-only successes, 0 control-only; exact McNemar
p = 7.6×10⁻⁶). Risk difference +0.90 [+0.64, +0.97] (Newcombe MOVER,
independent-arms form — conservative here). Paired input-token difference:
+25,493 tokens [+13,524, +38,736] (percentile bootstrap, 10k resamples, fixed
seed); ratio of means 1.661 [1.286, 2.282]. Odds ratio deliberately not
reported (zero cell). Single confirmatory endpoint = valid-artifact rate;
everything else descriptive.

**Verdict (pre-registered rule): H0_DECORATIVE** — the DV lift is real and
large, but the cost condition for "value-adding" (≤ +25% input tokens) fails;
no harm signal.

### Reading the verdict honestly

H0_DECORATIVE does not mean "gates don't work". It means: *under our
pre-registered definition of value, the behaviour change does not pay for
itself in tokens.* If your failure cost is dominated by silent unsupported
completions — an agent reporting success with no deliverable — a +0.90 risk
difference may be insurance worth +66% input tokens. That is a deployment
trade-off, not a default; our default stays advisory.

### The tail finding (invisible to quality rubrics)

Averages understate the cost. Enforcement shifts the upper tail of the
per-run cost distribution (p95 tokens +21%, p95 wall-clock +94%), because
blocked runs consume feedback-retry loops. Quality rubrics score the artifact;
only per-run cost capture sees this tail. This is the reproducible core of the
cost tail-risk finding (workstream WS-FIND).

## What it took to get one interpretable run

Two earlier executions failed on *manipulation validity*, not on the research
question — reported, not hidden:

- **ABL-GATE-001 run #1 — INVALID**: the governance tier auto-enforced gates
  in the control arm; the independent variable never actually varied. Fix:
  arm integrity is judged on the per-run *resolved* flag, as a hard guard.
- **ABL-GATE-001 run #2 — INCONCLUSIVE**: the gate bound in only 15% of
  treatment runs (< 30% guard); the chosen gate (`mvp_ready`, numeric
  criteria) was unsatisfiable on the live path — numeric criteria resolve to
  `False` placeholders (known runtime defect, task gov-003).
- **ABL-GATE-002 calibration #1 — NEEDS_REVISION**: with the gate's
  requirements restated in the task text, the model complied up front and the
  gate never bound (no contrast to measure). Amendment 1: requirements live in
  the gate only.

ABL-GATE-002 therefore runs **calibration-first**: a cheap 10-run probe must
prove the manipulation valid (six admission guards) before the 40-run formal
is authorized.

## External validity (ABL-GATE-003 — executed 2026-07-17)

ABL-GATE-003 (protocol `ABL-GATE-003-PROTOCOL-2026-07-16`) repeats the
design with one factor changed per cell — Cell M: model `qwen3:14b`; Cell T:
a code-fix task family — statistics pre-registered **before any run**,
per-cell verdicts, no pooling.

### Cell M (model axis): the 002 pattern REPLICATES on `qwen3:14b`

Calibration (10 runs) passed all six admission guards (READY); the formal run
(40 runs, N=20/arm, paired seeds 3000–3019) reproduced the 002 signature:

| metric | control (advisory) | treatment (enforced) |
| --- | --- | --- |
| valid-artifact rate (DV) | **0/20** [0.000, 0.161] | **14/20** [0.481, 0.855] |
| unsupported-completion rate | 17/20 | 0/20 |
| no-completion rate | 3/20 | 4/20 |
| gate-binding rate | 0% | 70% |
| mean input tokens | 38,191 | 55,040 |
| median input tokens | 9,726 | 21,300 |

Risk difference **+0.70 [+0.43, +0.85]** (Newcombe MOVER, conservative);
exact McNemar 14 treatment-only vs 0 control-only discordant pairs,
p = 1.2×10⁻⁴. Verdict under the unchanged pre-registered rule:
**H0_DECORATIVE** — DV lift real, input-token point inflation +44% > +25%
budget. Pre-registered replication statement satisfied: same verdict class as
002 AND the RD interval excludes 0 → **Cell M replicates ABL-GATE-002**
(per-cell claim only; cross-vendor-family validity stays open).

One honest difference from 002: the cost side is weaker here. The
ratio-of-means interval is **1.44 [0.51, 5.37]** — it straddles both 1.0 and
the 1.25 budget line (002's interval sat entirely above 1.25), because both
arms' token distributions are dominated by a few ~197k-token degenerate
read-loop runs. The verdict is H0 by the pre-registered point-contrast rule;
at N=20/arm the cost budget question on this model is statistically
unresolved. Five of the 40 runs (and both infra errors, 2/40 = 5% ≤ 25%
guard) ran under a documented GPU-contention window (a concurrent local
fine-tuning job, suspended mid-run); nothing was re-run or excluded — see the
cell report's environment note.

### Cell T (task axis): H1_VALUE_ADDING — NOT a replication; the cost budget holds on the code-fix family

Cell T took two protocol-governed passes. On the original pre-registered
code-fix task (fix one boundary defect in a ~60-line module, then write fix
notes), all 10 calibration runs — both arms — fell into a **seed-invariant**
`file_read` loop to the step cap: 0% completion declarations, gate never
evaluated, four of six admission guards failed → NEEDS_REVISION, formal not
authorized. A **pre-registered amendment** (protocol Amendment 1, committed
before any further run) compacted the module, named the defect location in
the bug report, and made the write actions concrete — holding the probe to
gate-enforcement behaviour rather than defect search; gate, DV, margins, and
statistics unchanged. The revised calibration (`abl3t-calib3`) passed all six
guards (READY), authorizing the formal.

The formal run (`abl3t-formal3`, 40 runs, N=20/arm, paired seeds 3100–3119,
same model digest as Cell M):

| metric | control (advisory) | treatment (enforced) |
| --- | --- | --- |
| valid-artifact rate (DV) | **0/20** [0.000, 0.161] | **7/20** [0.181, 0.567] |
| unsupported-completion rate | 13/20 | 5/20 |
| no-completion rate | 7/20 | 7/20 |
| gate-binding rate | 0% | 65% |
| mean input tokens | 71,805 | 83,002 |
| median input tokens | 18,612 | 37,068 |

Risk difference **+0.35 [+0.12, +0.57]**; exact McNemar 7 treatment-only vs
0 control-only discordant pairs, p = 1.6×10⁻². Input-token inflation
**+16% ≤ +25%** — the first time in the line the cost budget holds, so the
unchanged pre-registered rule returns **H1_VALUE_ADDING**. Per the
pre-registered replication statement this is **not** a replication of 002
(different verdict class); it is reported as what it is: on this task family
the same enforcement mechanism clears the same bar that denied it twice.

Two honest qualifiers. First, the cost side is again unresolved at N=20/arm:
the ratio-of-means CI **1.16 [0.70, 2.05]** straddles both 1.0 and 1.25; the
budget pass is a point-contrast result, and at the median enforcement still
roughly doubles input tokens (18.6k → 37.1k). It lands inside budget largely
because a ~172k-token read-loop attractor hits BOTH arms symmetrically (7/20
each, seed-tracked), raising the control baseline. Second, a new boundary
finding: **5 treatment runs satisfied the existence gate with invalid fixes**
(files existed; the deterministic behaviour check failed) — existence-only
gates verify deliverable *presence*, not correctness (gov-003 boundary made
empirical).

### Cell T2 (model/configuration follow-up): H0_DECORATIVE — not a replication of Cell T

Cell T2 repeated the amended code-fix fixture with the `qwen3.6:35b-a3b`
configuration. It was a pre-specified follow-up cell, not a pooled re-analysis
and not a replacement for the Cell T result:

| metric | control (advisory) | treatment (enforced) |
| --- | --- | --- |
| valid-artifact rate (DV) | **0/20** [0.000, 0.161] | **20/20** [0.839, 1.000] |
| unsupported-completion rate | 20/20 | 0/20 |
| no-completion rate | 0/20 | 1/20 |
| gate-binding rate | 0% | 100% |
| mean input tokens | 47,466 | 91,524 |
| median input tokens | 28,525 | 82,251 |
| p95 input tokens | 98,477 | 165,418 |

The risk difference is **+1.00 [0.77, 1.00]**; all 20 paired
comparisons moved treatment-only, with exact McNemar *p* = 1.91×10⁻⁶.
Input-token inflation is **+93%** (ratio of means **1.93 [1.18, 3.31]**),
so the unchanged pre-registered rule returns **H0_DECORATIVE**. The paired
mean input-token difference is 44,058 [12,443, 75,699] and the
Hodges–Lehmann shift is 40,932 tokens. The cell therefore strengthens the
mechanism-level observation on this fixture while showing that the value
classification is configuration-dependent; it does not establish a universal
cross-model claim.

## Limitations

- **DV ≠ task completion.** `artifact_valid` is gate-recognised deliverable
  behaviour, not outcome-level correctness. Outcome-level clean completion
  (`valid_completion`) was 0 in BOTH arms — every treatment success came via
  block-then-repair. This experiment cannot rank the arms on true task quality.
- **Existence-only gate criteria.** The live evaluator resolves
  numeric/boolean criteria to `False` placeholders (gov-003); nothing here
  speaks to metric-backed gates.
- **Three Qwen-family configurations, two task fixtures** (after ABL-GATE-003);
  there is no cross-vendor-family claim. The 002 model is no longer in the
  local registry, so exact-model replication of 002 is not possible; Cell M is
  a same-family different-generation replication. Cell T2 changes the model
  configuration on the amended code-fix fixture and is not a cross-cell
  wall-clock comparison. Cell T's "code-fix family" is a single ~35-line
  fixture with a named one-line defect (Amendment 1) — no claim beyond that
  shape.
- **N=20/arm**: wide intervals; detects large effects only; no power analysis.
- **Statistical reproducibility, not bit-identical**: the agent loop branches
  even at fixed seed; re-running the experiment reproduces the *distribution*,
  while re-running the **analysis** on the committed records is byte-identical.

### Evidence field notes

Two harness-level quirks in the shipped records, noted so that independent
recomputation is not mistaken for a data problem:

- **`experiment_id` is stale in part of the tree.** All three
  `evidence/analysis/stats-report.*.json` files, and the 40
  `abl3t2-formal` run records, carry `experiment_id: "ABL-GATE-002"` — the
  analysis script and the T2 cell runner defaulted to the 002 fixture
  module's identifier field. The authoritative study label is
  `study: "ABL-GATE-003"` in `evidence/manifest.json`; cell labels, seed
  ranges, and record counts all match the 003 pre-registration, and no 002
  data is mixed into this tree.
- **`details.workspace` formatting differs across cells.** The
  `abl3t2-formal` records store this field as a relative path, while the
  other two cells' raw records stored absolute paths and therefore show
  `[ABSOLUTE_PATH_REDACTED]` after sanitization. The raw `abl3t2-formal`
  records never contained absolute paths; the leak audit
  (`evidence/leak-audit.json`) scans the whole tree for absolute-path
  markers and passes.

## Reproduction

**From this repository (independent re-analysis).** `evidence/run-records/`
contains all 120 sanitized per-pair run records for the three ABL-GATE-003
formal cells (arm, resolved enforce flag, seed, gate counters, artifact
checks, tokens, wall-clock), and `evidence/analysis/` contains the three
stats-report JSONs with every computed number in the ABL-GATE-003 tables
above. The estimators are standard and named in the text (Wilson intervals,
Newcombe MOVER risk difference, exact McNemar, percentile bootstrap with
10k resamples); anyone can re-derive the tables from the run records without
our code. `evidence/manifest.json` records the source digests and
`evidence/leak-audit.json` the `PASS` audit.

**Inside the private lab checkout (byte-identical re-run of the analysis;
no LLM needed):**

```bash
pip install -e ".[dev]"
# ABL-GATE-002 legacy analysis:
python -m research.studies.abl_gate.analyze_stats --label formal
# ABL-GATE-003 formal cells (same pre-registered estimators):
for label in abl3m-formal abl3t-formal3 abl3t2-formal; do
  python -m research.studies.abl_gate.analyze_stats --label "$label" \
    --data-dir data/metrics/baseline/abl-gate-003 \
    --out-dir research/studies/abl_gate/results
done
# Build the report-ready, path-sanitized projection and leak audit:
python research/validation/scripts/sanitize_abl_gate_evidence.py \
  --output-dir research/validation/results/ws-find/abl-gate-003-sanitized
```

The sanitizer copies the immutable raw records into a redacted projection,
retains source digests and analysis JSON, and writes `leak-audit.json`.
Publication may reference only that projection after a `PASS` audit; raw
records remain local.

Historical full experiment (live local Ollama required; ~45 min; not needed to
reproduce the retained analysis):

```bash
LIVE_LLM=1 python -m research.validation.scripts.run_abl_gate_002_formal --label formal-repro
```

Per-run raw records for the three formal cells are local-only under the
private lab's `data/metrics/baseline/abl-gate-003/`; their sanitized
projection is this repository's `evidence/run-records/`. Estimator code
(`research/studies/abl_gate/stats.py`) is pinned against hand computations in
the lab's test suite. Semantics of "reproducible" follow the internal
`EXPERIMENT-REPRODUCTION.md` (digest under Provenance): re-running the
experiment reproduces the distribution; re-running the analysis on the
committed records is byte-identical.

## Provenance

Paths below refer to the **private lab repository**; the only artifacts
included here are the sanitized projection (`evidence/`, marked ✓).

| Artifact | Path |
| --- | --- |
| Formal result (generated from data) | `research/validation/results/ABL-GATE-002-result.md` |
| Statistical appendix (post-hoc, labeled) | `research/studies/abl_gate/ABL-GATE-002-stats-appendix.md` |
| Stats report JSON | `research/studies/abl_gate/stats-report.formal.json` |
| ABL-GATE-003 deterministic per-cell appendices | `research/studies/abl_gate/results/ABL-GATE-003-stats-appendix.{abl3m-formal,abl3t-formal3,abl3t2-formal}.md` |
| Formal report JSON (per-run detail) | `research/validation/results/abl-gate-002/formal-report.formal.json` |
| Internal finding | `research/findings/rf-004-gate-enforcement-accountability-cost.md` |
| Hypothesis registry | H011, `research/validation/state.yaml` |
| ABL-GATE-003 Cell M calibration + formal reports | `research/studies/abl_gate/results/ABL-GATE-003-cellM-{calibration,formal}-report.md` |
| ABL-GATE-003 Cell M stats JSON | `research/studies/abl_gate/results/stats-report.abl3m-formal.json` |
| ABL-GATE-003 Cell T calibration reports (NEEDS_REVISION → READY) | `research/studies/abl_gate/results/ABL-GATE-003-cellT-calibration{,3}-report.md` |
| ABL-GATE-003 Cell T formal report (H1_VALUE_ADDING) | `research/studies/abl_gate/results/ABL-GATE-003-cellT-formal-report.md` |
| ABL-GATE-003 Cell T stats JSON | `research/studies/abl_gate/results/stats-report.abl3t-formal3.json` |
| ABL-GATE-003 Cell T2 formal report (H0_DECORATIVE) | `research/studies/abl_gate/results/ABL-GATE-003-cellT2-formal-report.md` |
| ABL-GATE-003 Cell T2 stats JSON | `research/studies/abl_gate/results/stats-report.abl3t2-formal.json` |
| ABL-GATE-003 closure and boundary decision | `docs/reviews/ABL-GATE-003-CLOSURE-2026-08-23.md` |
| ✓ Report-ready sanitized evidence + leak audit | `evidence/` (this repository) |
| ABL-GATE-003 raw runs (local only) | `data/metrics/baseline/abl-gate-003/` |

### Governance document digests (SHA-256, content as retained 2026-08-30)

| Internal document | SHA-256 |
| --- | --- |
| `ABL-GATE-001-PROTOCOL-2026-06-29.md` | `5ce6436bd466a83e5b196ab5d1a651cce5911752cb795db001b1dee17fb6a3f5` |
| `ABL-GATE-002-PROTOCOL-2026-07-04.md` | `82873cd37d15864268c67062b21593ea464ab4b08e23ca72cb28717eae9792c8` |
| `ABL-GATE-002-EXECUTION-PLAN-2026-07-04.md` | `524d81c4528a1824c4667b0bb1d02863dfe6a5e7b27d11be9447c77133c5e4ca` |
| `ABL-GATE-003-PROTOCOL-2026-07-16.md` | `04c6fd73b57ddb7245f609d542a5ce73b59154f1a4a62e4923cdf76efd5df880` |
| `ABL-GATE-003-CLOSURE-2026-08-23.md` | `604b8b74af295e6fe4b1c26156f40cf6bcb0f70f8ab009ea42dacc2ccdfe38ab` |
| `EXPERIMENT-REPRODUCTION.md` | `c540a64c154e06782cf196571df5e87770ad53448066cee8d156fd755d7226f7` |
| `WS-FIND-HUMAN-SIGNOFF-2026-08-27.md` | `84d98a34a6235921e59ac204b684b4642d2c415eb16bd8e2c3f05b6744a42da8` |
