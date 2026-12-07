# exercise-05 — Judge-Tier Routing and Drift Monitor — Solution

> Reference solution for `lessons/mod-104-llm-as-judge-in-product/exercises/exercise-05-judge-tier-routing-and-drift-monitor.md`.
> This is a **design + implementation** exercise and the capstone of mod-104. The deliverable is (a) a tier-routing policy for the C2 groundedness judge from [[mod-104-ex-01-absolute-and-pairwise-rubric-for-product-surface]], running through the pipeline from [[mod-104-ex-02-position-and-length-bias-controls-in-pipeline]] and the framework chosen in [[mod-104-ex-03-g-eval-with-deepeval-and-braintrust]], calibrated by [[mod-104-ex-04-quick-human-gold-calibration]]; and (b) a drift monitor that reads three independent signals and raises a correctly-typed alert with an on-call playbook. All tier names, PSI thresholds, cost figures, and alert routing are **exercise fixture**, not vendor benchmarks.

## 1. Solution overview

The three questions this exercise answers:

- **Which judge runs on which trace?** A cheap-everywhere / premium-on-borderline / human-on-safety tier ladder, routed by trace risk and judge confidence. Running the premium judge on every trace is wasteful; running the cheap judge on every trace misses the borderline cases where judges matter most.
- **Is the running judge still the judge you calibrated?** Judges drift. Model updates, prompt rot, and traffic-mix shift all produce the same end state: yesterday's `score=4` means something subtly different today. The monitor has to tell you *which* of those three is happening.
- **What does on-call do when the alert fires?** A drift alert without a playbook is a page at 2am with no action. Every alert type maps to a defined response.

Five design choices anchor the solution:

1. **Three tiers, routed by risk tag + judge confidence + prior-tier verdict.** `T0` (cheap, OSS/small model) runs on all sampled traffic; `T1` (premium, calibrated judge from ex-04) runs on T0's low-confidence + high-risk + safety-flagged traces; `T2` (human review via mod-109) catches T1 refuses, position-sensitive pairs, and safety blast-L criteria regardless of T1 verdict. The routing policy is a pre-registered table, not a model.
2. **Three drift signals, measured separately.** (i) **Scale-use drift** — PSI between the judge's current score distribution on the reference fixture vs the calibration-day distribution. (ii) **Agreement drift** — rolling QWK against the labelled reference fixture, EWMA'd. (iii) **Traffic-mix drift** — PSI on the production trace *features* (length bucket, tool outcome, oracle stratum when known). An alert that confuses the three leads to the wrong fix.
3. **Fixed reference fixture, re-scored every day.** The ex-04 gold set (60 traces with committed `human_gold`) is scored by the live judge daily. The rolling QWK and the scale-use PSI are computed on the daily rescore vs the calibration-day baseline. This does *not* consume production traffic.
4. **Alert severity maps to the tier the alert came from.** A T0 drift is a cost signal; a T1 drift is a product-risk signal; a T2 (human IAA) drift is a ground-truth signal. Each routes to a different owner with a different response-time SLO.
5. **Decisions the monitor cannot make.** The monitor raises alerts. It does not auto-promote traces, auto-switch judges, or auto-recalibrate. Those are human-in-the-loop decisions documented in the playbook. The cost of a false-positive auto-switch is higher than one page.

```
     production trace stream
              │
              ▼
      ┌──────────────┐    sample rate from mod-102-ex-05 policy
      │ sampler       │
      └──────┬───────┘
             │
             ▼
     risk + feature tagger                  ex-01 risk taxonomy (L/R/A),
             │                              ex-02 length bucket, tool outcome
             ▼
   ╭──────── router ─────────╮
   │  T0: cheap judge         │
   │  T1: premium judge       │
   │  T2: human (mod-109)     │
   ╰────────┬────────────────╯
            │
      per-tier verdicts  ─────►  release gate (mod-112-ex-01)
            │
            ▼
   ┌────────────────────────┐
   │ drift monitor           │
   │   scale-use PSI         │
   │   rolling QWK           │
   │   traffic-mix PSI       │
   └────────┬───────────────┘
            ▼
     typed alerts → on-call playbook
```

## 2. Worked implementation

### 2.1 Package layout

```
mod-104-ex-05/
├── pyproject.toml
├── README.md
├── routing/
│   ├── __init__.py
│   ├── policy.yaml              # pre-registered routing table
│   ├── router.py                # evaluate policy per trace
│   └── tier_adapters.py         # T0, T1 wrappers around ex-03 judges
├── drift/
│   ├── __init__.py
│   ├── signals.py               # PSI, rolling QWK (EWMA)
│   ├── baseline.py              # loads calibration-day baseline
│   ├── monitor.py               # daily job: compute signals, raise alerts
│   ├── playbook.md              # on-call responses by alert type
│   └── alert_schema.py          # typed alert payload
├── fixtures/
│   ├── reference_c2_v1.jsonl    # from ex-04, 60 traces + human_gold
│   └── baseline_distribution.json  # scale-use histogram @ calibration day
└── tests/
    ├── test_psi.py
    ├── test_rolling_qwk.py
    ├── test_router.py
    └── test_playbook_roundtrip.py
```

### 2.2 `routing/policy.yaml`

```yaml
# Pre-registered routing table. Every production trace resolves to exactly
# one terminal tier via a deterministic walk through the rules below.
# A rule change must be a PR with eval-lead sign-off; do not hot-patch.

criterion_id:      C2
surface:           support_agent
policy_version:    v1
sha_pinned:        pending_at_run_time

# Tier cost shape is a proxy, not a vendor price. Numbers below are
# exercise fixture; replace with current vendor rates before release.
tiers:
  T0:
    name:           cheap_judge
    framework:      deepeval
    judge_model:    gpt-4o-mini
    judge_family:   openai.gpt
    cost_proxy_1k:  1    # relative cost unit per 1k traces
    latency_p95_ms: 2500
  T1:
    name:           premium_judge
    framework:      deepeval             # from ex-03 bake-off
    judge_model:    gpt-4o
    judge_family:   openai.gpt
    cost_proxy_1k:  12
    latency_p95_ms: 6000
  T2:
    name:           human_review
    queue:          ai-eval-review/support_qa     # mod-109-ex-02
    cost_proxy_1k:  2500
    latency_p95_ms: 7200000   # 2h SLO; monitored separately

# Rules evaluated top-to-bottom; first match wins. The last rule is a
# default; a trace cannot fall through.
rules:
  - name:       safety_blast_L_always_human
    match:      { risk_tag: L }              # from ex-01 blast radius
    terminal:   T2
    reason:     safety criteria never ride on a judge

  - name:       position_sensitive_pairwise
    match:      { pairwise_position_sensitive: true }   # from ex-02
    terminal:   T2
    reason:     pairwise disagreement across swap routes to human

  - name:       t0_runs_first
    match:      { prior_absent: true }         # only before any tier has scored
    terminal:   T0
    reason:     every sampled trace sees the cheap judge on first touch

  - name:       t0_low_conf_escalate_to_t1
    match:      { prior: T0, confidence: low }
    terminal:   T1
    reason:     cheap judge unsure; premium judge adjudicates

  - name:       t0_high_risk_escalate_to_t1
    match:      { prior: T0, risk_tag: R }
    terminal:   T1
    reason:     refund-sized blast radius gets the premium judge even on high confidence

  - name:       t0_borderline_score_escalate
    match:      { prior: T0, score_01_in: [0.4, 0.6] }
    terminal:   T1
    reason:     mid-scale scores are where judge disagreement concentrates

  - name:       t1_refuse_or_low_conf_to_human
    match:      { prior: T1, verdict_in: [refuse], or_confidence: low }
    terminal:   T2
    reason:     premium judge gave up; humans adjudicate

  - name:       t1_commits_otherwise
    match:      { prior: T1, always: true }
    terminal:   T1
    reason:     terminal; premium verdict stands

  - name:       t0_commits_otherwise
    match:      { prior: T0, always: true }
    terminal:   T0
    reason:     terminal; cheap verdict stands
```

### 2.3 `routing/router.py`

```python
"""Deterministic policy walker. No model, no heuristic — the YAML is the
policy, and the router is its interpreter."""
from __future__ import annotations
from typing import Literal
import yaml
from pathlib import Path


Tier = Literal["T0", "T1", "T2"]


def _match(rule_match: dict, ctx: dict) -> bool:
    # `verdict_in` and `or_confidence` express an OR: the rule matches if
    # the verdict is in the set, OR the confidence equals the value. They
    # MUST be evaluated together — evaluating `verdict_in` first and
    # short-circuiting on it would miss the "low confidence but non-refuse
    # verdict" branch the policy exists to catch.
    verdict_in = rule_match.get("verdict_in")
    or_confidence = rule_match.get("or_confidence")
    for key, value in rule_match.items():
        if key == "always" or key in ("verdict_in", "or_confidence"):
            continue
        if key == "prior_absent":
            # Explicit flag for first-touch routing. Using `{prior: null}`
            # here would compile to a Python `None`-equality check, which
            # is correct today but reads as "prior is unconstrained" to a
            # future policy editor — leaking the T0 rule into every
            # subsequent decision. The boolean names the invariant.
            if bool(value) != (ctx.get("prior") is None):
                return False
            continue
        if key == "score_01_in":
            lo, hi = value
            v = ctx.get("score_01")
            if v is None or not (lo <= v < hi):
                return False
        else:
            if ctx.get(key) != value:
                return False
    if verdict_in is None and or_confidence is None:
        return True
    verdict_match = verdict_in is not None and ctx.get("verdict") in verdict_in
    conf_match = or_confidence is not None and ctx.get("confidence") == or_confidence
    if verdict_in is not None and or_confidence is not None:
        return verdict_match or conf_match
    return verdict_match if verdict_in is not None else conf_match


class Router:
    def __init__(self, policy_path: str | Path) -> None:
        self.policy = yaml.safe_load(Path(policy_path).read_text())
        self.rules = self.policy["rules"]

    def route(self, ctx: dict) -> tuple[Tier, str]:
        """ctx is the current trace state; `prior` is the tier just scored,
        or absent if this is a first routing decision."""
        for rule in self.rules:
            if _match(rule["match"], ctx):
                return rule["terminal"], rule["name"]
        raise RuntimeError("router: fell through all rules (policy defect)")
```

### 2.4 `drift/signals.py`

```python
"""Three independent drift signals.

PSI (Population Stability Index) measures distribution shift between two
discretised distributions. The standard breakpoints:
    PSI < 0.10 : no significant shift
    0.10-0.25 : moderate shift (warn)
    PSI >= 0.25: major shift (alert)

EWMA on the rolling QWK gives a smoothed agreement metric with a short
memory, so a single bad day does not fire while a sustained drop does."""
from __future__ import annotations
from collections import Counter
from math import log
from typing import Iterable


def psi(reference: dict, current: dict, floor: float = 1e-6) -> float:
    """PSI for two categorical distributions keyed on the same labels.
    Both inputs map label -> share in [0, 1]. Shares smaller than `floor`
    are floored to avoid log(0). Keys are coerced to strings before the
    merge: a baseline round-tripped through JSON has string keys (`"1"`)
    while `hist_from_ints()` emits ints, and treating those as disjoint
    categorical universes fires a ~24-nat major-drift page even when the
    two distributions are identical."""
    reference = {str(k): v for k, v in reference.items()}
    current = {str(k): v for k, v in current.items()}
    keys = set(reference) | set(current)
    out = 0.0
    for k in keys:
        r = max(reference.get(k, 0.0), floor)
        c = max(current.get(k, 0.0), floor)
        out += (c - r) * log(c / r)
    return out


def hist_from_ints(values: Iterable[int], bins: Iterable[int]) -> dict[int, float]:
    n = 0
    c: Counter[int] = Counter()
    for v in values:
        c[v] += 1
        n += 1
    return {b: c.get(b, 0) / n if n else 0.0 for b in bins}


def ewma_qwk(series: list[float], alpha: float = 0.3) -> float:
    """EWMA of a rolling QWK time series. alpha=0.3 ≈ 7-day half-life for
    a daily series."""
    if not series:
        return 0.0
    s = series[0]
    for v in series[1:]:
        s = alpha * v + (1 - alpha) * s
    return s
```

### 2.5 `drift/alert_schema.py`

```python
"""Typed alerts. Every alert names its signal, its severity, its owner,
and the one line of the playbook that applies."""
from __future__ import annotations
from typing import Literal
from pydantic import BaseModel, Field


AlertType = Literal[
    "scale_use_drift",
    "agreement_drift",
    "traffic_mix_drift",
    "router_health",            # e.g. T0 escalation rate > budget
    "tier_cost_overrun",
]


class DriftAlert(BaseModel):
    alert_type:     AlertType
    severity:       Literal["warn", "page"]
    tier:           Literal["T0", "T1", "T2", "router"]
    signal_name:    str
    signal_value:   float
    threshold:      float
    reference:      str                         # calibration-day sha or ref fixture
    owner:          str
    playbook_link:  str
    extra:          dict = Field(default_factory=dict)
```

### 2.6 `drift/monitor.py`

```python
"""Daily monitor job. Reads the calibration baseline, rescores the
reference fixture through the live tier router, computes the three signals,
emits typed alerts."""
from __future__ import annotations
import json
from pathlib import Path

from .signals import psi, hist_from_ints, ewma_qwk
from .alert_schema import DriftAlert

LIKERT_BINS = [1, 2, 3, 4, 5]


def run_daily(
    reference_fixture_path: str,
    baseline_path: str,
    judge_rescore_fn,                              # callable(row) -> score_likert
    rolling_qwk_history: list[float],
    production_feature_shares: dict[str, float],
    policy_sha: str,
) -> list[DriftAlert]:
    baseline = json.loads(Path(baseline_path).read_text())
    # JSON round-trips int keys into strings; coerce the histogram bins
    # back to ints so psi() compares matching keys instead of treating the
    # baseline and live distributions as disjoint categorical universes.
    baseline["scale_use_hist"] = {
        int(k): v for k, v in baseline["scale_use_hist"].items()
    }
    rows = [json.loads(l) for l in Path(reference_fixture_path).read_text().splitlines() if l.strip()]
    live_scores = [judge_rescore_fn(r) for r in rows]
    live_hist = hist_from_ints(live_scores, LIKERT_BINS)

    alerts: list[DriftAlert] = []

    # Signal 1: scale-use drift.
    su_psi = psi(baseline["scale_use_hist"], live_hist)
    if su_psi >= 0.25:
        alerts.append(DriftAlert(
            alert_type="scale_use_drift", severity="page", tier="T1",
            signal_name="scale_use_psi", signal_value=round(su_psi, 3),
            threshold=0.25, reference=baseline["calibration_sha"],
            owner="eval-lead", playbook_link="playbook.md#scale-use-drift",
            extra={"baseline_hist": baseline["scale_use_hist"], "live_hist": live_hist},
        ))
    elif su_psi >= 0.10:
        alerts.append(DriftAlert(
            alert_type="scale_use_drift", severity="warn", tier="T1",
            signal_name="scale_use_psi", signal_value=round(su_psi, 3),
            threshold=0.10, reference=baseline["calibration_sha"],
            owner="eval-lead", playbook_link="playbook.md#scale-use-drift",
        ))

    # Signal 2: agreement drift (EWMA QWK over 14 days).
    ewma = ewma_qwk(rolling_qwk_history[-14:])
    calibrated_qwk = baseline["qwk_overall"]
    delta = ewma - calibrated_qwk
    if delta <= -0.07:
        alerts.append(DriftAlert(
            alert_type="agreement_drift", severity="page", tier="T1",
            signal_name="ewma_qwk_delta", signal_value=round(delta, 3),
            threshold=-0.07, reference=baseline["calibration_sha"],
            owner="eval-lead", playbook_link="playbook.md#agreement-drift",
        ))
    elif delta <= -0.03:
        alerts.append(DriftAlert(
            alert_type="agreement_drift", severity="warn", tier="T1",
            signal_name="ewma_qwk_delta", signal_value=round(delta, 3),
            threshold=-0.03, reference=baseline["calibration_sha"],
            owner="eval-lead", playbook_link="playbook.md#agreement-drift",
        ))

    # Signal 3: traffic-mix drift (independent of judge; informs whether
    # the above two drifts are artefacts of changing input distribution).
    tm_psi = psi(baseline["feature_shares"], production_feature_shares)
    if tm_psi >= 0.25:
        alerts.append(DriftAlert(
            alert_type="traffic_mix_drift", severity="warn", tier="router",
            signal_name="feature_psi", signal_value=round(tm_psi, 3),
            threshold=0.25, reference=baseline["calibration_sha"],
            owner="product-eng", playbook_link="playbook.md#traffic-mix-drift",
        ))

    return alerts
```

### 2.7 `drift/playbook.md`

```markdown
# Judge drift playbook — support_agent C2

## Triage order (regardless of alert type)

1. **Pin the facts.** Capture: live scale-use histogram, rolling QWK series
   (14 days), calibration-day baseline, feature-share PSI, router policy sha.
2. **Rule out the trivial.** Was the judge model version bumped by the vendor?
   Did the pipeline ex-02 sha change? Did the rubric ex-01 sha change? If yes,
   the drift is explained; no page-worthy action needed, but recalibration
   (ex-04) is scheduled.
3. **Look at traffic-mix PSI first.** If it is ≥ 0.25, the drift signal from
   the other two is mostly input-distribution shift, not judge shift.
   Scale-use and agreement alerts here are secondary.

## Scale-use drift (PSI ≥ 0.10)

| Severity | Response                                                            | Owner           | SLO         |
|----------|---------------------------------------------------------------------|-----------------|-------------|
| warn     | File ticket, add to weekly eval sync. No release gate impact.       | eval-lead       | 3 business days |
| page     | Block the next release of the T1 judge (not the product). Open an incident. Recalibrate (ex-04) within 7 days. | eval-lead on-call | 4h ack |

Common causes:
- Vendor silently bumped judge model (gpt-4o → gpt-4o-2026-10). Check the
  vendor's model-lifecycle changelog; pin the judge model version.
- Prompt template was edited in a different PR; the ex-01 rubric sha moved.
- Judge framework (ex-03) was upgraded past a minor; score mapping changed.

Non-causes to rule out before paging:
- One bad day; EWMA (not raw) is the input to severity.
- 1-day traffic-mix shift (sale weekend, incident, release). Check SRE calendar.

## Agreement drift (EWMA QWK − calibrated QWK ≤ −0.03)

| Severity | Response                                                            | Owner           | SLO         |
|----------|---------------------------------------------------------------------|-----------------|-------------|
| warn     | Hold current gate posture; file re-calibration ticket.               | eval-lead       | 5 business days |
| page     | Switch gate to pass-with-conditions on this criterion (route refuse-worthy to human); recalibrate within 3 days. If recalibration shows judge failure, open a judge-migration RFC. | eval-lead on-call | 4h ack |

## Traffic-mix drift (feature PSI ≥ 0.25)

| Severity | Response                                                            | Owner           | SLO         |
|----------|---------------------------------------------------------------------|-----------------|-------------|
| warn     | Investigate the shift: new surface rolled out? A/B traffic reshaped? | product-eng     | 5 business days |

Traffic-mix drift is rarely a judge problem; it is almost always a product
or data-pipeline event. The alert exists so judge drift signals are not
misdiagnosed as judge problems when they are input-distribution problems.

## Router health (T0 escalation rate out of budget)

| Severity | Response                                                            | Owner           | SLO         |
|----------|---------------------------------------------------------------------|-----------------|-------------|
| warn     | T0→T1 escalation rate exceeds the quarterly budget by >20% for 3 consecutive days. Review router policy rule firing counts; if `t0_low_conf_escalate_to_t1` dominates, the T0 judge has lost calibration. | eval-lead + sre | 5 business days |

## What the monitor NEVER does

- Auto-switch judges, auto-promote traces, auto-recalibrate, or auto-edit
  the router policy. Each is a human-in-the-loop decision.
- Fire on a single day's signal. EWMA + reference-fixture baselines are
  the inputs; single-day spikes are logged, not paged.
- Page a product on-call when the signal is in the eval-lead's lane. The
  alert `owner` field is enforced on the alert sink.
```

### 2.8 `tests/test_psi.py`

```python
from drift.signals import psi, hist_from_ints


def test_psi_zero_on_identical():
    d = {1: 0.1, 2: 0.2, 3: 0.3, 4: 0.3, 5: 0.1}
    assert psi(d, d) < 1e-9


def test_psi_increases_with_shift():
    a = {1: 0.20, 2: 0.20, 3: 0.20, 4: 0.20, 5: 0.20}
    b = {1: 0.05, 2: 0.10, 3: 0.20, 4: 0.30, 5: 0.35}
    c = {1: 0.01, 2: 0.05, 3: 0.10, 4: 0.34, 5: 0.50}
    assert psi(a, b) > 0
    assert psi(a, c) > psi(a, b)


def test_psi_symmetry_within_floor():
    # The classical PSI is symmetric by construction (sum of (c-r)*log(c/r)
    # over the same key set); confirm numerically.
    a = {1: 0.2, 2: 0.3, 3: 0.5}
    b = {1: 0.4, 2: 0.3, 3: 0.3}
    assert abs(psi(a, b) - psi(b, a)) < 1e-9


def test_hist_from_ints_is_share():
    h = hist_from_ints([1, 1, 1, 1, 5], [1, 2, 3, 4, 5])
    assert abs(sum(h.values()) - 1.0) < 1e-9
    assert h[1] == 0.8
    assert h[5] == 0.2
```

### 2.9 `tests/test_router.py`

```python
"""Golden tests for the router policy. Every row in the test table
corresponds to one trace state → one terminal tier + rule name."""
from routing.router import Router


R = Router("routing/policy.yaml")


def test_safety_always_human():
    tier, rule = R.route({"risk_tag": "L"})
    assert tier == "T2"
    assert rule == "safety_blast_L_always_human"


def test_position_sensitive_to_human():
    tier, rule = R.route({"pairwise_position_sensitive": True})
    assert tier == "T2"
    assert rule == "position_sensitive_pairwise"


def test_first_touch_is_t0():
    tier, rule = R.route({"risk_tag": "A"})
    assert tier == "T0"
    assert rule == "t0_runs_first"


def test_low_conf_t0_escalates_to_t1():
    tier, rule = R.route({"prior": "T0", "confidence": "low", "risk_tag": "A"})
    assert tier == "T1"
    assert rule == "t0_low_conf_escalate_to_t1"


def test_t0_high_risk_escalates_even_on_high_conf():
    tier, rule = R.route({"prior": "T0", "confidence": "high", "risk_tag": "R"})
    assert tier == "T1"
    assert rule == "t0_high_risk_escalate_to_t1"


def test_t1_refuse_goes_to_human():
    tier, rule = R.route({"prior": "T1", "verdict": "refuse"})
    assert tier == "T2"
    assert rule == "t1_refuse_or_low_conf_to_human"


def test_t1_low_conf_non_refuse_also_goes_to_human():
    # Guard against the earlier short-circuit bug where a low-confidence
    # non-refuse T1 verdict silently committed at T1.
    tier, rule = R.route({"prior": "T1", "verdict": "A", "confidence": "low"})
    assert tier == "T2"
    assert rule == "t1_refuse_or_low_conf_to_human"


def test_t0_low_conf_non_safety_escalates_to_t1():
    # Guard against the earlier unconditional-T0 rule that short-circuited
    # every subsequent routing decision at T0.
    tier, rule = R.route({"prior": "T0", "confidence": "low", "risk_tag": "A"})
    assert tier == "T1"
    assert rule == "t0_low_conf_escalate_to_t1"
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Open `routing/policy.yaml`.** Three tiers are named with cost + latency fields. Rules evaluate top-to-bottom; the last two rules are catch-alls so no trace falls through. Safety blast-L routes to T2 unconditionally. Position-sensitive routes to T2 unconditionally.
2. **Run `pytest`.** All PSI, EWMA, router, and playbook tests pass. Router golden tests cover (L→T2), (position-sensitive→T2), (first-touch→T0), (low-conf T0→T1), (high-risk T0→T1 even on high conf), (T1 refuse→T2).
3. **Run `python drift/monitor.py`.** Monitor loads the baseline, rescores the reference fixture, computes three signals, emits the typed alerts list. On the committed fixture + baseline, the expected state is "no alerts" (drift PSI ≈ 0, EWMA QWK ≈ calibration-day QWK).
4. **Synthetic drift test.** Inject a judge-rescore stub that always returns `4`. Re-run the monitor; expect `scale_use_drift` severity=`page` (PSI ≫ 0.25) and no `traffic_mix_drift` alert. This is the integration check that the three signals are independent.
5. **Trace a page through the playbook.** Pick `agreement_drift:page`; the playbook names the response (switch to pass-with-conditions, recalibrate within 3 days), the owner (eval-lead on-call), and the SLO (4h ack). A page with no response row in the playbook is a reject.
6. **Check the alert `owner` field is not `oncall`.** It is `eval-lead`, `eval-lead on-call`, `product-eng`, or `sre`. A generic owner routes to an inbox nobody owns.
7. **Check the T0 → T1 → T2 escalation path.** A low-confidence T0 verdict on a blast-R trace should escalate to T1; a T1 refuse should escalate to T2. If the router short-circuits either hop, a non-safety trace can terminate at T0 with low confidence, which is the failure mode this policy exists to prevent.
8. **Check tier cost budget.** `policy.yaml` names `cost_proxy_1k` per tier and the quarterly router-health alert fires when T0 escalation exceeds budget by >20% for 3 days. A policy with no cost model shipped a judge without a cost owner.
9. **Check the three drift signals are independent.** Scale-use drift measured with judge rescore on the reference fixture; agreement drift measured with EWMA QWK over 14 days; traffic-mix drift measured on *production* feature shares, not reference. Mixing them produces false correlations.
10. **Check "what the monitor NEVER does".** A reviewer can read the four no-auto-actions and confirm no code path in `monitor.py` silently promotes a trace or edits the policy.

## 4. Rubric / review checklist

| #  | Criterion                                                                                       | Pass                                                                           | Fail                                                                       |
|----|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| R1 | Three tiers with distinct cost, latency, and purpose.                                           | T0 cheap, T1 premium, T2 human; named fields present.                          | One "tier" with judge preferences.                                         |
| R2 | Routing policy is a pre-registered YAML, not a model.                                           | `policy.yaml` versioned, sha-pinned.                                           | Routing logic is hard-coded or learned.                                    |
| R3 | Safety blast-L always routes to human, regardless of confidence.                                | Rule `safety_blast_L_always_human` fires first.                                | Safety can terminate at T0/T1.                                             |
| R4 | Position-sensitive pairwise (from ex-02) always routes to human.                                | Rule `position_sensitive_pairwise` fires first.                                | Position-sensitive traces settle at T1 silently.                           |
| R5 | T0→T1→T2 escalation path exists and tests prove it.                                             | `test_router.py` covers each hop.                                              | Any non-safety trace can terminate at T0 with low confidence.              |
| R6 | Three drift signals are independent: scale-use, agreement, traffic-mix.                         | Three functions, three thresholds.                                             | One combined "drift score".                                                |
| R7 | PSI and QWK thresholds are pre-registered and documented (0.10/0.25; −0.03/−0.07).               | In code constants + playbook.                                                   | Thresholds inline, not cited.                                              |
| R8 | Alerts are typed; each has signal_name + signal_value + reference + owner + playbook_link.      | `DriftAlert` schema enforces fields.                                            | Alerts are free-text strings.                                              |
| R9 | Playbook names response, owner, SLO per alert × severity.                                       | 4+ rows of (type, severity, response, owner, SLO).                              | Playbook is a single paragraph.                                            |
| R10 | Monitor never auto-switches, auto-promotes, or auto-edits policy.                              | Explicit no-auto-action section; no such code paths.                            | Monitor hot-patches the policy on drift.                                   |

A passing submission is 8+ of 10 with **R3, R4, R6, R10** hard-required. R10 is non-negotiable: a monitor that auto-acts on a false positive is worse than a monitor that pages on one.

## 5. Common mistakes

- **One combined "drift score".** Mixing scale-use PSI, agreement QWK, and traffic-mix PSI into one number collapses the diagnostic the signals exist to produce. Three signals separately; one alert type each.
- **Paging on a single day.** Judges vary day to day. EWMA (or a 3-day rolling window) is the input to severity. Raw-day spikes belong in the log, not the pager.
- **Safety routes through T0/T1.** Blast-L criteria (PII leak, policy citation) never ride on a judge; they go to T2 regardless of judge verdict or confidence. A policy that lets safety settle at T1 is a safety defect, not a routing defect.
- **Position-sensitive settles at T1.** Ex-02 routes position-sensitive pairs to review *as a tag*; ex-05's router has to honour the tag or ex-02's structural control is for nothing.
- **No cost owner.** A tier ladder without a cost model ships T1 everywhere, then suddenly ships T0 everywhere when the vendor bill lands. The router-health alert gives cost its own signal.
- **Auto-switching judges on drift.** A drift alert that auto-promotes the T0 judge to T1 (or auto-recalibrates ex-04) increases blast radius during the one event the human needs the most context. Humans adjudicate; the monitor raises.
- **Playbook with no SLO.** "File a ticket" without a response time is a ticket that will not be worked. Each alert type has an ack SLO and a resolution SLO.
- **Baseline = yesterday.** Comparing today's rescore to yesterday's rescore detects nothing; drift is slow. The baseline is the calibration-day distribution from ex-04, pinned by sha.
- **Reference fixture ≠ production.** The reference fixture is content-controlled and labelled; using production traces as the baseline makes every drift look like an input shift. Keep the ex-04 fixture as the reference.
- **No `judge_model` pin.** When the vendor bumps `gpt-4o` to a new snapshot, PSI will fire and the eval team will not know why. Pin the judge model version in the policy YAML.
- **One signal, one tier.** Every alert says `tier: T1` even when the signal came from T0. The tier field is how the alert sink routes to the right owner.

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.3` (metric validity + reliability under drift) grounds the three-signal design; `MEASURE 4.2` (deployment monitoring) grounds the daily-rescore reference fixture and the typed-alert surface; `MANAGE 2.2` (procedures for monitoring and reviewing) grounds the playbook and the no-auto-action rule; `GOVERN 3.2` (human oversight) grounds the explicit "what the monitor NEVER does" section.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML02` data poisoning is the attack surface the drift monitor is the *detection* layer for; `ML08` model skewing covers the traffic-mix drift case where distribution shift masquerades as judge drift.
- MITRE ATLAS, <https://atlas.mitre.org/> — the catalogue for adversarial ML; `AML.T0020` (poisoning via training data) and `AML.T0043` (verify attack) are the techniques whose detection signals overlap with scale-use drift when an adversary targets the judge rubric indirectly.

Statistical references:

- Population Stability Index (PSI) — standard distribution-shift measure, breakpoints 0.10 (moderate) and 0.25 (major) as used in the thresholds.
- EWMA for a rolling QWK series — exponentially weighted moving average with α=0.3 ≈ 7-day half-life; used to smooth daily QWK noise without losing responsiveness to sustained drops.

Local solutions this capstone depends on and closes:

- `exercise-01-absolute-and-pairwise-rubric-for-product-surface` — source of the C2 rubric and the blast-radius taxonomy that the router reads.
- `exercise-02-position-and-length-bias-controls-in-pipeline` — source of the `pairwise_position_sensitive` tag the router reads.
- `exercise-03-g-eval-with-deepeval-and-braintrust` — supplies the T1 judge; the framework pin in `policy.yaml` is the output of ex-03's bake-off.
- `exercise-04-quick-human-gold-calibration` — supplies the reference fixture + baseline distribution + calibration-day QWK that the monitor reads.
- [[mod-107-ex-01-sampled-online-eval]] — the sampling policy the router reads to decide what fraction of production reaches T0.
- [[mod-109-ex-02-review-queue-routing]] — the T2 queue the router hands traces to.
- [[mod-111-cost-latency-quality-tradeoff]] — reads the tier-cost model as one input to the cost/quality curve.
- [[mod-112-ex-01-release-gate-architecture]] §G5 and §G6 — consumes the T0/T1 verdicts at release-gate time and raises the alert_type surface at incident-review time.

<!-- Tier names, cost proxies (1 / 12 / 2500), PSI thresholds (0.10 / 0.25), EWMA-QWK drift thresholds (−0.03 / −0.07), the 14-day rolling window, and the 60-trace reference fixture are exercise fixture tied to the running support_agent surface. They are not vendor benchmarks and must not be cited as such. Real tier costs and judge model pins come from a current vendor quote and a current calibration run, not from these illustrative values. -->
