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

## Future investigation loop

```text
Gather evidence
      |
      v
Reason over current state
      |
      v
Important evidence missing? -- yes --> choose authorized read tool
      |                                  |
      no <-------------------------------+
      |
      v
Evidence-backed assessment
      |
      v
Recommend response
      |
      v
Policy check --> approval if required --> deterministic execution
      |
      v
Verify outcome
```
