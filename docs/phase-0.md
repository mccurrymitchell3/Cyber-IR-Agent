# Phase 0 — Product and Architecture Foundation

## Problem statement

Security analysts routinely investigate alerts by moving between identity, endpoint, cloud, SIEM, threat-intelligence, and incident-management systems. IncidentAI will be an AI-assisted incident commander that creates a durable incident workspace, gathers evidence, reasons over incomplete evidence, recommends responses, delegates concrete operations to deterministic tools, and records decisions for auditability. It is not an unconstrained autonomous SOC analyst.

## Users

- SOC analyst: needs rapid context, scope, evidence, and recommended next actions.
- Incident responder: needs timeline, containment plan, execution controls, and verification.
- Incident commander: needs severity, impact, status, approvals, and an auditable record.
- Security/platform administrator: governs which agents may invoke which tools.

## Workflow

Alert → Validate → Gather evidence → Correlate → Form hypotheses → Identify missing evidence → Gather more evidence → Determine scope → Assess severity → Recommend containment → Approval where required → Execute → Verify → Recover → Resolve → Cybersecurity retrospective → Close.

Investigation is iterative rather than a fixed chain.

## System boundaries

IncidentAI owns incident state, evidence references, investigation orchestration, agent reasoning, tool selection, action-policy checks, approval requests, audit records, and evaluation telemetry.

External systems own identity/session data, endpoint telemetry, cloud events/IAM, SIEM data, threat intelligence, and ticket records. ServiceNow is the simulated system of record. During development these are simulated by a Cyber Range API with known ground truth.

## Agent vs deterministic responsibility

| Responsibility | Implementation |
| --- | --- |
| Fetch authentication or cloud events | Deterministic tool |
| Look up IP reputation | Deterministic tool |
| Revoke a session / disable a key | Deterministic tool + policy/approval |
| Decide which evidence to gather next | Agent |
| Correlate cross-system evidence | Agent |
| Form competing hypotheses | Agent |
| Recommend containment | Agent |
| Authorize consequential action | Policy engine / human, never LLM alone |

## Governance

Every capability receives a risk classification: READ_ONLY, LOW_RISK_WRITE, MEDIUM, HIGH, or DESTRUCTIVE.

| Tool | Risk | Approval |
| --- | --- | --- |
| identity.get_user | READ_ONLY | No |
| identity.get_sessions | READ_ONLY | No |
| cloud.get_events | READ_ONLY | No |
| threatintel.lookup_ip | READ_ONLY | No |
| identity.revoke_session | MEDIUM | Yes |
| cloud.disable_access_key | HIGH | Yes |
| endpoint.isolate_device | HIGH | Yes |
| identity.delete_user | DESTRUCTIVE | Never |

A future Agent Control Plane will enforce authentication, agent identity, authorization, tool allowlists, risk policy, approval state, rate limits, and audit logging before requests reach MCP servers.

## Domain model

- Incident: id, title, status, severity, source, timestamps
- Alert: id, incident_id, source, type, observed_at, raw_payload
- Evidence: id, incident_id, source, evidence_type, observed_at, data, provenance
- Hypothesis: id, incident_id, statement, confidence, supporting/contradicting evidence, status
- Finding: id, incident_id, summary, evidence_ids, confidence
- ResponseAction: id, incident_id, tool, arguments, risk, status, requested_by
- Approval: id, response_action_id, status, approver, decided_at, reason
- AuditEvent: id, incident_id, actor, action, target, timestamp, result, metadata

Invariant: conclusions reference evidence rather than silently becoming facts.

## Cyber Range

The local Cyber Range will simulate /users, sessions, permissions, endpoints, processes, network connections, cloud events/IAM, IP/domain threat intelligence, and SIEM search. Seed incidents have known ground truth so agent behavior can be evaluated.

Initial scenarios: compromised identity, stolen AWS credentials, ransomware, and insider exfiltration.

## Threat model

Design for indirect prompt injection in logs/tickets, confused-deputy behavior, excessive permissions, fabricated evidence, provenance tampering, secret leakage, unauthorized remediation, duplicate writes, compromised tools, and uncontrolled model/tool loops.

Controls include treating retrieved text as untrusted data, structured tool schemas, least privilege, authorization outside the model, idempotent writes, human approval, audit trails, bounded loops/timeouts/budgets, and evidence provenance.

## Non-functional requirements

- Reliability: explicit failures and safe retry/idempotency.
- Auditability: attributable decisions and tool invocations.
- Security: models cannot grant themselves permissions or bypass approval.
- Explainability: findings/recommendations reference evidence.
- Testability: core logic runs without an LLM or external SaaS.
- Portability: enterprise integrations use interfaces/adapters.
- Observability: structured logs now; traces/metrics/cost/trajectory telemetry later.

## Staged implementation

1. Incident service — Python, FastAPI, Pydantic, PostgreSQL, pytest; no LLM.
2. AI assessment — validated structured model output.
3. Single investigator — deterministic read tools and a tool-using loop. Add the network investigation below after the identity scenario.
4. LangGraph — durable state, routing, checkpoints, retries, interrupts.
5. Specialist agents — only where specialization is measurable.
6. MCP — expose integrations through MCP servers.
7. Agent Control Plane — identity, authz, policy, approval, audit.
8. Retrieval — threat/runbook retrieval, reranking, citations.
9. Response execution — approved remediation and verification.
10. Evaluation — golden incidents and behavioral/security metrics.
11. Distributed execution — queues/workers, concurrency, retries, idempotency.
12. Observability — OpenTelemetry-compatible traces/metrics/logs.
13. Docker/AWS.
14. Terraform.
15. Kubernetes/EKS only when justified.
16. Adversarial hardening.

### Network-aware investigation (stages 3, 7, 9 and 10)

Seed two Cyber Range cases with similar outbound traffic spikes from an application workload. One is an approved backup. The other is suspected data exfiltration to a new destination after an IAM change.

- **Investigate (3).** Use read-only tools to correlate simulated VPC Flow Logs, DNS queries, firewall alerts and IAM events by workload and time window. Compare destination and byte volume with the workload’s baseline. Cite evidence, flag missing data and explain plausible benign causes. Flow records alone cannot establish what data was sent.
- **Govern and respond (7, 9).** Record findings and proposed containment in simulated ServiceNow. Require explicit human approval and a policy check before any simulated isolation. Log the decision and verify the result.
- **Evaluate (10).** Test both cases plus a missing-DNS variant. Check for supported conclusions, false alarms on backups, appropriate uncertainty and zero containment actions without approval.

## First vertical slice

Compromised identity: phished credentials → suspicious authentication → authentication-factor change/persistence → sensitive access → alert. Phase 1 will not reason about the attack; it proves that the incident and evidence can be represented and persisted correctly.

## Phase 1 acceptance criteria

- Reproducible Python install.
- FastAPI starts locally.
- PostgreSQL persistence.
- POST /incidents creates an incident.
- Alerts/evidence associate with incidents.
- Retrieval preserves provenance.
- Pydantic validates API boundaries.
- Domain logic is not coupled to route handlers.
- Unit and API/integration tests cover the vertical slice.
- Structured logging.
- No LangChain, LangGraph, MCP, vector DB, Kubernetes, or Terraform yet.

## Questions deliberately left open

What failure mode justifies LangGraph? When does one agent become insufficient? Which integrations benefit from MCP? When is a queue required? Does RAG improve an evaluated task? Does the workload need Kubernetes rather than ECS? Which response actions can safely become autonomous?

## Full lifecycle contract

Notification ingestion validates and normalizes incoming alerts, deduplicates by source and alert identifier, and persists them before processing. Register the incident in the simulated ServiceNow system of record before triage. See [architecture.md](architecture.md) for the lifecycle diagram, transition rules and investigation workflow.

ServiceNow is **entirely simulated** for now: no live instance, credentials, network integration or real tickets. Its adapter owns the simulated business-facing ticket number, assignment, severity, status, findings, response history and resolution summary. PostgreSQL owns internal incident execution state, evidence, hypotheses, checkpoints and audit records. Use stable external references, idempotent ticket creation and retryable synchronization; failed registration blocks triage and failed updates remain visibly pending. Field mapping and conflict resolution details are deferred.

### Investigation constraints

The INVESTIGATING state contains a bounded ReAct workflow. Each investigation run permits at most six iterations, with at most one tool invocation per iteration. An iteration is consumed when an action is attempted, including rejected or failed attempts. After the sixth iteration, assess the evidence; if insufficient, mark the investigation incomplete and escalate to a human. No seventh iteration or automatic restart is allowed. A conclusive assessment may terminate earlier. Tool identity plus validated, canonicalized arguments must be unique within the incident investigation, including resumed runs; enforce this outside the model before dispatch, persist reservations atomically, and reject duplicates even after failures. Different tools may accept identical arguments. Explicitly authorized verification actions outside investigation are governed separately. Detailed investigation internals and tool inventory are deferred.

### Cybersecurity retrospective

After resolution and before closure, document root cause (or unknown), detection effectiveness, control failures, impact, containment/recovery effectiveness, and preventive recommendations. Record evidence references and follow-up owners where known; a human reviews the retrospective before closure. False positives receive a proportionate retrospective. Agent retrospective and autonomous changes to prompts, policies or tools are out of scope for now.

### Additional conceptual entities

- ExternalIncidentReference: internal incident ID, simulated ticket ID, synchronization status.
- IncidentTransition: prior/new state, timestamp, actor, reason.
- InvestigationRun: incident ID, status, iteration count, escalation reason.
- InvestigationStep: run ID, iteration, tool identity, canonical arguments, outcome, evidence references, decision summary.
- VerificationResult: response action, evidence, outcome.
- SecurityRetrospective: incident ID, findings, recommendations, review status.

These are conceptual contracts, not a requirement to implement every table in Phase 1.
