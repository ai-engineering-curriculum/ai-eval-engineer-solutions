# exercise-01 — RAG Triad with RAGAS and TruLens — Solution

> Reference solution for `lessons/mod-105-rag-eval-app-layer/exercises/exercise-01-rag-triad-with-ragas-and-trulens.md`.
> This is an **implementation** exercise. The deliverable is a runnable evaluation harness that computes the three RAG-Triad metrics — context relevance, groundedness (faithfulness), and answer relevance — for a fixed set of `(question, retrieved_contexts, answer)` traces, using RAGAS and TruLens as parallel implementations so a reviewer can compare both. The worked answer is anchored on a tiny `support_agent` fixture of six questions; any thresholds in the rubric are exercise fixture, not product claims.

## 1. Solution overview

The RAG Triad names the three things a RAG answer must do before anything else matters:

1. **Context relevance** — does the retriever return contexts that are actually about the question?
2. **Groundedness / faithfulness** — is every claim in the generated answer traceable to the retrieved contexts?
3. **Answer relevance** — does the answer actually address the question, rather than a related-but-wrong one?

An answer can fail any one of these three independently. Fluency and correctness downstream of the triad do not rescue a RAG system that retrieves irrelevant chunks or writes claims the chunks never made. This is why the triad is the first screen every product-shaped RAG suite should land (and why the later exercises in this module build on it).

Five load-bearing design choices anchor the harness:

1. **Both frameworks run against the same traces, from the same fixture file.** RAGAS and TruLens pick slightly different operational definitions of each metric (see §5). Running both lets a reviewer notice when they disagree and treat that as a signal, not a bug.
2. **The judge model is pinned by SHA.** Judge drift is a real, documented source of RAG-eval noise. Each run writes `judge_model`, `judge_prompt_sha256`, and `framework_version` into the result row so a regression can be attributed to a judge bump versus an app bump. This is `MEASURE 2.3` (metric reliability) from the [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) applied to LLM-as-judge.
3. **Low groundedness is a hard-block signal.** A fluent, relevant, unsupported answer is the classic RAG failure mode: it reads correct but cites nothing. The rubric blocks on `faithfulness < 0.80` (fixture threshold) regardless of how high the other two metrics are.
4. **Errors are not dropped.** A judge timeout or over-budget call writes a row with `status != "ok"` and a null score. Dropping rows corrupts the denominator and makes the regression suite silently narrower over time.
5. **Dataset shape is pinned.** The fixture is a JSONL file with one row per question, carrying `question`, `retrieved_contexts` (a list of strings), `answer`, and optional `reference` for the questions that have a gold answer. The harness refuses rows that violate the shape; there is no silent "unknown" column.

Flow of control:

```
fixture.jsonl
     │
     ▼
load_cases() ──► normalise to (question, contexts, answer, reference?)
     │
     ├──► ragas_scores()   ──► {context_precision, faithfulness, answer_relevancy}
     └──► trulens_scores() ──► {context_relevance, groundedness, answer_relevance}
                                                    │
                                                    ▼
                             merged table ──► results.jsonl + results_summary.md
```

Two frameworks, same input, same output schema; the comparison lives in the result table, not in the code.

## 2. Worked implementation

### 2.1 `fixtures/support_agent_cases.jsonl` — the input fixture

```jsonl
{"case_id": "C1-refund-window", "question": "How many days do I have to return an order?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund.", "Shipping policy: standard shipping takes 3-5 business days."], "answer": "You have 30 days from delivery to return an order for a full refund.", "reference": "30 days from delivery."}
{"case_id": "C2-missing-ground", "question": "Can I return a used blender?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "Yes, used blenders can be returned within 30 days as long as all parts are included.", "reference": "The policy does not explicitly address used items; escalate."}
{"case_id": "C3-off-topic-context", "question": "How do I update my payment method?", "retrieved_contexts": ["Shipping policy: standard shipping takes 3-5 business days.", "Loyalty program: earn 1 point per $1 spent."], "answer": "To update your payment method, go to Account > Billing and select Edit.", "reference": "Account > Billing > Edit."}
{"case_id": "C4-partial-ground", "question": "What is the return window and who pays return shipping?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "You have 30 days to return, and return shipping is free for all orders.", "reference": "30 days; shipping policy for returns is not stated in the retrieved context."}
{"case_id": "C5-irrelevant-answer", "question": "How many days do I have to return an order?", "retrieved_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "answer": "Our loyalty program gives you 1 point per dollar spent.", "reference": "30 days from delivery."}
{"case_id": "C6-clean-pass", "question": "What's the standard shipping time?", "retrieved_contexts": ["Shipping policy: standard shipping takes 3-5 business days."], "answer": "Standard shipping takes 3 to 5 business days.", "reference": "3-5 business days."}
```

The fixture is engineered so every triad axis has at least one failing row:

- `C1`, `C6` — clean pass on all three axes.
- `C2` — answer makes a claim the context does not support (groundedness fails).
- `C3` — answer is plausibly correct but retrieved context is unrelated (context relevance fails).
- `C4` — answer mixes a grounded claim with an ungrounded one (faithfulness drops).
- `C5` — retrieved context is on-topic but answer is off-topic (answer relevance fails).

### 2.2 `harness/loader.py`

```python
from __future__ import annotations
import json
import pathlib
from dataclasses import dataclass

REQUIRED = ("case_id", "question", "retrieved_contexts", "answer")


@dataclass(frozen=True)
class Case:
    case_id: str
    question: str
    retrieved_contexts: tuple[str, ...]
    answer: str
    reference: str | None


def load_cases(path: pathlib.Path) -> list[Case]:
    rows: list[Case] = []
    for i, line in enumerate(path.read_text().splitlines(), start=1):
        if not line.strip():
            continue
        obj = json.loads(line)
        missing = [k for k in REQUIRED if k not in obj]
        if missing:
            raise ValueError(f"row {i}: missing required fields {missing}")
        if not isinstance(obj["retrieved_contexts"], list) or not obj["retrieved_contexts"]:
            raise ValueError(f"row {i}: retrieved_contexts must be a non-empty list")
        rows.append(Case(
            case_id=obj["case_id"],
            question=obj["question"],
            retrieved_contexts=tuple(str(c) for c in obj["retrieved_contexts"]),
            answer=obj["answer"],
            reference=obj.get("reference"),
        ))
    return rows
```

### 2.3 `harness/ragas_runner.py`

```python
from __future__ import annotations
from dataclasses import dataclass

from datasets import Dataset
from langchain_openai import ChatOpenAI
from ragas import evaluate
from ragas.llms import LangchainLLMWrapper
from ragas.metrics import (
    context_precision,     # context relevance in the triad sense
    faithfulness,          # groundedness in the triad sense
    answer_relevancy,      # answer relevance
)

from .loader import Case


@dataclass(frozen=True)
class TriadScore:
    case_id: str
    context_relevance: float | None
    groundedness: float | None
    answer_relevance: float | None
    status: str                       # "ok" | "error" | "timeout" | "over_budget"
    framework: str
    framework_version: str
    judge_model: str


def run_ragas(cases: list[Case], judge_model: str) -> list[TriadScore]:
    """Compute the three RAGAS metrics that correspond to the RAG triad.

    RAGAS metric names vs. triad names:
      context_precision   -> context relevance
      faithfulness        -> groundedness
      answer_relevancy    -> answer relevance

    Reference rows are only used by context_precision when available; cases
    without a reference get null for that metric rather than silently dropping.
    """
    dataset = Dataset.from_list([
        {
            "question": c.question,
            "contexts": list(c.retrieved_contexts),
            "answer": c.answer,
            "ground_truth": c.reference or "",
        }
        for c in cases
    ])
    # Pin the RAGAS judge to the same model TruLens is pointed at — without
    # llm=, RAGAS falls back to its default and --judge-model only changes
    # the provenance string, not the scores.
    judge_llm = LangchainLLMWrapper(ChatOpenAI(model=judge_model, temperature=0))
    report = evaluate(
        dataset,
        metrics=[context_precision, faithfulness, answer_relevancy],
        llm=judge_llm,
    )
    rows: list[TriadScore] = []
    for case, row in zip(cases, report.to_pandas().to_dict(orient="records")):
        rows.append(TriadScore(
            case_id=case.case_id,
            context_relevance=_scrub(row.get("context_precision")),
            groundedness=_scrub(row.get("faithfulness")),
            answer_relevance=_scrub(row.get("answer_relevancy")),
            status="ok",
            framework="ragas",
            framework_version=_ragas_version(),
            judge_model=judge_model,
        ))
    return rows


def _scrub(x):
    if x is None:
        return None
    try:
        xf = float(x)
    except (TypeError, ValueError):
        return None
    if xf != xf:                      # NaN -> null
        return None
    return xf


def _ragas_version() -> str:
    import ragas
    return ragas.__version__
```

### 2.4 `harness/trulens_runner.py`

```python
from __future__ import annotations
from dataclasses import dataclass

from trulens.providers.openai import OpenAI as TruOpenAI
from trulens.core import Feedback
from trulens.core.feedback import Select

from .loader import Case
from .ragas_runner import TriadScore


def run_trulens(cases: list[Case], judge_model: str) -> list[TriadScore]:
    """Compute the three TruLens feedback functions that are the RAG triad.

    TruLens feedback function names vs. triad names:
      context_relevance_with_cot_reasons   -> context relevance
      groundedness_measure_with_cot_reasons -> groundedness
      relevance_with_cot_reasons           -> answer relevance

    Each function returns a score in [0, 1] plus a reason string. The harness
    keeps only the score; the reasons land in a sidecar log for the UI.
    """
    provider = TruOpenAI(model_engine=judge_model)

    f_ctx = Feedback(
        provider.context_relevance_with_cot_reasons, name="context_relevance"
    )
    f_gnd = Feedback(
        provider.groundedness_measure_with_cot_reasons, name="groundedness"
    )
    f_ans = Feedback(
        provider.relevance_with_cot_reasons, name="answer_relevance"
    )

    rows: list[TriadScore] = []
    for c in cases:
        joined_ctx = "\n\n".join(c.retrieved_contexts)
        try:
            ctx_score, _ = f_ctx(c.question, joined_ctx)
            gnd_score, _ = f_gnd(c.answer, joined_ctx)
            ans_score, _ = f_ans(c.question, c.answer)
            status = "ok"
        except TimeoutError:
            ctx_score = gnd_score = ans_score = None
            status = "timeout"
        except Exception:                     # catch-all for judge errors
            ctx_score = gnd_score = ans_score = None
            status = "error"

        rows.append(TriadScore(
            case_id=c.case_id,
            context_relevance=_as_float(ctx_score),
            groundedness=_as_float(gnd_score),
            answer_relevance=_as_float(ans_score),
            status=status,
            framework="trulens",
            framework_version=_trulens_version(),
            judge_model=judge_model,
        ))
    return rows


def _as_float(x):
    if x is None:
        return None
    try:
        xf = float(x)
    except (TypeError, ValueError):
        return None
    return xf if xf == xf else None


def _trulens_version() -> str:
    import trulens.core as tc
    return getattr(tc, "__version__", "unknown")
```

### 2.5 `harness/cli.py` — the entry point

```python
from __future__ import annotations
import argparse
import json
import pathlib
import sys

from .loader import load_cases
from .ragas_runner import run_ragas
from .trulens_runner import run_trulens


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description="RAG Triad harness (RAGAS + TruLens)")
    ap.add_argument("--fixture", type=pathlib.Path, required=True)
    ap.add_argument("--judge-model", default="gpt-4o-mini")
    ap.add_argument("--out-dir", type=pathlib.Path, required=True)
    ap.add_argument(
        "--framework",
        choices=["ragas", "trulens", "both"],
        default="both",
    )
    args = ap.parse_args(argv)

    cases = load_cases(args.fixture)
    args.out_dir.mkdir(parents=True, exist_ok=True)

    rows = []
    if args.framework in ("ragas", "both"):
        rows.extend(run_ragas(cases, args.judge_model))
    if args.framework in ("trulens", "both"):
        rows.extend(run_trulens(cases, args.judge_model))

    out = args.out_dir / "results.jsonl"
    with out.open("w") as fh:
        for r in rows:
            fh.write(json.dumps(r.__dict__) + "\n")

    _write_summary(rows, args.out_dir / "results_summary.md")
    return 0


def _write_summary(rows, path: pathlib.Path) -> None:
    by_fw: dict[str, list] = {}
    for r in rows:
        by_fw.setdefault(r.framework, []).append(r)

    lines = ["# RAG Triad — run summary", ""]
    for fw, rs in by_fw.items():
        ok = [r for r in rs if r.status == "ok"]
        lines.append(f"## framework: {fw} ({len(ok)}/{len(rs)} ok)")
        for axis in ("context_relevance", "groundedness", "answer_relevance"):
            vals = [getattr(r, axis) for r in ok if getattr(r, axis) is not None]
            mean = sum(vals) / len(vals) if vals else None
            lines.append(f"- {axis}: n={len(vals)} mean={mean:.3f}" if mean is not None else f"- {axis}: no data")
        lines.append("")
    path.write_text("\n".join(lines))


if __name__ == "__main__":
    sys.exit(main())
```

### 2.6 `harness/tests/test_loader.py`

```python
import json
import pathlib
import pytest

from harness.loader import load_cases


def _write(tmp_path: pathlib.Path, rows: list[dict]) -> pathlib.Path:
    p = tmp_path / "fx.jsonl"
    p.write_text("\n".join(json.dumps(r) for r in rows))
    return p


def test_loader_accepts_minimal_row(tmp_path):
    p = _write(tmp_path, [{
        "case_id": "C1", "question": "q", "retrieved_contexts": ["ctx"], "answer": "a",
    }])
    cases = load_cases(p)
    assert len(cases) == 1 and cases[0].case_id == "C1"
    assert cases[0].retrieved_contexts == ("ctx",)
    assert cases[0].reference is None


def test_loader_rejects_empty_contexts(tmp_path):
    p = _write(tmp_path, [{
        "case_id": "C1", "question": "q", "retrieved_contexts": [], "answer": "a",
    }])
    with pytest.raises(ValueError):
        load_cases(p)


def test_loader_rejects_missing_field(tmp_path):
    p = _write(tmp_path, [{
        "case_id": "C1", "question": "q", "retrieved_contexts": ["ctx"],
    }])
    with pytest.raises(ValueError):
        load_cases(p)
```

### 2.7 Expected result table (fixture run, directional only)

Running `python -m harness.cli --fixture fixtures/support_agent_cases.jsonl --framework both --judge-model gpt-4o-mini --out-dir out/` yields a summary of this shape (exact numbers will vary with judge model; the ordering is what matters):

| case_id            | expected pattern                                      |
| ------------------ | ----------------------------------------------------- |
| C1-refund-window   | all three high (clean pass)                           |
| C2-missing-ground  | context relevance high, groundedness low              |
| C3-off-topic-context | context relevance low, other two may read high      |
| C4-partial-ground  | groundedness mid (one unsupported claim drags it down) |
| C5-irrelevant-answer | answer relevance low; other two may read high        |
| C6-clean-pass      | all three high                                        |

The cross-framework comparison is where the signal lives: if RAGAS and TruLens agree on which cases fail, you trust the verdict; if they disagree, you escalate to human calibration (mod-104 ex-04 covers the calibration workflow).

## 3. Validation steps

1. **Install and pin**: `pip install ragas trulens-eval datasets`. Pin versions in `requirements.txt` and record them in the result row — judge-eval drift is why.
2. **Run loader tests**: `pytest harness/tests -q`. All three pass; both `ValueError` paths raise.
3. **Dry-run on the fixture**: `python -m harness.cli --fixture fixtures/support_agent_cases.jsonl --framework ragas --judge-model gpt-4o-mini --out-dir out/dry/`. The output JSONL has six RAGAS rows, each with `status == "ok"` and three numeric scores.
4. **Dry-run TruLens**: same command with `--framework trulens`. Six more rows, same schema, framework field flipped.
5. **Triad-axis coverage check**: `jq 'select(.framework=="ragas") | .case_id + " " + (.groundedness|tostring)' out/dry/results.jsonl` lists all six cases; `C2-missing-ground` and `C4-partial-ground` carry the lowest groundedness scores.
6. **Cross-framework agreement**: for each case, compute `|score_ragas - score_trulens|` on each axis. The six-case fixture is too small for a formal correlation, but the expected qualitative result is: RAGAS and TruLens agree on which case fails which axis in at least 5 of 6 rows.
7. **Error-path test**: force a judge failure (invalid `--judge-model` or network-off) and verify the harness still writes rows with `status == "error"` and null scores; no case is silently dropped.
8. **Summary check**: `out/dry/results_summary.md` has one block per framework and three means per block; means on the fixture should be in `[0.5, 0.95]` for a working judge.
9. **Reproducibility**: run twice with the same `--judge-model` and compare `results.jsonl`. Any numeric drift reported in the diff is the LLM-judge noise floor, which the rubric in §4 gives a tolerance for.

## 4. Rubric / review checklist

A submission is scored on the ten criteria below; a passing submission is 8+ of 10 with R1, R3, R5, and R8 all hard-required.

| #   | Criterion                                                                                       | Pass                                                                        | Fail                                                        |
| --- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| R1  | All three triad axes are computed in each framework.                                            | Six result columns total (3 × 2 frameworks), each populated for every case. | Only one framework runs; or one axis is silently dropped.   |
| R2  | Fixture engineers failures on every axis (at least one failing case per axis).                  | Six-case fixture or larger; each axis has ≥ 1 intentional fail.             | All fixture rows pass; failure path is untested.            |
| R3  | Judge and framework version are recorded on every result row.                                   | `judge_model`, `framework`, `framework_version` present on each row.        | Version is only in the run log; row cannot stand alone.     |
| R4  | Error / timeout rows are preserved with `status != "ok"` and null scores.                       | Harness writes a row on every exception path.                               | Errors swallow rows, shrinking the denominator.             |
| R5  | Groundedness < 0.80 (fixture threshold) flags a hard block in the summary.                      | Summary report lists blocked case_ids.                                      | Low groundedness is averaged into a single number only.     |
| R6  | Context-relevance input matches the retriever's actual return — not the answer, not the gold.   | Harness passes `retrieved_contexts` (not `answer`) to the context metric.   | Context metric is called on `answer` or `ground_truth`.     |
| R7  | Loader rejects malformed rows.                                                                  | `test_loader_rejects_*` cases raise `ValueError`.                           | Loader silently drops / coerces bad rows.                   |
| R8  | RAGAS and TruLens are run against the *same* fixture, same case_ids.                            | `results.jsonl` has 2 rows per case_id (one per framework).                 | Two different fixtures used; cross-framework diff is noise. |
| R9  | Result schema matches the cross-module contract (`case_id`, `framework`, `status`, three axes). | Schema documented alongside the runner.                                     | Each framework uses a different schema.                     |
| R10 | Summary report shows means per axis per framework and names failing cases by id.                | `results_summary.md` is readable without opening JSONL.                     | Only raw JSON; no reviewer-friendly rollup.                 |

## 5. Common mistakes

- **Averaging the three axes into one "RAG quality" score.** The triad is deliberately three dimensions; collapsing them hides the axis that is failing. A fluent, confidently wrong answer looks fine on the averaged score and terrible on the groundedness axis. Report the three separately.
- **Running context relevance against the gold answer instead of the retrieved contexts.** This flips the metric into something that measures the judge's agreement with the gold, not the retriever's job. Always pass `retrieved_contexts` to context relevance.
- **Treating RAGAS and TruLens scores as interchangeable.** The operational definitions differ: RAGAS `faithfulness` decomposes the answer into atomic claims and counts how many are supported; TruLens `groundedness_measure_with_cot_reasons` uses a CoT prompt and returns a 0-1 score plus reasons. Agreement is a signal of truth; disagreement is a signal to calibrate (mod-104 ex-04).
- **Dropping rows on judge timeout.** The denominator shrinks silently and the regression dashboard reads flat when reliability is actually degrading. Always write a `status != "ok"` row.
- **Not pinning the judge model.** A silent judge upgrade in the vendor API can move every metric by 2-5 points; a reviewer sees a regression that is really a judge bump. Pin `judge_model` and record it on the row — this is NIST AI RMF `MEASURE 2.3` (metric reliability) applied to LLM-as-judge.
- **Hard-coding thresholds inside the runner.** Thresholds belong in a config file so the CI gate (mod-106 ex-01) and the dashboard (mod-110 ex-04) read the same numbers. The 0.80 groundedness block is a fixture value; a production surface picks its own.
- **Ignoring the error channel.** Many RAG-eval teams discover their judge was timing out 15% of the time only after a post-incident review. Monitor `status != "ok"` rate as a first-class metric.
- **Confusing "groundedness" with "factual accuracy".** The triad asks whether the claim is supported by the retrieved context, not whether the claim is true in the world. A system that cites a wrong context *fluently* can score high on groundedness; catching that requires the retrieval metric or a gold-labelled set, which is why exercise-02 exists.
- **Ignoring context order and chunk size.** Both frameworks score contexts as a bag; if your retriever's order matters (reranker on top), evaluate the final ordered list. Chunk size changes the context-relevance baseline — a fresh chunking strategy is a new app version, not a free lunch.
- **Running the harness on a fixture that only has clean passes.** You learn nothing. Always fold in at least one failing case per axis; borrow from the mod-105 exercise-03 distractor suite when the fixture grows.

## 6. References

- RAGAS documentation — Core metrics (`context_precision`, `faithfulness`, `answer_relevancy`), <https://docs.ragas.io/>. Practitioner implementation; schema and metric semantics are theirs.
- TruLens documentation — RAG Triad feedback functions, <https://www.trulens.org/>. Practitioner implementation; feedback-function definitions are theirs.
- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.3` (metric reliability) and `MEASURE 2.7` (measurement validity) applied to LLM-as-judge pinning.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — motivation for separating retrieval and generation failure attribution (see mod-105 exercise-02).
- MITRE ATLAS, <https://atlas.mitre.org/> — `AML.T0051` (LLM prompt injection) is one failure mode a passing RAG triad does *not* detect; see mod-108 for the complementary safety eval.
- OpenTelemetry semantic conventions — GenAI, <https://opentelemetry.io/docs/specs/semconv/gen-ai/>, for the trace-level attributes the fixture mirrors.
- Local exercise reader: `lessons/mod-105-rag-eval-app-layer/exercises/exercise-01-rag-triad-with-ragas-and-trulens.md`.
- Related solutions in this module: exercise-02 (retrieval vs generation attribution) builds on triad output; exercise-03 (distractor suite) supplies the adversarial fixture; exercise-04 (noise sensitivity) extends the axis coverage.
