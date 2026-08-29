# ABL-GATE — Do Enforced Completion Gates Change Agent Behaviour?

A pre-registered, paired ablation line on LLM coding agents, asking one narrow
question: when an agent can declare "done", does **enforcing** a completion
gate (the declaration is blocked until the deliverable files actually exist)
change behaviour relative to an **advisory** gate — and at what cost?

**Findings, in three lines:**

- Enforcement changes gate-recognised behaviour in every cell: valid-artifact
  rates rose 0%→90% / 70% / 35% / 100% across the four formal cells
  (RD +0.90, +0.70, +0.35, +1.00, each CI excluding zero). Unsupported
  completions (the agent says "done" with no valid deliverable) fell to zero
  in three of the four cells (90%→0%, 85%→0%, 100%→0%) — and fell without
  vanishing on the code-fix task (65%→25%).
- Whether it is *worth it* is model- and task-family-dependent: under a
  pre-registered ≤ +25% input-token budget, three of four cells return
  **H0_DECORATIVE** (real effect, too expensive) and one returns
  **H1_VALUE_ADDING** (+35pp at +16% tokens).
- The cost hides in the **tail**: enforcement moved p95 input tokens ~+21% and
  p95 wall-clock +94%, driven by block-then-repair retry loops — invisible to
  quality rubrics that only score the artifact.

Full report: [`REPORT.md`](REPORT.md)

## What is in this repository

```
REPORT.md         the technical report (verdicts, statistics, limitations)
evidence/
  manifest.json        source digests, per-cell record counts
  leak-audit.json      125-file audit: no absolute paths leaked, verdict PASS
  analysis/            three stats-report JSONs (every computed number)
  run-records/         120 sanitized per-run records, 3 cells × 2 arms × 20 pairs
```

The `evidence/` tree is a **path-sanitized projection** of the immutable raw
run records; the raw records, harness, and pre-registration documents remain
in a private lab repository (SHA-256 digests of the governance documents are
listed in the report's Provenance section). Every number in the ABL-GATE-003
tables can be independently recomputed from `evidence/run-records/` — the
estimators are standard and named in the report.

## What this is not

- Not a claim that "gates work" or "gates don't work" in general: three
  Qwen-family configurations, two task fixtures, N=20/arm, existence-only gate
  criteria. The report's Limitations section is part of the finding.
- Not outcome-level quality evidence: the dependent variable is
  gate-recognised deliverable behaviour, not task correctness.

## Provenance

Produced by the AINE lab (WS-FIND workstream). Publication of this sanitized
projection was approved by the human owner on 2026-08-27
(`ws-find-human-signoff-20260827`); the leak audit over all 125 published
files is `PASS` (`evidence/leak-audit.json`).

## License

[CC BY 4.0](LICENSE) — report text and sanitized evidence alike. Please cite
the repository and the WS-FIND workstream when reusing the data.
