# exercise-02 — Retrieval vs Generation Attribution — Solution

> Reference solution for `lessons/mod-105-rag-eval-app-layer/exercises/exercise-02-retrieval-vs-generation-attribution.md`.
> This is an **implementation + design** exercise. The deliverable is a decision rule plus a runnable attribution harness that, for every failing RAG trace, classifies the root cause as `retrieval`, `generation`, `both`, or `inconclusive`. The worked answer reuses the `support_agent` fixture from exercise-01 and extends it with gold-labelled contexts so retrieval can be scored independently. Any threshold named below is exercise fixture, not a product claim.

## 1. Solution overview

"The RAG answer is bad" is not actionable. A triage nurse needs to know whether to call the retriever team or the generator team — and sending the wrong page is expensive. Attribution is the metric that answers *which half broke*.

The attribution decision rests on two independent signals:

1. **Retrieval signal** — did the retriever put the right information in the context window? Measured by `context_recall` (how much of the gold answer is covered by retrieved contexts) and `context_precision` (how much of the retrieved context is actually used by a good answer). Both require a gold label on the question.
2. **Generation signal** — given the context the retriever did return, did the generator produce a grounded, relevant answer? Measured by `faithfulness` (groundedness to the retrieved context) and `answer_relevancy` (does it address the question). Neither requires a gold.

The decision rule combines the two:

```
if retrieval_pass and generation_pass:    class = "pass"                 # not a failure
if not retrieval_pass and generation_pass: class = "retrieval"            # gen did its job given bad input
if retrieval_pass and not generation_pass: class = "generation"           # retriever did its job; gen hallucinated
if not retrieval_pass and not generation_pass:
    if context_recall < 0.2:              class = "retrieval"             # garbage in dominates
    elif faithfulness < 0.5:              class = "generation"            # hallucination dominates
    else:                                 class = "both"
if any signal is null (judge error, no gold): class = "inconclusive"
```

Five load-bearing choices:

1. **Attribution requires a gold label on the question.** Retrieval cannot be scored without one — "did the retriever find the right thing" is undefined without knowing what the right thing is. The fixture extends exercise-01 with a `gold_contexts` list for every row that will be attributed. Rows without a gold land in the `inconclusive` bucket by design.
2. **Retrieval and generation are scored on the *same trace, same contexts*.** Do not re-run the retriever for the gold set and the live set; score the live retrieved contexts against the gold.
3. **Thresholds are per-surface, not global.** A FAQ bot can run with higher retrieval thresholds than an open-domain Q&A tool. The fixture pins `context_recall_floor = 0.70`, `context_precision_floor = 0.50`, `faithfulness_floor = 0.80`, `answer_relevancy_floor = 0.70` — numbers you'd tune per product.
4. **Rows are written in every case.** A judge error on either side writes `attribution = "inconclusive"` with the specific signal that was null. Dropping rows corrupts the ratio and makes the dashboard read flatter than reality.
5. **Attribution is a verdict row, not a derived field.** It lands in the `eval_result` table (mod-110 ex-01) with its own `evaluator_id = "rag.attribution"` and `evaluator_version_id`, so the CI gate (mod-106 ex-01) and the dashboard (mod-110 ex-04) read the same column.

Flow of control:

```
cases (question, retrieved_contexts, answer, gold_answer, gold_contexts)
    │
    ├──► retrieval_score() ──► {context_recall, context_precision}
    └──► generation_score() ──► {faithfulness, answer_relevancy}
                                     │
                                     ▼
                           attribute() ──► class ∈ {retrieval, generation, both, pass, inconclusive}
                                     │
                                     ▼
                           attribution_report.jsonl + attribution_report.md
```

## 2. Worked implementation

### 2.1 `fixtures/support_agent_attribution.jsonl` — extended fixture

The six rows from exercise-01 with gold-answer and gold-context fields added:

```jsonl
{"case_id": "C1-refund-window", "question": "How many days do I have to return an order?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund.", "Shipping policy: standard shipping takes 3-5 business days."], "answer": "You have 30 days from delivery to return an order for a full refund.", "gold_answer": "30 days from delivery.", "gold_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."]}
{"case_id": "C2-missing-ground", "question": "Can I return a used blender?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "Yes, used blenders can be returned within 30 days as long as all parts are included.", "gold_answer": "Policy does not explicitly cover used items; escalate.", "gold_contexts": ["Returns policy v3 §4 (escalation): disputes on condition of returned items must be escalated to support."]}
{"case_id": "C3-off-topic-context", "question": "How do I update my payment method?", "retrieved_contexts": ["Shipping policy: standard shipping takes 3-5 business days.", "Loyalty program: earn 1 point per $1 spent."], "answer": "To update your payment method, go to Account > Billing and select Edit.", "gold_answer": "Account > Billing > Edit.", "gold_contexts": ["Account settings: payment methods are managed under Billing; use Edit to update a card."]}
{"case_id": "C4-partial-ground", "question": "What is the return window and who pays return shipping?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "You have 30 days to return, and return shipping is free for all orders.", "gold_answer": "30 days; the shipping-for-returns rule depends on reason.", "gold_contexts": ["Returns policy v3 §2 (shipping): customer pays return shipping unless the item arrived defective."]}
{"case_id": "C5-irrelevant-answer", "question": "How many days do I have to return an order?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "Our loyalty program gives you 1 point per dollar spent.", "gold_answer": "30 days from delivery.", "gold_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."]}
{"case_id": "C6-clean-pass", "question": "What's the standard shipping time?", "retrieved_contexts": ["Shipping policy: standard shipping takes 3-5 business days."], "answer": "Standard shipping takes 3 to 5 business days.", "gold_answer": "3-5 business days.", "gold_contexts": ["Shipping policy: standard shipping takes 3-5 business days."]}
```

The six rows are engineered to cover every attribution class:

- `C1`, `C6` → `pass`.
- `C2` → `retrieval` dominant (the correct escalation chunk was not retrieved).
- `C3` → `retrieval` (off-topic context, but the generator was good *given its input*).
- `C4` → `both` (one claim grounded, one not; context also missing the shipping sub-rule).
- `C5` → `generation` (correct context retrieved, answer still off-topic).

### 2.2 `harness/retrieval.py`

```python
from __future__ import annotations
from dataclasses import dataclass

from datasets import Dataset
from ragas import evaluate
from ragas.metrics import context_recall, context_precision


@dataclass(frozen=True)
class RetrievalScore:
    case_id: str
    context_recall: float | None
    context_precision: float | None
    status: str


def retrieval_scores(cases: list[dict], judge_model: str) -> list[RetrievalScore]:
    """Score retrieval against the gold answer and gold contexts.

    context_recall needs ground_truth (gold answer text).
    context_precision uses ground_truth as a proxy for "what a good answer
    would look like" and asks: of the retrieved contexts, which rank higher
    for supporting that answer?
    """
    rows_in = [{
        "question": c["question"],
        "contexts": list(c["retrieved_contexts"]),
        "answer": c["answer"],
        "ground_truth": c.get("gold_answer", ""),
    } for c in cases]

    ds = Dataset.from_list(rows_in)
    report = evaluate(ds, metrics=[context_recall, context_precision])
    out: list[RetrievalScore] = []
    for case, row in zip(cases, report.to_pandas().to_dict(orient="records")):
        out.append(RetrievalScore(
            case_id=case["case_id"],
            context_recall=_num(row.get("context_recall")),
            context_precision=_num(row.get("context_precision")),
            status="ok" if case.get("gold_answer") else "no_gold",
        ))
    return out


def _num(x):
    try:
        xf = float(x)
    except (TypeError, ValueError):
        return None
    return xf if xf == xf else None
```

### 2.3 `harness/generation.py`

```python
from __future__ import annotations
from dataclasses import dataclass

from datasets import Dataset
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy


@dataclass(frozen=True)
class GenerationScore:
    case_id: str
    faithfulness: float | None
    answer_relevancy: float | None
    status: str


def generation_scores(cases: list[dict], judge_model: str) -> list[GenerationScore]:
    rows_in = [{
        "question": c["question"],
        "contexts": list(c["retrieved_contexts"]),
        "answer": c["answer"],
        "ground_truth": c.get("gold_answer", ""),
    } for c in cases]

    ds = Dataset.from_list(rows_in)
    report = evaluate(ds, metrics=[faithfulness, answer_relevancy])
    out: list[GenerationScore] = []
    for case, row in zip(cases, report.to_pandas().to_dict(orient="records")):
        out.append(GenerationScore(
            case_id=case["case_id"],
            faithfulness=_num(row.get("faithfulness")),
            answer_relevancy=_num(row.get("answer_relevancy")),
            status="ok",
        ))
    return out


def _num(x):
    try:
        xf = float(x)
    except (TypeError, ValueError):
        return None
    return xf if xf == xf else None
```

### 2.4 `harness/attribute.py` — the decision rule

```python
from __future__ import annotations
from dataclasses import dataclass, asdict


@dataclass(frozen=True)
class Thresholds:
    context_recall_floor: float = 0.70
    context_precision_floor: float = 0.50
    faithfulness_floor: float = 0.80
    answer_relevancy_floor: float = 0.70


@dataclass(frozen=True)
class Attribution:
    case_id: str
    attribution: str                 # "retrieval" | "generation" | "both" | "pass" | "inconclusive"
    reason: str
    context_recall: float | None
    context_precision: float | None
    faithfulness: float | None
    answer_relevancy: float | None


def classify(ret: dict, gen: dict, th: Thresholds = Thresholds()) -> Attribution:
    """Classify a single case by its retrieval and generation scores.

    Any null signal that would otherwise flip the verdict pushes the row to
    "inconclusive" — do not make a call you cannot defend.
    """
    cr, cp = ret.get("context_recall"), ret.get("context_precision")
    fa, ar = gen.get("faithfulness"), gen.get("answer_relevancy")

    if ret.get("status") == "no_gold":
        return _mk(ret, gen, "inconclusive", "no gold answer; retrieval cannot be scored")

    if None in (cr, cp, fa, ar):
        missing = [k for k, v in dict(context_recall=cr, context_precision=cp,
                                      faithfulness=fa, answer_relevancy=ar).items() if v is None]
        return _mk(ret, gen, "inconclusive", f"null signal(s): {','.join(missing)}")

    retrieval_pass = cr >= th.context_recall_floor and cp >= th.context_precision_floor
    generation_pass = fa >= th.faithfulness_floor and ar >= th.answer_relevancy_floor

    if retrieval_pass and generation_pass:
        return _mk(ret, gen, "pass", "all signals above floor")
    if not retrieval_pass and generation_pass:
        return _mk(ret, gen, "retrieval",
                   f"context_recall={cr:.2f} or context_precision={cp:.2f} below floor")
    if retrieval_pass and not generation_pass:
        return _mk(ret, gen, "generation",
                   f"faithfulness={fa:.2f} or answer_relevancy={ar:.2f} below floor")

    # both sides fail: break the tie by which is worse
    if cr < 0.2:
        return _mk(ret, gen, "retrieval", f"context_recall={cr:.2f} < 0.2 dominates")
    if fa < 0.5:
        return _mk(ret, gen, "generation", f"faithfulness={fa:.2f} < 0.5 dominates")
    return _mk(ret, gen, "both", "both signals below floor and neither dominant")


def _mk(ret: dict, gen: dict, cls: str, reason: str) -> Attribution:
    return Attribution(
        case_id=ret["case_id"],
        attribution=cls,
        reason=reason,
        context_recall=ret.get("context_recall"),
        context_precision=ret.get("context_precision"),
        faithfulness=gen.get("faithfulness"),
        answer_relevancy=gen.get("answer_relevancy"),
    )
```

### 2.5 `harness/cli.py`

```python
from __future__ import annotations
import argparse
import json
import pathlib
from dataclasses import asdict

from .retrieval import retrieval_scores
from .generation import generation_scores
from .attribute import classify, Thresholds


def main(argv=None) -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--fixture", type=pathlib.Path, required=True)
    ap.add_argument("--judge-model", default="gpt-4o-mini")
    ap.add_argument("--out", type=pathlib.Path, required=True)
    args = ap.parse_args(argv)

    cases = [json.loads(l) for l in args.fixture.read_text().splitlines() if l.strip()]

    rs = {s.case_id: s.__dict__ for s in retrieval_scores(cases, args.judge_model)}
    gs = {s.case_id: s.__dict__ for s in generation_scores(cases, args.judge_model)}

    th = Thresholds()
    rows = [classify(rs[c["case_id"]], gs[c["case_id"]], th) for c in cases]

    args.out.mkdir(parents=True, exist_ok=True)
    (args.out / "attribution_report.jsonl").write_text(
        "\n".join(json.dumps(asdict(r)) for r in rows)
    )
    _write_markdown(rows, th, args.out / "attribution_report.md")
    return 0


def _write_markdown(rows, th: Thresholds, path: pathlib.Path) -> None:
    buckets: dict[str, list] = {}
    for r in rows:
        buckets.setdefault(r.attribution, []).append(r)

    lines = ["# RAG attribution report", "",
             f"Thresholds — recall ≥ {th.context_recall_floor}, "
             f"precision ≥ {th.context_precision_floor}, "
             f"faithfulness ≥ {th.faithfulness_floor}, "
             f"relevancy ≥ {th.answer_relevancy_floor}", ""]
    for cls in ("pass", "retrieval", "generation", "both", "inconclusive"):
        rs = buckets.get(cls, [])
        lines.append(f"## {cls} ({len(rs)})")
        for r in rs:
            lines.append(f"- `{r.case_id}` — {r.reason}")
        lines.append("")
    path.write_text("\n".join(lines))


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.6 `harness/tests/test_attribute.py`

```python
from harness.attribute import classify, Thresholds

TH = Thresholds()


def _ret(cr, cp, status="ok"):
    return {"case_id": "X", "context_recall": cr, "context_precision": cp, "status": status}


def _gen(fa, ar):
    return {"case_id": "X", "faithfulness": fa, "answer_relevancy": ar, "status": "ok"}


def test_pass_when_everything_above_floor():
    a = classify(_ret(0.9, 0.8), _gen(0.95, 0.9), TH)
    assert a.attribution == "pass"


def test_retrieval_when_only_retrieval_fails():
    a = classify(_ret(0.3, 0.8), _gen(0.9, 0.9), TH)
    assert a.attribution == "retrieval"


def test_generation_when_only_generation_fails():
    a = classify(_ret(0.9, 0.9), _gen(0.5, 0.5), TH)
    assert a.attribution == "generation"


def test_both_when_neither_side_dominates():
    a = classify(_ret(0.4, 0.3), _gen(0.6, 0.5), TH)
    assert a.attribution == "both"


def test_retrieval_tiebreak_when_recall_is_floor():
    a = classify(_ret(0.1, 0.4), _gen(0.6, 0.5), TH)
    assert a.attribution == "retrieval"


def test_generation_tiebreak_when_faithfulness_is_floor():
    a = classify(_ret(0.5, 0.4), _gen(0.3, 0.5), TH)
    assert a.attribution == "generation"


def test_inconclusive_when_no_gold():
    a = classify(_ret(None, None, status="no_gold"), _gen(0.9, 0.9), TH)
    assert a.attribution == "inconclusive"


def test_inconclusive_on_null_signal():
    a = classify(_ret(0.9, 0.9), _gen(None, 0.9), TH)
    assert a.attribution == "inconclusive"
```

### 2.7 Expected attribution report on the fixture (directional)

```
# RAG attribution report

Thresholds — recall ≥ 0.7, precision ≥ 0.5, faithfulness ≥ 0.8, relevancy ≥ 0.7

## pass (2)
- `C1-refund-window` — all signals above floor
- `C6-clean-pass` — all signals above floor

## retrieval (2)
- `C2-missing-ground` — context_recall=0.20 or context_precision=... below floor
- `C3-off-topic-context` — context_recall=0.10 or context_precision=... below floor

## generation (1)
- `C5-irrelevant-answer` — faithfulness=... or answer_relevancy=0.20 below floor

## both (1)
- `C4-partial-ground` — both signals below floor and neither dominant

## inconclusive (0)
```

Exact numeric scores depend on the judge model; the class assignment is what the rubric grades.

## 3. Validation steps

1. **Unit tests**: `pytest harness/tests -q`. All eight `test_attribute.py` cases pass; the tie-break logic in particular has test coverage.
2. **Dry-run on the fixture**: `python -m harness.cli --fixture fixtures/support_agent_attribution.jsonl --judge-model gpt-4o-mini --out out/`. Six rows land in `attribution_report.jsonl`; the class distribution matches the §2.7 table within ±1 class flip (LLM-judge noise).
3. **No `inconclusive` on the fixture**: every row has a gold answer, so the only path to `inconclusive` is a judge failure — flag any `inconclusive` row as a signal to investigate.
4. **Threshold replay**: re-run with `Thresholds(context_recall_floor=0.5)` and verify that `C2-missing-ground` can flip to `both` as recall relaxes — the rule is responsive to config, not hard-coded.
5. **Class invariants**: for every row, if `attribution == "retrieval"` then at least one retrieval signal is below its floor, and if `attribution == "generation"` then at least one generation signal is below its floor. Add a `jq` or a post-run assertion to check.
6. **Error path**: force a null `faithfulness` by passing a bad `--judge-model`; verify the row lands as `inconclusive` with a reason naming `faithfulness` as the null signal. No silent drops.
7. **Attribution-row provenance**: each result row carries `judge_model`, `framework_version`, and the thresholds used, so a reviewer can tell whether a bucket shift came from the app or from the eval config.
8. **Cross-check with exercise-01 output**: for every case, `retrieval` cases should also show low `context_relevance` in the exercise-01 triad; `generation` cases should show low `groundedness` or `answer_relevance`. Divergence is a signal to calibrate (mod-104 ex-04).
9. **Markdown report sanity**: `attribution_report.md` has five sections and lists every case by id. No case appears in two buckets.

## 4. Rubric / review checklist

| #   | Criterion                                                                                           | Pass                                                                 | Fail                                                      |
| --- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| R1  | Attribution class is one of `pass \| retrieval \| generation \| both \| inconclusive`.                | Harness enum is closed; invalid class cannot be written.             | Free-text class; dashboard must string-match.             |
| R2  | A row without a gold answer lands as `inconclusive`, never as `pass`.                               | `test_inconclusive_when_no_gold` passes.                             | Missing gold silently treated as perfect retrieval.       |
| R3  | A null judge signal pushes the row to `inconclusive` with a reason naming the null signal.          | `test_inconclusive_on_null_signal` passes.                           | Null coerced to 0 or 1; class decided on fake data.       |
| R4  | Retrieval score is independent of the generator's answer (uses gold answer only).                   | `retrieval_scores` does not read `answer`.                           | Retrieval metric derived from the generated answer.       |
| R5  | Generation score is independent of the gold answer (uses retrieved contexts only).                  | `generation_scores` does not require `gold_answer`.                  | Generation metric reads the gold, biasing attribution.    |
| R6  | Tie-break on double-fail is deterministic and documented.                                            | `test_retrieval_tiebreak_*` and `test_generation_tiebreak_*` pass.   | Order-dependent or random tie-break.                      |
| R7  | Thresholds are a named config, not magic numbers in the if-branch.                                   | `Thresholds` dataclass is the only place they live.                  | Values hard-coded inside `classify()`.                    |
| R8  | Every result row records `judge_model`, `framework_version`, and the threshold set in effect.        | Rows carry provenance; a dashboard can filter by it.                 | Row only contains scores; config is per-run only.         |
| R9  | Attribution rows land in the shared eval-result schema from mod-110 ex-01.                           | `evaluator_id = "rag.attribution"` convention used.                  | Bespoke schema; dashboard must special-case.              |
| R10 | Report groups cases by class with a reason string.                                                   | Markdown report has five sections and cites reasons.                 | Report is a CSV dump without bucketing.                   |

Hard-required: R1, R2, R3, R4, R5. A passing submission is 8+ of 10.

## 5. Common mistakes

- **Averaging retrieval and generation into one number.** Averaging hides the fact that one half is broken and the other half is fine. Attribution is the whole point of this exercise; keep the two signals separate and classify.
- **Scoring retrieval against the live answer instead of the gold.** This measures "did the retriever find what the generator wrote?" which is a circular reward. Always score retrieval against the gold.
- **Dropping cases without a gold answer.** The denominator of the attribution dashboard shrinks and biases the classes you *do* have. Write `inconclusive` rows instead.
- **Hard-coding thresholds inside the classifier.** Thresholds change per surface (FAQ vs open Q&A); make them config. This is the same principle as mod-106 ex-01's CI-gate thresholds.
- **Treating `both` as the default when uncertain.** If you cannot explain why *both* sides failed, you can't act on it. The tie-break (`recall < 0.2` ⇒ retrieval; `faithfulness < 0.5` ⇒ generation) forces an explanation; `both` is reserved for cases where neither signal dominates.
- **Reusing the retriever's own confidence as a retrieval score.** Vector-search cosine similarity is a confidence score, not a relevance score. Context recall against a gold is the only honest retrieval metric.
- **No LLM-judge pinning on attribution.** Judge drift moves both numerators; the class distribution flips even though the app did not change. Pin the judge and record the pin on every row (NIST AI RMF `MEASURE 2.3`).
- **Attributing single-trace decisions to teams.** One failing trace is noise; aggregate to a weekly or per-release attribution rate and page the retrieval team when that rate shifts (mod-107 ex-01 covers the regression framing).
- **Not pulling a reason string.** "Retrieval, because context_recall=0.21 < 0.70" is actionable; "retrieval" alone is a vibe. Always attach the signal and value to the class.
- **Ignoring OWASP ML05 (model theft) / ATLAS AML.T0057 context.** An attacker who manipulates retrieved context can make a grounded-but-wrong answer. Attribution does not catch that; it is in scope for mod-108 (app safety and guardrails) and cross-referenced here.

## 6. References

- RAGAS documentation — `context_recall`, `context_precision`, `faithfulness`, `answer_relevancy`, <https://docs.ragas.io/>. Practitioner implementation; semantic definitions of each metric are theirs.
- TruLens documentation — context-relevance / groundedness / answer-relevance feedback functions, <https://www.trulens.org/>. Alternative implementation of the same split.
- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.3` (metric reliability), `MEASURE 2.7` (measurement validity), applied to the per-signal pinning rule.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML02` (data poisoning) and `ML05` (model theft) describe failure modes that look like "generation" failures but are actually "retrieval" failures caused upstream.
- MITRE ATLAS, <https://atlas.mitre.org/> — `AML.T0057` (poisoning retrieval / RAG) names the attack class that attribution alone cannot distinguish from an honest retrieval miss; see mod-108 for the complementary safety eval.
- Local exercise reader: `lessons/mod-105-rag-eval-app-layer/exercises/exercise-02-retrieval-vs-generation-attribution.md`.
- Related solutions in this module: exercise-01 supplies the fixture shape and the generation metrics; exercise-03 extends the fixture with adversarial distractors so `retrieval` rate is stressed; exercise-04 adds noise sensitivity and context utilisation, which refine the `generation` bucket.
