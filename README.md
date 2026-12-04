# IncidentAI

An enterprise-style cyber incident response platform that combines deterministic automation with agentic AI.

## Goal

IncidentAI is a learning-first project for building production-grade agentic systems from first principles. The platform will investigate security incidents, gather and correlate evidence, recommend response actions, and eventually execute approved containment through governed tools.

> Agents decide what needs doing. Deterministic tools do it.

Consequential actions must be authorized, auditable, and human-controlled.

The full lifecycle includes notification ingestion, simulated ServiceNow registration, triage, bounded ReAct investigation, governed response, verification, recovery, resolution, cybersecurity retrospective and closure. ServiceNow is entirely simulated; agent retrospective is out of scope.

## Phase 0

Phase 0 defines the problem, system boundaries, domain model, safety model, and staged implementation plan before framework choices become implementation dependencies.

See [docs/phase-0.md](docs/phase-0.md).

## Initial incident scenarios

1. Compromised identity
2. Stolen cloud credentials
3. Ransomware / endpoint compromise
4. Insider data exfiltration

The first implemented scenario will be a compromised identity because it provides a focused path through alert ingestion, evidence collection, investigation, authorization, and response.

## Learning progression

Python → FastAPI → PostgreSQL → async/concurrency → LLM structured outputs → tool calling → LangGraph → MCP → authorization → RAG → evaluations → observability → Docker → AWS → Terraform → Kubernetes.

The project intentionally starts without an agent framework so each abstraction is introduced only after the underlying problem is understood.
