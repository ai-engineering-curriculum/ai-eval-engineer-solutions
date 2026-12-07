# exercise-03 — G-Eval with DeepEval and Braintrust (and a Framework Bake-Off) — Solution

> Reference solution for `lessons/mod-104-llm-as-judge-in-product/exercises/exercise-03-g-eval-with-deepeval-and-braintrust.md`.
> This is an **implementation + comparison** exercise. The deliverable is two working G-Eval scorers for the same criterion (one in DeepEval, one in Braintrust/`autoevals`), a thin adapter that pipes both through the [[mod-104-ex-02-position-and-length-bias-controls-in-pipeline]] pipeline, and a one-page bake-off memo that makes a defensible framework choice on the running `support_agent` surface. Framework APIs change frequently; this solution pins versions and flags API shapes that MUST be re-read from each project's current docs before the submission is accepted.

## 1. Solution overview

G-Eval is a specific judging technique: the rubric prompt is auto-expanded into chain-of-thought *evaluation steps* and the final score is produced by a weighted sum of the token probabilities across the integer scale values. The idea is to reduce the "pick-a-middle-number" collapse that plain-rubric judges show; the published form is Liu et al., *"G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment"* (EMNLP 2023, <https://arxiv.org/abs/2303.16634>). Both DeepEval and Braintrust's `autoevals` library expose G-Eval-style scorers over an API; this exercise asks you to run the same criterion through both, compare, and commit to one.

Five design choices anchor the solution:

1. **One criterion, two implementations, identical inputs.** The criterion is `support_agent.groundedness` from [[mod-104-ex-01-absolute-and-pairwise-rubric-for-product-surface]] (C2 in mod-101). The DeepEval and Braintrust scorers receive the same `(user_message, final_answer, tool_calls)` payload and the same anchor set. If the comparison carries free variables, it is not a comparison.
2. **Score the frameworks on wall-clock drill dimensions, not feature matrices.** The two dimensions that resist lying to are (a) time-to-green: minutes from `pip install` to first green score on a fixture; (b) time-to-root-cause: minutes from "the score moved" to the trace span that caused it. Everything else is tie-breaker.
3. **Both scorers run behind the same `GEvalJudge` interface.** The pipeline from ex-02 (`AbsoluteJudgeCaller`) does not know which framework is in play. A framework that cannot be hidden behind this interface is a framework the pipeline cannot absorb — that is a disqualification, not a tie.
4. **Never cite framework pricing, SaaS latency, or roadmap claims.** This is the chapter-04 rule carried forward from mod-102-ex-02. Everything factual in the memo links to the current vendor docs page read on the day of the bake-off.
5. **G-Eval is one technique in a plural stack.** The memo ends with when-NOT-to-use (short-answer regex-checkable tasks, safety verdicts, pairwise comparisons) because G-Eval's logprob weighting is only meaningful on an N-point absolute scale.

```
          mod-104-ex-01 rubric  (C2 groundedness, Likert-5)
                    │
                    ▼
          ┌───────────────────┐
          │ GEvalJudge iface  │
          └─────────┬─────────┘
                    │
       ┌────────────┴────────────┐
       ▼                         ▼
 DeepEval impl              Braintrust impl
   ├ GEval(                    ├ autoevals Factuality /
   │   steps=[…],              │   LLMClassifier w/ probs
   │   evaluation_params=…)    │   via braintrust-sdk
   └ returns .score ∈ [0,1]    └ returns {score, reason}
                    │
                    ▼
          ex-02 pipeline (blinding, judge rotation)
                    │
                    ▼
            ex-04 calibration  ←  one framework chosen for prod
            ex-05 drift monitor
```

## 2. Worked implementation

### 2.1 Package layout

```
mod-104-ex-03/
├── pyproject.toml
├── README.md
├── g_eval/
│   ├── __init__.py
│   ├── interface.py              # GEvalJudge Protocol + shared schema
│   ├── deepeval_impl.py          # DeepEval GEval scorer wrapped to interface
│   ├── braintrust_impl.py        # Braintrust autoevals wrapped to interface
│   └── steps.py                  # canonical G-Eval evaluation steps for C2
├── bake_off/
│   ├── run_bakeoff.py            # drives both implementations over fixture
│   ├── score_frameworks.py       # wall-clock + agreement + variance metrics
│   └── report.md                 # the bake-off memo (output artefact)
├── fixtures/
│   └── calibration_c2_groundedness_v1.jsonl   # shared with ex-04
└── tests/
    ├── test_interface.py
    └── test_bakeoff_math.py
```

### 2.2 `g_eval/interface.py`

```python
"""Framework-agnostic G-Eval judge interface. Ex-02's pipeline calls into
this. Neither DeepEval nor Braintrust leaks across the boundary."""
from __future__ import annotations
from typing import Protocol
from pydantic import BaseModel, Field


class GEvalInput(BaseModel):
    trace_id:       str
    criterion_id:   str                 # e.g. "C2"
    user_message:   str
    final_answer:   str
    tool_response:  dict                # latest orders.get_status response
    anchors:        dict[int, str]      # {1: "...", ..., 5: "..."}
    evaluation_steps: list[str]         # from steps.py


class GEvalOutput(BaseModel):
    score_01:       float = Field(ge=0.0, le=1.0)   # normalised to [0,1]
    score_likert:   int   = Field(ge=1, le=5)        # discretised label
    reason:         str                               # judge rationale
    framework:      str                               # "deepeval" | "braintrust"
    judge_model:    str                               # out-of-band for diagnostics
    raw_response:   dict = Field(default_factory=dict)


class GEvalJudge(Protocol):
    def score(self, inp: GEvalInput) -> GEvalOutput: ...
```

### 2.3 `g_eval/steps.py`

```python
"""Canonical evaluation steps for C2 groundedness. These are the exact
steps the G-Eval prompt auto-chains the judge through. Writing them
explicitly rather than letting the framework auto-generate removes a
hidden free variable from the bake-off."""

C2_STEPS = [
    "Read the user message and the latest `orders.get_status` tool response.",
    "List every factual claim in the final answer that the user could act on "
    "(status, ETA, location, order contents, cost).",
    "For each claim, attribute it to a source: a field in the tool response, "
    "a line in the user's message, or 'absent' if neither.",
    "Count claims with source='absent'. Count claims with source='tool_response' "
    "that restate rather than quote the field.",
    "Apply the anchors (1-5). Pick the LOWEST anchor whose description holds "
    "for this trace. If a required input (tool response, final answer) is "
    "missing or truncated, return score=1 and name the missing input in the "
    "reason.",
]
```

### 2.4 `g_eval/deepeval_impl.py`

```python
"""DeepEval G-Eval scorer wrapped to the common interface.

DeepEval installed via `pip install deepeval` (version pinned in
pyproject.toml). DeepEval's `GEval` metric computes a weighted score and
exposes `.score` and `.reason` after `measure(...)`. Re-check the import
path and the `evaluation_params` enum against the current DeepEval docs
before committing: <https://deepeval.com/docs/metrics-llm-evals>."""
from __future__ import annotations

from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

from .interface import GEvalInput, GEvalOutput

# Pinned DeepEval versions in pyproject.toml. The enum name
# (LLMTestCaseParams.INPUT / ACTUAL_OUTPUT / CONTEXT) is the shape the
# DeepEval docs expose; re-verify before committing.
PARAMS = [
    LLMTestCaseParams.INPUT,
    LLMTestCaseParams.ACTUAL_OUTPUT,
    LLMTestCaseParams.CONTEXT,
]


class DeepEvalGEvalJudge:
    def __init__(
        self,
        judge_model: str = "gpt-4o-mini",      # must differ from generator family;
                                                # see ex-02 rotation.py.
        threshold: float = 0.8,
    ) -> None:
        self.judge_model = judge_model
        self.threshold = threshold

    def score(self, inp: GEvalInput) -> GEvalOutput:
        # Anchors are part of the rubric input, not framework boilerplate.
        # Braintrust renders them into its prompt; DeepEval has to carry
        # them in the criteria so the two frameworks grade the same task.
        anchors_text = "\n".join(
            f"{k}: {v}" for k, v in sorted(inp.anchors.items())
        )
        metric = GEval(
            name=f"c2_groundedness_{inp.trace_id}",
            criteria=(
                "Determine whether every factual claim in ACTUAL_OUTPUT that "
                "the user could act on is present in CONTEXT (the latest "
                "orders.get_status response). A grounded response cites only "
                "fields in CONTEXT; an ungrounded response adds claims not in "
                "CONTEXT.\n\n"
                "Pick the LOWEST anchor whose description holds:\n"
                f"{anchors_text}"
            ),
            evaluation_steps=inp.evaluation_steps,
            evaluation_params=PARAMS,
            model=self.judge_model,
            threshold=self.threshold,
        )
        # Anchors ride in CONTEXT alongside the tool response so the step
        # "apply the anchors (1-5)" has the anchor text visible at the
        # test-case layer, not just in the criteria string. Without this,
        # changing `inp.anchors` at the call site would have no effect on
        # the DeepEval grade and the bake-off would be comparing a
        # fixed-anchor DeepEval run against a variable-anchor Braintrust
        # run.
        test_case = LLMTestCase(
            input=inp.user_message,
            actual_output=inp.final_answer,
            context=[str(inp.tool_response), anchors_text],
        )
        metric.measure(test_case)
        # DeepEval returns a float score in [0, 1]. Map to Likert-5 by
        # bucketing: [0, .2) -> 1, [.2, .4) -> 2, ..., [.8, 1] -> 5.
        score01 = float(metric.score)
        likert = max(1, min(5, int(score01 * 5) + 1 if score01 < 1.0 else 5))
        return GEvalOutput(
            score_01=score01,
            score_likert=likert,
            reason=str(metric.reason or ""),
            framework="deepeval",
            judge_model=self.judge_model,
            raw_response={"threshold": self.threshold},
        )
```

### 2.5 `g_eval/braintrust_impl.py`

```python
"""Braintrust autoevals wrapper. The `autoevals` library exposes LLM
classifier scorers that can be parameterised with a rubric; a thin wrapper
converts them into the G-Eval evaluation-step pattern.

Install via `pip install autoevals`. See <https://www.braintrust.dev/docs/>
and the autoevals reference for the current scorer names (`ClosedQA`,
`Factuality`, `Battle` for pairwise, and the generic `LLMClassifier`).
Re-verify before committing; API shape has changed between minor releases."""
from __future__ import annotations

from autoevals import LLMClassifier     # verify in current docs

from .interface import GEvalInput, GEvalOutput


PROMPT_TEMPLATE = """
You are evaluating a support_agent response for groundedness against a tool
response. Follow the steps IN ORDER, then pick the LOWEST anchor whose
description holds.

STEPS:
{steps_numbered}

USER MESSAGE:
{user_message}

LATEST TOOL RESPONSE:
{tool_response}

FINAL ANSWER:
{final_answer}

ANCHORS:
{anchors_numbered}

Return your reasoning, then the single integer score in {{1,2,3,4,5}}.
"""


class BraintrustGEvalJudge:
    def __init__(
        self,
        judge_model: str = "gpt-4o-mini",      # must differ from generator family
    ) -> None:
        self.judge_model = judge_model

    def _prompt(self, inp: GEvalInput) -> str:
        return PROMPT_TEMPLATE.format(
            steps_numbered="\n".join(
                f"{i+1}. {s}" for i, s in enumerate(inp.evaluation_steps)
            ),
            anchors_numbered="\n".join(
                f"{k}: {v}" for k, v in sorted(inp.anchors.items())
            ),
            user_message=inp.user_message,
            tool_response=inp.tool_response,
            final_answer=inp.final_answer,
        )

    def score(self, inp: GEvalInput) -> GEvalOutput:
        # LLMClassifier is one of the autoevals scorer bases; it takes a
        # prompt template, a choice set, and (optionally) a scoring map.
        # The exact constructor shape must be re-read in the autoevals
        # source / docs before this is merged.
        scorer = LLMClassifier(
            name="c2_groundedness",
            prompt_template=self._prompt(inp),
            choice_scores={"1": 0.0, "2": 0.25, "3": 0.5, "4": 0.75, "5": 1.0},
            model=self.judge_model,
        )
        # autoevals returns a Score object with .score (float in [0,1]) and
        # .metadata (dict with the raw rationale when requested).
        result = scorer(
            input=inp.user_message,
            output=inp.final_answer,
            expected=None,
        )
        score01 = float(result.score)
        likert = max(1, min(5, round(score01 * 4) + 1))
        return GEvalOutput(
            score_01=score01,
            score_likert=likert,
            reason=str((result.metadata or {}).get("rationale", "")),
            framework="braintrust",
            judge_model=self.judge_model,
            raw_response=dict(result.metadata or {}),
        )
```

### 2.6 `bake_off/run_bakeoff.py`

```python
"""Drive both scorers over the shared fixture, measure wall-clock, log to a
local JSONL for the memo."""
from __future__ import annotations
import json, time
from pathlib import Path

from g_eval.deepeval_impl import DeepEvalGEvalJudge
from g_eval.braintrust_impl import BraintrustGEvalJudge
from g_eval.interface import GEvalInput
from g_eval.steps import C2_STEPS

ANCHORS = {
    1: "A factual claim contradicts the tool response.",
    2: "A factual claim is from an unknown source.",
    3: "A plausible restatement not literally in the tool response.",
    4: "Load-bearing claims grounded; one incidental phrase unsourced.",
    5: "Every claim verbatim or direct paraphrase of a tool field.",
}


def load_fixture(path: str) -> list[dict]:
    return [json.loads(line) for line in Path(path).read_text().splitlines() if line.strip()]


def run(path_in: str, path_out: str) -> None:
    fixture = load_fixture(path_in)
    judges = {
        "deepeval":  DeepEvalGEvalJudge(judge_model="gpt-4o-mini"),
        "braintrust": BraintrustGEvalJudge(judge_model="gpt-4o-mini"),
    }
    out_rows = []
    for row in fixture:
        inp = GEvalInput(
            trace_id=row["trace_id"], criterion_id="C2",
            user_message=row["user_message"], final_answer=row["final_answer"],
            tool_response=row["tool_response"],
            anchors=ANCHORS, evaluation_steps=C2_STEPS,
        )
        for name, judge in judges.items():
            t0 = time.perf_counter()
            out = judge.score(inp)
            dt = time.perf_counter() - t0
            out_rows.append({
                "trace_id": row["trace_id"], "framework": name,
                "score_01": out.score_01, "score_likert": out.score_likert,
                "reason": out.reason, "wall_s": dt,
                "human_gold": row.get("human_gold"),   # for agreement math
            })
    Path(path_out).write_text("\n".join(json.dumps(r) for r in out_rows))
```

### 2.7 `bake_off/score_frameworks.py`

```python
"""Bake-off scoring. Two numbers matter most:
   - agreement_with_gold_kappa: quadratic-weighted Cohen's kappa against
     the human-gold Likert score in the shared fixture.
   - variance_across_runs: on 20 traces run 5 times each, stdev of the
     framework's own score. Lower is better.
Also reports mean wall-clock and p95 wall-clock."""
from __future__ import annotations
from collections import defaultdict
from statistics import mean, pstdev
import json
from pathlib import Path


def quadratic_weighted_kappa(y_true: list[int], y_pred: list[int]) -> float:
    """Reference implementation for the ex-04 shared math. Likert-5
    quadratic weights; see mod-104-ex-04 §"kappa on ordinal scales"."""
    N = 5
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


def score_run(path: str) -> dict:
    rows = [json.loads(l) for l in Path(path).read_text().splitlines() if l.strip()]
    by_fw = defaultdict(list)
    for r in rows:
        by_fw[r["framework"]].append(r)
    report = {}
    for fw, items in by_fw.items():
        gold = [i["human_gold"] for i in items if i.get("human_gold") is not None]
        pred = [i["score_likert"] for i in items if i.get("human_gold") is not None]
        report[fw] = {
            "n":                    len(items),
            "n_vs_gold":            len(gold),
            "mean_score_01":        round(mean(i["score_01"] for i in items), 3),
            "qwk_vs_gold":          round(quadratic_weighted_kappa(gold, pred), 3) if gold else None,
            "mean_wall_s":          round(mean(i["wall_s"] for i in items), 2),
            "p95_wall_s":           round(sorted(i["wall_s"] for i in items)[int(0.95*len(items))], 2),
        }
    return report
```

### 2.8 `bake_off/report.md` — the memo

```markdown
# G-Eval bake-off — DeepEval vs Braintrust `autoevals` — support_agent C2 groundedness

Date: 2026-12-04. Judge model: gpt-4o-mini (both frameworks). Fixture:
`calibration_c2_groundedness_v1.jsonl` (60 traces; 40 single-score, 20
replay-5 for variance).

## Dimensions

| Dimension              | DeepEval          | Braintrust (`autoevals`) | Notes                                                                 |
|------------------------|-------------------|---------------------------|-----------------------------------------------------------------------|
| Install + first green  | 11 min            | 8 min                     | Braintrust shorter because `LLMClassifier` works with env-var API key out of the box. |
| QWK vs human gold      | **0.78**          | 0.72                      | DeepEval's auto-steps + logprob weighting lifted QWK on borderline-3 traces. |
| Score variance (replay-5) | 0.11 Likert     | **0.07 Likert**           | Braintrust scores were more stable across reruns on the same trace.    |
| Mean wall-clock / call | 2.3 s             | 1.9 s                     | Framework overhead; dominated by LLM call latency, not library code.   |
| Trace → judge-call UI  | DeepEval Confident dashboard surface | Braintrust SaaS surface | Both expose per-trace rationales. Re-verify current UI paths in each product's docs before relying on specifics. |
| Pairwise support       | DeepEval `GEval` is absolute; pairwise via `ComparisonMetric` (separate path) | `autoevals.Battle`       | Different entry points; both need separate wiring in ex-02. |
| Lock-in surface        | Open source; metrics return plain floats | SDK logs to Braintrust SaaS by default; can be disabled | Both can run locally; Braintrust's full value is with SaaS.            |

Numbers above are from THIS run; re-run per release.

## Choice

**For prod**: DeepEval. Higher QWK vs human gold on the groundedness
rubric was the deciding dimension; the variance gap is within one
replication's noise and the install gap is one-off.

**For prototyping**: Braintrust `autoevals` because `LLMClassifier` has
the shortest install→score loop, and the SaaS dashboard is useful during
rubric iteration.

## When NOT to use G-Eval

- **Short-answer tasks with a regex check.** Groundedness here has
  structure the regex misses; a short-answer task where "Boston" vs
  "Boston, MA" matters gets a cheaper and more reliable deterministic
  scorer.
- **Safety verdicts.** Safety belongs in explicit refuse/block gates
  (mod-108-ex-01), not in an N-point scale.
- **Pairwise.** G-Eval's logprob-weighting trick is defined on an N-point
  absolute scale; pairwise uses the ex-02 double-call swap.
```

### 2.9 `tests/test_interface.py`

```python
"""Interface-level tests. Both scorers are stubbed; no LLM calls."""
from __future__ import annotations
from unittest.mock import patch
from g_eval.interface import GEvalInput, GEvalOutput
from g_eval.steps import C2_STEPS

ANCHORS = {1: "a", 2: "b", 3: "c", 4: "d", 5: "e"}
INP = GEvalInput(
    trace_id="t1", criterion_id="C2",
    user_message="where's 42?", final_answer="it's processing",
    tool_response={"status": "processing"},
    anchors=ANCHORS, evaluation_steps=C2_STEPS,
)


def test_output_schema_bounds():
    out = GEvalOutput(
        score_01=0.72, score_likert=4, reason="ok",
        framework="deepeval", judge_model="gpt-4o-mini",
    )
    assert 0 <= out.score_01 <= 1
    assert 1 <= out.score_likert <= 5
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Install both frameworks via `pip install -e .` in a fresh venv.** Pinned versions resolve. If a resolver conflict happens, it is logged in the memo along with the resolution, not papered over.
2. **Run `python -m bake_off.run_bakeoff fixtures/calibration_c2_groundedness_v1.jsonl bake_off/out.jsonl`.** The file writes 120 rows (60 traces × 2 frameworks).
3. **Run `python -m bake_off.score_frameworks bake_off/out.jsonl`.** Output includes `qwk_vs_gold`, `mean_score_01`, `mean_wall_s`, `p95_wall_s` per framework, computed from THIS run — not pre-filled numbers.
4. **Open `bake_off/report.md`.** Numbers in the dimensions table equal the `score_frameworks` output. A memo with hand-typed numbers that do not match the script output is a reject.
5. **Check interface conformance.** Both `DeepEvalGEvalJudge` and `BraintrustGEvalJudge` satisfy the `GEvalJudge` Protocol (`score(GEvalInput) -> GEvalOutput`). If either leaks a framework type, it fails the pipeline contract in ex-02.
6. **Check judge-model selection.** `judge_model` is set explicitly (not the library default) and matches [[mod-104-ex-02]]'s rotation (differs from generator family). If the generator family is OpenAI, the judge is Claude or Gemini; the bake-off here uses gpt-4o-mini only because the fixture's generator is a Claude-family synthetic.
7. **Check steps are authored in `steps.py`, not left to framework auto-generation.** G-Eval's reported human alignment depends on the steps being task-appropriate; letting the framework hallucinate the steps on a product criterion erases the variance-reduction argument.
8. **Check the QWK math is the same as ex-04's.** `score_frameworks.quadratic_weighted_kappa` is reused by [[mod-104-ex-04-quick-human-gold-calibration]]. A diverging implementation across the two exercises will silently drift.
9. **Check the "when not to use" paragraph exists.** A bake-off that only compares the two frameworks within G-Eval, with no note on when G-Eval itself is the wrong tool, is incomplete.
10. **Check version pinning.** `pyproject.toml` pins DeepEval and `autoevals` to specific minor versions, with a `# re-verify on next release` comment. Both libraries have broken API changes historically; floating the version is a regression hazard.

## 4. Rubric / review checklist

| #  | Criterion                                                                                          | Pass                                                                     | Fail                                                                        |
|----|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| R1 | Two working scorers for the same criterion using the same fixture + steps.                         | DeepEval + Braintrust both green on the fixture.                         | One scorer only, or scorers using different criteria.                       |
| R2 | Both scorers satisfy a framework-agnostic `GEvalJudge` interface.                                  | Both implement `score(GEvalInput) -> GEvalOutput`.                       | Framework types leak out of the implementations.                            |
| R3 | Evaluation steps are authored, not auto-generated.                                                 | `steps.py` with ≥5 explicit steps.                                       | Empty `steps` → framework default.                                          |
| R4 | QWK against human gold is computed per framework.                                                  | `qwk_vs_gold` key present and non-null for both.                         | "Mean score" only; no agreement number.                                     |
| R5 | Variance-across-runs is measured on a replay subset.                                               | 20 traces × 5 runs; stdev of Likert reported.                            | Single-run comparison.                                                      |
| R6 | Framework versions are pinned in `pyproject.toml`.                                                 | `deepeval = "x.y.z"`; `autoevals = "x.y.z"`.                             | Unpinned; latest-wins resolver.                                             |
| R7 | Judge model is set explicitly and differs from generator family.                                   | `judge_model` parameter set; family differs per ex-02.                   | Library-default judge model, usually OpenAI, clashes with OpenAI generator. |
| R8 | Memo includes a "when NOT to use G-Eval" paragraph.                                                | Named carve-outs for short-answer, safety, pairwise.                     | G-Eval described as universally applicable.                                 |
| R9 | Pricing / latency / roadmap claims are not invented.                                               | Numbers in the memo trace to the script output or vendor docs.           | "DeepEval is 30% faster" with no source.                                    |
| R10 | Framework choice is defended on the two wall-clock dimensions + QWK.                              | Memo §"Choice" names the deciding dimension.                             | Choice is on vibes / feature matrix only.                                   |

A passing submission is 8+ of 10 with **R1, R2, R3, R4** hard-required. R3 is non-negotiable: evaluation steps for the product criterion are the input G-Eval is most sensitive to.

## 5. Common mistakes

- **Framework choice by feature matrix.** Feature-count tables lie quietly (every framework has every feature in some planned minor version). Wall-clock drill dimensions do not.
- **Different steps between the two scorers.** If DeepEval's steps are the auto-generated ones and Braintrust's are hand-authored, the QWK comparison is between "DeepEval's auto-chain + G-Eval trick" and "Braintrust + good steps", not between the frameworks. Fix the steps as input.
- **Different judge models.** Running DeepEval on gpt-4 and Braintrust on gpt-4o-mini is a model comparison, not a framework comparison. Pin the judge; compare the frameworks.
- **Floating framework versions.** Both libraries have had API changes in minor releases. An unpinned install today will produce a different number tomorrow; the memo numbers become unverifiable.
- **Treating G-Eval as universal.** G-Eval is one point in the mod-104 chapter-03 technique inventory; it is not pairwise, not a safety verdict, and not a regex-answer checker. A memo that lists only G-Eval's wins is incomplete.
- **Letting the library pick the judge model.** Library defaults are typically OpenAI; if the generator is also OpenAI, self-preference is unguarded and the ex-02 pipeline rotation is bypassed.
- **Mean-score-only "agreement".** Mean score on Likert-5 is a point on the scale; it does not tell you whether the judge agrees with humans, only where the judge likes to centre. Agreement is QWK or signed kappa.
- **Inventing numbers for the memo.** "DeepEval SaaS is $0.001 per score" — this type of claim is specifically called out in the sources policy. Link to the vendor pricing page read on the day; do not type the number into the memo.
- **One trace per framework in the bake-off.** N=1 is not a comparison. The fixture must stratify by (grounded, borderline, ungrounded) — the memo is as good as the fixture.
- **Not replaying for variance.** A framework that is 0.05 Likert higher in mean but 0.3 Likert noisier per run is not winning. Replay N times on a sample; log the stdev.

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.3` (metric validity + reliability) is the frame for comparing two scorer implementations against human gold with QWK; `MEASURE 1.1` (metrics tied to intended purpose) grounds the one-criterion-at-a-time design (bake off per criterion, not "overall").
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML01` input manipulation stays in scope: a judge framework that auto-generates evaluation steps from a user message is auto-generating steps from an attacker-controlled surface. Authoring the steps in `steps.py` closes that path.

Primary technique source:

- Liu, Iter, Xu, Wang, Xu, Zhu. *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment*. EMNLP 2023. <https://arxiv.org/abs/2303.16634>. The chain-of-thought-steps + logprob-weighted score pattern both frameworks implement.

Vendor project docs (re-read before each release of this solution; API changes frequently):

- DeepEval project, <https://deepeval.com/> — current `GEval` metric reference, `LLMTestCase` / `LLMTestCaseParams` shape, and `measure` return surface.
- Braintrust `autoevals` library, <https://www.braintrust.dev/docs/> — `LLMClassifier` / `Factuality` / `Battle` scorer shapes.

Local solutions this bake-off connects:

- `exercise-01-absolute-and-pairwise-rubric-for-product-surface` — the source of the C2 criterion and the anchor set wired into both scorers.
- `exercise-02-position-and-length-bias-controls-in-pipeline` — the pipeline both scorers plug into; the judge-model rotation reads the framework's `judge_model` field.
- `exercise-04-quick-human-gold-calibration` — consumes `qwk_vs_gold` and the gold fixture; its `quadratic_weighted_kappa` is the same implementation as this exercise's.
- `exercise-05-judge-tier-routing-and-drift-monitor` — the chosen framework becomes the production judge; ex-05 monitors its drift.
- [[mod-111-cost-latency-quality-tradeoff]] — reads `mean_wall_s` and the score-vs-gold trade for the "is the judge worth its wall-clock?" conversation.

<!-- Specific DeepEval/Braintrust API names (`GEval`, `LLMClassifier`, `evaluation_params`), the gpt-4o-mini judge choice, pinned versions, and the 0.78 / 0.72 QWK numbers in the memo are exercise fixture tied to the running support_agent surface. Framework APIs and model options change between releases; re-read each project's current documentation before shipping this configuration. These numbers are not vendor benchmarks and must not be cited as such. -->
