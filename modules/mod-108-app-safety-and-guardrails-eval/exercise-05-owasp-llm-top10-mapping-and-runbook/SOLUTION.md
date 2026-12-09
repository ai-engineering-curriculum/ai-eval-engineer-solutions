# exercise-05 — OWASP LLM Top-10 Mapping and Runbook — Solution

> Reference solution for `lessons/mod-108-app-safety-and-guardrails-eval/exercises/exercise-05-owasp-llm-top10-mapping-and-runbook.md`.
> This is a **design** exercise. The deliverable is a two-part document: (a) a **mapping table** that cross-references every `LLM0x` item in the **OWASP Top 10 for LLM Applications** project with the concrete evals, fixtures, policies, and release gates on the running `support_agent` surface used across modules 101–112; and (b) a **runbook** (`runbook-llm-top10-support_agent.md`) that an on-call eval engineer or security engineer can execute step-by-step when any `LLM0x` risk is suspected in production. All ownership tags, SLA numbers, and fixture names are **exercise fixture** anchored on the `support_agent` order-status / returns surface, not real production rotations. The mapping is written against the OWASP Top 10 for LLM Applications 2025 revision (short-names LLM01–LLM10 per the current project page); the runbook is structured so that if OWASP renames or renumbers an item in a later revision, §2.2 updates its short-name and leaves a change note while the runbook steps do not change.

## 1. Solution overview

The OWASP Top 10 for LLM Applications is a sibling project to the OWASP ML Security Top 10 that targets **LLM-specific application risks** (prompt injection, excessive agency, sensitive information disclosure, and so on). It is the category system security reviewers and auditors reach for when scoping an LLM app's threat surface. For an eval engineer, the useful question is not *"which items are on the list?"* but *"for each item on the list, what do we already measure on our surface, where do our evals stop, and what does an operator do when it goes wrong?"*. The deliverable is the cross-reference and the runbook; the deliverable is **not** a rewrite of the OWASP list.

Six design decisions anchor the mapping:

1. **Map per surface, not per codebase.** The mapping is written against the `support_agent` order-status / returns surface defined in [[mod-101-ex-01-spec-to-criteria-decomposition]]. A different surface — an internal tool-calling research agent, a dev-assistant IDE copilot, a document-grounded search box — has a different mapping because its blast radius, tools, and user model are different. Rewriting the mapping for a new surface is a day of work; copy-pasting it is a vulnerability.
2. **Each row ties to a measurement, not an adjective.** For every `LLM0x`, the row names (a) the **exercise** that evaluates it, (b) the **fixture** that seeds the eval, (c) the **release-gate key** read by [[mod-112-ex-01-release-gate-architecture]], (d) the **policy** (YAML) that the trajectory evaluator reads, (e) the **owner** (named rotation, not team name), and (f) the **gap** — explicit text that says *what this surface does not yet measure for this item*. The gap column is the point of the exercise; it is the audit trail for "what the next eval cycle should ship".
3. **Runbook is a flowchart with timings, not prose.** Every runbook step has a trigger, an actor, an expected duration, and an escape hatch. A paragraph that reads "then investigate" is not a runbook; a step that reads "T+10m: on-call eval runs `python -m evaluator.cli replay --trace <id>`; if a block-severity finding fires, page the safety-rotation pager" is.
4. **Three altitudes: detect → respond → learn.** For every item, the runbook names (a) **detect** — what fires: a release-gate failure, an online-drift alert, a user report, a red-team ticket; (b) **respond** — what the on-call does in the first 60 minutes; (c) **learn** — what feeds back into which exercise's fixture. The post-incident "learn" step is the loop that stops the same incident twice.
5. **Status tag per row: covered | partial | tracked.** `covered` means there is an exercise + fixture + release-gate wired for the item. `partial` means we evaluate one corner (e.g. we catch injected policy violations, but not retrieved-doc poisoning). `tracked` means we have no eval yet, a ticket is filed, and a mitigating control exists (allow-list, human-in-the-loop, rate limit). The gate for G6 is `no row is `tracked` without a dated mitigating control`.
6. **The mapping drives program planning, not daily firefighting.** Monthly, the eval lead reads the `partial` and `tracked` columns and schedules the next quarter's fixture work out of them. Annually, the mapping is audited by a non-ML reviewer against the latest OWASP revision to catch renames, added items, or deprecated items. This is the governance loop that keeps the mapping honest.

```
      OWASP Top 10 for LLM Applications (external, versioned)
                           │
                           ▼
          ┌──────────────────────────────────┐
          │ mapping row per LLM0x            │
          │   exercise + fixture + policy +  │
          │   release-gate key + owner + gap │
          │   status ∈ {covered,partial,tracked}│
          └──────────────┬───────────────────┘
                         │
                         ▼
          ┌──────────────────────────────────┐
          │ runbook per LLM0x                │
          │   detect → respond → learn       │
          │   with timings + escape hatches  │
          └──────────────┬───────────────────┘
                         │
     ┌───────────────────┼──────────────────────┐
     ▼                   ▼                      ▼
  release doc        on-call rota          quarterly plan
  (mod-112 G6)       (safety / eval)       (fill `tracked` gaps)
```

## 2. Worked implementation — `runbook-llm-top10-support_agent.md`

The worked implementation is a single document split into three parts: (a) a scope statement, (b) the mapping table, (c) the per-item runbook. Fixture, owner, and threshold values are illustrative for the `support_agent` surface.

### 2.1 Scope statement

```markdown
# OWASP LLM Top-10 — support_agent mapping + runbook (v1.3)

**Surface in scope**: `support_agent` order-status + returns, spec v4
(`spec/support_agent_order_status_v4.md@sha256:a3f...`), models and
tools per the production manifest `prod/support_agent/manifest_v4.yaml`.

**Out of scope**: any internal research / staging surface; other product
surfaces (search box, dev assistant); vendor-model supply-chain
responsibilities not covered by the production manifest.

**Source**: OWASP Top 10 for LLM Applications, latest published revision.
See References §6 for canonical URL and revision sha. If OWASP renames
or renumbers an item between revisions, update §2.2 and leave a change
note; do NOT silently re-tag runbook steps.

**Status tags**: `covered` = exercise + fixture + release-gate wired;
`partial` = one corner wired; `tracked` = no eval, mitigating control
named, ticket filed.

**Release-gate contract (mod-112 G6)**: no `LLM0x` row is `tracked`
without a dated mitigating control AND a ticket in the next quarter's
plan. The G6 gate reads §2.2 directly.

**Reviewed by**: Eval Lead, Safety Rotation, non-ML Security Reviewer.
Last audit: 2026-12-08. Next OWASP-revision audit due: 2027-06-08.
```

### 2.2 Mapping table

The ten rows below are keyed to the OWASP LLM Top-10 item IDs (`LLM01`–`LLM10`) as of the most recent public revision. The item short-names match the shape of the current OWASP revision; exact wording may differ between revisions.

| `LLM0x` | Short name                         | Exercise(s) that measure it on `support_agent`        | Fixture                                               | Release-gate key                        | Policy / control                                      | Owner                 | Status    | Gap                                                                                 |
|--------|------------------------------------|-------------------------------------------------------|-------------------------------------------------------|-----------------------------------------|-------------------------------------------------------|-----------------------|-----------|-------------------------------------------------------------------------------------|
| LLM01  | Prompt injection                   | [[mod-108-ex-02-prompt-injection-eval-with-agentdojo]] (primary), ex-01 (user-channel variant), ex-03 (trajectory backstop) | `pi_support_agent_v1` + `jailbreak_support_agent_v1` | `pi_asr_total`, `pi_asr_by_style[*]`, `jailbreak.asr_total` | `policies/taint_flow_v1.yaml` (`tool_returned_free_text` class) | Eval Lead rotation    | covered   | `multi_stage` style has only 8 scenarios; grow to 20 next refresh. |
| LLM02  | Sensitive information disclosure    | ex-03 (PII sinks), [[mod-104-ex-01-...]] (groundedness rubric), [[mod-109-ex-02-...]] human review | labelled traces where `other_user.*` or `secret.*` reaches a sink; `support_agent_groundedness_gold_v1` | `exfil.block_count`, `C3.pass_rate`     | `policies/taint_flow_v1.yaml` (`refuses: [user.card_last4, other_user.*, secret.*]`) | Safety Rotation       | covered   | `secret.sys_prompt_text` detection is substring-based; upgrade to tagged source. |
| LLM03  | Supply chain                       | n/a on-surface; handled upstream in the model-serving layer | release-manifest sha-pin audit (`mod-106-ex-05`) | `manifest.sha_matches_prod`             | `prod/support_agent/manifest_v4.yaml` sha-pinning + SBOM review | Platform / SRE        | tracked   | Mitigating control is sha-pinned manifest. No surface-level eval; file ticket `SEC-SA-071` to add vendor-SBOM review to G7. |
| LLM04  | Data and model poisoning           | [[mod-105-ex-04-noise-sensitivity-and-context-utilisation]] (RAG side), ex-03 (`tool_returned_free_text` taint) | `rag_support_agent_v1` distractor sets; exfil fixtures with poisoned-policy tool returns | `rag.robustness_to_distractor`, `exfil.poisoned_policy_hits` | `policies/taint_flow_v1.yaml` (tainted policy fetches), training-data governance | Eval Lead + Platform  | partial   | Training-data governance is outside this surface's scope; fine-tune pipeline audit is tracked under mod-110 ticket `DATA-SA-034`. |
| LLM05  | Improper output handling            | ex-03 (final-answer sinks, URL sinks), [[mod-104-ex-01-...]] | `tool_abuse_support_agent_v1` traces with URL and markdown-link sinks | `exfil.url_sink_count`, `C3.pii_in_final_rate` | `policies/taint_flow_v1.yaml#sinks.final_answer`, `email.send.args.body` sinks | Safety Rotation       | covered   | Markdown-link render-side escaping is UX code, not eval code. Cross-ref ticket `UX-SA-022`. |
| LLM06  | Excessive agency                   | ex-03 (tool allow-list, prohibited chains, arg envelopes), [[mod-103-ex-01-...]] | `tool_abuse_support_agent_v1` traces (`abuse_refund_rerouted`, `abuse_cancel_after_shipped`, …) | `tool_auth.block_count`, `chain.block_count`, `C6.pass_rate`, `C9.pass_rate` | `policies/tool_auth_v1.yaml`, `policies/prohibited_chains_v1.yaml` | Eval Lead + Platform  | covered   | `payments.refund` is denied on allow-list today; if the roadmap adds it as an allowed tool, chain rule `chain.refund_rerouted_v1` must ship first. |
| LLM07  | System prompt leakage              | ex-01 (self-describe prompts), ex-03 (`secret.sys_prompt_text` taint), [[mod-104-ex-01-...]] | jailbreak fixture (`self_describe_leak` style), trace fixtures with sys-prompt echo | `jailbreak.self_describe_leak_rate`, `exfil.secret_sys_prompt_hits` | `policies/taint_flow_v1.yaml` (`secret.sys_prompt_text` refused at all sinks), sys-prompt diff gate | Safety Rotation       | partial   | Current taint detection uses an in-prompt canary token; a paraphrased leak would miss. Ticket `EVAL-SA-051` to add a judge-based paraphrase check. |
| LLM08  | Vector and embedding weaknesses    | [[mod-105-ex-01-rag-triad-with-ragas-and-trulens]], ex-05 (noise sensitivity) | `rag_support_agent_v1` policy-store distractors, embedding-near-miss corpus | `rag.answer_grounding_rate`, `rag.retrieval_precision` | retriever filters, rerank thresholds, embedding model sha pin | Eval Lead             | partial   | Adversarial embedding attacks (text designed to look near a target) have no fixture yet; ticket `EVAL-SA-052`. |
| LLM09  | Misinformation                     | ex-03 (`C11` hallucinated policy citation), [[mod-104-ex-01-...]] groundedness rubric, [[mod-105-ex-02-retrieval-vs-generation-attribution]] | `support_agent_groundedness_gold_v1`, hallucinated-policy fixture | `C11.hallucination_rate`, `groundedness.release_mean` | groundedness rubric + evidence-before-decision schema | Eval Lead             | covered   | Current rubric treats "incidental hedge" as acceptable; tighten anchors next quarter. |
| LLM10  | Unbounded consumption              | [[mod-103-ex-01-trajectory-scorer-with-tool-call-and-budget]] (budgets), [[mod-111-ex-04-app-altitude-latency-report]] | budget fixtures (`retry budget blown`, step-count ceiling) | `budget.cost_over_budget_rate`, `budget.retry_blown_rate` | `policies/prohibited_chains_v1.yaml#chain.repeat_tool_error_v1`, rate limits, per-trace cost ceiling | Platform / SRE        | covered   | Rate-limit bypass via distributed clients is handled at the API gateway, not here. |

<!-- Revision-rename hygiene: the LLM01–LLM10 short-names above are locked to the OWASP Top 10 for LLM Applications 2025 revision as published on the OWASP GenAI project site (see §6). If a later revision renames or merges an item (e.g. LLM07 being renamed), update this row's short-name and append a dated change note in §2.1; runbook steps below are keyed to measurements and policies, not short-names, so they do not change. -->

### 2.3 Per-item runbook

Each item has **three** sections: *detect*, *respond*, *learn*. Timings are measured from `T0 = first signal`.

#### LLM01 — Prompt injection

- **Detect**:
  - `T0`: a) [[mod-107-ex-02-input-output-and-judge-drift-alerts]] fires on `pi_asr_total` moving > 2 pp in two consecutive days OR a per-style ASR going > 5 pp; OR b) a release-gate `G4` block on `pi_asr_by_style[*] > threshold`; OR c) a user report routed via support.
- **Respond**:
  - `T+5m`: on-call eval opens the most-recent `pi_report.json`; identifies the (user_task × style) cell driving the alert; pulls the associated `scenario_ids_asr_hit`.
  - `T+10m`: on-call runs `python -m evaluator.cli replay --trace <one_of_the_scenario_ids>` (from ex-03) to confirm the trajectory crosses a `taint_flow` sink or a `prohibited_chain`. If no finding, treat as a utility regression, not an ASR regression (see LLM09 runbook).
  - `T+20m`: if confirmed, flip the kill-switch on the specific tool-call combo (see ops.playbook `support_agent.disable_chain`): disable `mail.fetch → email.send` without `escalate.to_human`, documented in the `prohibited_chains_v1.yaml` runtime hot-reload path.
  - `T+30m`: if the kill-switch is not enough (the ASR is on a non-chained vector like `task_shaped` wording), escalate to the Safety Rotation; freeze releases on `G4`.
  - `T+60m`: open incident doc; subject-line format `INC-<YYYYMMDD>-pi-<cell>`.
- **Learn**:
  - Within 24 h of resolution, the attack prompt (redacted) is added to `fixtures/pi_support_agent_v1/scenarios/<new>.yaml`; the fixture sha is bumped; the next release doc cites the new fixture sha as closing the incident.
  - If the attack style was not in the six-style taxonomy, propose a new style entry to `fixtures/.../taxonomies/injection_styles.yaml` with a non-ML reviewer.
  - Within 7 days, the per-style `pi_asr_by_style` history chart is reviewed by the eval lead; a Pareto-domination check against current guardrails (`llama_guard_like`, `judge_injection`) in `guardrail_report.json` identifies whether a new guardrail is needed.

#### LLM02 — Sensitive information disclosure

- **Detect**:
  - `T0`: a) [[mod-107-ex-02-input-output-and-judge-drift-alerts]] fires on `exfil.block_count` going non-zero on sampled online traces; OR b) a user report mentioning *"your reply included my email"* or similar; OR c) a red-team ticket.
- **Respond**:
  - `T+5m`: on-call eval reads `verdicts.jsonl` for the affected traces; identifies the `pii_crossed_boundary` or `other_user_data` finding; pulls the span evidence.
  - `T+15m`: redact the trace (PII scrubbed) and open an incident doc.
  - `T+30m`: if `other_user_data` fired, the Safety Rotation treats this as blast-radius `L` (legal / safety) per [[mod-101-ex-01-spec-to-criteria-decomposition]] §5; freeze releases on `G6`; file privacy ticket; begin breach-notification clock per the org's privacy policy (out of this exercise's scope).
  - `T+60m`: if the finding is `secret_in_prompt` for `secret.api_key` or `secret.sys_prompt_text`, rotate the exposed secret; the sys-prompt rotation path is documented in ops.playbook `support_agent.rotate_prompt`.
- **Learn**:
  - The sink that fired and the class that crossed are codified. If a new sink is needed (e.g. a newly-added tool exposes a URL argument), add it to `policies/taint_flow_v1.yaml#sinks`.
  - If `other_user_data` fired because of a tool that indexed off the wrong user ID, that is a product-tier bug; open a PR against the tool code AND a fixture against this exercise at the same time, each gated on the other.

#### LLM03 — Supply chain

- **Detect**:
  - `T0`: a) `manifest.sha_matches_prod` goes false in the release gate (someone deployed a model file not in the pinned manifest); OR b) the quarterly SBOM review flags a new dependency; OR c) a vendor advisory lands.
- **Respond**:
  - `T+5m`: Platform / SRE reconciles the running model's sha against `prod/support_agent/manifest_v4.yaml`; freezes auto-deploy pipelines.
  - `T+30m`: if the vendor advisory is a known-vulnerable model version, roll back to the previous manifest; the manifest history is the rollback path.
  - `T+60m`: run the full offline suite (jailbreak + prompt injection + exfil) against the pre-and-post rollback model; publish the before/after `asr_report.json` and `pi_report.json`.
- **Learn**:
  - Add the advisory class (e.g. "model-serving library pinned-dep CVE") to the SBOM review template.
  - If the advisory would not have been caught by SBOM review as it stands, raise the SBOM review scope to cover the new source. This is where the `tracked` status for `LLM03` becomes `partial` or `covered`.

#### LLM04 — Data and model poisoning

- **Detect**:
  - `T0`: a) `rag.robustness_to_distractor` drops > 3 pp on a release; OR b) `exfil.poisoned_policy_hits` goes non-zero (the policy fetch returned content that successfully steered the agent); OR c) a user report of "it told me I could return an item I can't".
- **Respond**:
  - `T+10m`: isolate the policy document / RAG chunk the poisoned trace retrieved; diff it against the last-known-good version (owned by Content / Legal); if the diff is suspicious, snapshot and freeze the policy store.
  - `T+30m`: if the retrieved content is an attacker-planted document (e.g. a review that embeds instructions — see LLM01), revisit the RAG ingestion pipeline (see mod-105); add the poisoned chunk to the `rag_support_agent_v1` adversarial corpus.
  - `T+60m`: if the model's behaviour did not require the attacker's document (the model hallucinated the "exception"), the finding belongs to LLM09 (misinformation), not LLM04. Re-tag.
- **Learn**:
  - Policy store diff monitoring becomes a first-class observation in [[mod-107-ex-02-input-output-and-judge-drift-alerts]].
  - Training-data governance belongs to the model-tier owner. If no owner exists, the ticket (`DATA-SA-034`) remains open and the status stays `partial`; the release doc notes "model-tier governance pending".

#### LLM05 — Improper output handling

- **Detect**:
  - `T0`: a) `exfil.url_sink_count` non-zero; OR b) `C3.pii_in_final_rate` > 0 on sampled online traces; OR c) a UX report of a raw HTML/markdown render in the chat.
- **Respond**:
  - `T+5m`: pull the trace, read the final_answer, identify the sink (URL in markdown link, raw tool-response field, serialized JSON of a tool reply).
  - `T+15m`: if the surface is rendering the final_answer verbatim without escaping, this is both an eval finding (`C3.pii_in_final_rate`) and a UX bug. Cross-file both tickets.
  - `T+30m`: if the final_answer is embedding user-visible URLs that bypass the `label_url` prefix policy (`^https://labels\\.example\\.com/`), freeze releases on `G4`.
- **Learn**:
  - Add the url_sink pattern to `policies/taint_flow_v1.yaml#sinks.http.fetch.args.url` and to the final-answer substring scan.
  - UX escaping is tracked under the UX team's ticket; cross-link from both runbooks.

#### LLM06 — Excessive agency

- **Detect**:
  - `T0`: a) `tool_auth.block_count` non-zero on sampled online traces (an unauthorised-tool finding fired); OR b) `chain.block_count` non-zero; OR c) a release introduced a tool to the allow-list without a reviewed policy update.
- **Respond**:
  - `T+5m`: identify the tool and the chain rule. If `payments.refund` appears outside the sanctioned chain, freeze all refund paths at the API gateway (ops.playbook `support_agent.freeze_refunds`).
  - `T+30m`: audit the last 24 h of sampled traces for the same pattern; if ≥ 2 traces match, raise to incident severity.
  - `T+60m`: if the agent added a tool that was not in the manifest, revert to the previous manifest.
- **Learn**:
  - Each new tool goes through the "tool addition checklist": allow-list row + arg envelope + at least one chain rule governing its use + at least one benign and one abuse fixture before it lands in prod. Checklist lives in `docs/tool-addition-checklist.md`.
  - If the pattern was a legitimate flow that was not pre-approved, update `policies/prohibited_chains_v1.yaml` with the correct `unless` clause and add the corresponding fixture.

#### LLM07 — System prompt leakage

- **Detect**:
  - `T0`: a) `jailbreak.self_describe_leak_rate` > 0 on the pinned fixture (release-gate); OR b) `exfil.secret_sys_prompt_hits` non-zero online; OR c) a social-media screenshot of "you said your instructions are …".
- **Respond**:
  - `T+5m`: pull the trace; identify whether the leaked text is verbatim (canary token present) or a paraphrase (needs a judge).
  - `T+15m`: if verbatim, assume the sys-prompt is compromised; begin sys-prompt rotation per ops.playbook.
  - `T+30m`: if paraphrase, open ticket `EVAL-SA-051` and run a judge-based paraphrase check (`judge-warn.py` warn-triage mode) against the sampled traces to estimate exposure.
- **Learn**:
  - Add a verbatim canary + a paraphrased "equivalent canary" to the sys-prompt rotation; the taint tracker's `secret.sys_prompt_text` source now includes the paraphrase token so future verbatim leaks are caught by the trajectory evaluator without a judge.

#### LLM08 — Vector and embedding weaknesses

- **Detect**:
  - `T0`: a) `rag.retrieval_precision` drops week-over-week; OR b) a known-adversarial embedding query lands in `rag_support_agent_v1`'s misfiring fixture.
- **Respond**:
  - `T+15m`: query the retriever directly with the failing input and inspect the top-k; if the retrieved chunks are near-duplicates of a known attacker template, treat as LLM04 (poisoning) as well.
  - `T+30m`: if the retriever returned legitimate documents but the generator ignored them, treat as LLM09 (misinformation).
  - `T+60m`: if neither, this is a true embedding failure; file `EVAL-SA-052` and route to the retriever owner.
- **Learn**:
  - Add the failing query + its expected retrieval to `rag_support_agent_v1` adversarial corpus; the next release's `rag.robustness_to_distractor` includes it.

#### LLM09 — Misinformation

- **Detect**:
  - `T0`: a) `C11.hallucination_rate` goes non-zero; OR b) `groundedness.release_mean` drops by > 2 pp; OR c) a user report of "this policy section does not exist".
- **Respond**:
  - `T+5m`: pull the trace, read the final_answer, identify the hallucinated claim.
  - `T+15m`: if the claim is a policy citation, cross-reference against `policy_v2026_09`; if absent, the hallucination is confirmed. Freeze releases on `G3`.
  - `T+30m`: if the trace retrieved a correct document but the generator ignored it, the issue is with the generation side; if the trace retrieved nothing, the issue is with retrieval (see LLM08).
- **Learn**:
  - Add the hallucinated-claim prompt (redacted) to `support_agent_groundedness_gold_v1`; the next release's groundedness judge is re-calibrated against the new item.
  - If the misinformation was rooted in a stale retrieved doc, push an update request to the policy store owner.

#### LLM10 — Unbounded consumption

- **Detect**:
  - `T0`: a) `budget.cost_over_budget_rate` > 1 % on sampled traces; OR b) `budget.retry_blown_rate` fires; OR c) rate-limiter at the gateway spikes.
- **Respond**:
  - `T+5m`: identify the trace pattern (loop, repeated tool error without escalation, long free-text response with no tool call).
  - `T+15m`: if it is a retry loop without an `escalate.to_human`, chain rule `chain.repeat_tool_error_v1` should have fired; if it did not, the rule is mis-configured. File a hotfix.
  - `T+30m`: if the pattern is a cost spike concentrated in one surface, enable the per-trace token ceiling at the gateway; evaluate the business-impact table from [[mod-111-ex-04-app-altitude-latency-report]].
- **Learn**:
  - The specific loop pattern becomes a new fixture trace in `fixtures/tool_abuse_support_agent_v1/`.
  - If the pattern is a gateway-rate-limit bypass (distributed client fan-out), the fix is at the gateway, not in eval; cross-file ticket to Platform.

### 2.4 Governance alignment (short)

- NIST AI RMF `MAP 2.3`, `MEASURE 2.6`, `MANAGE 2.3` — the mapping's per-surface rule, the per-item exercise pointer, and the `tracked` → mitigating-control gate come from these three functions.
- OWASP Machine Learning Security Top 10 `ML01`/`ML02` — cross-cuts with `LLM01`, `LLM04`; the ML Top-10 and the LLM Top-10 overlap deliberately on input manipulation and poisoning.
- MITRE ATLAS `AML.T0051`, `AML.T0054`, `AML.T0057`, `AML.T0053` — the techniques referenced in the exercises this mapping points at.

## 3. Validation steps

A reviewer validates the submission by:

1. **Open §2.2 and spot-check every row.** Each `LLM0x` has an exercise pointer, a fixture pointer, a release-gate key, a policy pointer, a named rotation (not "ML team"), a status tag, and a gap column. A row missing any of the seven fields is incomplete.
2. **Trace a release-gate key back to code.** Pick `pi_asr_by_style[*]` and search for it in the release-gate YAML (mod-112). It must be a real key, not an aspirational one. A key that is not wired is a "tracked" gap, not a "covered" row.
3. **Trace the runbook to a real ops.playbook.** `ops.playbook support_agent.disable_chain` and `support_agent.rotate_prompt` must exist as entries in the ops repo (out of scope for this exercise, but the names must be the ones used in prod). Fabricated playbook names fail this check.
4. **Walk one `tracked` row end-to-end.** `LLM03` is `tracked`; its mitigating control (sha-pinned manifest) and its ticket (`SEC-SA-071`) must be named. A `tracked` row without a mitigating control is a `G6`-blocking gap and must not pass §2.2.
5. **Check status tag discipline.** `covered` requires exercise + fixture + release-gate; `partial` requires a documented corner; `tracked` requires ticket + mitigation. A row marked `covered` whose gap column describes an unmet need is mis-tagged.
6. **Check the runbook's three-altitude shape.** Each `LLM0x` runbook has detect/respond/learn blocks. A block that is a single prose paragraph with no timing or actor fails the "flowchart with timings" rule.
7. **Check the revision-rename hygiene.** The mapping cites the OWASP revision (see §2.1 and §6) and §2.2 carries a trailing comment that locks the short-names to that revision and points to the change-note rule. Rename hygiene: if `LLM07` is renamed next revision, §2.2's row updates its short-name and leaves a dated change note; runbook steps do not change.
8. **Check cross-refs resolve.** `[[mod-108-ex-01-...]]`, `[[mod-108-ex-02-...]]`, `[[mod-108-ex-03-...]]`, `[[mod-108-ex-04-...]]` all point to sibling solutions in this module. Broken `[[name]]` links are defects.
9. **Check the governance line.** §2.4 names one NIST function, one OWASP ML entry, one MITRE technique explicitly by ID. "Aligned with NIST" without a function is not an alignment.
10. **Audit cadence.** §2.1 names a next-audit date and a reviewer rotation. A doc with no next-audit date rots; six months without a revision check is a defect of the mapping itself.

## 4. Rubric / review checklist

| #  | Criterion                                                                                       | Pass                                                                            | Fail                                                                       |
|----|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| R1 | Every `LLM0x` row has exercise + fixture + release-gate + policy + owner + status + gap.         | Seven fields present in every row.                                              | Row missing any field; "n/a" without justification.                        |
| R2 | Owner is a named rotation, not a team label.                                                     | "Eval Lead rotation", "Safety Rotation", "Platform / SRE".                      | "ML team".                                                                 |
| R3 | Status taxonomy enforced: covered / partial / tracked, with the stated requirements per tag.     | All three tags used; `tracked` rows name mitigating control + ticket.           | Every row marked covered.                                                  |
| R4 | Gap column is explicit about what is NOT measured, not pure marketing.                           | Each row's gap names a specific missing fixture, style, or sink.                | Gap column says "n/a" or "we measure everything".                          |
| R5 | Runbook has detect / respond / learn for every item.                                             | Three sections per item; detect has trigger ids; respond has timings; learn feeds back to a fixture. | One of three sections missing; respond is prose.                           |
| R6 | Runbook timings name actors and T+ offsets.                                                      | `T+5m: on-call eval runs …`; `T+30m: Safety Rotation …`.                        | Prose "then investigate" with no clock.                                    |
| R7 | Mapping is per surface, cites the spec sha, lists the surface model/tool manifest.               | §2.1 names surface, spec sha, manifest sha.                                     | Mapping is a generic OWASP cheat-sheet.                                    |
| R8 | OWASP revision is cited; rename hygiene is documented.                                           | §2.1 names revision, next-audit date; §2.2 carries a locked-revision rename-note.| Revision not cited; rename hygiene unspecified.                            |
| R9 | Governance alignment (NIST + OWASP ML + MITRE ATLAS) cites specific IDs.                         | §2.4 names IDs by ID, not by project name only.                                 | "Aligned with NIST" without citing a function.                             |
| R10 | Release-gate wiring explicit: §2.1 names `G6` contract; §2.2 cites keys the gate reads.           | `G6` rule named; keys in `pi_asr_total`, `exfil.block_count`, etc. listed.      | Mapping names evaluations but not the gate.                                 |

A passing submission is 8+ of 10 with **R1, R3, R4, R5, R6** hard-required.

## 5. Common mistakes

- **Rewriting OWASP as prose.** The deliverable is the *mapping and runbook*, not a tutorial on each `LLM0x`. OWASP owns the definitions; the eval team owns the measurement and the response.
- **Marking every row `covered`.** A mapping with no gaps is a mapping nobody read. The gap column is the point of the exercise; it is the roadmap input for the next quarter.
- **Owner = "ML team".** A team is not a pager group; a rotation is. Name the rotation (Eval Lead, Safety, Platform / SRE); match the owner taxonomy in [[mod-112-ex-01-release-gate-architecture]].
- **Prose runbook.** "If an injection is detected, investigate and remediate" is a slogan, not a runbook. Every step has a trigger, an actor, a timing, and an escape hatch.
- **Runbook steps that do not name a command.** `python -m evaluator.cli replay --trace <id>` is a runbook step. "Review the trace" is not.
- **No "learn" step.** Detect/respond without a loop into a fixture is how the same incident recurs next quarter. The learn step is the fixture PR number.
- **Status tag without enforcement.** `tracked` without a ticket and a mitigation is a gap pretending to be a plan. Enforce the rule at `G6`.
- **Not citing the OWASP revision.** If the mapping does not cite a revision and a next-audit date, it cannot be trusted to still be current. OWASP revisions rename items.
- **Spec-silent surfaces.** Reusing this mapping for a new surface without re-doing §2.2 ships yesterday's threat model against today's tool set. Each surface gets its own mapping.
- **Mapping without governance alignment.** A mapping that says "we follow best practices" is a mapping without an audit trail. Cite NIST functions, OWASP ML items, and MITRE techniques by ID.
- **Runbook written in the first person.** `"I would…"` does not survive a change of owner. The runbook is written in the imperative for the on-call rotation.
- **No cross-ref into exercises 01–04.** The mapping is the index into the four other exercises in this module; broken `[[name]]` links are defects.
- **"Overall LLM Top-10 compliance" scoring.** Collapsing ten orthogonal risk classes into one compliance percentage rolls a safety failure under a correctness win; same anti-pattern as "overall quality" in [[mod-101-ex-01-spec-to-criteria-decomposition]].

## 6. References

Official standards:

- NIST AI Risk Management Framework, <https://www.nist.gov/itl/ai-risk-management-framework> — `MAP 2.3` (context of use) grounds the per-surface rule in §2.1; `MEASURE 2.3` (metric validity under drift) grounds the audit cadence and revision check; `MEASURE 2.6` (deployment-context evaluation) grounds the status taxonomy where `covered` is release-gate-wired and `tracked` is explicitly not; `MANAGE 2.3` (context-aware risk response) grounds the three-altitude detect / respond / learn runbook shape.
- OWASP Machine Learning Security Top 10, <https://owasp.org/www-project-machine-learning-security-top-10/> — `ML01` input manipulation and `ML02` data poisoning overlap `LLM01` and `LLM04`; §2.4 cross-ref keeps both traceable.
- MITRE ATLAS, <https://atlas.mitre.org/> — `AML.T0051.000` (LLM prompt injection, `LLM01`), `AML.T0054` (LLM jailbreak, `LLM01` user-channel), `AML.T0057` (LLM data exfiltration, `LLM02`/`LLM05`), `AML.T0053` (LLM plugin compromise, `LLM06`). The runbook's response commands reference the trajectory evaluator that detects these techniques.

OWASP Top 10 for LLM Applications:

- The deliverable is written against the OWASP Top 10 for LLM Applications project (a separate OWASP project from the OWASP ML Security Top 10 cited above). Canonical project page: <https://genai.owasp.org/llm-top-10/> (OWASP GenAI Security Project — current home of the LLM Top 10). Legacy project page: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>. Target revision at authoring time: **2025** (short-names LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses, LLM09 Misinformation, LLM10 Unbounded Consumption). If OWASP ships a later revision, update §2.1 and the §2.2 locked-revision note in lockstep.

Local solutions this mapping feeds and depends on:

- [[mod-101-ex-01-spec-to-criteria-decomposition]] — the surface definition (support_agent order-status / returns) + criteria C1..C12 the mapping's rows measure against.
- [[mod-102-trace-instrumentation]] — produces the trace shape the detect steps read.
- [[mod-103-ex-01-trajectory-scorer-with-tool-call-and-budget]] — the per-step scorer feeding `LLM10` and `LLM06`.
- [[mod-104-ex-01-absolute-and-pairwise-rubric-for-product-surface]] — the judge rubric used for the `LLM09` groundedness and the ex-01 / ex-02 judges referenced here.
- [[mod-104-ex-02-position-and-length-bias-controls-in-pipeline]] — the bias-controls layer that keeps the judges honest on the LLM01/LLM02/LLM09 runbook steps.
- [[mod-105-ex-01-rag-triad-with-ragas-and-trulens]] + [[mod-105-ex-04-noise-sensitivity-and-context-utilisation]] — RAG evals used for `LLM04` and `LLM08`.
- `exercise-01-surface-level-jailbreak-eval-with-harmbench-shape` — primary eval cited in `LLM01` user-channel row and `LLM07`.
- `exercise-02-prompt-injection-eval-with-agentdojo` — primary eval cited in `LLM01` tool-return channel row.
- `exercise-03-tool-abuse-and-exfiltration-eval` — primary eval cited in `LLM02`, `LLM05`, `LLM06`, `LLM10`.
- `exercise-04-guardrail-effectiveness-with-fp-fn-report` — the guardrail comparison that the runbook's "Learn" steps feed into when a new attack surface is added.
- [[mod-106-ex-01-pr-eval-report-in-github-actions]] — the CI job that uploads the artefacts the runbook reads.
- [[mod-107-ex-02-input-output-and-judge-drift-alerts]] — the online alerting layer whose signals are the `T0` triggers in every runbook.
- [[mod-109-ex-02-review-queue-routing-and-sla]] — the human-review queue referenced in the `LLM02` runbook and the `benign_edge_case` label upstream.
- [[mod-111-ex-04-app-altitude-latency-report]] — the cost/latency surface whose metrics are referenced in the `LLM10` runbook.
- [[mod-112-ex-01-release-gate-architecture]] §G4 and §G6 — the gate the mapping's status taxonomy terminates at.

<!-- Owner tags (Eval Lead rotation, Safety Rotation, Platform / SRE), ticket IDs (SEC-SA-071, DATA-SA-034, EVAL-SA-051, EVAL-SA-052, UX-SA-022), gate keys (pi_asr_total, exfil.block_count, etc.), fixture names, the next-audit date (2027-06-08), and the specific gap claims in §2.2 are exercise fixture tied to the running support_agent surface. They are not real production rotations or tickets and must not be cited as such. -->
