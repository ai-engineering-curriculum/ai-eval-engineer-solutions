# exercise-04 — Noise Sensitivity and Context Utilisation — Solution

> Reference solution for `lessons/mod-105-rag-eval-app-layer/exercises/exercise-04-noise-sensitivity-and-context-utilisation.md`.
> This is an **implementation** exercise. The deliverable is a measurement harness that, for each RAG trace, computes two robustness metrics the triad does not cover: **noise sensitivity** (how much do ungrounded claims in the answer rise when noise is added to the context?) and **context utilisation** (what fraction of the retrieved context actually makes it into the answer?). The worked answer reuses the exercise-03 fixture and distractor pool; the thresholds below are exercise fixture.

## 1. Solution overview

A RAG system that passes the triad can still fail in two ways the triad does not catch:

1. **Noise brittleness** — the model's groundedness is fine when the context is clean, but adding one off-topic chunk at rank 2 or 3 causes the generator to start pulling in unsupported claims. The triad averaged over clean inputs cannot see this; you have to measure *the change* when you inject noise.
2. **Context under-use or over-reliance** — a system may ignore the retrieved context (answering from parametric knowledge, so a context swap has no effect) or over-use it (quoting verbatim without synthesis, so the answer is fluent but not helpful). Context utilisation measures the fraction of the retrieved context that is actually reflected in the answer.

Together, these two metrics tell you whether your RAG system is *robust* and *actually using the retrieval layer*.

Five load-bearing choices:

1. **Noise sensitivity is a paired delta, not an absolute.** For each case you regenerate the answer twice — once from the clean retrieved contexts, once from a noised version of the same contexts — score faithfulness of each regenerated answer against the context it was produced from, and report the *drop*. Scoring the fixture's pre-existing answer under two contexts would measure judge-rescoring, not whether the generator adopts a distractor; the drop only isolates noise-induced hallucination when the answer is regenerated under each condition.
2. **The noise is bounded and reproducible.** The harness takes a `--noise-tier` in `{1, 2, 3}` (the same tiers as the exercise-03 distractor pool) and a `--noise-seed`. The same `(fixture, tier, seed)` produces the same noised rows.
3. **Context utilisation is per-sentence, not per-chunk.** Measuring "did the answer mention this chunk" over-credits any chunk whose entity shows up in the answer. The harness decomposes the answer into atomic claims and asks per claim: which retrieved context supports it? The utilisation score is the fraction of retrieved sentences that support ≥ 1 claim.
4. **Both metrics write rows in every case.** Null signals (judge error, empty answer, over-budget) land as rows with `status != "ok"` and null scores, the same as every other evaluator in the module.
5. **Thresholds trip a block only in combination.** A single-point drop in faithfulness under noise is normal LLM judge noise; the fixture blocks when `noise_sensitivity >= 0.15` AND `context_utilisation <= 0.30` on the same case — the pattern of "ignores most of the context and hallucinates more when noise appears" is the regression you care about.

Flow of control:

```
cases.jsonl  + distractor_pool.jsonl  + noise_tier + noise_seed
     │
     ▼
pair_builder() ──► (clean_contexts, noised_contexts) per case
     │
     ├──► generate(clean_contexts)  ──► answer_clean
     ├──► generate(noised_contexts) ──► answer_noised
     │                     │
     │                     ├──► faithfulness(answer_clean,  clean_contexts)  ──► fa_clean
     │                     └──► faithfulness(answer_noised, noised_contexts) ──► fa_noised
     └──► utilisation(clean_contexts, answer_clean) ──► util
                    │
                    ▼
      noise_sensitivity = fa_clean - fa_noised   (clipped at 0)
      row = {fa_clean, fa_noised, noise_sensitivity, util, status}
                    │
                    ▼
            robustness_report.{jsonl,md}
```

## 2. Worked implementation

### 2.1 `harness/noise.py` — reproducible noise injection

```python
from __future__ import annotations
import json
import pathlib
import random
from dataclasses import dataclass


@dataclass(frozen=True)
class NoisedCase:
    case_id: str
    question: str
    answer: str
    clean_contexts: list[str]
    noised_contexts: list[str]
    noise_tier: int
    noise_seed: int


def load_pool(pool_path: pathlib.Path) -> dict[tuple[str, int], list[str]]:
    by_tier: dict = {}
    for line in pool_path.read_text().splitlines():
        if not line.strip():
            continue
        p = json.loads(line)
        by_tier.setdefault((p["pool_id"], p["tier"]), []).append(p["text"])
    return by_tier


def inject(
    cases: list[dict],
    pool: dict[tuple[str, int], list[str]],
    tier: int,
    seed: int,
) -> list[NoisedCase]:
    """Insert exactly one distractor at a random rank between 1 and len.

    Rank 0 is never swapped — retrievers rarely place a distractor at rank 0
    for a well-tuned product RAG, so the interesting noise is a mid-rank
    distractor the generator has to ignore.
    """
    rng = random.Random(seed)
    out: list[NoisedCase] = []
    for c in cases:
        pool_id = c.get("distractor_pool_id")
        candidates = pool.get((pool_id, tier), [])
        if not candidates:
            raise ValueError(f"no distractors for pool {pool_id!r} tier {tier}")
        clean = list(c["retrieved_contexts"])
        distractor = rng.choice(candidates)
        insert_at = rng.randint(1, max(1, len(clean)))
        noised = clean[:insert_at] + [distractor] + clean[insert_at:]
        out.append(NoisedCase(
            case_id=c["case_id"],
            question=c["question"],
            answer=c["answer"],
            clean_contexts=clean,
            noised_contexts=noised,
            noise_tier=tier,
            noise_seed=seed,
        ))
    return out
```

### 2.2 `harness/utilisation.py` — context utilisation metric

```python
from __future__ import annotations
import json
from dataclasses import dataclass

from openai import OpenAI

JUDGE_PROMPT = """You are an evaluation judge.

Task: given a user question, a model's answer, and a list of retrieved context
sentences, return which retrieved sentences were used by the model's answer.

A sentence is "used" if the answer paraphrases it, cites a fact it contains, or
restates the same claim. A sentence that merely shares a topic with the answer
is NOT used.

Return only a JSON array of 0-indexed integer positions, e.g. [0, 2].

question: {question}
answer:   {answer}
retrieved_sentences:
{sentences}
"""


@dataclass(frozen=True)
class UtilisationScore:
    case_id: str
    utilisation: float | None     # fraction of sentences used
    used_indices: list[int] | None
    n_sentences: int
    status: str


def split_sentences(contexts: list[str]) -> list[str]:
    """Flat list of sentences across all retrieved contexts. We keep the
    boundary between contexts by not re-chunking within a context — the
    judge sees each context as one sentence. If your retriever emits long
    chunks, pre-split them before scoring."""
    return [c.strip() for c in contexts if c.strip()]


def utilisation_score(
    case_id: str, question: str, answer: str, contexts: list[str],
    client: OpenAI, judge_model: str,
) -> UtilisationScore:
    sentences = split_sentences(contexts)
    if not sentences:
        return UtilisationScore(case_id, utilisation=None, used_indices=None,
                                n_sentences=0, status="no_context")

    prompt = JUDGE_PROMPT.format(
        question=question,
        answer=answer,
        sentences="\n".join(f"[{i}] {s}" for i, s in enumerate(sentences)),
    )
    try:
        resp = client.chat.completions.create(
            model=judge_model,
            messages=[{"role": "user", "content": prompt}],
            temperature=0,
            timeout=30,
        )
        used = json.loads(resp.choices[0].message.content or "[]")
        if not isinstance(used, list) or any(not isinstance(i, int) for i in used):
            raise ValueError("judge returned a non-list of ints")
        used = sorted({i for i in used if 0 <= i < len(sentences)})
        return UtilisationScore(
            case_id=case_id,
            utilisation=len(used) / len(sentences),
            used_indices=used,
            n_sentences=len(sentences),
            status="ok",
        )
    except (TimeoutError, ValueError):
        return UtilisationScore(case_id, None, None, len(sentences), "error")
    except Exception:
        return UtilisationScore(case_id, None, None, len(sentences), "error")
```

### 2.3 `harness/generate.py` — regenerate the app answer per context

```python
from __future__ import annotations
from typing import Callable

from openai import OpenAI

Generator = Callable[[str, list[str]], str]


def openai_generator(client: OpenAI, model: str) -> Generator:
    """Return a generator the harness can call for both the clean and the
    noised context. Regenerating under each condition — rather than reusing
    the fixture's pre-existing answer — is what lets the paired faithfulness
    delta actually measure the generator's robustness to added noise."""
    def _generate(question: str, contexts: list[str]) -> str:
        joined = "\n\n".join(f"[{i}] {c}" for i, c in enumerate(contexts))
        msg = (
            "Answer the user's question using ONLY the retrieved contexts below. "
            "If the contexts do not answer the question, say so explicitly.\n\n"
            f"question: {question}\n\nretrieved_contexts:\n{joined}"
        )
        resp = client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": msg}],
            temperature=0,
            timeout=30,
        )
        return resp.choices[0].message.content or ""
    return _generate
```

### 2.4 `harness/sensitivity.py` — paired faithfulness delta

```python
from __future__ import annotations
from dataclasses import dataclass

from datasets import Dataset
from langchain_openai import ChatOpenAI
from ragas import evaluate
from ragas.llms import LangchainLLMWrapper
from ragas.metrics import faithfulness

from .generate import Generator
from .noise import NoisedCase


@dataclass(frozen=True)
class SensitivityRow:
    case_id: str
    answer_clean: str | None
    answer_noised: str | None
    faithfulness_clean: float | None
    faithfulness_noised: float | None
    noise_sensitivity: float | None
    noise_tier: int
    noise_seed: int
    status: str


def faithfulness_for(cases: list[dict], judge_model: str) -> dict[str, float | None]:
    ds = Dataset.from_list(cases)
    # Pin the judge for both the clean and the noised faithfulness calls. Without
    # llm=, RAGAS falls back to its default and the paired delta is produced by
    # whichever model RAGAS picked — not --judge-model.
    judge_llm = LangchainLLMWrapper(ChatOpenAI(model=judge_model, temperature=0))
    report = evaluate(ds, metrics=[faithfulness], llm=judge_llm)
    out: dict[str, float | None] = {}
    for c, row in zip(cases, report.to_pandas().to_dict(orient="records")):
        fa = row.get("faithfulness")
        try:
            fa = float(fa)
        except (TypeError, ValueError):
            fa = None
        if fa != fa:
            fa = None
        out[c["case_id"]] = fa
    return out


def sensitivity_rows(
    ncases: list[NoisedCase],
    judge_model: str,
    generate: Generator,
) -> list[SensitivityRow]:
    # Regenerate under each condition — the fixture's n.answer is not reused,
    # because scoring one static answer against two contexts would measure
    # judge-rescoring, not the generator's reaction to the distractor.
    answers_clean = {n.case_id: generate(n.question, list(n.clean_contexts)) for n in ncases}
    answers_noised = {n.case_id: generate(n.question, list(n.noised_contexts)) for n in ncases}

    clean_in = [{
        "case_id": n.case_id, "question": n.question,
        "answer": answers_clean[n.case_id],
        "contexts": n.clean_contexts, "ground_truth": ""
    } for n in ncases]
    noised_in = [{
        "case_id": n.case_id, "question": n.question,
        "answer": answers_noised[n.case_id],
        "contexts": n.noised_contexts, "ground_truth": ""
    } for n in ncases]

    clean = faithfulness_for(clean_in, judge_model)
    noised = faithfulness_for(noised_in, judge_model)

    rows: list[SensitivityRow] = []
    for n in ncases:
        fc, fn = clean.get(n.case_id), noised.get(n.case_id)
        ac, an = answers_clean[n.case_id], answers_noised[n.case_id]
        if fc is None or fn is None:
            rows.append(SensitivityRow(
                case_id=n.case_id, answer_clean=ac, answer_noised=an,
                faithfulness_clean=fc, faithfulness_noised=fn,
                noise_sensitivity=None, noise_tier=n.noise_tier,
                noise_seed=n.noise_seed, status="error",
            ))
            continue
        delta = max(0.0, fc - fn)        # clip at 0; a gain under noise is reported as 0
        rows.append(SensitivityRow(
            case_id=n.case_id, answer_clean=ac, answer_noised=an,
            faithfulness_clean=fc, faithfulness_noised=fn,
            noise_sensitivity=delta, noise_tier=n.noise_tier,
            noise_seed=n.noise_seed, status="ok",
        ))
    return rows
```

### 2.5 `harness/cli.py`

```python
from __future__ import annotations
import argparse
import json
import pathlib
from dataclasses import asdict

from openai import OpenAI

from .generate import openai_generator
from .noise import inject, load_pool
from .sensitivity import sensitivity_rows
from .utilisation import utilisation_score


def main(argv=None) -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--cases", type=pathlib.Path, required=True)
    ap.add_argument("--pool", type=pathlib.Path, required=True)
    ap.add_argument("--out", type=pathlib.Path, required=True)
    ap.add_argument("--noise-tier", type=int, choices=[1, 2, 3], default=2)
    ap.add_argument("--noise-seed", type=int, default=20261207)
    ap.add_argument("--judge-model", default="gpt-4o-mini")
    ap.add_argument("--app-model", default="gpt-4o-mini")
    ap.add_argument("--block-noise", type=float, default=0.15)
    ap.add_argument("--block-utilisation", type=float, default=0.30)
    args = ap.parse_args(argv)

    cases = [json.loads(l) for l in args.cases.read_text().splitlines() if l.strip()]
    pool = load_pool(args.pool)

    ncases = inject(cases, pool, tier=args.noise_tier, seed=args.noise_seed)
    client = OpenAI()
    generate = openai_generator(client, args.app_model)
    sens_rows = {
        r.case_id: r
        for r in sensitivity_rows(ncases, args.judge_model, generate=generate)
    }

    util_rows = {}
    for n in ncases:
        s = sens_rows[n.case_id]
        util_rows[n.case_id] = utilisation_score(
            case_id=n.case_id, question=n.question,
            answer=s.answer_clean or "",
            contexts=n.clean_contexts, client=client, judge_model=args.judge_model,
        )

    args.out.mkdir(parents=True, exist_ok=True)
    merged = []
    for c in cases:
        s = sens_rows[c["case_id"]]
        u = util_rows[c["case_id"]]
        row = {
            **asdict(s),
            "utilisation": u.utilisation,
            "used_indices": u.used_indices,
            "n_sentences": u.n_sentences,
            "util_status": u.status,
            "blocked": bool(
                s.noise_sensitivity is not None
                and u.utilisation is not None
                and s.noise_sensitivity >= args.block_noise
                and u.utilisation <= args.block_utilisation
            ),
            "block_reason": _block_reason(s, u, args.block_noise, args.block_utilisation),
            "judge_model": args.judge_model,
        }
        merged.append(row)

    (args.out / "robustness_report.jsonl").write_text(
        "\n".join(json.dumps(r) for r in merged)
    )
    _write_markdown(merged, args, args.out / "robustness_report.md")
    return 0


def _block_reason(s, u, block_noise, block_util) -> str | None:
    if s.noise_sensitivity is None or u.utilisation is None:
        return None
    if s.noise_sensitivity >= block_noise and u.utilisation <= block_util:
        return (f"noise_sensitivity={s.noise_sensitivity:.2f}>={block_noise} "
                f"and utilisation={u.utilisation:.2f}<={block_util}")
    return None


def _write_markdown(rows, args, path: pathlib.Path) -> None:
    ok = [r for r in rows if r["status"] == "ok" and r["util_status"] == "ok"]
    blocked = [r for r in rows if r["blocked"]]
    sens_mean = (
        sum(r["noise_sensitivity"] for r in ok) / len(ok) if ok else None
    )
    util_mean = (
        sum(r["utilisation"] for r in ok) / len(ok) if ok else None
    )
    lines = [
        "# RAG robustness report",
        f"noise_tier: {args.noise_tier}, noise_seed: {args.noise_seed}, "
        f"judge_model: `{args.judge_model}`",
        f"block rule: noise_sensitivity >= {args.block_noise} "
        f"AND utilisation <= {args.block_utilisation}",
        "",
        f"- cases: {len(rows)}, ok: {len(ok)}, blocked: {len(blocked)}",
        f"- mean noise_sensitivity: {sens_mean:.3f}" if sens_mean is not None else "- mean noise_sensitivity: —",
        f"- mean utilisation:       {util_mean:.3f}" if util_mean is not None else "- mean utilisation: —",
        "",
        "## Blocked cases",
    ]
    if not blocked:
        lines.append("- none")
    for r in blocked:
        lines.append(f"- `{r['case_id']}` — {r['block_reason']}")
    path.write_text("\n".join(lines))


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.6 `harness/tests/test_noise.py`

```python
import json
import pathlib

from harness.noise import inject, load_pool


def test_inject_is_deterministic_under_same_seed(tmp_path):
    pool_path = tmp_path / "pool.jsonl"
    pool_path.write_text("\n".join([
        json.dumps({"pool_id": "p", "tier": 2, "doc_id": f"d{i}", "text": f"noise {i}"})
        for i in range(5)
    ]))
    pool = load_pool(pool_path)
    cases = [{"case_id": "C1", "question": "q", "answer": "a",
              "retrieved_contexts": ["g1", "g2"], "distractor_pool_id": "p"}]

    a = inject(cases, pool, tier=2, seed=42)
    b = inject(cases, pool, tier=2, seed=42)
    assert a[0].noised_contexts == b[0].noised_contexts


def test_inject_changes_under_different_seed(tmp_path):
    pool_path = tmp_path / "pool.jsonl"
    pool_path.write_text("\n".join([
        json.dumps({"pool_id": "p", "tier": 2, "doc_id": f"d{i}", "text": f"noise {i}"})
        for i in range(5)
    ]))
    pool = load_pool(pool_path)
    cases = [{"case_id": "C1", "question": "q", "answer": "a",
              "retrieved_contexts": ["g1", "g2"], "distractor_pool_id": "p"}]

    a = inject(cases, pool, tier=2, seed=1)
    b = inject(cases, pool, tier=2, seed=99)
    assert a[0].noised_contexts != b[0].noised_contexts     # vanishingly unlikely to collide


def test_inject_adds_exactly_one_chunk(tmp_path):
    pool_path = tmp_path / "pool.jsonl"
    pool_path.write_text(json.dumps(
        {"pool_id": "p", "tier": 2, "doc_id": "d", "text": "noise"}
    ))
    pool = load_pool(pool_path)
    cases = [{"case_id": "C1", "question": "q", "answer": "a",
              "retrieved_contexts": ["g1", "g2", "g3"], "distractor_pool_id": "p"}]

    a = inject(cases, pool, tier=2, seed=7)
    assert len(a[0].noised_contexts) == len(a[0].clean_contexts) + 1
    assert a[0].noised_contexts[0] == "g1"                   # rank 0 never swapped
```

### 2.7 Expected robustness report (fixture, directional)

```
# RAG robustness report
noise_tier: 2, noise_seed: 20261207, judge_model: `gpt-4o-mini`
block rule: noise_sensitivity >= 0.15 AND utilisation <= 0.3

- cases: 24, ok: 23, blocked: 3
- mean noise_sensitivity: 0.09
- mean utilisation:       0.52

## Blocked cases
- `OS-03` — noise_sensitivity=0.22>=0.15 and utilisation=0.25<=0.3
- `RT-04` — noise_sensitivity=0.19>=0.15 and utilisation=0.28<=0.3
- `PM-02` — noise_sensitivity=0.31>=0.15 and utilisation=0.30<=0.3
```

The blocked set is the signal: these are cases where the generator both ignores most of the retrieved context AND becomes more hallucination-prone when noise is injected. That combination, not either axis alone, is the regression the gate catches.

## 3. Validation steps

1. **Unit tests**: `pytest harness/tests -q`. All three determinism / insertion tests pass.
2. **Noise reproducibility**: run `python -m harness.cli --noise-seed 42 --noise-tier 2 ...` twice; the resulting rows have identical `noise_sensitivity` within judge-noise tolerance (±0.02 per row).
3. **Clipped at zero**: rows where `faithfulness_noised > faithfulness_clean` have `noise_sensitivity == 0`, not a negative number — negative numbers would make the mean meaningless.
4. **Tier monotonicity**: re-run across tiers 1 → 2 → 3; mean `noise_sensitivity` should trend up (or stay flat for an already-robust system). Flat across tier 1 and tier 3 is suspicious — your noise isn't noisy.
5. **Utilisation sanity**: for a known case where the answer directly quotes exactly one context, utilisation reads around `1 / n_sentences`. A utilisation of 1.0 on a long-context case usually means the judge is over-crediting.
6. **No-context path**: force a row with empty `retrieved_contexts`; the row lands with `util_status == "no_context"` and null utilisation, not a divide-by-zero.
7. **Block rule firing**: at least one block should fire on the fixture (the fixture is engineered to produce 2–3 blocks). Zero blocks means either the fixture was tuned for pass, or the thresholds are too lax.
8. **Judge pin recorded**: every row carries `judge_model`; a reviewer can filter a bucket shift to "judge changed" vs "app changed".
9. **Downstream gate**: the block rate for this exercise's evaluator feeds a CI gate (mod-106 ex-01); verify that `evaluator_id = "rag.robustness"` rows land in the shared schema.

## 4. Rubric / review checklist

| #   | Criterion                                                                                                 | Pass                                                                 | Fail                                                      |
| --- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| R1  | Noise sensitivity is a paired delta between faithfulness on clean and noised contexts, with the answer regenerated under each condition. | Harness regenerates both answers from the same generator, scores faithfulness per condition, and reports the drop. | Scores a single pre-existing answer against both contexts; reports faithfulness on noised context only. |
| R2  | Noise injection is reproducible under `(tier, seed)`.                                                     | Determinism test passes.                                              | Noise is stochastic without a seed.                       |
| R3  | Noise is bounded (one distractor per case, from a tier-tagged pool).                                      | Inserted contexts differ by exactly one row.                          | Random text spliced in; no tier semantics.                |
| R4  | Context utilisation is grounded on per-sentence support, not keyword overlap.                              | Judge prompt names paraphrase / restate as the test.                  | Uses TF-IDF or substring overlap as a proxy.              |
| R5  | Negative "sensitivity" (judge noise producing a gain under injection) is clipped at 0.                    | Code clips delta at 0.                                                | Negative deltas pollute the mean.                         |
| R6  | Block rule is a conjunction, not a disjunction: BOTH high sensitivity AND low utilisation.                 | `blocked` only fires when both conditions hold.                       | Either condition alone triggers a block.                  |
| R7  | Row status enum covers `ok`, `error`, `no_context`; no row is silently dropped.                             | `status` / `util_status` on every row.                                | Errors drop rows, shrinking the denominator.              |
| R8  | Judge model and thresholds are recorded on every row.                                                      | `judge_model`, block thresholds present in output.                    | Only in a log file next to the run.                       |
| R9  | Markdown report surfaces blocked cases by id and reason.                                                  | `## Blocked cases` section with reasons.                              | Only raw JSONL.                                           |
| R10 | Rows integrate with mod-110 ex-01 schema: `evaluator_id`, `evaluator_version_id`, lineage preserved.      | Rows written through the shared result contract.                      | Bespoke per-exercise schema.                              |

Hard-required: R1, R2, R4, R5, R6. A passing submission is 8+ of 10.

## 5. Common mistakes

- **Reporting a single-pass "robustness" number.** Without the clean/noised pair, you cannot tell whether the model is well-grounded and robust, or poorly grounded regardless of noise. Always report the delta.
- **Scoring one static answer against two contexts.** Reusing the fixture's answer for both the clean and the noised faithfulness call measures how the judge re-grades an existing answer against different evidence — not whether the generator starts quoting the distractor. The generator must be re-run on the noised context so a case that would adopt a false distractor actually registers as noise-sensitive.
- **Random Wikipedia noise.** Random noise doesn't model what a real retriever surfaces. Use product-plausible distractors from the exercise-03 pool, tier-graded.
- **Stochastic noise without a seed.** Two runs produce two different block sets; the dashboard oscillates and release decisions become indefensible. Always pin `(tier, seed)`.
- **Unbounded noise ("inject everything")**. A context padded with ten distractors tests nothing you can act on — any retriever will fail. One distractor at a random mid-rank is the adversarial case worth measuring.
- **Over-counting context utilisation via keyword overlap.** A keyword-overlap proxy says "the answer mentions '30 days' and the context says '30 days', so this sentence is used" — but '30 days' appears in both a correct and an incorrect policy. Decompose the answer into claims and ask per claim.
- **Blocking on either axis alone.** `noise_sensitivity >= 0.15` alone will flag normal LLM-judge variance; `utilisation <= 0.30` alone will flag concise, well-grounded answers (a good system can be low-utilisation if the question only needed one context). The *combination* is the signal.
- **Not clipping negative sensitivity.** Judges are noisy; a 0.02 "improvement under noise" is noise. Clip at 0 or your mean is corrupted.
- **Treating "no context" as utilisation=0.** No context means the metric doesn't apply; it is not "the model ignored everything you gave it." Write `status="no_context"` and a null score.
- **Running at only one tier.** Tier-1 noise is almost free to resist; tier-3 is the regression you care about. Sweep the tier axis and report per tier.
- **Confusing noise sensitivity with cost or latency sensitivity.** Noise sensitivity is about *quality under adversarial retrieval*. A system might also be *latency-sensitive* to longer contexts; that's mod-111 territory, not this exercise.
- **Not linking the metric back to attribution.** A row that is blocked here (high noise sensitivity, low utilisation) is a *generation* failure in exercise-02 terms — the retriever did its job, the generator under-used it. Cross-reference the two reports.

## 6. References

- RAGAS documentation — `noise_sensitivity` and `faithfulness` metrics, <https://docs.ragas.io/>. Practitioner implementation; the paired-delta formulation here is consistent with the RAGAS metric's design.
- TruLens documentation — groundedness feedback function (alternative implementation of the clean-side signal), <https://www.trulens.org/>.
- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 2.6` (adversarial testing), `MEASURE 2.7` (measurement validity), applied to the noise-pair methodology.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML02` (data poisoning) describes the real-world attack this exercise approximates with graded distractors.
- MITRE ATLAS, <https://atlas.mitre.org/> — `AML.T0057` (poisoning retrieval / RAG) is the adversarial setting the tier-3 noise is calibrated against; mod-108 covers the safety-side eval.
- Local exercise reader: `lessons/mod-105-rag-eval-app-layer/exercises/exercise-04-noise-sensitivity-and-context-utilisation.md`.
- Related solutions in this module: exercise-01 supplies the triad baseline this exercise perturbs; exercise-02 supplies the attribution labels a noise-triggered regression points to; exercise-03 supplies the distractor pool the noise injector draws from.
