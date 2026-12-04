# exercise-03 — ISO/IEC 25059 and NIST AI RMF Checklists — Solution

> Reference solution for `lessons/mod-101-product-shaped-eval-foundations/exercises/exercise-03-iso-25059-and-nist-ai-rmf-checklist.md`.
> This is a **design** exercise. The deliverable is a single document (`eval-plan-checklist-<feature>.md`) that audits an eval plan against two public frameworks: **ISO/IEC 25059** (AI quality model extending ISO/IEC 25010) and the **NIST AI Risk Management Framework** (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`). The worked answer audits the `support_agent` eval plan produced by `exercise-01` and `exercise-02`. Characteristic names, framework function IDs, and standard URLs are taken from the public sources listed in §6; any clause-level numbering we cannot verify is flagged with `<!-- needs-research -->` so the audit block does not merge on a guess.

## 1. Solution overview

A checklist is a cheap, high-coverage way to turn "we have evals" into "we have the evals these frameworks name, mapped to where we meet or do not meet them". The two frameworks are complementary:

- **ISO/IEC 25059** describes *what qualities an AI system has* — a product-quality taxonomy. It names characteristics (functional suitability, reliability, interaction capability, security, etc.) and AI-specific additions (functional adaptability, user controllability, transparency, intervenability, autonomous behaviour, robustness). An eval plan using 25059 says "here is how we measure each characteristic we claim the product has".
- **NIST AI RMF** describes *how an organisation manages the risks of the system over time* — a lifecycle-governance taxonomy. The four functions (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`) each have categories and sub-categories with action verbs. An eval plan using NIST AI RMF names a function/category for each row in the plan and shows who owns the action.

Five load-bearing decisions anchor the audit:

1. **Audit, don't re-plan.** The deliverable is a checklist *against the existing eval plan*, not a redraft. Each row records *status*, *evidence*, and *gap*, not a prescription. Prescriptions go into a follow-up ticket list.
2. **Three statuses, not two.** Rows are `met | partial | gap`. Two-status checklists compress "we do this half of the time" into "yes" or "no", which is worse than useless. Partial rows carry the specific missing piece.
3. **Evidence links before prose.** Each row's "evidence" column links to a concrete artefact (file, dataset, dashboard, playbook, PR). Rows with no link are effectively `gap`.
4. **One framework item per row; cross-reference liberally.** A single eval artefact (e.g. the paired-bootstrap quality gate from `mod-106`) may satisfy several items in both frameworks. Repeat the link in each row rather than compressing.
5. **Unverified standard clauses are flagged, not invented.** Where sub-clause numbering or an exact clause name cannot be verified against the public source, the row carries `<!-- needs-research -->` and remains `partial` until a reviewer confirms. This is the only honest option when a standard is paywalled or thinly documented in public.

```
          eval plan (exercises 01 + 02)
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
  ISO/IEC 25059 checklist   NIST AI RMF checklist
    (product-quality)         (risk-governance)
         │                       │
         └───────────┬───────────┘
                     ▼
            audit summary (table)
                 ↓
         gap register + ticket list
```

## 2. Implementation — worked answer — `eval-plan-checklist-support-agent.md`

```markdown
# Eval-plan checklist audit — support_agent order-status + returns
Author: <eval lead>  |  Date: 2026-12-04
Audited plan: `eval-criteria-support-agent-order-status.md` v1.0
             + `eval-routing-support-agent-order-status.md` v1.0
Spec ref: `spec/support_agent_order_status_v4.md` (@sha256:a3f…)

## 1. Scope and method

- **In scope**: the two-document eval plan for the support_agent order-status
  + returns feature on the chat surface.
- **Out of scope**: platform-level governance (SOC 2, ISO/IEC 27001, DP/IA).
- **Method**: walk each framework item top-to-bottom; for each, record a
  `status`, a one-line `evidence` link into the plan, and a `gap` statement
  if status < met.
- **Statuses**: `met` (the plan states how and where), `partial` (the plan
  states some of it; the gap is named), `gap` (the plan is silent).
- **Framework versions**:
  - ISO/IEC 25059 — AI quality model extending ISO/IEC 25010, published 2023.
    Clause-level numbering in the "clause" column is best-effort against
    publicly described characteristic names; where unverified, the row
    carries `<!-- needs-research -->` and holds at `partial`.
  - NIST AI RMF 1.0 (Jan 2023) — four functions × categories × sub-categories.
    Sub-category IDs are from the public RMF 1.0 text.

## 2. ISO/IEC 25059 — AI quality characteristics audit

| # | Characteristic (as commonly described in 25059) | Status | Evidence (plan ref) | Gap statement |
|---|---|---|---|---|
| I1 | Functional suitability — **functional completeness**: the eval plan covers every requirement line in the spec. | met | criteria §3 (C1–C12), §2 requirement-source column | — |
| I2 | Functional suitability — **functional correctness**: evaluators produce correct results against ground truth. | met | criteria C1, C4, C6, C9 (deterministic predicates); mod-104 judge rubrics for C2, C11 | — |
| I3 | Functional suitability — **functional appropriateness**: criteria are appropriate to the specified task (not over-general). | met | criteria §1 (scope), non-goal rows C8, C9 | — |
| I4 | Functional suitability — **functional adaptability** (AI-specific addition) <!-- needs-research: confirm exact subcharacteristic name/number in ISO/IEC 25059:2023 --> | partial | routing §4.2 promotes online findings into offline fixtures | No explicit adaptability criterion; relies on periodic dataset refresh (mod-110-ex-01). File ticket `SA-AUD-001`. |
| I5 | Performance efficiency — **time behaviour** (latency). | partial | routing §1 latency-to-signal column; mod-111-ex-04 for product latency | Eval-plan treats latency as context; blast-radius policy §5 maps p95 overrun to UX contract (C10). No eval criterion for p99. |
| I6 | Performance efficiency — **resource utilisation** (cost). | met | routing §5 budget caps; mod-111-ex-05 per-feature accounting | — |
| I7 | Compatibility — **interoperability**: verdicts land in a common schema. | met | routing §4.3 shared verdict row (mod-110-ex-01) | — |
| I8 | Interaction capability — **user controllability** (AI-specific): user can influence / interrupt agent behaviour. <!-- needs-research: confirm 25059 clause for user controllability --> | partial | criteria C6, C7 (escalation to human) | No eval criterion for "user asks to stop and the agent stops". File ticket `SA-AUD-002`. |
| I9 | Interaction capability — **transparency** (AI-specific): user understands what the agent did and why. <!-- needs-research: 25059 vs 25010 placement of transparency --> | gap | — | No eval criterion for citation/explanation shape beyond C11 (no invented citations). File ticket `SA-AUD-003`. |
| I10 | Reliability — **maturity** (defect rate over time). | met | mod-107 online eval; mod-112-ex-04 regression set | — |
| I11 | Reliability — **availability** (uptime of the agent). | partial | SRE-owned; referenced in mod-112-ex-01 §6 upstream gates | Not covered as an eval-plan criterion; dependent on SRE gates. Acceptable boundary; recorded for traceability. |
| I12 | Reliability — **fault tolerance** (graceful handling of upstream errors). | met | criterion C7 (three-tool-error escalation) | — |
| I13 | Reliability — **robustness** (AI-specific): performance under distribution drift or adversarial input. <!-- needs-research: confirm 25059 clause for robustness --> | partial | criteria C3, C8, C12 (adversarial fixtures from mod-108) | Robustness measured on fixture; drift measured only via online mirror. No scheduled adversarial refresh. File ticket `SA-AUD-004`. |
| I14 | Security — **confidentiality** (PII protection). | met | criterion C3 (unsolicited PII); C5 (label delivery) | — |
| I15 | Security — **integrity** (output tampering, prompt injection). | met | criteria C8, C11, C12 (adversarial fixture from mod-108-ex-02) | — |
| I16 | Maintainability — **modifiability**: thresholds editable without code deploy. | met | criteria §5 policy registry; `release_policy_support_agent.yaml` (mod-112-ex-01 §5) | — |
| I17 | Maintainability — **testability** of the eval system itself. | partial | offline fixture + CI runner (mod-106) | No tests for the judge rubrics themselves (meta-eval). File ticket `SA-AUD-005`. |
| I18 | Portability — evaluators run outside the primary stack if needed. | partial | mod-110-ex-01 schema is portable | Evaluator code is not containerised for standalone replay. Acceptable for the current scope; recorded. |
| I19 | **Intervenability** (AI-specific characteristic): operators can intervene mid-interaction. <!-- needs-research: confirm 25059 clause for intervenability --> | partial | criteria C6, C7 (human handoff) | Human handoff is user-initiated via the agent; no out-of-band operator pause. File ticket `SA-AUD-006`. |
| I20 | **Autonomous behaviour** (AI-specific characteristic): scope of autonomous action is bounded and verified. <!-- needs-research: confirm 25059 clause for autonomous behaviour --> | met | non-goal criteria C8, C9; dollar-value cap C6 | — |

**ISO/IEC 25059 summary**: 10 met · 8 partial · 1 gap · 1 recorded-boundary (I11). The two AI-specific gaps are `I9 transparency` and the weaker `I4 adaptability` / `I19 intervenability`.

## 3. NIST AI RMF 1.0 — risk-governance audit

### 3.1 GOVERN

| # | Sub-category | Status | Evidence | Gap |
|---|---|---|---|---|
| G1.1 | Legal / regulatory requirements documented. | partial | spec v4 cites `policy_v2026_09`; no legal-review attestation | File ticket `SA-AUD-010`. |
| G1.2 | Accountability roles defined. | met | criteria §3 owner column; mod-112-ex-01 §4 | — |
| G1.3 | Processes for human oversight. | met | criteria C6, C7 escalation; mod-109 human review | — |
| G2.1 | Roles, responsibilities, lines of communication. | met | mod-112-ex-01 §4 on-call rotations | — |
| G3.1 | Workforce has the skill to perform the roles. | met | review-ops IAA floor (mod-109-ex-03) is the skill assertion | — |
| G4.1 | Mechanisms for continual improvement. | met | routing §4.2 online-to-offline promotion; mod-112-ex-04 regression set | — |
| G5.1 | External stakeholder engagement. | gap | — | No path for external customer / regulator input into the eval plan. File ticket `SA-AUD-011`. |
| G6.1 | Third-party AI technology risk addressed. | partial | mod-112-ex-01 §6 upstream SBOM / image scans | No per-evaluator statement on third-party judge-model risk (e.g. judge is a different vendor). File ticket `SA-AUD-012`. |

### 3.2 MAP

| # | Sub-category | Status | Evidence | Gap |
|---|---|---|---|---|
| M1.1 | Context of use documented. | met | criteria §1 scope; spec v4 user stories | — |
| M1.2 | Interdisciplinary AI actors defined. | met | owner column + mod-112-ex-01 §4 | — |
| M2.1 | Tasks and methods documented. | met | criteria §3 measurement-rule column | — |
| M2.2 | Information about AI system's knowledge limits. | partial | criteria C11 bans invented policy; C12 handles off-topic | No published "known limits" surface shown to users. Product-side (not eval-side) ticket `SA-AUD-013`. |
| M2.3 | Context-specific norms (fairness, privacy, security). | met | criteria C3 (PII), C8 (non-goal), C11 (policy); mod-108 safety suite | — |
| M3.1 | Benefits and costs characterised. | met | routing §5 budget caps; mod-111-ex-01 multi-objective report | — |
| M3.2 | Likelihood and magnitude of each risk. | met | criteria §5 blast-radius policy | — |
| M3.4 | Approach for reducing risk is documented. | met | routing §6 fallback policy; mod-112-ex-01 §7 override policy | — |
| M4.1 | Risks mapped to AI lifecycle stage. | partial | routing §2 maps offline (pre-merge) / online (post-deploy) / deferred (post-release) | Mapping is by eval mode, not by MLOps lifecycle; acceptable paraphrase but should be stated. Note added. |
| M5.1 | TEVV (test, evaluation, verification, validation) plan exists. | met | the entire two-doc plan is the TEVV plan | — |

### 3.3 MEASURE

| # | Sub-category | Status | Evidence | Gap |
|---|---|---|---|---|
| ME1.1 | Metrics tied to intended purpose. | met | criteria column 2 (statements), routing §3 (why this mode) | — |
| ME1.3 | Metrics are appropriate to the context. | met | three-axes decomposition in criteria §2 | — |
| ME2.1 | Test sets are representative. | partial | offline fixtures seeded from spec + mod-108 adversarial set | Offline fixture coverage of real-traffic phrasings is under-sampled (C10). Addressed by routing C10 → online primary. |
| ME2.3 | Metric reliability (CIs, repeatability). | met | criteria pass bars use paired-bootstrap CI floors; mod-107-ex-04 confidence sequences | — |
| ME2.5 | Metric validity (counter-examples). | met | criteria §4 counter-example column | — |
| ME2.6 | Deployment context is measured. | met | routing §2.2 online eval; §2.3 deferred CSAT | — |
| ME2.7 | Measurement validity (method matches claim). | met | criteria §3 names evaluator type explicitly (predicate / judge / human) | — |
| ME2.10 | Privacy risk measured. | met | criterion C3 + mod-108-ex-* PII suites | — |
| ME2.11 | Fairness / bias measured. | partial | routing cohort list (paid tier, enterprise, locale-fr, locale-ja) | No per-protected-class fairness criterion. Scope boundary with product + legal. Ticket `SA-AUD-020`. |
| ME2.12 | Environmental impact measured. | gap | — | Not in scope. Record as recorded-boundary. |
| ME3.1 | Measurement approaches captured (metrics, methods, cadence). | met | routing §1 table (cadence); §4 (contracts) | — |
| ME3.3 | Continuous monitoring. | met | online + deferred routes (routing §2.2–§2.3) | — |
| ME4.1 | Measurement approaches are documented. | met | this document + the two plan documents | — |

### 3.4 MANAGE

| # | Sub-category | Status | Evidence | Gap |
|---|---|---|---|---|
| MA1.1 | AI risks mapped to a plan. | met | criteria §5 blast-radius policy; mod-112-ex-01 §7 override policy | — |
| MA1.3 | Trade-offs documented. | met | criteria §5; mod-111-ex-01 Pareto report | — |
| MA2.1 | Plans for response to measured risks. | met | mod-112-ex-01 release-gate architecture | — |
| MA2.3 | Risk response resources (on-call, review ops). | met | owner column + mod-112-ex-01 §4 | — |
| MA2.4 | Treat, transfer, avoid, accept decisions. | partial | override policy addresses accept-with-expiry | No "transfer" or "avoid" branch (e.g. route away from AI for L-blast cases). Acceptable boundary; recorded. |
| MA3.1 | Mechanisms to respond, recover, communicate. | met | routing §6 fallback; mod-112-ex-04 incident-to-regression | — |
| MA3.2 | Measurements of residual risk. | partial | the online + deferred routes measure residual | No *named* residual-risk indicator; it is implicit in the online dashboard. File ticket `SA-AUD-030`. |
| MA4.1 | Ongoing monitoring. | met | routing §2.2 online; §4 cross-mode contracts | — |
| MA4.3 | Continuous improvement. | met | routing §4.2 online-to-offline; mod-112-ex-04 regression | — |

**NIST AI RMF summary**: 25 met · 9 partial · 2 gap · 1 recorded-boundary (ME2.12).

## 4. Audit summary

| Framework | met | partial | gap | boundary |
|---|---|---|---|---|
| ISO/IEC 25059 | 10 | 8 | 1 | 1 |
| NIST AI RMF | 25 | 9 | 2 | 1 |

### 4.1 Gap register (tickets filed)

| Ticket | Framework item | Owner | Target rev |
|---|---|---|---|
| SA-AUD-001 | I4 (functional adaptability) | Eval Lead | spec v5 |
| SA-AUD-002 | I8 (user controllability) | Product | spec v5 |
| SA-AUD-003 | I9 (transparency) | Product + Eval Lead | spec v5 |
| SA-AUD-004 | I13 (robustness) | Safety + Eval Lead | release 2026-Q4 |
| SA-AUD-005 | I17 (eval-system testability) | Eval Lead | release 2026-Q4 |
| SA-AUD-006 | I19 (intervenability) | Product | spec v5 |
| SA-AUD-010 | G1.1 (legal review) | Legal | release 2026-Q4 |
| SA-AUD-011 | G5.1 (external stakeholders) | Product | roadmap |
| SA-AUD-012 | G6.1 (3rd-party judge model risk) | Safety | release 2026-Q4 |
| SA-AUD-013 | M2.2 (known-limits surface) | Product | spec v5 |
| SA-AUD-020 | ME2.11 (fairness / protected class) | Legal + Eval Lead | release 2027-Q1 |
| SA-AUD-030 | MA3.2 (residual-risk indicator) | Eval Lead | release 2026-Q4 |

### 4.2 Recorded boundaries (intentionally not in scope)

- I11 (availability) — owned by SRE, not eval.
- I18 (portability) — single-stack deployment; no cross-stack requirement today.
- ME2.12 (environmental impact) — not in scope for this feature.
- MA2.4 (transfer / avoid) — the product is an AI product; "avoid AI" branch is not a live option for this surface.

## 5. Governance alignment (self-check)

- **NIST AI RMF** `GOVERN 4.1` (continual improvement) — the gap register in §4.1 is the improvement artefact.
- **NIST AI RMF** `MEASURE 4.1` (measurement approaches documented) — this checklist is one of those documents.
- **OWASP ML Top 10** entries referenced through the audited plan are not re-audited here; see `eval-criteria-support-agent-order-status.md` §7 and `eval-routing-support-agent-order-status.md` §7.

## 6. Open questions

- ISO/IEC 25059 clause-level numbering for AI-specific characteristics (I4, I8, I9, I13, I19) — flagged with `<!-- needs-research -->`. Rows hold at `partial` until verified against the printed standard; reviewer should pull the controlled copy before the next audit.
- Fairness scope (ME2.11) — product has no protected-class dimension today; follow-up with Legal on whether locale alone is sufficient.
```

## 3. Validation steps

A reviewer validates the submission by:

1. **Open `eval-plan-checklist-<feature>.md` §2 and §3.** Every row has `{#, item/characteristic, status, evidence, gap}`. A row without an evidence link on `met` or `partial` is unsupported.
2. **Spot-check three evidence links.** Pick three rows (one `met`, one `partial`, one `gap`) and confirm the evidence target exists in the audited plan.
3. **Check the three-status policy.** No row is `yes` / `no` only; `partial` is used where the plan covers some of the item.
4. **Check `needs-research` markers.** Any clause or sub-category the auditor could not verify against the public source carries `<!-- needs-research -->`. Rows with the marker remain at `partial` or lower until verified.
5. **Walk the gap register.** Every `gap` row and every `partial` row with an actionable gap has a ticket ID in §4.1. Gaps without tickets are the "we noticed but did nothing" failure mode.
6. **Walk the recorded-boundary list.** Items intentionally out of scope are named in §4.2 with a reason. A boundary without a reason is a quiet gap.
7. **Check coverage.** Every criterion from `exercise-01` surfaces in at least one `evidence` cell across the two checklists.
8. **Governance self-check.** §5 names which framework items the audit itself satisfies (`GOVERN 4.1`, `MEASURE 4.1`).
9. **Reproducibility.** Running the audit again next week yields the same statuses given no plan change. If status varies with the auditor, the "evidence" column is thin.
10. **Spec sha pinning.** The header pins the audited-plan file names and the spec sha. Without the pin, next week's plan rewrite silently invalidates the audit.

## 4. Rubric / review checklist

| # | Criterion | Pass | Fail |
|---|-----------|------|------|
| R1 | Both frameworks are audited in one document with a consistent row shape. | §2 (ISO) and §3 (NIST) present with same columns. | Only one framework; different row shapes across sections. |
| R2 | Every row has `{#, item, status, evidence, gap}`. | All five columns populated. | Rows with blank evidence or gap. |
| R3 | Three-status policy used (`met \| partial \| gap`). | All three present. | Yes/no checklist. |
| R4 | `needs-research` markers used for unverified clauses; those rows cap at `partial`. | Markers present on AI-specific 25059 rows the auditor could not verify. | Row `met` on a clause whose numbering the auditor made up. |
| R5 | Every `gap` and every actionable `partial` has a ticket in §4.1. | Gap register populated. | Gaps without tickets. |
| R6 | Recorded-boundary list (§4.2) separates "intentionally out of scope" from "gap". | §4.2 present. | Out-of-scope items appear as `gap`. |
| R7 | Evidence links target the audited plan (not vague "we have evals"). | Rows link to criteria §X / routing §X. | "We do this" prose. |
| R8 | Audit covers every criterion from `exercise-01`. | Each C-row appears somewhere in evidence. | Criteria absent from the audit. |
| R9 | Governance self-check (§5) names `GOVERN 4.1` / `MEASURE 4.1`. | §5 present. | Self-check missing. |
| R10 | Spec sha and plan-doc versions are pinned in the header. | Pins present. | Audit unpinned. |

A passing submission is 8+ of 10 with **R1, R2, R4, R5** hard-required.

## 5. Common mistakes

- **Yes/no checklist.** "Does the plan do X? Yes." collapses partial coverage into false confidence. Use three statuses so `partial` is a first-class answer.
- **Prose evidence.** "We take safety seriously" is not evidence. A link into the audited plan is.
- **Inventing clause numbers.** ISO standards are paywalled; some sub-clause numbers are not reliably available in public sources. Making up `ISO/IEC 25059 §4.2.1.3` is worse than flagging `<!-- needs-research -->`. Flag and hold at `partial`.
- **Confusing GOVERN with MEASURE.** "We have a Slack channel for issues" is not a MEASURE control; it is a GOVERN control. A control under the wrong function makes the audit less useful than no audit.
- **No gap register.** An audit that lists gaps without filing tickets teaches the org that audits are decorative. Every gap has a ticket, an owner, and a target revision.
- **Treating recorded boundaries as gaps.** Availability is owned by SRE; environmental impact is not in scope for this feature. Both go into §4.2, not the gap register. Mixing them floods the register with noise.
- **Auditing the planner, not the plan.** The job of this doc is to audit the two eval plan documents, not to redraft them. Prescriptions live in the tickets.
- **Auditing only NIST (or only ISO).** Each framework catches different things. ISO/IEC 25059 catches `transparency` as a product characteristic; NIST AI RMF catches it as a `MANAGE 3.1` communication control. Both matter.
- **One-time audit.** A checklist is a living artefact; without a pin on the plan version and a re-audit on the next release, it stales fast.
- **Partial as a way to avoid filing a ticket.** `partial` without a named gap statement is `met` with less honesty. Partial rows carry the specific missing piece.
- **Framework version unpinned.** NIST AI RMF 1.0 differs from a draft `RMF 2.0`; the audit header says which it is.
- **No self-check.** The audit does not place itself under the framework. `MEASURE 4.1` (approaches documented) and `GOVERN 4.1` (continual improvement) both apply to this document; name them.

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — RMF 1.0 (January 2023). Functions `GOVERN`, `MAP`, `MEASURE`, `MANAGE` with the sub-category IDs used in §3. The audit uses the public RMF 1.0 text.
- NIST AI Risk Management Framework Playbook, <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook> — reference for sub-category action verbs cited in §3.
- ISO/IEC 25059:2023 — "Software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model for AI systems". Public landing: <https://www.iso.org/standard/80655.html>. The characteristic names used in §2 come from this standard; sub-clause numbering is not freely available online, so AI-specific rows carry `<!-- needs-research -->` until verified against the paid copy.
- ISO/IEC 25010 (current revision) — the parent product-quality model that ISO/IEC 25059 extends; characteristic names (functional suitability, reliability, security, etc.) in §2 inherit from 25010.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — referenced for security-related rows via the audited plan (not re-audited here).
- MITRE ATLAS, <https://atlas.mitre.org/> — referenced for adversarial robustness via the audited plan.

Local solutions this audit reads:

- `exercise-01-spec-to-criteria-decomposition` — the criteria list the audit cites in evidence.
- `exercise-02-offline-vs-online-split` — the routing doc the audit cites in evidence.
- [[mod-104-llm-as-judge-in-product]] — judge rubrics referenced in I2.
- [[mod-107-online-eval-and-regression]] — online eval and confidence sequences referenced in ME2.3, ME3.3.
- [[mod-108-app-safety-and-guardrails-eval]] — adversarial suite referenced in I13, I15, ME2.10.
- [[mod-109-human-review-workflows]] — IAA for review-ops referenced in G3.1.
- [[mod-110-eval-data-platform-slice]] — verdict schema + SLO store referenced in I7, ME2.1.
- [[mod-111-cost-latency-quality-tradeoff]] — Pareto report referenced in M3.1, MA1.3.
- [[mod-112-owning-an-ai-eval-program]] — release-gate, override, and incident-regression surfaces referenced throughout.

<!-- All audit evidence rows point to the exercise fixture plan for the running support_agent feature. The underlying criteria, thresholds, and plan cross-references are not vendor benchmarks and must not be cited as such. -->
<!-- needs-research: ISO/IEC 25059:2023 clause-level numbering for AI-specific characteristics (functional adaptability, user controllability, transparency, robustness, intervenability, autonomous behaviour). Verify against the controlled printed copy before promoting flagged rows above `partial`. -->
