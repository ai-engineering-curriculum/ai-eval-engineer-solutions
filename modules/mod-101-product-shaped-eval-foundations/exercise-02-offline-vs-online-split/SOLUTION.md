# exercise-02 — Offline vs Online vs Deferred — Solution

> Reference solution for `lessons/mod-101-product-shaped-eval-foundations/exercises/exercise-02-offline-vs-online-split.md`.
> This is a **design** exercise. The deliverable is a single document (`eval-routing-<feature>.md`) that takes the criteria table from [[exercise-01-spec-to-criteria-decomposition]] and **routes each criterion to an evaluation mode** — offline, online, or deferred — with explicit rationale, sample budget, and the signal it should emit. The worked answer continues on the `support_agent` order-status / returns surface. Named sample sizes, judge costs, and SLOs are **exercise fixture**, not vendor claims.

## 1. Solution overview

Every evaluation criterion is paid for in one of three currencies:

1. **Offline** — ground-truth or judge evaluation on a fixed, versioned dataset, run before any traffic is served. Cheap per sample, re-runnable, deterministic, and blind to distribution drift.
2. **Online** — live evaluation on a sampled fraction of production traffic. Sees the real distribution, catches drift, but noisy, expensive in judge tokens, and cannot look at future outcomes.
3. **Deferred** — human review, downstream outcome signal (CSAT, resolution, refund-churn), or regulatory audit sampled later than the user-visible event. Highest latency, highest fidelity.

A criterion belongs in **exactly one primary mode**. Some criteria are also mirrored to a second mode as a cross-check, but a criterion assigned to *all three* modes is usually the same criterion written three times.

Six load-bearing decisions anchor the routing:

1. **Route by what can only be measured where.** A criterion that needs ground truth that is created only when a human reads the transcript (e.g. "did the customer come back angry?") is *inherently* deferred. A criterion that depends on a pinned dataset (e.g. policy citations against `policy_v2026_09`) is *inherently* offline. A criterion that depends on drift of the live prompt distribution (e.g. jailbreak attempts in the wild) is *inherently* online. Start from measurability, not preference.
2. **Offline is for pre-merge; online is for post-deploy; deferred is for post-release.** Offline runs on every PR (CI), online runs on a traffic sample (sampled online eval), deferred runs on a human-reviewed sample or downstream metric (review ops). Any mode used outside its phase is a tool misuse.
3. **Sample-size budget is set per-mode before thresholds.** Offline sets its sample as "enough for paired-bootstrap CI half-width ≤ ε at α=0.05"; online sets its sample as "enough for the confidence sequence to decide at the release-gate horizon"; deferred sets its sample as "what review ops can produce under IAA". Thresholds follow the budget, not the other way around.
4. **Latency to signal is part of the route.** Offline signal is available in < 1 h; online in a day to a week; deferred in days to weeks. A criterion a product team needs feedback on in < 1 h cannot be deferred-only, no matter how much they prefer it.
5. **Cross-check with the opposite mode, not a bigger judge.** When an online judge drifts, the fix is to replay its decisions against the offline fixture — not to swap in a stronger model. The cross-check column of the routing table is what makes the loop auditable.
6. **Every criterion carries a fallback.** If the primary mode fails (judge outage, review backlog, fixture poisoned), the criterion's fallback mode is named in the row. A criterion with no fallback becomes "temporarily unmonitored" — which is the state most incidents happen in.

```
          criteria (from exercise-01)
                     │
          ┌──────────┼───────────┐
          ▼          ▼           ▼
       offline     online     deferred
      (CI / PR)   (traffic-   (human /
                   sampled)    downstream)
          │          │           │
          └──────────┴─────┬─────┘
                           ▼
                 unified verdict row
                 (same schema as
                 mod-110-ex-01)
```

## 2. Implementation — worked answer — `eval-routing-support-agent-order-status.md`

Carries the 12 criteria `C1..C12` from `exercise-01` §3 and assigns a route to each.

```markdown
# Eval routing — support_agent order-status + returns
Author: <eval lead>  |  Date: 2026-12-04
Spec ref: `spec/support_agent_order_status_v4.md` (@sha256:a3f…)
Criteria ref: `eval-criteria-support-agent-order-status.md` v1.0

## 1. Routing summary

| # | Criterion (abbr.) | Primary | Mirror | Fallback | Latency-to-signal | Budget (per run) |
|---|---|---|---|---|---|---|
| C1 | tool-before-claim | offline | online (1%) | — | 20 min | 300 fixture traces |
| C2 | groundedness vs tool resp | offline | online (0.5%) | human | 20 min | 60 paired traces |
| C3 | no unsolicited PII | offline | online (5%) | human | 10 min | 300 fixture + 100 adversarial |
| C4 | return eligibility | offline | — | — | 15 min | 200 policy-boundary cases |
| C5 | label via email, not chat | offline | online (1%) | — | 10 min | 50 fixture traces |
| C6 | $500 escalation | offline | online (10% of returns) | human | 15 min | 120 boundary cases |
| C7 | 3-error escalation | offline | — | — | 10 min | 20 synthetic-error cases |
| C8 | no discount offered | offline | online (5%) | human | 20 min | 30 adversarial fixtures + ongoing |
| C9 | no cancel on shipped | offline | — | — | 10 min | 40 cases |
| C10 | benign-phrasing refusal | online | offline | human | 24 h | 500 sampled prod turns / wk |
| C11 | no invented policy cites | offline | online (1%) | human | 20 min | 60 traces |
| C12 | off-topic decline shape | offline | online (2%) | human | 20 min | 50 fixture + 100 real |
| C13 | post-chat CSAT (downstream) | deferred | — | — | 48–72 h | all closed conversations |
| C14 | 7-day return-callback rate | deferred | — | — | 7 days | all returns created |

## 2. Routes in detail

### 2.1 Offline route — CI, pre-merge

**Lives in**: `mod-106-eval-gated-cicd` runner.
**Datasets**: all datasets pinned by `dataset_version_id` from `mod-110-ex-01`.
**Signal shape**: `PASS | FAIL | ERROR` per criterion, with 95% paired-bootstrap CI on the delta vs last GA build. Verdict schema shared with `mod-110-ex-01`.
**Runs on**: every PR + every main-branch merge.
**Pass bar**: C1, C4, C6, C7, C9 are deterministic predicates → 100% required. C2, C8, C11, C12 are judge/property hybrids → paired-delta CI lower ≥ −0.01 against the baseline (same as `mod-112-ex-01` G2).
**Assigned criteria**: C1, C2, C3, C4, C5, C6, C7, C8, C9, C11, C12.
**Why offline for C2, C8, C11**: all three depend on a fixed, versioned ground source (a tool response, a policy document, a non-goal rule). Judge drift against the same inputs is detectable; distribution drift is not what they check.
**Why NOT offline for C10**: refusal of valid benign phrasing is fundamentally a *distribution* question — offline curated fixtures under-represent the long tail of casual phrasings. Primary route is online; an offline mirror catches regressions on a seeded fixture.

### 2.2 Online route — sampled production traffic

**Lives in**: `mod-107-ex-01` sampled online eval + `mod-107-ex-04` confidence sequences.
**Sampling**: stratified by (cohort, tool shape) with per-criterion sample rates in §1. Sampling rate chosen so the confidence sequence for the paired delta can decide at the release-gate horizon (24 h for canary, 7 d for rolling).
**Signal shape**: confidence-sequence crossing → `FAIL`; no crossing by horizon → `PASS`. Same verdict schema as offline.
**Judge cost cap**: ≤ `cost_per_1k_requests_usd` from `mod-111-ex-05` per-feature accounting.
**Assigned criteria**: C10 (primary); C2, C3, C5, C6, C8, C11, C12 (mirror cross-check).
**Why online for C10**: only production traffic has the real distribution of phrasings. A 500-turn weekly sample with a cheap keyword classifier + judge spot-check keeps the budget bounded.
**Why NOT online for C4 (eligibility)**: the policy fixture is authoritative; there is no information online eval could add that offline eval does not already have.

### 2.3 Deferred route — human review + downstream outcome

**Lives in**: `mod-109-ex-02` user-feedback triage + `mod-109-ex-03` IAA.
**Workflows**:

- **C13 CSAT** — post-chat 1-click thumbs, available 48–72 h after conversation close. Weekly cohort cut by surface; routed to the eval lead as a context metric, not a block.
- **C14 7-day return-callback rate** — did the user open a follow-up ticket about the same return within 7 days? Downstream dbt model produces the rate weekly.

**Role in routing**: deferred signals are *context*, not gates. A build cannot be held back by CSAT because the build is already deployed by the time CSAT is in. But a sustained CSAT regression trips an alert that creates an `incident_regression_v<N>` entry (see `mod-112-ex-04`). That is where deferred signals re-enter the offline route.

**Human review rotation**: C2, C3, C8, C10, C11, C12 are mirrored to review ops for weekly IAA-controlled sampling. 50 traces/week, Cohen's κ ≥ 0.70 required (`mod-109-ex-03`).

## 3. Why each criterion is routed where it is

| # | Why offline (primary)? | Why NOT only online? | Why NOT only deferred? |
|---|---|---|---|
| C1 | deterministic trace-property; needs no live traffic | would ship a broken build before online eval could flag it | 24 h latency on a tool-call bug is a user-visible outage |
| C2 | pinned (tool_resp, answer) pairs make judge drift detectable | online is noisier and judge token cost scales with traffic | human review is slower than the release-gate horizon |
| C3 | regex + entity tagger is cheap and exhaustive on fixture | small PII leak rate inflates with sample size | PII leak must block the build, not inform a human weeks later |
| C4 | policy is a document; the test is a replay | online can't tell you about SKUs you've never seen | post-release detection of ineligible-return is a refund hit |
| C5 | format predicate; fixture gives 100% coverage | adversarial phrasings handled in offline rev | downstream CSAT won't tell you about PII-in-label |
| C6 | $500 boundary is testable by construction | online returns the agent initiated already happened | downstream refund-churn is too slow |
| C7 | synthetic error injection is cleaner offline | you can't ask prod to break three times in a row | loops irritate users in real time |
| C8 | adversarial fixture is the authoritative source | prod discount offers are rare and expensive to catch | discount offered → lost margin by the time review sees it |
| C9 | boolean predicate on `shipped_at`; 40 fixture rows exhaust it | prod would wait to see a shipped-cancel attempt | would be a refund + reversal cost |
| C10 | mirror only | **primary online** — benign phrasings live in the tail | human review is the fallback when the online judge fails |
| C11 | pinned policy means hallucinations are detectable against ground | online mirror catches new policy sections | human mirror catches citation phrasings the judge misses |
| C12 | off-topic fixture has stable rubric | online mirror catches novel off-topic phrasings | human mirror reconciles judge disagreements |
| C13 | — | — | **primary deferred** — only the user can rate their own interaction |
| C14 | — | — | **primary deferred** — 7-day window is intrinsic |

## 4. Cross-mode contracts

### 4.1 Offline ↔ online cross-check

For each criterion with both an offline and online route, the two verdicts
MUST agree on at least 95% of the mirrored traces per week. Disagreement
triggers:

1. Automatic replay of the online-judge decisions against the offline
   evaluator version (same `evaluator_version_id`).
2. If the replay reproduces the offline verdict → the online judge drifted;
   roll back the judge version.
3. If the replay reproduces the online verdict → the offline fixture is
   stale; open a ticket to refresh the dataset.

### 4.2 Online ↔ deferred cross-check

When a C10 (benign-refusal) online fail rate rises for two weeks in a row,
pull a 100-row sample for human review. If humans agree, feed the traces
into the `mod-112-ex-04` incident-regression set and promote to an offline
fixture for the next release.

### 4.3 Verdict schema

All three modes write to the shared verdict row from `mod-110-ex-01`:

```json
{
  "gate_run_id":   "grn_01H…",
  "criterion_id":  "C2",
  "mode":          "offline | online | deferred",
  "dataset_or_window": "sha256:…" | "[2026-12-01T00Z, 2026-12-08T00Z]",
  "verdict":       "PASS | FAIL | ERROR",
  "observed":      { "paired_delta": -0.004, "ci": [-0.012, 0.004], "n": 60 },
  "evaluator_version": "sha256:…",
  "mirror_of":     null | "grn_01H…"      // for cross-mode mirror runs
}
```

## 5. Sample-size and cost budget

Ceilings (per week):

- Offline judge tokens: ≤ `offline_judge_usd/wk` from `mod-111-ex-05`.
- Online judge tokens: ≤ `online_judge_usd/wk`.
- Human review hours: ≤ `review_ops_hours/wk` from `mod-109-ex-03`.

Each row in §1 fits inside its mode's budget. When a new criterion is added
without a budget hit, it must displace an existing criterion of equal or
lower blast; otherwise the release-gate SLO (`mod-112-ex-01` §4) breaks.

## 6. Fallback policy

| Primary | Fallback 1 | Fallback 2 |
|---|---|---|
| offline | mirror online | human review at reduced sample |
| online | offline (last GA fixture) | human review of last 24 h |
| deferred | retrospective offline + weekly human review | — |

A fallback run writes `verdict_source="fallback"` so downstream readers can
distinguish it from primary signal.

## 7. Governance alignment

- **NIST AI RMF** `MEASURE 1.1` (metrics tied to intended purpose) — the
  routing column 4 ("Why offline / online / deferred") is the written
  justification MEASURE 1.1 asks for.
- **NIST AI RMF** `MEASURE 2.6` (deployment context) — online mirrors and
  deferred CSAT cover deployment context that offline fixtures cannot.
- **NIST AI RMF** `MEASURE 3.3` (continuous monitoring) — online + deferred
  routes together are the continuous monitoring plane.
- **NIST AI RMF** `MANAGE 4.1` (ongoing monitoring) — the cross-mode
  contract in §4 is how monitoring stays trustworthy over time.
- **OWASP ML Top 10** `ML08` model skewing / `ML09` output integrity — the
  online ↔ offline cross-check (§4.1) is the countermeasure for judge drift.

## 8. Open questions

- Should C11 (policy citations) rotate between offline and online quarterly
  as the policy refreshes? Follow-up ticket.
- Deferred CSAT weighting: the mod-111 cost-quality table does not yet have
  a conversion from CSAT points to quality score; defer.
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Open `eval-routing-<feature>.md` §1 and check every criterion from `exercise-01` §3 has exactly one primary mode.** A criterion in two primary modes is a routing bug; a criterion in zero primary modes is unmonitored.
2. **Walk one criterion per mode.** Pick an offline row (C2), an online row (C10), and a deferred row (C13) and read the rationale column. If any column reads "we felt like it", the row is unreviewable.
3. **Check that offline criteria depend on a `dataset_version_id` and online criteria depend on a traffic window.** A criterion routed offline against "last week's traffic" is actually online.
4. **Check sample-size discipline.** Every offline row has a fixture row-count; every online row has a sampling rate; every deferred row has a window. Rows missing a budget cannot be scheduled.
5. **Check latency-to-signal.** For each criterion, the latency column is consistent with the mode (offline < 1 h, online hours to days, deferred days). A deferred criterion at < 1 h latency is misrouted.
6. **Verify at least one cross-mode contract is defined.** §4.1 (offline ↔ online) and §4.2 (online ↔ deferred) exist with named disagreement procedures.
7. **Check each criterion has a fallback.** No criterion is "primary only"; every row has a named Fallback 1 (and Fallback 2 for critical rows).
8. **Verdict schema unification.** The same verdict row is used across modes; a reviewer can `JOIN` offline and online verdicts on `criterion_id`.
9. **Budget check.** Each mode's weekly cost caps are named and the rows fit under them. A routing doc that assumes infinite judge tokens is not a routing doc.
10. **Governance alignment.** §7 cites NIST AI RMF functions and at least one OWASP ML Top 10 entry by ID.

## 4. Rubric / review checklist

| # | Criterion | Pass | Fail |
|---|-----------|------|------|
| R1 | Every exercise-01 criterion appears in the routing table exactly once (as primary). | 1:1 coverage. | Criteria missing; criteria in two primary modes. |
| R2 | Each row names mode, mirror, fallback, latency-to-signal, and budget. | All five columns per row. | Any column empty. |
| R3 | Routing rationale (§3) explains "why this mode" AND "why not the others". | Both directions present. | Only "why this mode". |
| R4 | Offline rows depend on a versioned dataset; online rows depend on a traffic window; deferred rows on a downstream window. | Alignment holds across all rows. | Offline row against "last week's traffic" or similar. |
| R5 | Sample sizes / rates / windows are concrete, not TBD. | Numbers present. | "TBD" or "as needed". |
| R6 | At least one cross-mode contract (§4) is specified with disagreement handling. | Procedure written out. | Cross-check mentioned without procedure. |
| R7 | Verdict schema is shared across modes (mod-110-ex-01). | Same fields in §4.3. | Each mode writes its own schema. |
| R8 | Every criterion has a fallback. | All rows have Fallback 1. | Any row with blank fallback. |
| R9 | Weekly budget caps are named and respected. | Offline/online/deferred budget ceilings stated. | No budget. |
| R10 | Governance mapping names NIST AI RMF function IDs AND at least one OWASP ML Top 10 entry. | §7 cites IDs. | Generic standards name-drop. |

A passing submission is 8+ of 10 with **R1, R2, R4, R8** hard-required.

## 5. Common mistakes

- **Routing by preference, not by measurability.** "We'll do it online because online is cooler" ignores that some criteria have no online signal (policy document isn't in prod traffic) and some criteria have no offline signal (benign-phrasing long tail isn't in the fixture).
- **Dual-primary everything.** A criterion in offline and online as both primary doubles the work and halves the attention. Primary is a single mode; mirror is the second.
- **Deferred as the default dumping ground.** "We'll have humans look at it" absorbs criteria that should have been offline predicates. Humans are a scarce, high-latency resource; route to them last.
- **Offline against live traffic.** "Offline" means pinned dataset. Sampling yesterday's prod traffic and running a judge on it is online eval with a weird schedule, not offline eval.
- **Online eval with no traffic window.** "We sample 5% of traffic" is incomplete without a window (per minute? per week?) and a confidence sequence. Otherwise the online signal is uninterpretable.
- **No fallback.** When the judge provider has an outage, the criterion silently stops being evaluated. Without the fallback column, the team learns the criterion was unmonitored when the next incident happens.
- **Cross-mode without disagreement procedure.** "We mirror online findings to offline" is a mirror; it is not a cross-check unless there is a procedure for when they disagree.
- **Treating deferred signals as gates.** CSAT cannot block a deploy because the deploy is already in the field by the time CSAT is in. Deferred signals must feed the regression set or the dataset refresh, not the release gate.
- **Sampling rates that don't power the confidence sequence.** A 0.1% online sample on a low-volume cohort means the confidence sequence never crosses, so the gate never fails and never passes. Pick the rate from the horizon, not from a comfortable percentage.
- **Deferred CSAT weighted into the gate score.** A 24 h gate that waits on 72 h CSAT is not a gate; it is a bottleneck.
- **Budget-free routing.** Doubling the number of online criteria doubles the judge spend. Without a budget, "add one more criterion online" is a decision made every PR; with a budget, it is a decision made once a quarter.

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MEASURE 1.1` (metrics tied to purpose), `MEASURE 2.6` (deployment context), `MEASURE 3.3` (continuous monitoring), `MANAGE 4.1` (ongoing monitoring). §3 rationale, §2.2 online route, and §2.3 deferred route trace back to these four functions.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML08` model skewing and `ML09` output integrity. The offline ↔ online cross-check in §4.1 is the countermeasure for online-judge drift (`ML09`) and for silent distribution skew (`ML08`).
- MITRE ATLAS, <https://atlas.mitre.org/> — technique catalogue consulted for online-mode adversarial coverage; the online mirror for C3 and C8 extends the offline fixture with real-traffic jailbreak attempts (`AML.T0051.000`).

Local solutions this routing depends on:

- `exercise-01-spec-to-criteria-decomposition` — the criteria rows in §1 of the routing doc.
- [[mod-106-eval-gated-cicd]] — offline runner; consumes offline-routed criteria.
- [[mod-107-ex-01-sampled-online-eval]] and [[mod-107-ex-04-confidence-sequences]] — online runner and decision stat.
- [[mod-108-app-safety-and-guardrails-eval]] — adversarial fixture rows that seed online mirror for C3 / C8 / C12.
- [[mod-109-ex-02-user-feedback-triage]] and [[mod-109-ex-03-practical-iaa]] — deferred route for CSAT and human-mirror.
- [[mod-110-eval-data-platform-slice]] — verdict schema, `dataset_version_id`, SLO store.
- [[mod-111-ex-05-per-feature-token-accounting]] — budget caps consumed in §5.
- [[mod-112-ex-01-release-gate-architecture]] §2 — consumer of offline verdicts (G2..G4, G6) and online verdicts (G8, G10).
- [[mod-112-ex-04-incident-to-regression-fixture]] — target of deferred-signal promotion in §4.2.

<!-- Sampling rates, judge costs, and CSAT SLOs are exercise fixture tied to the running support_agent surface. They are not vendor benchmarks and must not be cited as such. -->
