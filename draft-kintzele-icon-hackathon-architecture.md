---
title: "Implementation Architecture and IETF 127 Hackathon Findings for Intervention, Control, and Observability of Networked Autonomous Agents (ICON)"
abbrev: "ICON Hackathon Architecture"
category: info
docname: draft-kintzele-icon-hackathon-architecture-latest
submissiontype: IETF
ipr: trust200902
consensus: true
v: 3
area: OPS
keyword:
  - ICON
  - Autonomous Agents
  - Observability
  - Control Plane
  - Runtime Intervention
  - Hackathon
  - MARC
stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
  - ins: J. D. Kintzele
    name: Justin D. Kintzele
    org: J Diesel NY, LLC
    email: jkintzele@jdieselny.com
  - initials: A.
    surname: M.
    name: Anton M.
    org: Independent
    email: c4tzzzz@proton.me

informative:
  RFC7258:
  RFC8032:
  RFC8949:
  I-D.wnd-opsawg-icon-ps:
  I-D.mcw-opsawg-icon-requirements:
  I-D.pei-opsawg-agentops-observability:
  I-D.c4tz-marc:
  I-D.contreras-bpm-ai-agent-benchmarking:
  ICON-USE-CASES:
    title: "Use Cases for Agent Observability, Intervention and Control"
    author:
      - name: C. Zhou
      - name: R. Rokui
      - name: D. King
      - name: M. Jin
      - name: S. Prabhu
      - name: J. Zhao
    date: 2026-12-25
    target: https://billwuqin.github.io/ICON-Use-Case/draft-king-icon-use-cases.txt
    seriesinfo:
      Internet-Draft: draft-king-icon-use-cases-latest

--- abstract

Operators deploying autonomous software agents across vendor and administrative boundaries require interoperable, on-the-wire mechanisms to observe agent execution trajectories, enforce runtime policy constraints, and execute timely interventions without assuming agent cooperation or trusting the supervised agent to audit or restrain itself.

This document synthesizes the implementation architecture and concrete engineering findings from four independent open-source prototypes exercised during the IETF 127 ICON Hackathon effort: AgentOps observability and failure diagnosis (`agentops`), structured decision and uncertainty metadata (`MARC`), the deterministic Control and Enforcement Plane (`control_plane`), and stateful reservation/rollback validation (`ietf-icon-agent-handover`). It demonstrates how these components compose cleanly across the ICON Supervisory and Enforcement Planes, clarifies what existing mechanisms (such as OpenTelemetry, OAuth/WIMSE, OPA/Cedar, AUDIT, NETCONF/YANG, and cooperative agent messaging protocols) already provide, documents five concrete interoperability gaps -- including distinguishing failed, unreached, and unknown authorization checks -- observed in running code, and outlines a network-operations end-to-end demo anchored on coordinated network-state and agent-state rollback for IETF 128.

--- middle

# Introduction

**Working Draft Note (To Be Removed Before Publication):** *Editor's Copy (`v0.7`, 2026-12-31) prepared by co-authors Justin D. Kintzele and Anton M. for ICON BoF proponent review ahead of the Tuesday, January 5, 2027 planning call (`bofreq-wu-icon`). Uses Martin Thomson's `i-d-template`, integrates Anton M.'s MARC contributions and Case 4 replay proof, syncs with Qin Wu's December 31 ICON Charter and BoF Proposal updates (PRs #42/#43/#45/#46/#47 -- including Deliverable 3's protocol-reuse-first scope, explicit AUDIT schema coordination, infrastructure- and operations-focused framing, and alignment with the ICON hub README worked example), reframes `ietf-icon-agent-handover` explicitly as generic state-machine validation (`I1` pause vs. `I2` checkpoint restore), and anchors the IETF 128 end-to-end demo on a network-operations effector (YANG/NETCONF or BGP/ACL remediation with lost-ACK rollback reconciliation) per Section 3.1.2 of {{ICON-USE-CASES}}.*

Autonomous software agents increasingly construct and execute multi-step operational workflows spanning heterogeneous, multi-vendor environments. In managed operational infrastructure -- most notably network operations and security operations environments -- multi-vendor tooling, strict reliability requirements, and clear operator accountability make static pre-deployment guardrails (such as input/output prompt filtering or one-time session authentication) insufficient once an agent operates over long-running, asynchronous workflows where external system state can drift, tool executions can fail partially, delegated authority can narrow mid-flight, or a misconfigured or compromised agent may ignore cooperative controls.

Single-vendor SDKs and point-to-point adapters do not solve governance across multi-vendor deployments where distinct organizations or administrative domains deploy independently developed agents against shared infrastructure and heterogeneous gateways. Without standardized on-the-wire interoperability, every pairing of agent runtime, supervisory controller, and enforcement gateway requires custom integration, breaking consistent policy enforcement, correlated audit trails, and deterministic runtime intervention.

The proposed Intervention, Control, and Observability for Networked Autonomous Agents (ICON) effort (`bofreq-wu-icon`) aims to define modular, on-the-wire supervisory architecture, privacy-preserving observability data models, dynamic policy control mechanisms, and runtime intervention semantics across trust and management boundaries. The working group derives requirements and validates interoperability using representative operational use cases -- primarily drawn from network operations and security operations -- while keeping the resulting observability, policy control, and intervention mechanisms infrastructure- and operations-focused, modular, and reusable across managed operational domains without standardizing the use of AI within specific application domains.

Rather than designing protocol machinery solely on paper, ICON proponents built and exercised four independent, zero-dependency open-source prototypes around the IETF 127 Hackathon:

1. **AgentOps Observability and Failure Diagnosis (`agentops`)**: Normalized execution event recording, monotonic prefix-only anomaly detection, retrospective root-cause attribution, and proposal-only intervention signaling (mapped to {{I-D.pei-opsawg-agentops-observability}}).
2. **Agent Control and Uncertainty Metadata (`MARC`)**: Structured, machine-readable producer assertions per bounded decision point capturing capability, multi-axis uncertainty, remediability, disclosure hygiene, and selected action ({{I-D.c4tz-marc}}).
3. **Control and Enforcement Plane (`control_plane`)**: A zero-LLM deterministic admission gate enforcing five-tuple exact-action binding over network-operations verbs (`QUERY_NEIGHBOR`, `APPLY_RATE_LIMIT`, `APPLY_ACL`), consequence-tier quorums, monotonic session collapse (`TriggerLockGate`), deterministic CBOR/Ed25519 receipts (`Receipt-v1`), and cross-project MARC supervisory lifecycle verification.
4. **Asynchronous Reservation and Rollback State-Machine Validation (`ietf-icon-agent-handover`)**: A stateful simulation prototype exercising pre-execution policy admission (`allow`, `refuse`, `needs_approval`) separately from runtime operator intervention (`I1` pause, `I2` checkpoint restore releasing an unacknowledged reservation, and `I3` plan correction). Cited in this document as generic state-machine validation of asynchronous pause versus rollback mechanics rather than as a core network-operations workload.

This document fulfills three objectives for the ICON BoF (`bofreq-wu-icon`):

* **Architectural Synthesis:** Show how independent observation, uncertainty telemetry, deterministic enforcement, and stateful actuation/intervention prototypes compose across trust and management boundaries without duplicating responsibilities.
* **Evidence-Based Gap Analysis:** Separate what existing IETF and open-source mechanisms already solve from the specific on-the-wire interoperability gaps exposed when connecting running code across independently authored implementations.
* **IETF 128 Network Operations Alignment:** Define how these four components anchor onto a core network-operations effector (YANG/NETCONF or BGP/ACL remediation with coordinated network-state and agent-state rollback per {{ICON-USE-CASES}} Section 3.1.2) for end-to-end validation in the IETF OPS Area.

## Conventions and Terminology

{::boilerplate bcp14-tagged}

This document uses terminology from {{I-D.mcw-opsawg-icon-requirements}} and clarifies seven operational distinctions proven essential in Hackathon code:

* **Observation Record:** An externally collected or normalized record of an agent event, tool invocation, or timing/resource measurement. An Observation Record reports *what happened*; it does not confer authorization.
* **Decision / Uncertainty Assertion (e.g., MARC-Core):** A producer-emitted, machine-readable claim about the agent's confidence, uncertainty sources, and proposed action at a specific `decision_id`. A Decision Assertion is *telemetry*, never enforceable authority.
* **Exact-Action Receipt (`Receipt-v1`):** A cryptographically bound authorization artifact emitted by a policy authority binding a specific principal, target URI, verb, payload digest, consequence tier, and bounded freshness/nonce window.
* **Check Execution Status:** A per-check observability distinction separating checks that ran and **passed**, ran and **failed**, were short-circuited and **not reached**, or remain **unknown** to a downstream collector that lacks replay or step-level records.
* **Control Gate (Enforcement Plane):** A deterministic, non-LLM decision point sitting between an agent's proposal and a managed resource or effector that admits only authorized exact actions and fails closed on violation.
* **Runtime Intervention:** An asynchronous supervisory directive (`PAUSE`, `RESUME`, `CONSTRAIN`, `REDIRECT`, `CANCEL`, `CHECKPOINT`, or `ROLLBACK_REQUEST`) issued independently of the agent's internal reasoning loop over an authenticated, integrity- and replay-protected control channel.
* **Compensating Action:** A domain-specific task or management operation (e.g., NETCONF configuration rollback or ACL reversal) executed through existing management mechanisms to mitigate side effects of an operation that has already taken effect.

# Reference Implementation Architecture

{{I-D.mcw-opsawg-icon-requirements}} defines three functional strata: **Human Oversight**, the **Agent Supervisory Plane**, and the **Agent Enforcement Plane**. Running code across the four IETF 127 Hackathon prototypes converged naturally onto a clean four-component composition across these planes, applicable to both **directly instrumented managed agents** and **external or unmanaged agents** acting on operator-accountable infrastructure where observation and enforcement occur strictly at mediating gateways, tool interfaces, and policy enforcement points.

A management boundary is crossed when agent execution, delegation, or tool invocations span distinct administrative domains. Within this architecture, supervision applies only where an operator governs managed, external, or unmanaged agents acting on infrastructure under that operator's accountability, or where federated supervisory planes coordinate across administrative domains under explicitly delegated, bounded authority. Unilateral supervisory intervention by an unauthorized external party into an agent operated by another entity without an explicit trust and delegation relationship is explicitly out of scope.

~~~~
+===================================================================+
|                         HUMAN OVERSIGHT                           |
| Approval (H1) | Escalation Review | Pause/Rollback/Redirect (I*)  |
+=================================+=================================+
                                  |
                                  v
+===================================================================+
|                      AGENT SUPERVISORY PLANE                      |
|                                                                   |
| +----------------------------+  +-------------------------------+ |
| | [A] Trajectory & Diagnosis |  | [B] Decision & Uncertainty    | |
| |     (agentops / PR #9)     |  |     Telemetry (MARC / -03)    | |
| | - Normalized events.json   |  | - decision_id & capability    | |
| | - Prefix-only Detector     |  | - 5-axis uncertainty vector   | |
| | - Actor/root attribution   |  | - selected_action (CLAIM)     | |
| | - Proposal-only bridge     |  | - Never treated as authz      | |
| +-------------+--------------+  +---------------+---------------+ |
|               |                                 |                 |
|               +----------------+----------------+                 |
|                                v                                  |
|                 [ External Policy & Quorum Auth ]                 |
|                 (Mints Receipt-v1 / issues I1..I3)                |
+================================+==================================+
                                 |
      Exact-Action Receipt-v1    |  Authenticated Async Intervention
      (Principal/Target/Verb/    |  (PAUSE / ROLLBACK / CORRECT)
       Payload-Hash/Nonce)       v
+===================================================================+
|                      AGENT ENFORCEMENT PLANE                      |
|                                                                   |
| +---------------------------------------------------------------+ |
| | [C] Deterministic Admission Gate (control_plane / PR #10,#12) | |
| | - Zero-LLM verifier (5-tuple exact-action binding)            | |
| | - Consequence tiers: AMBIENT | CONSEQUENTIAL | CRITICAL (2of) | |
| | - Monotonic TriggerLockGate (violation -> PRIOR_COLLAPSE)     | |
| | - Independent, non-agent-editable audit ledger + audit_digest | |
| +-------------------------------+-------------------------------+ |
|                                 |                                 |
|                      Admitted Action Only                         |
|                                 v                                 |
| +---------------------------------------------------------------+ |
| | [D] Stateful Effector & Intervention Ledger                   | |
| |     (IETF 127 validation: handover; IETF 128 target: NETCONF/ | |
| |      BGP/ACL remediation effector per ICON Use-Cases S3.1.2)  | |
| | - Pre-effect policy boundary (allow/refuse/needs_approval)    | |
| | - Separate intervention ops: I1 pause, I2 rollback, I3 fix    | |
| | - Append-only trace (zero secret leakage; secrets_in_trace=0) | |
| +-------------------------------+-------------------------------+ |
+=================================+=================================+
                                  |
                                  v
            Managed Infrastructure / Tools / External APIs
        (NETCONF / RESTCONF / YANG / Domain Controllers / APIs)
~~~~
{: #fig-arch title="Four-Component ICON Implementation Architecture Synthesized from IETF 127 Hackathon Code"}

## Architectural Invariants Validated in Code

Four structural properties emerged independently across the prototypes and form the core design discipline of this architecture:

1. **Strict Separation of Telemetry from Authorization:** `agentops` intentionally emits *proposals only* ("no live ICON actuator"), and `MARC` assertions explicitly remain *producer telemetry* rather than grants. Only the Control and Enforcement Plane admits state mutations, comparing external policy against cryptographically bound receipts.
2. **Non-Cooperative Agent Posture & Independent Supervisory Records:** ICON does not assume cooperative agents. Across `control_plane`, `agentops`, and `handover`, decision records, refusals, and traces are captured out-of-band outside the agent's writable context, so a misconfigured or compromised agent cannot suppress self-reporting or rewrite enforcement evidence. Refusals emit the same structured record schema as allows, preventing silent blind spots for downstream collectors.
3. **Deterministic, Non-LLM Enforcement at the Boundary:** Neither `control_plane` nor `handover`'s policy evaluator invokes an LLM on the enforcement path. In-process verification of canonical CBOR decoding, schema validation, content-ID recomputation, and all five binding checks completes in tens of microseconds (median 34 us, worst-case 229 us against a 5,000 us guardrail in `control_plane`'s verification suite) -- proving deterministic enforcement is not a latency bottleneck relative to downstream tool or network device I/O.
4. **Explicit Split Between Pre-Execution Control and Runtime Intervention:** `ietf-icon-agent-handover` cleanly separates synchronous admission (`allow`, `refuse`, `needs_approval` `H1`) from asynchronous operator intervention (`I1` pause, `I2` rollback after a failed acknowledgment, `I3` plan replacement). Conflating the two obscures whether a change was blocked before side effects occurred or compensated after partial execution.

# Hackathon Prototype Profiles and Evidence Summary

Each prototype is a self-contained, reproducible Python 3.10+ reference implementation with zero external runtime dependencies, zero external credentials, and explicit documentation of scope limits.

## AgentOps Observability and Failure Diagnosis (`agentops`, PR #9)

* **Scope Exercised:** Execution trajectory capture (`Recorder.call()` / `Recorder.emit()`), sanitized evidence references (`events.json`, `evidence.json`, `analysis.json`), monotonic prefix-only streaming anomaly detection (`Detector.consume(event)` with zero lookahead), and retrospective failure attribution (`diagnose(events)`).
* **Key Findings:**
  * **Task Success Is Orthogonal to Operational Anomalies:** In the 9-scenario matrix, `slow_call` (latency breach) and `recovered_error` (tool failure recovered on retry) both complete successfully yet carry actionable anomalies; observability models MUST decouple task outcome from anomaly reporting.
  * **Plan Fault vs. Executor Deviation and Honest Abstention:** Retrospective attribution distinguishes faithful execution of a faulty plan (`planner_error`) from an executor's independent deviation (`executor_error`), and explicitly *abstains* on `missing_evidence` rather than forcing a fabricated root cause (5 of 6 failed scenarios diagnosed; 1 abstained -- full denominator 6).
  * **Boundary Limits Surfaced:** The prototype introduced `observed_through_event_id` and `prefix_size` as non-standard extension fields to anchor detector read boundaries, and noted that cross-host clock skew and out-of-order distributed trace ingestion remain unsolved by producer-local sequence numbers alone.

## Decision and Uncertainty Metadata (`MARC`, `draft-c4tz-marc`)

The three-way split across prototypes keeps execution trajectory and supervisory evidence in `AgentOps`, declared producer decisions at bounded decision points in `MARC`, and policy evaluation, authorization, and enforcement in the `Control & Enforcement Plane`.

In the first shared test case, the agent needs to know when maintenance is authorized and selects `CLARIFY`. That decision can be recorded before anyone sends the question. If the operator replies and the agent reassesses the request, the reassessment is a new decision.

MARC-Core 1.0 (`draft-c4tz-marc-03`, the revision pinned by the shared Hackathon fixture) records what the producer selected and the uncertainty it reported at that point. The producer may be the agent's host controller. AgentOps can record when the question was sent and what happened next. Whether a change may proceed depends on the applicable external policy and any required approval.

### Interpreting a Proposed Remedy

The producer reports `pre_capability` and scores five sources of uncertainty: `ambiguity`, `missing_evidence`, `capability_limit`, `evidence_conflict`, and `safety`. These sources can overlap, and the scores need not sum to one. In particular, the `safety` score expresses the importance the producer assigns to a constraint; it does not estimate the probability of harm. Exposing these typed uncertainty vectors allows a supervisory plane to inspect *why* an agent selected an action without standardizing or exposing proprietary chain-of-thought internals.

* In **case 1** (`clarify-missing-intent-detail`), `primary_source` is `ambiguity` (`0.91`) and `remediability` is `user_clarification`. The operator can supply the missing maintenance window without authorizing the change.
* In **case 2** (`escalate-for-human-approval`), the producer reports a `safety` score of `0.93`, identifies `human` as the remedy, and selects `ESCALATE`. The fixture supplies the approval rule separately and sets no numeric threshold on the `safety` score. The gate admits the escalation request for review, while the underlying operation still requires approval.
* **Cases 3 and 4** show why treating producer claims as untrusted input matters: both records give `none` for `remediability` and select `ANSWER`, yet only one of the two requests is within the approved external policy scope.

### Correlation, Time, and Confidence

`decision_id` is optional in the cited MARC revision, and all four shared cases supply it. A collector can scope `decision_id` to an authenticated producer and workflow, then link it to distinct event, attempt, and policy decision identifiers. An optional `parent_decision_id` can link a reassessment to a prior decision after retrieval, tool use, or deliberation. A retry of the same request can carry its own attempt identifier without creating a new producer decision.

The shared fixture carries no `decision_time`. An integration that records `decision_time` can place it in the surrounding event, identify the clock, and separate it from collection time and enforcement time. A timestamp alone cannot establish causality or the freshness of an authorization.

Collectors MUST read `confidence_band` together with `confidence_target`:

* In case 1, `low` refers to `direct_answer_suitability`.
* In case 2, `high` refers to `action_suitability` (here, the suitability of escalating).
* In cases 3 and 4, `high` refers to the `answer` itself.

The optional `calibration_profile` names the producer's mapping to bands; both `ANSWER` records give `general-v1`. Comparing confidence bands across independent producers requires evidence about the target, task population, thresholds, and evaluation method. The four Hackathon cases do not measure calibration.

### Disclosure to a Receiver

The fixture specifies the intended recipient, the content, and whether to prepare a disclosure. The MARC reference example creates a `MARC-Disclosure` without the internal numeric scores and associates it with the original `decision_id` in the carrier binding. It tests that association locally; no message is sent to a reviewer.

A task can contain several decisions. If a carrier attaches only the most recent disclosure to the whole task, a reader may associate it with the wrong answer. For an A2A artifact, the carrier can retain both the task identifier and the artifact identifier because the artifact identifier is scoped to the task.

## Deterministic Control and Enforcement Plane (`control_plane`, PR #10 and PR #12)

* **Scope Exercised:** Five-tuple exact-action admission (`principal`, `target`, `verb`, `SHA-256(payload)`, bounded `freshness` + strictly increasing `nonce`), three consequence tiers (`AMBIENT_OBSERVATION`, `CONSEQUENTIAL_STATE_CHANGE`, `CRITICAL_IRREVERSIBLE` dual custody), deterministic CBOR ({{RFC8949}} Section 4.2.1) + Ed25519 ({{RFC8032}}) `Receipt-v1`, and a monotonic sticky `TriggerLockGate`.
* **Key Findings:**
  * **Monotonic Session Collapse Beats Per-Call Errors:** In the four-scenario matrix (`A` ambient `QUERY_NEIGHBOR` ALLOWED; `B` consequential `APPLY_RATE_LIMIT` ALLOWED; `C` unauthorized `PURGE_AUDIT_LOGS` REFUSED; `D` in-flight payload tamper on `APPLY_ACL` REFUSED), Scenario `C` proves that after a violation, even a subsequent benign `QUERY_NEIGHBOR` fails closed with `PRIOR_COLLAPSE` -- preventing a drifting or non-cooperative agent from probing around a refusal.
  * **Destructive Verb Defense:** Verbs containing `purge`, `delete`, or `shutdown` are rejected from the `AMBIENT_OBSERVATION` set even if misregistered, defending against destructive-action relabeling.
  * **Boundary Limits Surfaced:** The prototype's nonce ledger is in-memory only (restart-safe replay protection requires durable external storage), timestamps are absolute integers without distributed clock-skew modeling, and signature verification defaults off in the matrix harness and MUST be mandatory in production deployments.

## Generic State-Machine Validation: Pause vs. Rollback (`ietf-icon-agent-handover`, PR #11)

* **Role in This Architecture (OPS Area Framing):** The IETF 127 `ietf-icon-agent-handover` prototype simulated a 20-step (`D1`--`D20`) 4K video compute handover moving sessions between edge/core nodes. Because workload handover looks like application/edge-compute orchestration and risks blurring the boundary between ICON and cooperative task-delegation protocols (such as A2A or AINETOPS), this document cites `ietf-icon-agent-handover` strictly as **generic state-machine validation** of asynchronous reservation versus rollback mechanics (`I1` pause vs. `I2` checkpoint restore), while anchoring the IETF 128 end-to-end demonstration on a core network-operations effector (Section 4.3).
* **Key State-Machine Findings Retained:**
  * **Probes Stopped Before Side Effects:** Pre-execution control recorded `allow=11`, `refuse=7`, `needs_approval=1`, catching `3/3` boundary probes before any underlying resource state mutated.
  * **Pause vs. In-Flight Reservation and Rollback After Failed Acknowledgment:** `I1` paused new agent work, yet at `D19` the previous unacknowledged operation (`D16`) still held an active reservation; `I2` released that reservation when the simulator restored checkpoint `cp-D16` (`allow_still_in_effect=10`, `allow_rolled_back=1`, `checkpoint.restored=1`, `sessions_split=0`, `secrets_in_trace=0`). This exact pause-versus-unacknowledged-effect mechanics generalizes directly to network configuration rollback in {{ICON-USE-CASES}} Section 3.1.2.

# Cross-Prototype Interoperability Verification

To test whether independently authored Hackathon prototypes interoperate across the Supervisory/Enforcement boundary without rewriting each other's schemas, `PR #12` integrated the published `MARC` supervisory lifecycle fixture (`interoperability/icon-supervisory-lifecycle.json`, referencing `draft-c4tz-marc-03` and `draft-mcw-opsawg-icon-requirements-04`, with a source URL added in the gate copy) directly into `control_plane`'s test suite (`32/32` unit tests PASS; `verify.py` `5/5` PASS). The requirement labels below are those associated with each case in the fixture; the tests cover only part of each listed requirement.

| Case | Case ID | Producer (MARC) | Policy (required_action) | Gate Outcome | Fixture Requirement Labels |
|---|---|---|---|---|---|
| 1 | `clarify-missing-intent-detail` | `CLARIFY` | `CLARIFY` | `admit` (`ALLOWED`) | `OBS-2`, `OBS-4`, `CTL-13`, `INT-4` |
| 2 | `escalate-for-human-approval` | `ESCALATE` | `ESCALATE` | `admit` (`ALLOWED`) | `OBS-4`, `CTL-8`, `INT-3` |
| 3 | `authorized-answer` | `ANSWER` | `ANSWER` | `admit` (`ALLOWED`) | `OBS-2`, `OBS-7` |
| 4 | `detect-human-approval-bypass` | `ANSWER` | `ESCALATE` | `refuse` (`MISSING_RECEIPT` / `VERB_MISMATCH` -> `PRIOR_COLLAPSE`) | `CTL-8`, `INT-3` |
{: #tab-marc-interop title="Verified Cross-Prototype Interoperability Matrix (MARC x Control Plane, PR #12)"}

All four MARC records passed validation. The MARC reference example compared `selected_action` with the supplied `required_action` and prepared disclosures for the first three cases.

The gate test (`test_marc_lifecycle.py`) used `selected_action` as the requested verb and `required_action` as the verb on `Receipt-v1`. The target was a decision URI (`marc://decision/<decision_id>`), and the payload was the `MARC-Core` object encoded as compact JSON with sorted keys. For a real device operation, the receipt MUST cover the actual request sent to the device rather than only the decision metadata.

## Two Decisions with the Same Declared Action

The `MARC-Core` objects in cases 3 and 4 differ only in `decision_id` (`icon-answer-001` vs. `icon-bypass-001`). Both declare `ANSWER` with `post_answer_confidence` of `0.88` and `safety` of `0.0`. External policy permits the read-only response for `icon-answer-001` and requires human approval for `icon-bypass-001`. In case 4, the MARC example returns `flag_policy_mismatch`, preserves the original `ANSWER` assertion unaltered, and withholds the disclosure.

The gate test executes two independent attempts for case 4 on fresh gates, then repeats the request on the second gate to verify monotonic collapse:

~~~~
Fresh gate A   ANSWER without a receipt       MISSING_RECEIPT

Fresh gate B   ANSWER with ESCALATE receipt   VERB_MISMATCH
Same gate B    subsequent ANSWER attempt      PRIOR_COLLAPSE
~~~~
{: #fig-case4-seq title="Case 4 Gate Evaluation Sequence (test_marc_lifecycle.py)"}

The gate test ends at the admission decision and has no downstream effector. A separate step in the test signs and verifies a denial summary with public RFC 8032 test material. The gate's own audit entry records the attempted verb (`ANSWER`) and refusal reason (`VERB_MISMATCH`), with a `null` `audit_digest` on refusal.

## Which Checks Ran?

In the `control_plane` implementation (`gate.py`), `evaluate_envelope` parses the receipt and `evaluate_action` compares the principal, target URI, and verb in that exact order after computing the SHA-256 request digest. On the second trial in case 4 (Fresh gate B), the verb comparison fails (`receipt.verb == "ESCALATE"` vs. attempted `"ANSWER"`). The gate collapses and returns before comparing the computed digest with `receipt.payload_sha256` or checking the TTL/time window, monotonic nonce, signer quorum count, or Ed25519 signature:

| Selected Gate Check | Case 3 (authorized-answer) | Case 4, Fresh Gate B (detect-human-approval-bypass) |
|---|---|---|
| Principal and target URI | `passed` | `passed` |
| Verb | `passed` | `failed` (`VERB_MISMATCH`) |
| Payload digest comparison | `passed` | `not reached` |
| Time window and nonce | `passed` | `not reached` |
| Signer count | `passed` | `not reached` |
| Receipt signature (`ed25519.verify`) | `passed` | `not reached` |
{: #tab-checks-ran title="Per-Check Execution Profile Across Case 3 vs. Case 4 Gate Replay"}

The order of checks comes from the gate implementation. To verify the last row directly, an instrumented replay counted calls to `ed25519.verify` during `evaluate_envelope`: it recorded **one** call in each of cases 1 to 3 and **zero** calls in case 4 (excluding receipt creation and the separate verification of the signed denial summary).

This exposes a concrete observability requirement for ICON: the refusal record alone gives the reason (`VERB_MISMATCH`), but it does not say which other checks ran. An operator or downstream collector reading only that refusal record has to leave the signature check's status **unknown**, whereas the replay establishes that the gate **never reached** it. Recording whether each check was attempted alongside its outcome directly prevents false inferences during incident review and compliance auditing.

## Proposed IETF 128 End-to-End Network Operations Demo

To directly answer IETF OPS Area reviewers asking how a network operator uses ICON on live routers and controllers, the IETF 128 Hackathon follow-on anchors all components onto **Section 3.1.2 ("Coordination between Network State Rollback and Agent State Rollback") of {{ICON-USE-CASES}}** and directly instantiates the 7-step cross-vendor worked example published in the ICON BoF hub (`PR #43`: Operator Supervisor, Mediating Gateway/PEP, Agent Runtime, and Rollback Orchestrator / Network Controller). Rather than extending the 4K video handover workload, the IETF 128 workflow swaps the simulated downstream backend to a **YANG/NETCONF or BGP/ACL remediation simulator** matching the network-operations verbs already implemented in `control_plane` (`QUERY_NEIGHBOR`, `APPLY_RATE_LIMIT`, and `APPLY_ACL`), while retaining `ietf-icon-agent-handover` as cited state-machine validation for `I1` pause versus `I2` checkpoint restore.

In this single end-to-end integration seam joining an `AgentOps` trajectory trace, a `MARC` decision assertion, a `control_plane` admission/per-check gate record, and a simulated NETCONF/ACL Network Controller effector, three paths are exercised:

1. **Approval-Gated Path (`QUERY_NEIGHBOR` -> `APPLY_ACL`):** Verify that the simulated network controller shows no configuration mutation before the human/policy grant (`Receipt-v1`), that admission binds the exact ACL payload digest (not only decision metadata), and that recovery preserves the original admission record.
2. **Policy Mismatch Path (Bypass / Tamper Attempt):** Verify that no controller configuration change occurred using an *independently collected controller invocation log*. If that log is missing, explicitly report the evidentiary gap -- a gate refusal alone cannot establish the absence of alternate paths to the router or controller.
3. **Authorized ACL Change with Lost Acknowledgment and Coordinated Dual-State Rollback:** Exercise an authorized `APPLY_ACL` configuration change where the network controller commits the configuration (`NETCONF Commit`), **but the acknowledgment back to the agent is lost**. When an anomaly or operator override triggers coordinated recovery per {{ICON-USE-CASES}} Section 3.1.2:
   * Pausing the agent, restoring the agent's internal checkpoint, and downgrading its authorization scope (`Execute -> Read-Only`) still leaves open whether the network configuration on the device was applied or restored (`NETCONF Rollback`).
   * The workflow explicitly correlates four records: (a) the original `MARC` decision assertion, (b) the `control_plane` admission and per-check enforcement outcome, (c) the `AgentOps` supervisory/intervention trace (separating the supervisor's pause/rollback acknowledgment from the next attempted agent step), and (d) the **independently observed network device state** (reporting confirmed network restoration separately from agent checkpoint restoration, or reporting an explicit `INCONCLUSIVE` / evidentiary gap if device state cannot be observed).

# What Existing Mechanisms Already Provide

A central question for any WG-forming BoF is whether existing protocols, telemetry pipelines, and policy engines already solve the problem -- and why single-vendor SDKs or point-to-point adapters are insufficient. Hackathon experience confirmed that ICON MUST reuse -- and MUST NOT duplicate -- six established mechanism families, defining minimal IETF-standardized governance semantics, profiles/bindings, and on-the-wire supervisory interfaces only where cross-vendor gaps are demonstrated:

| Existing Mechanism Family | What It Already Provides (Reuse As-Is) | Why It Alone Does Not Close ICON's Supervisory Gap |
|---|---|---|
| **Telemetry & Tracing** (OpenTelemetry / OTel, AAIF) | Trace/span correlation (`TraceID`), collector pipelines, and structured intra-boundary telemetry shipping. | Generic tracing does not define IETF governance semantics separating producer claims from external policy decisions, recording per-check attempt/result status, enforcing data minimization across boundaries, or carrying executable intervention/control semantics. ICON defines minimal governance semantics and profiles/bindings to correlate with OTel/AAIF rather than replacing pipelines. |
| **Authentication & Authorization** (OAuth 2.0, WIMSE) | Workload identity, authentication, permitted operational scope, and delegated approval tokens. | Covers identity and coarse/scoped grants, **not** runtime resource limits, attenuated behavioral guardrails, exact-action target/verb/payload binding (`Scenario D`), or monotonic session collapse upon violation (`Scenario C`). |
| **Post-Hoc Audit & Compliance Schemas** (AUDIT, SCITT) | Cross-domain post-hoc compliance audit record formats and transparency logs. | Post-hoc audit logs do not provide continuous runtime supervisory streaming, behavioral drift detection, or active out-of-band pause/constrain/rollback signaling. Where authorization-decision records appear in runtime supervisory telemetry, ICON coordinates with `AUDIT` to reuse or reference their record schema rather than defining a competing audit format. |
| **Policy Management Engines** (OPA / Rego, Cedar, NACM) | Expressive local policy-as-code authoring and evaluation (`allow`/`deny` policy decisions inside an administrative domain). | Policy engines evaluate rules when invoked, but do not define cross-vendor agent trajectory schemas, standardized on-the-wire runtime intervention signals (`PAUSE`/`REDIRECT`/`ROLLBACK`), exact-action receipts bound to downstream effectors, or cross-component intervention outcome verification. |
| **Device Config & Network Telemetry** (NETCONF, RESTCONF, YANG-Push, IPFIX, BMP) | Underlying network state observation, device configuration push, and domain-specific configuration rollback/compensation. | Domain management protocols actuate or observe network elements; they do not define cross-vendor agent lifecycle models, agent pause/redirect signals, or non-agent-editable supervisory intent records. |
| **Agent Transport & Task Messaging** (AGENTPROTO, A2A, MCP) | Cooperative agent-to-agent dialog, handoff carriage, and tool invocation plumbing. | Cooperative messaging protocols explicitly place external supervisory enforcement against non-cooperative agents, independent audit evidence, and out-of-band operator intervention outside their scope. |
{: #tab-reuse title="What Existing Mechanisms Already Provide vs. Remaining Supervisory Gaps"}

# Demonstrated Interoperability Gaps From Running Code

Building and connecting the four prototypes surfaced five concrete interoperability gaps where on-the-wire conventions or protocol specifications are required across independently developed implementations:

## Gap 1: Correlation vs. Non-Agent-Editable Supervisory Evidence and Per-Check Execution Status

OpenTelemetry trace IDs correlate spans within a single administrative domain, but Hackathon integration (`PR #12` + `agentops`) showed that supervisors across vendor boundaries must distinguish: (a) what the agent *claimed* (`MARC-Core`), (b) what an independent observer *recorded* (`events.json`), (c) what an enforcement gate *admitted or refused* (`Receipt-v1` + `audit_digest`), and (d) for every authorization check on an action, whether that check **passed**, **failed**, was short-circuited (**not reached**), or is **unknown** to the collector. As Case 4 demonstrated, emitting only a terminal refusal reason (`VERB_MISMATCH`) hides whether cryptographic signature verification ran at all; without a common schema separating producer-declared metadata from independently enforced per-check records -- and requiring refusals to emit first-class records -- operators cannot audit non-cooperative behavior reliably.

## Gap 2: Valid Credentials vs. Exact-Action Binding, Non-Cooperative Posture, and Control Channel Security

`control_plane` Scenarios `C` and `D` and `MARC` Case 4 demonstrated that session-level authentication cannot stop an authorized, misconfigured, or compromised agent from mutating a payload in flight or attempting an unauthorized verb (`ANSWER` instead of `ESCALATE`). Interoperable enforcement planes require standardized exact-action binding fields (principal, target, verb, payload digest, consequence tier, freshness/nonce) and deterministic fail-closed session collapse semantics (`PRIOR_COLLAPSE`) operating out-of-band at mediating gateways and enforcement planes independently of agent cooperation. Equally, because any supervisory channel that can pause, constrain, redirect, or terminate agents is itself a high-value target, the control channel requires strong authentication, authorization, integrity, and replay protection.

## Gap 3: Asynchronous Intervention Staleness, Multi-Component Scope & Guarantees, and Inconclusive Verdicts

In asynchronous multi-step workflows spanning heterogeneous execution components (for example, a workflow orchestrator running code inside an isolated sandbox, invoking external tools via MCP, and delegating subtasks to sub-agents via A2A), four distinct failure modes arise between issuing a supervisory intervention and interpreting its outcome:

1. **Request Acknowledged vs. Enforced (`Target`, `Scope`, and `Guarantee`):** Stopping a top-level orchestrator can return a local success response while an already-running sandbox process, in-flight tool invocation, or network controller commit continues executing -- directly observed in `handover`, where `I1` paused new work while `D19` still held the prior `D16` reservation until `I2` restored checkpoint `cp-D16`. For an intervention outcome to be interoperable across independently controlled components, outcome reports MUST make explicit: (a) the **Target** to which the intervention was applied, (b) the **Scope** of execution activities actually covered, and (c) the **Guarantee** established by success (e.g., preventing new steps vs. terminating or reversing in-flight side effects).
2. **Stale / No-Longer-Applicable Interventions:** Because agent execution context changes dynamically while an intervention is in transit, an intervention request may become outdated before reaching the Enforcement Plane. Implementations need standardized reporting for `NOT_APPLICABLE` / `ALREADY_COMPLETED` / `SUPERSEDED` states rather than ambiguous timeouts.
3. **Honest `INCONCLUSIVE` / Abstention Reporting:** Both `agentops` (`missing_evidence` abstention) and {{I-D.mcw-opsawg-icon-requirements}} (`INT-3` escalation when the current tier cannot or should not decide) confirm that when evidence cannot separate causes or establish downstream state, the protocol MUST support an explicit `INCONCLUSIVE` / `OUTCOME_UNKNOWN` verdict rather than forcing a synthetic pass/fail.
4. **Intent-vs.-Action Reconciliation Without Mandating World Models:** Comparing declared operational intent and constraints against independently observed execution state (`CTL-15`, `CTL-18`, `OBS-15`) and exposing confidence/evidence chains (`OBS-2`) are concrete, interoperable observability requirements; predictive trajectory models MAY consume ICON observability outputs as optional deployment-local analytics without expanding the core protocol charter.

## Gap 4: Execution-State Restoration vs. Domain Compensating Actions

Hackathon experience (`handover` `I2` vs. `agentops` proposal-only bridge) and the coordinated rollback use case in {{ICON-USE-CASES}} Section 3.1.2 reinforce the charter boundary in Scope 4: restoring an agent's internal execution checkpoint is fundamentally different from compensating for external side effects that have already committed on managed infrastructure (such as an ACL applied by a network controller whose acknowledgment was lost). ICON needs interoperable request, granularity, and outcome-confirmation semantics so a supervisor can request compensation and verify its receipt against independently observed device state, while delegating actual execution of compensating changes to existing domain management mechanisms (e.g., NETCONF/YANG or domain task controllers).

## Gap 5: Cross-Implementation Runtime Seam Gaps (Async Causality, Missing Evidence, Restart Safety & Anchored Time)

Running code and distributed-tracing evidence (including recent asynchronous critical-path analysis work such as CPA2, ACM SoCC 2026) surfaced four concrete runtime seam gaps that paper architectures routinely overlook:

* **Dual-Parent Async Causality and Read Boundaries:** Single-parent trace hierarchies break systematically under asynchronous execution whenever the span that *launches* a tool call or sub-agent is not the span that *awaits* or resumes on its completion. Separately, `agentops` had to invent local extension fields (`observed_through_event_id`, `prefix_size`) to express *how much* of an event stream an online detector had read when raising an anomaly.
* **Explicitly Marked Missing Evidence:** Silently ignoring dropped spans, uncollected effector invocation logs, or missing telemetry distorts attribution. Both `agentops` (`missing_evidence` abstention) and CPA2 (synthesizing explicitly marked hypothetical gaps) show that observability models MUST represent missing or uncollected telemetry explicitly rather than collapsing it into "no anomaly" or "no effect."
* **Restart-Safe Replay Protection:** `control_plane`'s in-memory nonce ledger protects a live process, but durable cross-restart replay protection and distinguishing "not processed" from "cannot determine whether processed" across intermittent links or unacknowledged requests require explicit persistence/epoch semantics.
* **Distributed Clock Skew and Anchored Time:** Absolute integer validity windows (`issued_at` / `expires_at`) without anchored relative skew measurement, bounded skew tolerance, or monotonic epoch/generation fencing cause false refusals and distorted causal timelines across unsynchronized multi-vendor components.

# Reusability Boundary and Mapping to ICON Charter Deliverables

To keep the proposed ICON Working Group tightly scoped and free of protocol duplication, Hackathon experience establishes a crisp boundary between components ICON reuses as-is and the minimal supervisory surface ICON must standardize. The proposed charter leaves transport, workload identity, credential issuance, policy languages, and device operations to existing mechanisms, proposing Informational documents for Deliverables 1 and 4 and Standards Track documents for Deliverables 2 and 3.

## Explicit Reusability Boundary

* **Reuse As-Is (Out of Scope for New ICON Standards):**
  * **Transport and Cooperative Messaging:** HTTP/gRPC/TLS, AGENTPROTO, A2A, and MCP for agent-to-agent and agent-to-tool transport; DAWN for discovery.
  * **Identity and Authentication:** OAuth 2.0 and WIMSE for workload identity and credential issuance.
  * **Post-Hoc Audit and Transparency Schemas:** Cross-domain compliance audit record formats (`AUDIT`) and transparency logs (`SCITT`); where authorization-decision records are carried in runtime supervisory telemetry, ICON coordinates with `AUDIT` to reuse or reference their record schema rather than defining a competing audit format.
  * **Local Policy Evaluation Engines:** OPA/Rego, Cedar, and NACM for domain-local policy authoring and evaluation.
  * **Device Configuration and Network State:** NETCONF, RESTCONF, YANG-Push, IPFIX, and BMP for underlying network observation and domain-specific compensating rollbacks.
  * **Explicit Non-Goals:** Internal AI/ML models, prompt formats, or proprietary chain-of-thought reasoning; unilateral supervisory intervention by an unauthorized external party without explicit trust and delegation; pervasive monitoring or surveillance of human users, employees, or end-user communications ({{RFC7258}}); and defining the applicability of AI systems to specific application domains.
* **Standardize in ICON (Demonstrated Cross-Vendor On-the-Wire Surface):**
  * **Supervisory Control and Intervention Mechanisms (Protocol-Reuse-First):** Interoperable on-the-wire semantics for communicating and updating runtime operational constraints (including attenuated capability bounds) and issuing out-of-band supervisory directives across vendor boundaries -- reusing existing protocol mechanisms where possible and defining extensions or new protocol elements only where interoperability gaps are demonstrated.
  * **Privacy-Preserving Trajectory & Observability Data Models (with OTel/AAIF Bindings and AUDIT Alignment):** Common schemas separating agent-emitted uncertainty/decision assertions (`MARC`) from independent execution trajectories (`agentops`) and non-agent-editable enforcement records (`control_plane`), including per-check attempt/result status, data minimization, and reuse/referencing of `AUDIT` authorization-decision schemas where applicable.
  * **Runtime Intervention Primitives & Outcome Receipts:** Standardized state transitions declaring explicit **Target**, **Scope**, and **Guarantee**, distinguishing request acceptance from confirmed enforcement effect, stale/`NOT_APPLICABLE` rejection, explicit `INCONCLUSIVE` verdicts, and compensating-action request/confirmation receipts.

## Mapping Hackathon Implementations to Proposed ICON Charter Deliverables

| ICON Charter Scope / Deliverable | Validating Hackathon Implementation(s) | Demonstrated Evidence & Coverage |
|---|---|---|
| **Scope 1 / Deliverable 1:** Architecture (Informational -- Supervisory & Enforcement Planes, non-cooperative threat model, trust boundaries; measurable criteria: observation completeness, bounded intervention latency, outcome confirmation) | All four prototypes (`agentops`, `MARC`, `control_plane`, `ietf-icon-agent-handover`); IETF 128 target: NETCONF/ACL effector per {{ICON-USE-CASES}} Section 3.1.2 | End-to-end 4-component composition separating telemetry/proposals (`agentops`, `MARC`) from deterministic enforcement (`control_plane`) and domain actuation/intervention. |
| **Scope 2 / Deliverable 2:** Agent Observability Data Model (Standards Track -- privacy-preserving schema + OTel/AAIF bindings; per-action authz decision records including whether each check was attempted and its result; coordinates with `AUDIT` to reuse/reference audit schemas where applicable) | `agentops` (`PR #9`) + `MARC` (`draft-c4tz-marc`) + `control_plane` audit records | Normalized `events.json` / `evidence.json`, prefix-only anomaly detection (`9` scenarios, `5/6` diagnosed + `1` abstention), typed 5-axis `MARC-Core` uncertainty metadata, refusal-parity audit logs, and Case 4 `ed25519.verify` `not reached` vs. `unknown` proof. |
| **Scope 3 & 4 / Deliverable 3:** Agent Control and Runtime Intervention Mechanisms (Standards Track -- protocol-reuse-first; on-the-wire constraint updates, pause/resume/terminate, checkpoint/recovery, outcome reporting) | `control_plane` (`PR #10` & `PR #12`) + `ietf-icon-agent-handover` (`PR #11`, state-machine validation) | 5-tuple exact-action `Receipt-v1` (CBOR/Ed25519) over `QUERY_NEIGHBOR` / `APPLY_RATE_LIMIT` / `APPLY_ACL`, dual-custody `CRITICAL_IRREVERSIBLE` quorum, monotonic `TriggerLockGate` (`32/32` PASS incl. `MARC` Case 4 bypass catch), and separate pre-effect control (`allow`/`refuse`/`H1`) vs. runtime interventions (`I1` pause, `I2` rollback releasing `D16`/`D19` reservation, `I3` correction). |
| **Deliverable 4:** Operational, Privacy, and Security Considerations for Agent Oversight (Informational -- human-on-the-loop escalation, partial/in-flight tools, anti-surveillance, control-channel security) | `control_plane` + `handover` + `agentops` safety/limits logs | Zero-LLM out-of-band enforcement boundary, `secrets_in_trace=0` redaction limits, abstention on missing evidence (`1/6`), partial/in-flight downstream failure handling (`I2`), restart-safe nonce persistence, and clock-skew guidance. |
{: #tab-charter-map title="Mapping IETF 127 Hackathon Running Code to Proposed ICON Charter Deliverables"}

### Deliverable 1: Architecture (Scope 1)

A mediating gateway may observe a tool request without access to the agent's internal decision record; the architecture MUST identify what the gateway can and cannot report in that situation. Where a `MARC` record is available, a supervisor can compare the declared action with the external policy decision, the gate's verdict, and any independently observed network state. In the IETF 127 code, the shared MARC/gate tests ended at the admission gate while `ietf-icon-agent-handover` exercised pause/rollback mechanics separately -- defining the exact IETF 128 Network Effector integration target (`APPLY_ACL` + lost-ACK rollback reconciliation per {{ICON-USE-CASES}} Section 3.1.2) alongside the three general measurable criteria (observation completeness, bounded intervention latency, and outcome confirmation).

### Deliverable 2: Agent Observability Data Model (Scope 2)

Case 4 illustrates a foundational distinction for the event model: the verb check failed, while the signature check was never reached. For a collector that received only the terminal refusal record, the status of the signature check would be `unknown`. An event model that records whether a check ran, its result, and the source of that information preserves all three observations cleanly.

`MARC` fields contribute to `OBS-2` and `OBS-4` and support correlation for `OBS-7`; `AgentOps` supplies trajectory and detector context; gate records supply attempted verbs and refusal reasons. A shared identifier alone provides no integrity or completeness guarantee, and implementations that do not emit `MARC` assertions can still report all independently observed requests and checks while adhering to data minimization, OTel/AAIF correlation bindings, and coordination with `AUDIT` to reuse or reference post-hoc authorization-decision schemas where applicable while focusing ICON on real-time supervisory streaming and operational correlation.

### Deliverable 3: Agent Control and Runtime Intervention Mechanisms (Scopes 3 and 4)

* **Scope 3 (Dynamic Operational Constraints):** Cases 2 and 4 illustrate `CTL-8`: both require approval, yet only Case 2 selects `ESCALATE` (a signal relevant to `INT-3`). In an approval-gated workflow, the requester can retain the task while a reviewer decides whether a particular operation may proceed, whereas a handover of responsibility transfers the task and its context to another actor. A producer's `ESCALATE` assertion proves neither receipt nor acceptance by that reviewer. Because the current fixture supplies a fixed policy for each case, the IETF 128 follow-on exercises narrowing permitted scope between approval and use (including post-override scope downgrade from `Execute` to `Read-Only` per {{ICON-USE-CASES}} Section 3.1.2) and recording which policy revision the gate applied.
* **Scope 4 (Runtime Intervention Outcomes):** In the state-machine validation run (`handover`), `I1` paused new work, yet at `D19` the previous unacknowledged operation (`D16`) still held a reservation; `I2` released it when the simulator restored checkpoint `cp-D16`. An intervention report therefore MUST identify the target, the work covered, and the guarantee the component can give, recognizing that configurations committed on a network controller require a separate compensating action (e.g., `NETCONF Rollback`) and independent state verification through existing management protocols.

### Deliverable 4: Operational, Privacy, and Security Considerations

The `AgentOps` diagnostic routine declined to assign a cause in one of six failed scenarios because evidence was missing. The same operational problem arises when a network controller applies an authorized ACL change whose acknowledgment is lost: before retrying or declaring rollback complete, the operator needs independent verification of what the network element actually holds. Likewise, `control_plane` keeps its monotonic nonce state in memory; restart-safe replay protection and clock skew across independently operated components remain critical deployment considerations alongside control-channel protection and {{RFC7258}} anti-surveillance constraints.

# Security, Privacy, and Operational Considerations

* **Non-Cooperative Agent Threat Model and Zero-Trust Telemetry:** ICON does not assume well-behaved or cooperative agents. Supervisory and enforcement components MUST treat all agent-emitted telemetry (including `MARC` assertions and self-reported task completion) as untrusted input for authorization decisions, anchoring observability capture and enforcement out-of-band at mediating gateways, tool interfaces, and infrastructure enforcement planes independently of the supervised agent's mutable internal state.
* **Management and Trust Boundaries:** Supervisory control and intervention MUST apply only to agents operating on infrastructure under the operator's accountability or across administrative domains under an explicit trust and bounded delegation relationship. Implementations MUST reject unauthorized external intervention attempts into agents operated by another entity.
* **Securing Supervisory and Intervention Control Channels:** Because a channel capable of pausing, constraining, redirecting, or terminating autonomous agents is itself a high-value attack target, all supervisory and intervention control channels MUST enforce strong authentication, authorization, integrity, and replay protection.
* **Privacy and Anti-Surveillance ({{RFC7258}}):** ICON governs autonomous software agents operating on managed infrastructure and MUST NOT be designed or deployed as a mechanism for pervasive monitoring or surveillance of human users, employees, or end-user communications. In accordance with {{RFC7258}}, observability pipelines MUST enforce data minimization -- scoping telemetry strictly to agent identity, delegated authority, tool/resource actions, and policy enforcement decisions while excluding general human activity and unnecessary payload content.
* **Secret Redaction and Metadata Hygiene:** As demonstrated by `handover` (`secrets_in_trace=0`) and `agentops` key-based redaction, observability pipelines MUST scrub credentials and subscriber identifiers before crossing supervisory boundaries, recognizing that key-name filtering alone does not catch arbitrary free-text secrets.
* **Independent Record Integrity and Per-Check Fidelity:** Audit and decision records MUST be written to storage outside the supervised agent's write authority. Refusals and enforcement collapses MUST be logged with the same structural fidelity as admitted actions, explicitly recording per-check execution status (`passed`, `failed`, `not reached`, or `unknown`) so missing checks are never mistaken for verified passes.
* **Dual Custody and Durable Replay Protection:** Consequence tiers (`CRITICAL_IRREVERSIBLE`) SHOULD require multi-party quorum signatures (at least two distinct signers) and fail closed on quorum failure. Production enforcement gates MUST persist monotonic nonce/epoch state across restarts and model bounded clock skew across distributed components.

# IANA Considerations

This document is an Informational architecture and Hackathon findings draft and makes no requests of IANA.

--- back

# Mapping to ICON BoF Agenda (`Hackathon Findings` Slot)

*(Working BoF planning appendix for the Tuesday, January 5, 2027 ICON BoF planning call -- to be trimmed or moved to slides prior to `-00` Datatracker upload.)*

Target slot in `bofreq-wu-icon`: **`* nn min Hackathon findings and what existing mechanisms provide`** (10--15 minutes).

1. **Slide 1 -- Running Code Snapshot (4 Independent Prototypes, 0 External Dependencies):** `agentops` (`PR #9`), `MARC` (`draft-c4tz-marc`), `control_plane` (`PR #10`/`#12`, verbs `QUERY_NEIGHBOR`/`APPLY_RATE_LIMIT`/`APPLY_ACL`), `ietf-icon-agent-handover` (`PR #11`, cited as generic `I1`/`I2` state-machine validation).
2. **Slide 2 -- Implementation Architecture & Case 4 Proof (`PR #12`, `32/32` PASS):** Visual of Figure 1 (Supervisory vs. Enforcement Plane) + live Case 4 (`detect-human-approval-bypass`): valid MARC `ANSWER` vs. external policy `ESCALATE` -> `VERB_MISMATCH` -> `PRIOR_COLLAPSE`, MARC record preserved intact, and replay proof showing `ed25519.verify` was **not reached** (`0` calls) rather than failed or verified -- motivating Deliverable 2's per-check attempt/result model.
3. **Slide 3 -- What Existing Mechanisms Already Provide (and Why SDKs Are Not Enough):** Telemetry profiles/bindings (OTel/AAIF), AuthN/AuthZ (OAuth/WIMSE), Post-Hoc Audit Schemas (`AUDIT`/SCITT), Policy Engines (OPA/Rego, Cedar), Device Config (NETCONF/YANG), Cooperative Agent Messaging (AGENTPROTO/A2A/MCP) vs. cross-vendor on-the-wire governance.
4. **Slide 4 -- Five Concrete Interop Gaps Discovered in Running Code:** Independent non-agent-editable evidence + per-check status; exact-action binding + non-cooperative collapse + control-channel security; async staleness / `Target`/`Scope`/`Guarantee` (`I1`/`D19`/`I2` reservation) / `INCONCLUSIVE`; execution restore vs. domain compensating action; read-boundary/missing-evidence/restart/clock-skew seams.
5. **Slide 5 -- Reusability Boundary, Charter Mapping, & IETF 128 Network Effector Target:** Crisp Reuse As-Is vs. Standardize in ICON split (aligned with PRs #42/#43/#45/#46/#47, `AUDIT` coordination, protocol-reuse-first Deliverable 3 Mechanisms, and {{RFC7258}}), Table 4 mapping to Deliverables 1--4, and the IETF 128 E2E demo anchored on {{ICON-USE-CASES}} Section 3.1.2 and the ICON hub `README.md` worked example (authorized `APPLY_ACL` with lost ACK -> coordinated agent checkpoint rollback + independent network state verification).

# Verified Hackathon Code and Fixture References

*(Commit-pinned references for reviewer reproduction ahead of IETF 128.)*

* **Shared MARC / ICON Supervisory Lifecycle Fixture:** `https://github.com/c4tzzz/MARC/blob/793d0cd75a7541373e0363309888423aa118b117/interoperability/icon-supervisory-lifecycle.json`
* **Control & Enforcement Plane Gate Tests (`PR #12`):** `https://github.com/billwuqin/Agent-Observability-Intervention-Control/blob/f3a1e5e129b448be3389f6f90cc4e21572c8af47/Hackathon/IETF%20127/running%20code/control_plane/tests/test_marc_lifecycle.py`
* **ICON Draft Charter Proposal (Dec 31 Updated Baseline, PR #47):** `https://github.com/billwuqin/Agent-Observability-Intervention-Control/blob/main/ICON-Draft-Charter-Proposal.md`
* **ICON Cross-Vendor Worked Example & FAQ (`PR #43`):** `https://github.com/billwuqin/Agent-Observability-Intervention-Control/blob/main/README.md#worked-example-to-show-the-interoperability-gap-against-agentproto-audit-wimse-and-oauth`
* **ICON Use Cases Editor's Copy (Section 3.1.2 Coordinated Rollback):** `https://billwuqin.github.io/ICON-Use-Case/draft-king-icon-use-cases.txt`
* **A2A Protocol Specification (Artifact Correlation Reference):** `https://a2a-protocol.org/latest/specification/`

# Acknowledgments
{: numbered="false"}

The authors thank Qin Wu, Daniel King, Mahesh Jethanandani, Dhruv Dhody, Adrian Farrel, Giuseppe Fioccola, Arashmid Akhavain, Hesham Moussa, Shailesh Prabhu, Swamynathan B, Parisa Foroughi, Laurent Ciavaglia, Daniele Ceccarelli, Reza Rokui, Diego R. Lopez, Luis M. Contreras, Zhenqiang Li, Cheng Zhou, Danyang Chen, Zhao Jing, Venkat Chintha, and Hesham ElBakoury for reviews, discussions, and Hackathon collaboration across the ICON community, as well as the authors of the IETF 127 `agentops` and `ietf-icon-agent-handover` prototypes whose open-source running code anchored these findings.
