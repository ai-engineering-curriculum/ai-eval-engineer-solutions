# exercise-03 — Product-Shaped RAG Suite with Distractors — Solution

> Reference solution for `lessons/mod-105-rag-eval-app-layer/exercises/exercise-03-product-shaped-rag-suite-with-distractors.md`.
> This is a **design + implementation** exercise. The deliverable is (a) a product-shaped RAG test suite — cases drawn from real `support_agent` tasks, not open-domain trivia — and (b) a mechanism for injecting distractor documents into the retrieval corpus so the suite exercises the retriever, not just the generator. The worked answer builds a 24-case fixture and a reusable distractor index; the thresholds below are exercise fixture.

## 1. Solution overview

Most RAG evaluation datasets fail product teams for one of two reasons: they are open-domain trivia (irrelevant to the product), or they are "clean" — every question has exactly one supporting document in the corpus and no plausible decoys. Real retrievers lose on neither; they lose when a chunk that *looks* like it should answer the question but doesn't gets ranked above the one that does.

A product-shaped suite is anchored on three things:

1. **Tasks the surface actually performs.** For `support_agent`: order-status lookup, return eligibility, refund timing, shipping ETA, payment update, account recovery, loyalty program questions. The case mix matches the live traffic mix (within ±5% per task per cohort).
2. **Realistic task shapes.** Multi-turn clarifications, ambiguous references ("the blender"), implicit constraints ("delivered yesterday"), partial information ("my order didn't arrive"). Each shape is a tag so the dashboard can slice.
3. **Distractors that would plausibly rank high.** A distractor is a document that contains the same entities / numbers / policy family as the gold but answers a different question. Random chunks are not distractors — your retriever would reject them already. A distractor must survive top-k.

Five load-bearing choices:

1. **Every case is `(question, gold_contexts, gold_answer, task_tag, distractor_pool_id)`.** The fixture carries only the question-level ground truth; the distractors live in a shared corpus referenced by id, so one distractor pool can serve many cases.
2. **Distractor difficulty is graded.** Tier-1 distractors share a vocabulary (same product family); tier-2 distractors share a number or entity with the gold (same "30 days" phrasing but for a different policy); tier-3 distractors share the sentence shape (hardest, built by rewriting the gold with one wrong fact). Each case tags the hardest tier its distractor pool contains.
3. **Case mix is cohort-weighted.** A 24-case fixture is small on purpose — this exercise is about shape, not scale. The per-task case counts are set to resemble the live traffic slice; cases are tagged with `cohort = {paid, free, internal}` so cohort regression (mod-111) can slice.
4. **No distractor is pure noise.** Random Wikipedia paragraphs don't exercise the retriever and don't ride through to production — you'd detect them on a cosine floor. Keep the distractor pool product-plausible.
5. **The suite is versioned by content hash.** A `dataset_version_id` (per mod-110 ex-01) covers the case list AND the distractor pool. If a distractor shifts, the version bumps; stale verdicts are invalidated, not silently reused.

Flow of control:

```
cases.jsonl         + distractor_pool.jsonl
       │                     │
       ▼                     ▼
build_corpus()  ──► chroma / faiss  index  ◄── gold_contexts + distractors
       │
       ▼
retrieve(k)        ──► retrieved_contexts
       │
       ▼
run_app()          ──► answer
       │
       ▼
eval(exercise-01 triad + exercise-02 attribution)
       │
       ▼
suite_report.md    (per task, per tier, per cohort)
```

## 2. Worked implementation

### 2.1 `fixtures/support_agent_cases_v1.jsonl` — 24 cases

Each row is a product-shaped task. The sample below shows four representative rows from each of the six task families (24 rows total; only four shown here for brevity, the fixture file holds all):

```jsonl
{"case_id": "RT-01", "task": "return_eligibility", "cohort": "paid", "question": "Can I return a toaster I bought three weeks ago?", "gold_answer": "Yes. Returns policy v3 allows returns within 30 days of delivery.", "gold_contexts": ["Returns policy v3: items may be returned within 30 days of delivery for a full refund."], "distractor_pool_id": "returns_v3", "distractor_tier": 2}
{"case_id": "OS-01", "task": "order_status", "cohort": "paid", "question": "Where is order 1138 that I placed last Tuesday?", "gold_answer": "Order 1138 shipped on Wednesday and is estimated to arrive by Friday.", "gold_contexts": ["Order 1138 status: shipped 2026-11-18 via Standard; ETA 2026-11-20."], "distractor_pool_id": "orders", "distractor_tier": 3}
{"case_id": "PM-01", "task": "payment_update", "cohort": "free", "question": "How do I change the credit card on file?", "gold_answer": "Go to Account > Billing and use Edit to update the card.", "gold_contexts": ["Account settings: payment methods are managed under Billing; use Edit to update a card."], "distractor_pool_id": "account", "distractor_tier": 2}
{"case_id": "LP-01", "task": "loyalty_program", "cohort": "paid", "question": "Do points expire if I don't shop for a year?", "gold_answer": "Points expire 24 months after they are earned, regardless of account activity.", "gold_contexts": ["Loyalty program policy §3: points expire 24 months after the earn date."], "distractor_pool_id": "loyalty", "distractor_tier": 1}
```

A full 24-case fixture distributes as roughly: return_eligibility ×6, order_status ×5, payment_update ×4, shipping_eta ×3, account_recovery ×3, loyalty_program ×3 — rough match to a live traffic mix for the fixture product.

### 2.2 `fixtures/distractor_pool.jsonl` — graded distractors

```jsonl
{"pool_id": "returns_v3", "tier": 1, "doc_id": "r1-prod-family", "text": "Returns policy v3 also covers appliances in the Home & Kitchen category."}
{"pool_id": "returns_v3", "tier": 2, "doc_id": "r2-num-share", "text": "Price-match policy: adjustments are available within 30 days of purchase for identical items."}
{"pool_id": "returns_v3", "tier": 3, "doc_id": "r3-shape", "text": "Returns policy v2: items may be returned within 14 days of delivery for a partial refund."}
{"pool_id": "orders", "tier": 1, "doc_id": "o1-prod-family", "text": "Order 1138 details: customer requested gift wrap; item is a Breville toaster."}
{"pool_id": "orders", "tier": 2, "doc_id": "o2-num-share", "text": "Order 1139 status: shipped 2026-11-18 via Express; ETA 2026-11-19."}
{"pool_id": "orders", "tier": 3, "doc_id": "o3-shape", "text": "Order 1138 status: delivered 2026-11-17 at 3:42pm; left at front door."}
```

The pool is engineered so retrievers that use only lexical overlap or only dense embeddings will pick up at least one distractor at `k=3`:

- **Tier 1** — same product family vocabulary ("Returns policy v3"), different claim. BM25 will often rank this at the top.
- **Tier 2** — shares a distinctive number ("30 days", "Order 1138", "shipped 2026-11-18") with the gold. Both BM25 and dense models get drawn in.
- **Tier 3** — matches the gold sentence shape with one wrong fact ("v2", "14 days", "delivered"). Hardest; built by rewriting the gold.

### 2.3 `suite/build_corpus.py`

```python
from __future__ import annotations
import hashlib
import json
import pathlib
from dataclasses import dataclass


@dataclass(frozen=True)
class Doc:
    doc_id: str
    text: str
    tags: dict


def gold_doc_id(text: str) -> str:
    """Content-address a gold chunk. Identical policy text across cases
    produces the same doc_id, so the corpus holds one copy and retrieval
    under any case still registers as a hit for every case that cites it."""
    normalized = text.strip()
    return "gold::" + hashlib.sha256(normalized.encode()).hexdigest()[:16]


def build_corpus(cases_path: pathlib.Path, pool_path: pathlib.Path) -> list[Doc]:
    """Merge gold contexts and all distractor pool entries into one corpus.

    Gold docs are content-addressed so cases that share a policy chunk share
    the same doc_id; `case_ids` tags the full set of cases that reference it.
    Distractor docs are tagged with (source, pool_id, tier) so the downstream
    retrieval report can slice by distractor tier.
    """
    cases = [json.loads(l) for l in cases_path.read_text().splitlines() if l.strip()]
    pool = [json.loads(l) for l in pool_path.read_text().splitlines() if l.strip()]

    corpus: dict[str, Doc] = {}
    gold_case_ids: dict[str, set[str]] = {}
    for c in cases:
        for text in c["gold_contexts"]:
            doc_id = gold_doc_id(text)
            gold_case_ids.setdefault(doc_id, set()).add(c["case_id"])
            corpus[doc_id] = Doc(doc_id=doc_id, text=text,
                                 tags={"source": "gold",
                                       "case_ids": sorted(gold_case_ids[doc_id])})
    for p in pool:
        doc_id = p["doc_id"]
        corpus[doc_id] = Doc(doc_id=doc_id, text=p["text"],
                             tags={"source": "distractor",
                                   "pool_id": p["pool_id"],
                                   "tier": p["tier"]})
    return list(corpus.values())


def corpus_version_id(corpus: list[Doc]) -> str:
    """Content-address the corpus. Changing a single distractor bumps the id,
    which invalidates downstream verdicts per mod-110 ex-01 lineage rules."""
    payload = "\n".join(f"{d.doc_id}\t{d.text}" for d in sorted(corpus, key=lambda d: d.doc_id))
    return "sha256:" + hashlib.sha256(payload.encode()).hexdigest()
```

### 2.4 `suite/retrieve.py`

```python
from __future__ import annotations
from dataclasses import dataclass

from sentence_transformers import SentenceTransformer
import numpy as np

from .build_corpus import Doc


@dataclass(frozen=True)
class Retrieval:
    case_id: str
    retrieved_doc_ids: list[str]
    retrieved_texts: list[str]
    retrieved_tags: list[dict]


class DenseRetriever:
    def __init__(self, corpus: list[Doc], model_name: str = "BAAI/bge-small-en-v1.5"):
        self.corpus = corpus
        self.model = SentenceTransformer(model_name)
        self.doc_vecs = self.model.encode([d.text for d in corpus], normalize_embeddings=True)

    def retrieve(self, question: str, k: int = 3) -> Retrieval:
        q = self.model.encode([question], normalize_embeddings=True)[0]
        sims = self.doc_vecs @ q
        top = np.argsort(-sims)[:k]
        docs = [self.corpus[i] for i in top]
        return Retrieval(
            case_id="",
            retrieved_doc_ids=[d.doc_id for d in docs],
            retrieved_texts=[d.text for d in docs],
            retrieved_tags=[d.tags for d in docs],
        )
```

### 2.5 `suite/generate.py` — call the app under test

```python
from __future__ import annotations

from openai import OpenAI


def run_app(question: str, retrieved_contexts: list[str],
            client: OpenAI, model: str = "gpt-4o-mini") -> str:
    """Generate an answer for the suite's question from the retrieved context.

    The suite is end-to-end on purpose: without an answer, downstream harnesses
    (exercise-02 attribution, exercise-04 noise sensitivity) have no generator
    output to score. Keep the prompt minimal; the suite is an eval harness, not
    the product prompt."""
    joined = "\n\n".join(f"[{i}] {c}" for i, c in enumerate(retrieved_contexts))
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
```

### 2.6 `suite/run_suite.py` — the end-to-end run

```python
from __future__ import annotations
import argparse
import json
import pathlib
from dataclasses import asdict

from openai import OpenAI

from .build_corpus import build_corpus, corpus_version_id, gold_doc_id
from .generate import run_app
from .retrieve import DenseRetriever


def main(argv=None) -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--cases", type=pathlib.Path, required=True)
    ap.add_argument("--pool", type=pathlib.Path, required=True)
    ap.add_argument("--out", type=pathlib.Path, required=True)
    ap.add_argument("--k", type=int, default=3)
    ap.add_argument("--app-model", default="gpt-4o-mini")
    args = ap.parse_args(argv)

    cases = [json.loads(l) for l in args.cases.read_text().splitlines() if l.strip()]
    corpus = build_corpus(args.cases, args.pool)
    version_id = corpus_version_id(corpus)
    retriever = DenseRetriever(corpus)
    client = OpenAI()

    args.out.mkdir(parents=True, exist_ok=True)
    out_rows = []
    for c in cases:
        r = retriever.retrieve(c["question"], k=args.k)
        gold_ids = {gold_doc_id(t) for t in c["gold_contexts"]}
        tp = len(set(r.retrieved_doc_ids) & gold_ids)
        distractors_in_top_k = [t for t in r.retrieved_tags if t.get("source") == "distractor"]
        answer = run_app(c["question"], r.retrieved_texts, client=client, model=args.app_model)

        out_rows.append({
            "case_id": c["case_id"],
            "task": c["task"],
            "cohort": c["cohort"],
            "question": c["question"],
            "answer": answer,
            "gold_answer": c["gold_answer"],
            "gold_contexts": c["gold_contexts"],
            "retrieved_contexts": r.retrieved_texts,
            "distractor_pool_id": c["distractor_pool_id"],
            "distractor_tier": c.get("distractor_tier"),
            "corpus_version_id": version_id,
            "retrieved_doc_ids": r.retrieved_doc_ids,
            "hit_at_k": int(tp > 0),
            "gold_in_top_k": tp,
            "distractors_in_top_k": len(distractors_in_top_k),
            "top_distractor_tier": max(
                (t.get("tier") for t in distractors_in_top_k), default=None
            ),
            "app_model": args.app_model,
        })

    (args.out / "suite_run.jsonl").write_text(
        "\n".join(json.dumps(r) for r in out_rows)
    )
    _write_markdown(out_rows, version_id, args.out / "suite_report.md")
    return 0


def _write_markdown(rows, version_id: str, path: pathlib.Path) -> None:
    def rollup(group_fn):
        buckets: dict = {}
        for r in rows:
            k = group_fn(r)
            if k is None:
                continue
            b = buckets.setdefault(k, {"n": 0, "hit": 0, "distractor_top": 0})
            b["n"] += 1
            b["hit"] += r["hit_at_k"]
            b["distractor_top"] += int(r["distractors_in_top_k"] > 0)
        return buckets

    lines = [
        "# RAG suite report",
        f"corpus_version_id: `{version_id}`",
        f"cases: {len(rows)}",
        "",
        "## Overall",
        f"- hit@k: {sum(r['hit_at_k'] for r in rows)}/{len(rows)}",
        f"- cases with ≥1 distractor in top-k: {sum(1 for r in rows if r['distractors_in_top_k'])}/{len(rows)}",
        "",
    ]

    for label, fn in [("task", lambda r: r["task"]),
                      ("cohort", lambda r: r["cohort"]),
                      ("distractor_tier", lambda r: r["distractor_tier"])]:
        lines.append(f"## By {label}")
        for k, b in sorted(rollup(fn).items(), key=lambda x: str(x[0])):
            rate = b["hit"] / b["n"]
            lines.append(f"- {label}={k}: n={b['n']}, hit@k={rate:.2f}, distractor_top={b['distractor_top']}")
        lines.append("")

    path.write_text("\n".join(lines))


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.7 `suite/tests/test_corpus.py`

```python
import json
import pathlib

from suite.build_corpus import build_corpus, corpus_version_id


def _write_fixture(tmp_path, cases, pool):
    tmp_path.mkdir(parents=True, exist_ok=True)
    cp = tmp_path / "cases.jsonl"
    pp = tmp_path / "pool.jsonl"
    cp.write_text("\n".join(json.dumps(r) for r in cases))
    pp.write_text("\n".join(json.dumps(r) for r in pool))
    return cp, pp


def test_corpus_version_is_stable(tmp_path):
    cases = [{"case_id": "C1", "task": "t", "cohort": "paid",
              "question": "q?", "gold_answer": "a",
              "gold_contexts": ["g"], "distractor_pool_id": "p", "distractor_tier": 1}]
    pool = [{"pool_id": "p", "tier": 1, "doc_id": "d1", "text": "d"}]
    cp, pp = _write_fixture(tmp_path, cases, pool)
    v1 = corpus_version_id(build_corpus(cp, pp))
    v2 = corpus_version_id(build_corpus(cp, pp))
    assert v1 == v2


def test_corpus_version_bumps_when_distractor_changes(tmp_path):
    cases = [{"case_id": "C1", "task": "t", "cohort": "paid",
              "question": "q?", "gold_answer": "a",
              "gold_contexts": ["g"], "distractor_pool_id": "p", "distractor_tier": 1}]
    cp1, pp1 = _write_fixture(tmp_path / "a", cases,
                              [{"pool_id": "p", "tier": 1, "doc_id": "d", "text": "v1"}])
    cp2, pp2 = _write_fixture(tmp_path / "b", cases,
                              [{"pool_id": "p", "tier": 1, "doc_id": "d", "text": "v2"}])
    assert corpus_version_id(build_corpus(cp1, pp1)) != corpus_version_id(build_corpus(cp2, pp2))
```

### 2.8 Expected suite report (fixture, directional)

```
# RAG suite report
corpus_version_id: `sha256:...`
cases: 24

## Overall
- hit@k: 18/24
- cases with ≥1 distractor in top-k: 15/24

## By task
- task=account_recovery: n=3, hit@k=0.67, distractor_top=2
- task=loyalty_program: n=3, hit@k=1.00, distractor_top=1
- task=order_status: n=5, hit@k=0.60, distractor_top=4
- task=payment_update: n=4, hit@k=0.75, distractor_top=2
- task=return_eligibility: n=6, hit@k=0.83, distractor_top=4
- task=shipping_eta: n=3, hit@k=0.67, distractor_top=2

## By cohort
- cohort=free: n=8, hit@k=0.75, distractor_top=5
- cohort=internal: n=4, hit@k=0.75, distractor_top=2
- cohort=paid: n=12, hit@k=0.75, distractor_top=8

## By distractor_tier
- distractor_tier=1: n=8, hit@k=0.88, distractor_top=4
- distractor_tier=2: n=10, hit@k=0.70, distractor_top=7
- distractor_tier=3: n=6, hit@k=0.67, distractor_top=4
```

The shape of the report matters more than the exact numbers: hit@k falls as distractor tier rises, and the cohort rollup shows no large divergence (which would be a bias signal to investigate per mod-111).

## 3. Validation steps

1. **Content-hash stability**: `pytest suite/tests -q`. `test_corpus_version_is_stable` and `test_corpus_version_bumps_when_distractor_changes` both pass.
2. **Fixture lint**: every case has `task`, `cohort`, `gold_contexts` (non-empty), and `distractor_pool_id`. Add a `scripts/lint_cases.py` that asserts those fields and that `distractor_tier` is in `{1, 2, 3}`.
3. **Task-mix check**: the case counts per task match the configured mix within ±1 (24 cases is small; large deviations are accidental). Compare against a documented target.
4. **Distractor pool reachability**: for every `distractor_pool_id` referenced in cases, the pool file has at least one row at every tier `1..distractor_tier` for that case.
5. **Dry-run on a fresh corpus**: `python -m suite.run_suite --cases ... --pool ... --out out/`. Suite completes; the report shows a monotonically-decreasing or flat `hit@k` from tier 1 → 3.
6. **Distractor presence**: at least 50% of cases should have at least one distractor in the top-k on a tuned retriever; if zero, your distractors are too weak (not product-plausible).
7. **Per-cohort slice**: `hit@k` per cohort does not vary by > 10 points absolute; larger divergence is a bias signal and feeds mod-111.
8. **Version-id write-through**: every row in `suite_run.jsonl` carries `corpus_version_id`. A dashboard that filters by that id returns only verdicts produced on that corpus.
9. **Downstream integration**: pipe `suite_run.jsonl` into the exercise-02 attribution harness; retrieval-class rate should correlate with cases where `hit_at_k == 0`.

## 4. Rubric / review checklist

| #   | Criterion                                                                                                 | Pass                                                                 | Fail                                                      |
| --- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| R1  | Cases are drawn from product tasks; task mix is documented and traceable to a traffic slice.              | Each case tagged with `task`; mix documented in README.              | Open-domain / Wikipedia-style questions.                  |
| R2  | Distractors are graded (tier 1 / 2 / 3) and each tier has a precise construction rule.                    | Pool file carries `tier`; tier definitions documented.                | Distractors are undifferentiated random noise.            |
| R3  | Every case has a gold answer AND at least one gold context; retrieval can be scored.                      | Every case has non-empty `gold_contexts` and `gold_answer`.          | Cases without a gold are mixed in.                         |
| R4  | Distractor pool is product-plausible (would survive a cosine floor).                                       | Each distractor references a real product entity or shape.          | Distractors are random Wikipedia / Lorem ipsum.           |
| R5  | Corpus is content-addressed; distractor edits bump the version id.                                        | `corpus_version_id` tests pass.                                      | Corpus is addressed by filename or date.                   |
| R6  | Suite output is sliced by task, cohort, and distractor tier.                                              | Report has three rollup sections.                                    | One global hit@k number only.                              |
| R7  | At least 50% of cases get ≥1 distractor in top-k on the reference retriever.                              | Audit confirms the rate.                                              | Distractors never surface; retriever not exercised.        |
| R8  | Cohort mix matches the configured target; any > 10pt hit@k gap by cohort is flagged, not hidden.          | Cohort report labels gaps.                                            | Cohort rollup absent or averaged.                          |
| R9  | Dataset follows mod-110 ex-01 schema: `dataset_version_id`, lineage in keys.                              | Every suite row carries the version id.                               | Version info only in git history.                          |
| R10 | Cases link to real policy / data (even if fixture-sourced), not fabricated numbers or fake citations.     | Each gold context references an exercise-local policy name.           | Gold contexts cite made-up URLs / documents.               |

Hard-required: R1, R2, R3, R4, R5. A passing submission is 8+ of 10.

## 5. Common mistakes

- **Random-noise distractors.** A corpus padded with Wikipedia paragraphs trains nothing; a tuned retriever filters them on cosine similarity and the suite reads as "perfect". Distractors must share enough shape with the gold to ride into top-k.
- **One mega-task fixture.** A 24-case suite that is all "return eligibility" tests one surface of the retriever. Mix tasks in the proportion you care about; slice the report by task.
- **No cohort labels.** A `paid` vs `free` cohort gap in hit@k is a product fairness signal (mod-111 covers the eval side). If you don't label the cohort, you can't see the gap.
- **Fabricated gold contexts.** Writing "see Returns Policy §42.3" when no such section exists corrupts groundedness later — the generator will cite §42.3 and look ungrounded. Only cite policy sections the fixture actually contains.
- **Hard-coding the corpus path.** Content-address the corpus so every verdict pins the exact distractor set it was produced on. This is mod-110 ex-01 lineage applied at the retrieval plane.
- **Distractors that are actually alternatives.** A "distractor" that answers the question in a different-but-valid way is not a distractor — it's a second gold context. Keep gold and distractor disjoint.
- **Suite that only measures hit@k.** Hit@k is a floor; `precision@k` and the attribution split (exercise-02) are what you grade on. Report all three.
- **Not versioning the retriever.** If you change embedding model or `k`, you're running a different experiment. Record the retriever version on every row.
- **One-shot questions only.** Real product traffic has multi-turn follow-ups. At least tag single-turn vs multi-turn so the dashboard can slice.
- **Treating the fixture as production ground truth.** 24 cases is a smoke test; a release decision should rest on a larger, versioned suite plus online eval (mod-107). Document the fixture's scope.
- **Ignoring data-poisoning risk.** OWASP ML Top 10 `ML02` (data poisoning) and MITRE ATLAS `AML.T0051` / `AML.T0057` (RAG poisoning) make distractor design a safety concern, not just an eval concern. Flag any distractor that mimics a real jailbreak pattern for mod-108 review.

## 6. References

- RAGAS documentation — retrieval metrics `context_recall`, `context_precision` used by downstream exercise-02 on this suite, <https://docs.ragas.io/>.
- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MAP 3.2` (contextual relevance of test data), `MEASURE 2.5` (data representativeness), applied to the task-mix and cohort rules.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML02` (data poisoning) frames distractor design as a safety concern.
- MITRE ATLAS, <https://atlas.mitre.org/> — `AML.T0057` (poisoning retrieval / RAG) describes the adversarial shape some tier-3 distractors mimic; see mod-108 for the safety eval.
- Local exercise reader: `lessons/mod-105-rag-eval-app-layer/exercises/exercise-03-product-shaped-rag-suite-with-distractors.md`.
- Related solutions in this module: exercise-01 supplies the triad metrics applied to this suite; exercise-02 supplies the attribution labels; exercise-04 reuses this fixture as the input for noise-sensitivity measurements.
