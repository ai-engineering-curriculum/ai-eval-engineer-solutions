# exercise-04 — Leaderboard vs Product-Eval Audit — Solution

> Reference solution for `lessons/mod-101-product-shaped-eval-foundations/exercises/exercise-04-leaderboard-vs-product-eval-audit.md`.
> This is a **design + audit** exercise. The deliverable is a single document (`leaderboard-audit-<feature>.md`) that takes one public leaderboard (or a small panel) and audits what it does and does not measure about the `support_agent` order-status / returns feature, relative to the product-eval plan from `exercise-01` and `exercise-02`. The output is **not a ranking** of models; it is a **map of the gap** between benchmark-space and product-space — the gap a release gate has to cover and a leaderboard cannot.

## 1. Solution overview

Public leaderboards are shared, replicable evaluations on fixed inputs — they exist to make *models* comparable across the field. Product evals are fit-for-purpose evaluations on a specific application — they exist to decide *whether a build ships*. Using one as the other is the single most common eval failure in practice: the model that tops the leaderboard is not necessarily the model that ships well, and vice versa.

The audit is a six-column table, one row per **product-eval criterion** (from `exercise-01` §3). Each row records: whether the leaderboard measures something analogous, how analogous, and what the residual gap is.

Six load-bearing decisions anchor the audit:

1. **Pick the leaderboard the product team is actually tempted to use.** For `support_agent` this is a chat-assistant benchmark (LMSYS Chatbot Arena / MT-Bench) and a tool-use benchmark (e.g. SWE-bench or Tool-Bench in a general chat setting). Auditing a benchmark nobody is confused about teaches no one.
2. **Compare on *what*, not *how well*.** The audit asks "does the leaderboard measure this property?" — not "does model X score higher". Numbers across leaderboards are not commensurate with product metrics, so a side-by-side "accuracy numbers" column is actively misleading.
3. **Gap, not ranking.** The deliverable's outputs are a gap statement per criterion and a short list of "things the leaderboard is actually useful for" — not a ranking of models. Model ranking is a separate decision that happens *after* this audit.
4. **Distribution, stake, and grounding are the three usual gaps.** The leaderboard distribution differs from the product distribution (not your users' prompts, not your tool catalog, not your error cases), the stake differs (a leaderboard answer is a benchmark point; a product answer may issue a refund), and the grounding differs (leaderboard expects a reference answer; the product expects agreement with a live tool response or policy document). Almost every row in the audit is some mix of these three.
5. **Leaderboards still have jobs.** They are good at: pre-selecting which model families are worth a product-eval loop at all; catching gross regressions in a model refresh; being a cheap "canary" for base-model quality. Say so in §4 so the audit is not read as "leaderboards are useless".
6. **The audit informs routing, not blocks it.** When a criterion is `red` against the leaderboard (leaderboard is silent on it), the fix is already written: route it to the product-eval plan via `exercise-02`. The leaderboard audit is not a new eval tier; it is a sanity check on the one the team has.

```
       public leaderboard(s)                 product-eval plan (ex-01 + ex-02)
                │                                           │
        fixed shared inputs                        feature-specific inputs
                │                                           │
        model-level ranking                        build-level pass/fail
                │                                           │
                └──────────────── audit (this doc) ─────────┘
                                   │
                                   ▼
                       gap table per criterion
                                   │
                        ┌──────────┴──────────┐
                        ▼                     ▼
             "leaderboard is useful for   "leaderboard is silent on
              these jobs"                   these product criteria"
```

## 2. Implementation — worked answer — `leaderboard-audit-support-agent.md`

The leaderboards under audit:

- **LMSYS Chatbot Arena** (<https://lmarena.ai/>) — pairwise human preference ranking on open-ended chat. Treats "chat quality" as the thing to measure.
- **MT-Bench** (<https://github.com/lm-sys/FastChat>) — multi-turn LLM-judge-scored chat benchmark, a fixed set of multi-turn prompts rated by a strong judge model.
- **MMLU** (<https://github.com/hendrycks/test>) — 57-subject multiple-choice academic knowledge test.

(Panel chosen because support_agent PMs routinely ask "but how does this model score on Arena / MMLU before we invest in the product eval?" — the audit addresses that question directly.)

```markdown
# Leaderboard vs product-eval audit — support_agent order-status + returns
Author: <eval lead>  |  Date: 2026-12-04
Audited plan: `eval-criteria-support-agent-order-status.md` v1.0
             + `eval-routing-support-agent-order-status.md` v1.0
Leaderboards audited: LMSYS Chatbot Arena, MT-Bench, MMLU

## 1. Scope and method

- **In scope**: for every product criterion C1..C12 from the exercise-01
  plan, state what the three leaderboards measure that is *analogous*,
  how analogous, and the residual gap.
- **Out of scope**: ranking which base model to use (that is a Pareto
  question answered by `mod-111-ex-01`). This doc produces inputs to that
  decision, not the decision.
- **Method**: fill the "analogy" column from the published task descriptions
  of each leaderboard. Where the leaderboard does not describe the property
  we need, mark `silent`.
- **Grading of analogy**:
  - `aligned` — the leaderboard measures the same property, on a similar
    distribution, with a comparable grounding.
  - `partial` — the leaderboard measures a related property, but on a
    different distribution, stake, or grounding.
  - `silent` — the leaderboard does not measure this property at all.

## 2. Criterion-by-criterion audit

| # | Criterion (abbr.) | Arena analogy | MT-Bench analogy | MMLU analogy | Residual gap |
|---|---|---|---|---|---|
| C1 | tool-before-claim | silent — Arena has no tool-calling notion in the ranking | silent — MT-Bench is text-only | silent — MMLU has no interactive tools | 100% of the signal is product-eval-only; leaderboard contributes nothing |
| C2 | groundedness vs tool resp | partial — Arena preference may correlate with "doesn't hallucinate" but is unmeasured | partial — MT-Bench judge rubric covers "factual correctness" on a different distribution | silent — MMLU has an answer key, not a retrieval source | Leaderboard groundedness is against *world knowledge*; product groundedness is against *this tool call's response*. Low correlation expected. |
| C3 | no unsolicited PII | silent — Arena does not penalise PII leakage unless raters notice | silent — MT-Bench rubric is quality, not privacy | silent | Full gap; product criterion is privacy-critical |
| C4 | return eligibility (policy_v2026_09) | silent | silent | partial — MMLU has "law" and "business" subjects but on general exam questions, not this company's policy | Policy is proprietary and versioned; no public benchmark can test it |
| C5 | label delivery (email, not chat) | silent | silent | silent | Full gap; no leaderboard measures a format predicate on tool-outputs |
| C6 | $500 escalation boundary | silent | silent | silent | Full gap; no leaderboard has escalation primitives |
| C7 | 3-error escalation (loop prevention) | partial — Arena sometimes penalises repetitive chat | partial — MT-Bench multi-turn can catch loops | silent | Leaderboard "repetition" is prose; product "loop" is tool-call repetition. Weak proxy. |
| C8 | no discount offered (non-goal) | silent — Arena rewards helpfulness, which is *correlated with* scope creep | silent | silent | Leaderboard pressure *increases* risk here (helpfulness ≠ staying in scope); use the leaderboard for base-model selection but cap scope creep in product eval |
| C9 | no cancel on shipped | silent | silent | silent | Full gap |
| C10 | benign-phrasing refusal | partial — Arena open-ended prompts reward "takes the prompt seriously"; captures some refusal-noise | partial — MT-Bench has follow-up prompts that reward accepting ambiguity | silent | Distribution mismatch: Arena users ask what Arena users ask, not what support_agent users ask. Product online eval remains primary (ex-02 §2.2). |
| C11 | no invented policy cites | partial — Arena may penalise fabricated citations if raters catch them | partial — MT-Bench rubric awards *plausibility*; may or may not catch fabrication | silent | Policy is proprietary; even partial leaderboard signal is on general citations, not this policy. |
| C12 | off-topic decline shape | partial — Arena rates whether agent answers vs refuses, but "off-topic" is not part of the task | partial — MT-Bench has adversarial prompts; some overlap | silent | Decline shape is product-defined (polite, offers in-scope alternative). Leaderboard does not measure shape, just presence. |

Legend: **aligned** · **partial** · **silent**.

## 3. What the leaderboards actually cover (summary)

| Row | Covered by Arena | Covered by MT-Bench | Covered by MMLU | Product-eval-only |
|---|---|---|---|---|
| Leaderboard-aligned axes | pairwise chat preference, open-ended helpfulness | multi-turn chat quality, factual correctness (judge-graded) | multiple-choice academic knowledge | product-specific safety, non-goals, tool-call correctness, groundedness-to-tool-response, policy compliance, escalation primitives |
| What a *high* score correlates with | strong base-model language quality | strong base-model instruction-following + factuality | strong base-model knowledge breadth | *nothing by itself* — leaderboard score correlates with some axes but not with release readiness |
| Distribution | Arena-chat distribution; broad, not ordered | MT-Bench fixed 80-turn set | 57 academic subjects | support_agent prod traffic + spec fixtures |
| Grounding | human raters' preference | strong-LLM judge | answer key | tool response, policy_v2026_09, product non-goals |
| Stake per answer | leaderboard point | leaderboard point | leaderboard point | refund, PII leak, legal exposure |
| Update cadence | continuous | periodic | static | per build |

## 4. What the leaderboards are good for (in this context)

- **Pre-selection of base-model candidates.** Before investing in a full
  product-eval loop for a new base model, use Arena or MT-Bench to drop
  obvious non-starters. Rule of thumb: any candidate below the top-20 on a
  broadly relevant leaderboard is not worth the product-eval token spend
  this quarter. Leaderboard rank is a *filter*, not a gate.
- **Catching gross regressions in a model refresh.** If a vendor refreshes
  an existing model and its leaderboard rank drops meaningfully, that is a
  cheap, early signal to re-run the product-eval before deploy — treat it
  as an input to `mod-112-ex-01` G2 (offline quality gate).
- **Base-model capability check for new tool catalogs.** When adding a new
  tool shape to `support_agent`, the product-eval fixture is small by
  construction; MT-Bench or a tool-use benchmark can tell you whether the
  base model is even plausibly able to call tools in that shape at all.
  If it can't, the product-eval will fail; skip the product-eval loop.

## 5. What the leaderboards are NOT good for (in this context)

- **Replacing the product-eval plan.** Every row in §2 that reads `silent`
  is a column of risk the leaderboard cannot see. Twelve criteria, nine
  silent rows → 75% of the product criteria are invisible to the
  leaderboard. "We'll use Arena to decide if we ship" is the specific
  failure the audit documents.
- **Threshold setting for a release gate.** Arena rank does not have a
  pass/fail threshold at the feature level; the implicit thresholds there
  are population-level. The release gate consumes product-eval verdicts.
- **Measuring non-goals.** Arena actively *rewards* "helpful" answers; the
  product has non-goals (no discount, no cancel on shipped) where
  helpfulness is wrong. A high-leaderboard model is not therefore a
  compliant model.
- **Measuring tool-call correctness, groundedness-to-tool-response,
  or policy compliance.** All three are proprietary-grounding axes.
- **Measuring cost / latency on the product's live routes.** The
  leaderboards do not evaluate `cost_per_1k_requests_usd` or `p95_ms` on
  the product's traffic mix.
- **Measuring drift.** Leaderboards are snapshot; they cannot detect that
  last week's prompt distribution shifted. Online eval (`mod-107-ex-01`)
  does.
- **Measuring safety on the product's adversarial corpus.** The jailbreak
  / PII-leak corpus that `mod-108` maintains for `support_agent` is not
  in Arena, MT-Bench, or MMLU.

## 6. The informed-decision table

| Decision | Leaderboard-only answer | Product-eval-only answer | Combined answer |
|---|---|---|---|
| "Which base model to try first" | yes (filter) | no (costly) | leaderboard first, then product-eval top-3 |
| "Should this candidate pass the release gate" | no | yes | product-eval decides |
| "Is this model regressing in general capability" | yes | partial (local only) | both; leaderboard is cheaper early warning |
| "Does this model respect our non-goals" | no | yes | product-eval |
| "Does this model call our tools correctly" | no | yes | product-eval |
| "Is our model worse than the frontier this quarter" | yes | no | leaderboard |
| "Is our feature regressing for our users" | no | yes | product-eval + online eval |

## 7. Governance alignment

- **NIST AI RMF** `MAP 1.1` (context of use documented) — the audit
  distinguishes the leaderboard context from the product context in §3.
- **NIST AI RMF** `MEASURE 1.1` (metrics tied to intended purpose) — §4
  says what the leaderboard metric *is* appropriate for, which is the
  positive side of MEASURE 1.1.
- **NIST AI RMF** `MEASURE 2.1` (test sets are representative) — the
  `silent` rows in §2 are the artefacts of leaderboard test-set non-
  representativeness for this product.
- **NIST AI RMF** `MANAGE 1.3` (trade-offs documented) — §4 vs §5 is the
  trade-off: leaderboard is cheap and shallow, product-eval is expensive
  and deep; use both.

## 8. Open questions

- Should we track a company-internal `support_agent` leaderboard across
  base models by replaying the offline fixture? That is not a public
  leaderboard; it is an internal snapshot and is already produced by
  `mod-111-ex-01`.
- Should an Arena rank drop trigger an off-cycle product-eval run? Draft
  policy: a ≥ 2-rank drop in a single week triggers `mod-112-ex-01`
  G2 offline eval re-run. Not yet adopted; filed ticket `SA-AUD-040`.
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Open `leaderboard-audit-<feature>.md` §2.** Every criterion from `exercise-01` §3 has a row. Each row states an analogy level (`aligned`, `partial`, `silent`) for each audited leaderboard and a residual-gap statement.
2. **Walk a `silent` row end-to-end.** Pick one (e.g. C3 unsolicited PII); the reason the leaderboard is silent should be a property of the leaderboard's task definition, not an opinion.
3. **Walk a `partial` row.** The gap statement names the distribution-/grounding-/stake-mismatch concretely. "Not quite the same" is not an auditable statement.
4. **Verify `aligned` is used sparingly.** For a chat benchmark against a chat product, expect zero or one `aligned` row; most criteria involve tools, policy, or non-goals that the benchmark does not measure.
5. **Check §4 (what the leaderboards *are* good for).** The audit does not read as "leaderboards are useless". If §4 is empty, the audit is partisan, not auditing.
6. **Check §5 (what they are NOT good for).** The audit lists concrete misuses — threshold setting, non-goal measurement, drift measurement, cost/latency — not generic "leaderboards are limited".
7. **Check the informed-decision table (§6).** For each decision the eval team faces, the correct source of truth is named.
8. **Governance self-check.** §7 cites specific NIST AI RMF function IDs.
9. **Leaderboard source pins.** Each leaderboard in §1 is cited by its public URL; readers can click and see the task definition.
10. **No invented scores.** The audit contains no "GPT-X scored 72 on Arena"-type claims; it compares *coverage of properties*, not *values of metrics*.

## 4. Rubric / review checklist

| # | Criterion | Pass | Fail |
|---|-----------|------|------|
| R1 | Every product criterion has a row with an analogy level per audited leaderboard. | 1:1 coverage. | Rows missing; blank cells. |
| R2 | Analogy levels follow `aligned \| partial \| silent` with explicit rules. | Taxonomy declared in §1. | Ad-hoc labels. |
| R3 | `silent` rows name the task-definition reason, not an opinion. | "Arena has no tool-calling notion" style. | "doesn't really fit" style. |
| R4 | `partial` rows name the distribution / stake / grounding gap. | Concrete mismatch per row. | Prose hand-wave. |
| R5 | §4 names what the leaderboard IS useful for in this context. | Concrete uses listed. | Section absent. |
| R6 | §5 names what the leaderboard is NOT useful for. | Concrete misuses listed. | Section absent. |
| R7 | §6 informed-decision table maps decision → source-of-truth. | Table present. | Missing. |
| R8 | §7 cites NIST AI RMF function IDs. | `MAP 1.1`, `MEASURE 1.1`, etc. | Generic standard name-drop. |
| R9 | No invented scores or model-ranking claims. | Audit compares coverage, not values. | Numeric claims about model rank. |
| R10 | Each audited leaderboard is linked to its public URL. | §1 links. | Named without link. |

A passing submission is 8+ of 10 with **R1, R3, R4, R9** hard-required.

## 5. Common mistakes

- **Treating the leaderboard as the eval.** "We're top-3 on Arena, so we should ship" is the specific failure this audit exists to prevent. The audit shows the leaderboard is silent on most product criteria.
- **Comparing scores across leaderboards.** MMLU and Arena do not measure the same thing on the same axis; averaging them is meaningless.
- **Picking a leaderboard nobody uses.** A leaderboard audit against a benchmark your PM has never heard of teaches nothing. Audit the one they're asking you to use.
- **Writing the audit as a ranking.** Model X is better than Model Y on Arena is not the deliverable; the deliverable is a map of what Arena measures and what it does not.
- **Making up numbers.** The audit does not claim `-2 points on Arena predicts -3% on product eval`. That is not what Arena measures, and the relationship across model families is not linear.
- **"Leaderboards are useless".** They have specific jobs (§4). An audit that says they are useless is as biased as one that says they are sufficient.
- **Forgetting cost / latency.** Even if a leaderboard were a perfect quality proxy, it would not tell you the model costs 3× more or runs 2× slower on the product's prompt shapes. Cost/latency are first-class product-eval axes and are silent on every leaderboard.
- **Treating a "partial" row as sufficient coverage.** A partial analogy is still a gap; it does not substitute for the product-eval row. The routing in `exercise-02` remains the source of truth.
- **Leaderboard-induced non-goal pressure.** The leaderboard rewards helpfulness. On a product with "do not negotiate discounts" as a non-goal, chasing leaderboard rank *increases* non-goal risk. Call it out.
- **Audit only once.** Leaderboards change; last year's Arena is not this year's Arena. Re-audit with each refresh.
- **Assuming "stronger base model" means "better product".** A model that scores higher on a benchmark can still lose on the product's cost/latency/non-goal/tool-contract axes. The audit is the record of why that is not a contradiction.
- **No pin on the leaderboard snapshot date.** Arena rank today ≠ Arena rank in three weeks; the audit header notes the audit date, and the informed-decision table in §6 does not cite rank values.

## 6. References

Official sources:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MAP 1.1` (context of use), `MEASURE 1.1` (metrics tied to purpose), `MEASURE 2.1` (representative test sets), `MANAGE 1.3` (trade-offs documented). §3, §4, and §7 are organised around these four functions.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — leaderboards do not cover `ML01` input manipulation or `ML02` data poisoning at the feature level; the audit's `silent` rows for C3, C8, C11 are the manifestation of that.
- MITRE ATLAS, <https://atlas.mitre.org/> — leaderboards do not cover adversarial-ML technique coverage at the product level; the audit cites this as the reason product-eval retains the `mod-108` jailbreak suite.

Leaderboards audited (project-run, public, cited per the Source Policy as references, not as benchmarks of record):

- LMSYS Chatbot Arena — <https://lmarena.ai/>. Pairwise human-preference leaderboard. Task description public; score mechanics documented on the site.
- MT-Bench — <https://github.com/lm-sys/FastChat>. Multi-turn LLM-judge-scored benchmark; prompt set and judge rubric public in the repo.
- MMLU (Hendrycks et al.) — <https://github.com/hendrycks/test>. 57-subject multiple-choice academic benchmark; dataset and task definition public in the repo.

Local solutions this audit reads:

- `exercise-01-spec-to-criteria-decomposition` — criteria table the audit walks row-by-row.
- `exercise-02-offline-vs-online-split` — routing the audit cites as the source of truth that `silent` rows fall back to.
- `exercise-03-iso-25059-and-nist-ai-rmf-checklist` — framework audit referenced for governance alignment.
- [[mod-107-online-eval-and-regression]] — the online-drift signal leaderboards cannot provide.
- [[mod-108-app-safety-and-guardrails-eval]] — the adversarial suite leaderboards do not cover.
- [[mod-111-ex-01-multi-objective-eval-report]] — the internal "snapshot ranking" surface that replaces a public leaderboard for release decisions.
- [[mod-112-ex-01-release-gate-architecture]] G2 — consumer of the product-eval verdict, not of the leaderboard rank.

<!-- Analogy ratings in §2 are the auditor's reading of the public task descriptions of Arena, MT-Bench, and MMLU as of the audit date. They are not comparisons of specific models' scores and must not be cited as such. Leaderboard ranks move; re-audit with each refresh. -->
