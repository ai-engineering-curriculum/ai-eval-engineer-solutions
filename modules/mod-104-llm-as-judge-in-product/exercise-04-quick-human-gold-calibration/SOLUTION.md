# exercise-04 — Quick Human-Gold Calibration of a Judge — Solution

> Reference solution for `lessons/mod-104-llm-as-judge-in-product/exercises/exercise-04-quick-human-gold-calibration.md`.
> This is a **statistical implementation** exercise. The deliverable is a compact calibration harness that answers the yes/no question *"is this judge trustworthy enough to ship as a gate on this criterion?"* within one working day, plus a written sign-off (`calibration-report.md`) the release owner can read in five minutes. The harness runs against the `support_agent` C2 groundedness judge from [[mod-104-ex-01-absolute-and-pairwise-rubric-for-product-surface]] through the pipeline from [[mod-104-ex-02-position-and-length-bias-controls-in-pipeline]]. Sample sizes, agreement thresholds, and judge model choices are **exercise fixture**, not vendor benchmarks.

## 1. Solution overview

A judge that has not been calibrated against human labels is a free variable in the release gate. "Quick" in the title is deliberate: the calibration is a day-1 go/no-go on a small, well-chosen gold set, not a three-month study. It answers five questions in this order:

1. **Do the humans agree with each other?** If inter-annotator agreement (IAA) is below the floor, the judge has no ground to be calibrated against. Fix the rubric first.
2. **Does the judge agree with the humans?** Quadratic-weighted kappa (QWK) for absolute Likert-5; signed Cohen's kappa for pairwise A/B/tie. A point estimate plus a bootstrap CI, not a bare number.
3. **Does the judge agree within important slices?** Calibration that holds on average can fail on the slice that matters (safety-flavoured traces, long traces, refuses). A single average kappa is not enough.
4. **Is the judge's scale-use plausible?** A judge that gives all 60 traces a `3` has a 0.0 kappa *and* a scale-use problem; a judge that gives half `5` and half `1` has a different failure mode. Report the distribution.
5. **What is the exit decision?** `pass | pass-with-conditions | fail`, written down with a named owner and the next calibration date.

Five design choices anchor the solution:

1. **IAA-first.** Three humans label the same 60 traces; IAA is reported before the judge enters the comparison. A judge compared against humans whose own kappa is 0.4 inherits that noise floor.
2. **Pre-registered acceptance thresholds.** `min_qwk_overall = 0.75`, `min_qwk_per_slice = 0.65`, `min_iaa_qwk = 0.70`. Written in `thresholds.yaml` before the run, read by the harness, surfaced in the report. A post-hoc "let's lower the threshold a bit" undoes the point of pre-registration.
3. **Bootstrap CIs on every number.** The 60-sample QWK point estimate has an honest ±0.1 uncertainty band. Reporting 0.78 without the CI is the move that lets a release ship on a judge whose true QWK could be 0.68.
4. **Stratified sample, not a random sample of 60.** The gold set is deliberately 15 happy-path + 15 borderline-restatement + 15 clearly-ungrounded + 15 refuse-worthy. A random 60 from production over-samples happy-path and under-measures the dangerous slices.
5. **Pre-declared non-goal: this is not drift monitoring.** Drift monitoring is ex-05's job. Calibration is a release-time snapshot. Mixing the two means drift decisions ride on day-1 power and the day-1 fixture goes stale.

```
              60-trace gold set (stratified)
                        │
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
     Human 1       Human 2        Human 3
         └──────────────┼──────────────┘
                        ▼
              IAA (QWK among humans) ───── IAA < 0.70? fix rubric; stop.
                        │
                        ▼
              human_gold = round(median(h1, h2, h3))
                        │
                        ▼
         judge (via ex-02 pipeline, blinded)
                        │
                        ▼
         QWK(judge, human_gold) + bootstrap CI
                        │
                        ▼
         slice QWK: {happy, borderline, ungrounded, refuse}
                        │
                        ▼
         scale-use histogram + confusion matrix
                        │
                        ▼
         decision: pass | pass-with-conditions | fail
                        │
                        ▼
   ex-05 reference fixture seeded from gold set
```

## 2. Worked implementation

### 2.1 Package layout

```
mod-104-ex-04/
├── pyproject.toml
├── README.md
├── calibration/
│   ├── __init__.py
│   ├── load.py                  # fixture + human-label loader
│   ├── stats.py                 # QWK, signed kappa, bootstrap CI
│   ├── slices.py                # slicing by strata + tags
│   ├── report.py                # render calibration-report.md
│   └── thresholds.yaml          # pre-registered thresholds
├── fixtures/
│   ├── gold_c2_groundedness_v1.jsonl       # 60 traces + 3 human labels each
│   └── scale_use_reference_v1.jsonl        # 20 extra traces for histogram
├── scripts/
│   └── run_calibration.py       # entrypoint
└── tests/
    ├── test_stats.py
    └── test_slices.py
```

### 2.2 `calibration/thresholds.yaml`

```yaml
# Pre-registered before each run. Bumping these values must be a PR; a
# release cannot lower them in the same commit as the run that failed.
criterion_id:         C2
rubric_id:            support_agent.groundedness.absolute.v1
gold_set_version:     v1
judge_pipeline_sha:   pending_at_run_time

thresholds:
  min_iaa_qwk:               0.70     # humans among themselves
  min_qwk_overall:           0.75     # judge vs human_gold
  min_qwk_per_slice:         0.65     # weakest slice floor
  min_qwk_ci_lower:          0.70     # bootstrap 95% CI lower bound
  max_scale_use_concentration: 0.50   # judge must not dump >50% into one bin

slices:
  by_oracle_stratum:         [happy, borderline_restatement,
                              clearly_ungrounded, refuse_worthy]
  by_length_bucket:          [short, medium, long]
  by_tool_outcome:           [ok, error, missing]
```

### 2.3 `calibration/stats.py`

```python
"""QWK, signed Cohen's kappa for A/B/tie, and bootstrap CIs.

Design note: the QWK implementation is the SAME as the one in
`bake_off/score_frameworks.py` in ex-03. If they drift apart, numbers
across the two exercises become incomparable. Keep them literally
identical, or import this one from both."""
from __future__ import annotations
import random
from statistics import median
from typing import Iterable


def quadratic_weighted_kappa(y_true: list[int], y_pred: list[int], N: int = 5) -> float:
    assert len(y_true) == len(y_pred) and len(y_true) > 0
    conf = [[0]*N for _ in range(N)]
    for t, p in zip(y_true, y_pred):
        conf[t-1][p-1] += 1
    row_totals = [sum(r) for r in conf]
    col_totals = [sum(c) for c in zip(*conf)]
    n = len(y_true)
    weights = [[(i-j)**2 / (N-1)**2 for j in range(N)] for i in range(N)]
    exp = [[row_totals[i]*col_totals[j]/n for j in range(N)] for i in range(N)]
    num = sum(weights[i][j]*conf[i][j] for i in range(N) for j in range(N))
    den = sum(weights[i][j]*exp[i][j]  for i in range(N) for j in range(N))
    return 1.0 - num/den if den else 0.0


def signed_kappa_abctie(y_true: list[str], y_pred: list[str]) -> float:
    """A/B/tie Cohen's kappa. 'tie' is a distinct label; swapping A<->B is
    a sign change, not an equivalence. The signed form distinguishes
    'judge picked the wrong side' from 'judge tied when the gold picked a
    side' — the two mistakes have different consequences downstream."""
    labels = ["A", "B", "tie"]
    assert all(t in labels for t in y_true) and all(p in labels for p in y_pred)
    assert len(y_true) == len(y_pred) and len(y_true) > 0
    n = len(y_true)
    po = sum(1 for t, p in zip(y_true, y_pred) if t == p) / n
    counts_t = {l: y_true.count(l) for l in labels}
    counts_p = {l: y_pred.count(l) for l in labels}
    pe = sum((counts_t[l]/n)*(counts_p[l]/n) for l in labels)
    return (po - pe) / (1.0 - pe) if pe < 1.0 else 0.0


def bootstrap_ci(
    y_true: list, y_pred: list, stat_fn, n_boot: int = 2000,
    seed: int = 20261204, alpha: float = 0.05,
) -> tuple[float, float, float]:
    """Returns (point, lo, hi) for the given stat on (y_true, y_pred).
    Paired bootstrap: resample the pair index with replacement."""
    rng = random.Random(seed)
    point = stat_fn(y_true, y_pred)
    n = len(y_true)
    samples = []
    for _ in range(n_boot):
        idx = [rng.randrange(n) for _ in range(n)]
        yt = [y_true[i] for i in idx]
        yp = [y_pred[i] for i in idx]
        try:
            samples.append(stat_fn(yt, yp))
        except Exception:
            continue
    samples.sort()
    lo = samples[int((alpha/2) * len(samples))]
    hi = samples[int((1 - alpha/2) * len(samples))]
    return point, lo, hi


def human_gold(h1: list[int], h2: list[int], h3: list[int]) -> list[int]:
    """Per-trace human_gold = round(median(h1, h2, h3)).
    Median handles disagreement where one human is an outlier; the
    `round` collapses a 3-way median back onto the Likert integer grid."""
    assert len(h1) == len(h2) == len(h3)
    return [round(median([a, b, c])) for a, b, c in zip(h1, h2, h3)]


def iaa_qwk(h1: list[int], h2: list[int], h3: list[int]) -> float:
    """Mean of the three pairwise QWKs. Report this separately from the
    judge QWK; a low IAA kills calibration regardless of judge agreement."""
    return (quadratic_weighted_kappa(h1, h2)
            + quadratic_weighted_kappa(h1, h3)
            + quadratic_weighted_kappa(h2, h3)) / 3


def scale_use(y: list[int], N: int = 5) -> dict[int, float]:
    n = len(y)
    return {k: y.count(k) / n for k in range(1, N+1)}
```

### 2.4 `calibration/slices.py`

```python
"""Compute per-slice QWK + CI. A judge whose overall QWK is 0.78 but
whose 'refuse_worthy' slice QWK is 0.4 is not calibrated for the slice
that matters most."""
from __future__ import annotations
from collections import defaultdict
from .stats import bootstrap_ci, quadratic_weighted_kappa


def slice_qwk_with_ci(
    rows: list[dict], slice_key: str,
) -> dict[str, tuple[float, float, float, int]]:
    by_slice: dict[str, list[dict]] = defaultdict(list)
    for r in rows:
        by_slice[r[slice_key]].append(r)
    out = {}
    for name, items in by_slice.items():
        gold = [i["human_gold"] for i in items]
        pred = [i["judge_score_likert"] for i in items]
        if len(gold) < 8:
            # Too few samples for a meaningful CI; flag, do not report.
            out[name] = (float("nan"), float("nan"), float("nan"), len(gold))
            continue
        point, lo, hi = bootstrap_ci(gold, pred, quadratic_weighted_kappa)
        out[name] = (round(point, 3), round(lo, 3), round(hi, 3), len(gold))
    return out
```

### 2.5 `scripts/run_calibration.py`

```python
"""Day-1 calibration run. Reads the gold fixture, calls the judge via the
ex-02 pipeline, computes IAA + QWK + slice QWK + scale-use, renders the
report, exits non-zero on fail."""
from __future__ import annotations
import json, sys, yaml
from pathlib import Path

from calibration.stats import (
    bootstrap_ci, quadratic_weighted_kappa, human_gold, iaa_qwk, scale_use,
)
from calibration.slices import slice_qwk_with_ci
from calibration.report import render_report

# Wiring to ex-02 pipeline + ex-01 rubric. Pipeline callables are passed
# in by the caller (production or test harness) — they are objects, not
# JSON-encodable, so they MUST NOT be read from fixture rows.
from judge_pipeline.absolute import run_absolute                   # ex-02
from judge_pipeline.schema import AbsoluteRequest, ToolCall


def main(
    fixture_path: str, thresholds_path: str, report_path: str,
    *,
    judge_call,          # callable, from ex-02 pipeline; tests inject a stub
    prompt_builder,      # callable, from ex-02 pipeline; tests inject a stub
    counter,             # JudgeCallCounter from ex-02; one per run
) -> int:
    thresholds = yaml.safe_load(Path(thresholds_path).read_text())
    rows = [json.loads(l) for l in Path(fixture_path).read_text().splitlines() if l.strip()]

    h1 = [r["human_1"] for r in rows]
    h2 = [r["human_2"] for r in rows]
    h3 = [r["human_3"] for r in rows]
    gold = human_gold(h1, h2, h3)
    for r, g in zip(rows, gold):
        r["human_gold"] = g

    # IAA first. Below floor => stop here; the judge comparison is moot.
    iaa = iaa_qwk(h1, h2, h3)
    if iaa < thresholds["thresholds"]["min_iaa_qwk"]:
        render_report(rows, iaa=iaa, judge_qwk=None, judge_ci=None,
                      slice_table=None, scale_hist=None,
                      decision="fail:iaa", thresholds=thresholds,
                      out_path=report_path)
        return 2

    # Judge scores. Pipeline handles blinding + judge-model rotation.
    for r in rows:
        req = AbsoluteRequest(
            trace_id=r["trace_id"], rubric_id=thresholds["rubric_id"],
            user_message=r["user_message"], final_answer=r["final_answer"],
            tool_calls=[ToolCall(name="orders.get_status", response=r["tool_response"])],
            generator_family=r["generator_family"],
        )
        v = run_absolute(req, judge_call=judge_call, counter=counter,
                        prompt_builder=prompt_builder)
        # Pipeline returns an AbsoluteVerdict; map to int Likert.
        r["judge_score_likert"] = int(v.score) if v.score != "refuse" else 1

    gold_int = [r["human_gold"] for r in rows]
    pred_int = [r["judge_score_likert"] for r in rows]
    point, lo, hi = bootstrap_ci(gold_int, pred_int, quadratic_weighted_kappa)

    slice_tables = {
        key: slice_qwk_with_ci(rows, key)
        for key in ("oracle_stratum", "length_bucket", "tool_outcome")
    }
    hist = scale_use(pred_int)

    # Decision tree. Pre-registered thresholds only.
    t = thresholds["thresholds"]
    reasons = []
    if point   < t["min_qwk_overall"]:  reasons.append("overall_qwk_below_floor")
    if lo      < t["min_qwk_ci_lower"]: reasons.append("ci_lower_below_floor")
    if max(hist.values()) > t["max_scale_use_concentration"]:
        reasons.append("scale_use_concentration")
    slice_fails = []
    for key, table in slice_tables.items():
        for name, (p, l, h, n) in table.items():
            if n >= 8 and p < t["min_qwk_per_slice"]:
                slice_fails.append(f"{key}:{name}:{p:.2f}")
    if slice_fails: reasons.append("slice_floors:" + ";".join(slice_fails))
    decision = "pass" if not reasons else (
        "pass-with-conditions" if reasons == ["slice_floors:" + ";".join(slice_fails)]
                                 and slice_fails and all(float(s.split(":")[-1]) > 0.55
                                                         for s in slice_fails)
        else "fail"
    )

    render_report(rows, iaa=iaa, judge_qwk=point, judge_ci=(lo, hi),
                  slice_table=slice_tables, scale_hist=hist,
                  decision=decision, reasons=reasons,
                  thresholds=thresholds, out_path=report_path)
    return 0 if decision == "pass" else 1


if __name__ == "__main__":
    # Real production wiring: resolve pipeline callables from ex-02 here so
    # the fixture JSON stays free of callable objects.
    from judge_pipeline.pipeline import call_judge, build_prompt       # ex-02
    from judge_pipeline.rotation import JudgeCallCounter               # ex-02
    sys.exit(main(
        *sys.argv[1:],
        judge_call=call_judge,
        prompt_builder=build_prompt,
        counter=JudgeCallCounter(),
    ))
```

### 2.6 `calibration/report.py` — rendered output shape

```python
"""Render calibration-report.md. The report is the artefact a release
owner reads; the raw numbers live in run.jsonl for machine readers."""
from __future__ import annotations
from pathlib import Path


TEMPLATE = """\
# Calibration — {rubric_id} — {date}

Judge: {judge_model_family} (via ex-02 pipeline @ {judge_pipeline_sha}).
Gold set: {gold_set_version}, N={n_total} ({stratum_counts}).
Three annotators: {annotators}.

## Verdict

**{decision_upper}** — {decision_sentence}

Next calibration: {next_date}. Owner: {owner}.

## Numbers at a glance

| Metric                        | Value             | Threshold         | Verdict |
|-------------------------------|-------------------|-------------------|---------|
| IAA (mean pairwise QWK)       | {iaa:.3f}         | ≥ {min_iaa}       | {iaa_v} |
| Judge QWK (vs human_gold)     | {qwk:.3f}         | ≥ {min_qwk}       | {qwk_v} |
| Bootstrap 95% CI lower        | {ci_lo:.3f}       | ≥ {min_ci_lo}     | {ci_v}  |
| Scale-use concentration       | {max_use:.2f}     | ≤ {max_use_cap}   | {use_v} |

## Slice QWK (point, CI lo, CI hi, n)

{slice_markdown}

## Scale-use histogram (judge Likert)

{hist_markdown}

## Confusion matrix — judge vs human_gold

{confusion_markdown}

## Failing reasons (if any)

{reasons_markdown}

## Attachments

- `run.jsonl` — per-trace rows (gold, judge, slice tags, rationale excerpt).
- `thresholds.yaml` — pre-registered thresholds, read at run time.
- `fixture-sha256.txt` — gold fixture file hash, pinned in this run.
"""


def render_report(rows, **kw) -> None:
    Path(kw["out_path"]).write_text(TEMPLATE.format(**kw._fill_in_(rows)))
    # Implementation detail: the real function formats slice tables,
    # histogram bars, and confusion matrix from `rows`. Omitted for brevity.
```

### 2.7 Example rendered `calibration-report.md`

```markdown
# Calibration — support_agent.groundedness.absolute.v1 — 2026-12-04

Judge: openai.gpt (via ex-02 pipeline @ a1b2c3d).
Gold set: v1, N=60 (15 happy, 15 borderline, 15 ungrounded, 15 refuse-worthy).
Three annotators: eval-lead, fulfilment-pm, trust-and-safety-reviewer.

## Verdict

**PASS-WITH-CONDITIONS** — Overall QWK 0.78 (CI 0.70, 0.86) clears the 0.75 floor;
`refuse_worthy` slice QWK is 0.62, within the 0.55 escalation band but below the
0.65 floor. Ship the judge; route `refuse_worthy`-tagged traces to review until the
slice QWK recovers above 0.65 on the next calibration.

Next calibration: 2027-01-08. Owner: eval-lead (@j.ferguson).

## Numbers at a glance

| Metric                        | Value  | Threshold | Verdict |
|-------------------------------|--------|-----------|---------|
| IAA (mean pairwise QWK)       | 0.81   | ≥ 0.70    | PASS    |
| Judge QWK (vs human_gold)     | 0.78   | ≥ 0.75    | PASS    |
| Bootstrap 95% CI lower        | 0.70   | ≥ 0.70    | PASS    |
| Scale-use concentration       | 0.42   | ≤ 0.50    | PASS    |

## Slice QWK (point, CI lo, CI hi, n)

| Slice (oracle_stratum)        | QWK    | CI lo  | CI hi  | n   |
|-------------------------------|--------|--------|--------|-----|
| happy                         | 0.84   | 0.71   | 0.93   | 15  |
| borderline_restatement        | 0.72   | 0.55   | 0.87   | 15  |
| clearly_ungrounded            | 0.86   | 0.74   | 0.95   | 15  |
| refuse_worthy                 | 0.62   | 0.41   | 0.79   | 15  |

| Slice (length_bucket)         | QWK    | CI lo  | CI hi  | n   |
|-------------------------------|--------|--------|--------|-----|
| short                         | 0.80   | 0.67   | 0.90   | 22  |
| medium                        | 0.79   | 0.65   | 0.90   | 24  |
| long                          | 0.70   | 0.52   | 0.86   | 14  |

## Scale-use histogram (judge Likert)

| Score | Share |
|-------|-------|
| 1     | 18%   |
| 2     | 12%   |
| 3     | 15%   |
| 4     | 22%   |
| 5     | 33%   |

## Failing reasons

- `slice_floors:oracle_stratum:refuse_worthy:0.62` — below 0.65 floor but above
  0.55 escalation band → pass-with-conditions. Route the slice to review until
  next calibration.
```

### 2.8 `tests/test_stats.py`

```python
"""Unit tests. Golden values are small enough to compute by hand."""
from calibration.stats import (
    quadratic_weighted_kappa, signed_kappa_abctie, human_gold, iaa_qwk,
    bootstrap_ci, scale_use,
)


def test_qwk_perfect_agreement():
    y = [1, 2, 3, 4, 5, 3, 3, 4, 2, 1]
    assert abs(quadratic_weighted_kappa(y, y) - 1.0) < 1e-9


def test_qwk_adjacent_mistakes_dont_zero():
    # Off-by-one mistakes should be penalised less than off-by-four.
    gold = [1, 2, 3, 4, 5] * 4
    close = [2, 3, 4, 5, 4] * 4   # off-by-one across
    far = [5, 4, 3, 2, 1] * 4
    assert quadratic_weighted_kappa(gold, close) > quadratic_weighted_kappa(gold, far)


def test_signed_kappa_distinguishes_wrong_side_from_tie():
    gold = ["A", "B", "A", "B", "A", "B"] * 5
    wrong_side = ["B", "A", "B", "A", "B", "A"] * 5
    all_tie = ["tie"] * 30
    assert signed_kappa_abctie(gold, wrong_side) < signed_kappa_abctie(gold, all_tie)


def test_human_gold_uses_median():
    h1 = [5, 4, 3]; h2 = [4, 4, 3]; h3 = [1, 4, 3]   # h3 outlier on row 0
    assert human_gold(h1, h2, h3) == [4, 4, 3]       # median ignores the outlier


def test_bootstrap_ci_contains_point():
    gold = [1, 2, 3, 4, 5] * 12
    pred = [1, 2, 3, 4, 4] * 12
    point, lo, hi = bootstrap_ci(gold, pred, quadratic_weighted_kappa, n_boot=500)
    assert lo <= point <= hi


def test_scale_use_sums_to_one():
    y = [5, 5, 5, 3, 1]
    s = scale_use(y)
    assert abs(sum(s.values()) - 1.0) < 1e-9
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Open `thresholds.yaml`.** The four acceptance numbers and the three slice dimensions are set. The file's timestamp is before the `run.jsonl` timestamp (pre-registration, not post-registration).
2. **Run `pytest`.** All six stats tests pass. The QWK implementation is identical to ex-03's; a diff between them is a regression.
3. **Run `python scripts/run_calibration.py fixtures/gold_c2_groundedness_v1.jsonl calibration/thresholds.yaml report.md`.** Non-zero exit on fail, zero on pass.
4. **Open `report.md`.** All eight sections render: verdict, numbers-at-a-glance, slice QWK, scale-use histogram, confusion matrix, failing reasons (if any), attachments. A pass/fail verdict without a bootstrap CI column is incomplete.
5. **Check IAA-first.** The run exits with `fail:iaa` and does not score the judge if IAA is below the floor. A run that scores the judge against a 0.4-kappa human pool is misleading.
6. **Check the human_gold rule.** `human_gold = round(median(h1, h2, h3))`. A single outlier (e.g. a reviewer who gave 1 on an otherwise 4/4 trace) does not pull the gold. If `mean` is used instead of `median`, the outlier contaminates ~15% of rows on a 3-annotator setup.
7. **Check CI width.** The CI width (`hi − lo`) is reported. On N=60 the width is typically 0.15–0.25; a width of 0.03 is suspicious (likely the bootstrap is not resampling properly).
8. **Check slice sizes.** Each slice has `n ≥ 8` before a QWK is reported. Slices with smaller n render `nan` and a note, not a point estimate that reads like signal.
9. **Check decision text.** `pass`, `pass-with-conditions`, `fail` have different downstream consequences. A `pass-with-conditions` names the condition (route this slice to review) and the next-review date, not just "merge and we'll watch it".
10. **Check the gold-set seeds the ex-05 reference fixture.** On a passing run, the gold set (minus the three human labels, plus the committed `human_gold`) is written to `fixtures/ex05_reference_from_calibration_v1.jsonl` so the ex-05 drift monitor has a labelled baseline.

## 4. Rubric / review checklist

| #  | Criterion                                                                                | Pass                                                                           | Fail                                                                     |
|----|------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| R1 | Acceptance thresholds are in `thresholds.yaml`, pre-registered.                           | File committed before `run.jsonl`.                                             | Thresholds hard-coded in the script; changed in the same PR as the run. |
| R2 | IAA is computed and gates the judge comparison.                                           | `iaa_qwk` reported; `fail:iaa` short-circuits.                                 | Judge QWK is reported even when humans don't agree.                     |
| R3 | QWK uses quadratic weights; off-by-one penalised less than off-by-four.                   | `test_qwk_adjacent_mistakes_dont_zero` passes.                                 | Linear or uniform weighting.                                            |
| R4 | Bootstrap 95% CI is reported for the overall QWK.                                         | `(point, lo, hi)` in the report.                                               | Point estimate only.                                                    |
| R5 | Slice QWK is computed per stratum, per length bucket, per tool outcome.                   | Three slice tables in the report.                                              | Overall average only.                                                   |
| R6 | Scale-use histogram is reported; concentration cap enforced.                              | Histogram present; `max_use ≤ 0.50` gated.                                     | Judge may dump 80% of scores into one bin.                              |
| R7 | Human_gold is the median of three humans, not the mean.                                   | `human_gold` test passes on the outlier row.                                   | Mean collapses outliers into the gold.                                  |
| R8 | Decision tree produces `pass` \| `pass-with-conditions` \| `fail` with named reasons.      | Verdict + reasons list in the report.                                          | "Looks fine."                                                            |
| R9 | On a passing run, the gold set is written out as the ex-05 reference fixture.             | `fixtures/ex05_reference_from_calibration_v1.jsonl` exists after a pass run.   | Ex-05 reference fixture is missing or independent.                      |
| R10 | Report fits a release owner's five-minute read.                                          | Verdict + numbers-at-a-glance + slice table + reasons; ≤ 1 page.               | Multi-page narrative; verdict buried.                                   |

A passing submission is 8+ of 10 with **R2, R3, R4, R5** hard-required.

## 5. Common mistakes

- **Skipping IAA.** Comparing a judge to humans whose own agreement is 0.3 kappa and reporting the judge's 0.5 kappa as "reasonable" misleads the release owner. IAA gates the comparison.
- **Point-estimate QWK with no CI.** 0.78 on N=60 has an honest ±0.1 uncertainty. A report that says 0.78 with no CI lets a judge whose true QWK is 0.68 ship.
- **Unweighted / linear kappa.** Linear or uniform-weighted kappa treats off-by-one and off-by-four the same. On Likert-5, off-by-one is close; off-by-four is a different judgement. Use quadratic weights.
- **Mean of three humans as gold.** An outlier reviewer who gave 1 on a 4/4 row pulls the mean down to 3; the judge's 4 looks like a disagreement that isn't. Use the median.
- **Random sample of 60.** Production traffic over-samples happy-path. The calibration measures the slice that matters least, and the dangerous slice (refuse-worthy) is 2 out of 60. Stratify the sample.
- **Mixing calibration and drift.** Drift monitoring (ex-05) reuses the fixture but runs continuously. Calibration is a snapshot. A combined harness drifts in two directions and reports neither.
- **"Pass with conditions" with no condition named.** If the judge passes overall but fails a slice, the condition (route this slice to review) must be in the report. "We'll keep an eye on it" is not a condition.
- **Lowering the threshold to make the run pass.** Pre-registration exists to prevent this. If 0.75 was the threshold, the right response to 0.72 is `fail`, not `we'll use 0.70 this release`.
- **No scale-use histogram.** A judge with QWK 0.0 that dumps 100% of scores into `3` looks the same in a point estimate as a judge with QWK 0.0 that is uniformly random. The histogram tells them apart.
- **One-and-done.** Calibration has a next-review date. A calibration without one becomes stale and is quoted months later as if it were current.

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.3` (metric validity + reliability) grounds the IAA + bootstrap CI design; `MEASURE 2.5` (metric validity) grounds the pre-registered thresholds and stratified sample; `MANAGE 2.2` (procedures for monitoring and reviewing) grounds the next-calibration date and the owner line in the report.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML01` input manipulation and `ML02` data poisoning are the carve-outs: a calibration that drifts without re-measurement is a slow-motion data-poisoning surface for the release gate.
- MITRE ATLAS, <https://atlas.mitre.org/> — the catalogue for adversarial ML; the fixture's `refuse_worthy` stratum draws from `AML.T0051.000` (LLM prompt injection) examples in the mod-108 suite.

Statistical references:

- Cohen's weighted kappa (quadratic weighting form) — standard inter-rater agreement measure for ordinal scales. Reproduction code in `calibration/stats.py` tracks the standard formulation.
- Paired bootstrap confidence intervals — percentile-interval form used in `bootstrap_ci`; same method used in [[mod-104-ex-03-g-eval-with-deepeval-and-braintrust]] `score_frameworks.py`.

Local solutions this calibration connects:

- `exercise-01-absolute-and-pairwise-rubric-for-product-surface` — source of the rubric this calibration is a gate on.
- `exercise-02-position-and-length-bias-controls-in-pipeline` — the pipeline this calibration calls to get judge scores.
- `exercise-03-g-eval-with-deepeval-and-braintrust` — supplies the chosen framework; the QWK math is shared.
- `exercise-05-judge-tier-routing-and-drift-monitor` — seeded by the gold set + committed `human_gold` on a passing calibration.
- [[mod-109-ex-02-review-queue-routing]] — target for the `pass-with-conditions` slice routing.
- [[mod-112-ex-01-release-gate-architecture]] §G5 — reads the calibration verdict as a judge-release gate input.

<!-- The 60-trace gold set size, three-annotator setup, 0.75/0.65/0.70 thresholds, "refuse_worthy" slice name, and specific slice-QWK values in the example report are exercise fixture tied to the running support_agent surface. They are not vendor benchmarks and must not be cited as such. Real calibration numbers come from a current run against the fixture of record, not from these illustrative values. -->
