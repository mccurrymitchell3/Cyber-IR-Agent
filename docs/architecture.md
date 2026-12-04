# Architecture

## Phase 0 logical architecture

```text
Security Alert
      |
      v
+------------------+
| Incident Service |
+------------------+
      |
      +--> Incident / Alert / Evidence Store
      |
      v
+---------------------+
| Investigation Layer |  (after Phase 1)
+---------------------+
      |
      v
+---------------------+
| Agent Control Plane |  (later)
| authn/authz/policy  |
| approval/audit      |
+---------------------+
      |
      v
+---------------------+
| Tool / MCP Adapters |
+---------------------+
  |       |      |       |
Identity EDR   Cloud  Ticketing
   \      |      /      /
       Cyber Range
```

## Design principles

1. Evidence before conclusions.
2. Agents reason; deterministic code executes.
3. Authorization is external to the model.
4. Consequential writes remain human-governed until proven safe.
5. Integrations are replaceable adapters.
6. Frameworks must solve demonstrated problems.
7. The system must be testable without an LLM.
8. Known-ground-truth incidents drive evaluation.


## Incident lifecycle state machine

![Incident lifecycle state machine](images/incident-lifecycle.svg)

The diagram shows the primary path; incident state and execution status are distinct. Every transition is validated and audited by deterministic code.

| State | Exit condition / next state |
| --- | --- |
| RECEIVED | Validated and deduplicated alert persisted; simulated ticket registered → REGISTERED |
| REGISTERED | Begin triage → TRIAGING |
| TRIAGING | Investigation objectives established → INVESTIGATING |
| INVESTIGATING | Sufficient evidence → RESPONSE_PLANNED; incomplete → remain INVESTIGATING with execution escalated and paused |
| RESPONSE_PLANNED | Policy requires approval → AWAITING_APPROVAL; otherwise authorized action → CONTAINING |
| AWAITING_APPROVAL | Approved and revalidated → CONTAINING; rejected or expired → RESPONSE_PLANNED or human escalation |
| CONTAINING | Authorized actions completed → VERIFYING; failure → pause/escalate or replan |
| VERIFYING | Containment verified → RECOVERING; threat persists → INVESTIGATING under explicit human authorization |
| RECOVERING | Recovery criteria satisfied → RESOLVED |
| RESOLVED | Begin cybersecurity retrospective → RETROSPECTIVE |
| RETROSPECTIVE | Reviewed retrospective recorded → CLOSED |
| CLOSED | Terminal for this lifecycle; reopening requires an audited human decision |

A supported benign/false-positive disposition can transition from TRIAGING or INVESTIGATING to RESOLVED without containment, subject to closure policy. Registration failure stays RECEIVED; synchronization failures are recorded and retried without duplicate tickets. Closure requires successful final ticket synchronization. Human escalation is an execution status, not a new incident lifecycle state.

## INVESTIGATING: bounded ReAct workflow

```mermaid
flowchart TD
 A[Enter INVESTIGATING or resume checkpoint] --> B[Assess evidence and hypotheses]
 B --> C{Evidence sufficient?}
 C -->|Yes| D[Persist evidence-backed assessment]
 D --> E[RESPONSE_PLANNED or benign resolution]
 C -->|No| F{Six iterations consumed?}
 F -->|Yes| G[Mark incomplete and escalate to human]
 F -->|No| H[Select one authorized read action]
 H --> I[Consume iteration and validate canonical tool arguments]
 I --> J{Previously attempted tool and arguments?}
 J -->|Yes| K[Reject and record duplicate]
 J -->|No| L[Reserve unique invocation and execute]
 L --> M[Persist observation or failure and evidence references]
 K --> B
 M --> B
```

Six iterations maximum per run, one attempted action per iteration; the final evidence assessment does not consume an iteration. Duplicate or failed attempts consume an iteration. Persist the counter and invocation ledger across checkpoints; the same tool with equivalent validated arguments cannot be dispatched twice during the incident investigation. Canonicalization normalizes argument ordering and schema defaults. If no eligible action remains, escalate early. No automatic restart after escalation. Human-authorized continuation must be audited and preserve the incident-level duplicate ledger. Detailed investigation node design is deferred.

## System of record

ServiceNow is completely simulated via a ticketing adapter; no live ServiceNow integration exists or is required. PostgreSQL persists internal execution state and evidence. The simulated ticket holds the business-facing incident record. Stable correlation IDs, idempotent writes, pending synchronization status and audited retries prevent lost or duplicate records. Detailed field mapping is deferred.

## Post-resolution cybersecurity retrospective

RESOLVED → RETROSPECTIVE → CLOSED. Review root cause, detection, control gaps, impact, response effectiveness and prevention recommendations, with evidence and human review. Agent retrospective is excluded from current scope.
