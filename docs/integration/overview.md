# CandidateOS ↔ Autopilot integration overview

This document describes how the two independently-owned product repos
interact. Both repos remain fully independent — this document does not
change their deployment or build topology, it only describes the
cross-repo contract.

- **CandidateOS** = `candidateos/` in this workspace = `dejspice/dejdash`
- **Autopilot** = `autopilot/` in this workspace = `dejspice/agentic-job`

## Flow

```
CandidateOS
   │
   │  POST /api/applications/:id/automate
   ▼
Autopilot  ──▶  Temporal  ──▶  Worker
                                  │
                                  │  status updates
                                  ▼
                              CandidateOS
```

End-to-end:

1. An operator (or automated trigger) in **CandidateOS** kicks off
   automation for an application:
   `POST /api/applications/:id/automate`.
2. **CandidateOS** calls **Autopilot** to enqueue the run.
3. **Autopilot** submits work to **Temporal**.
4. A **Worker** (owned by Autopilot) executes the workflow, including
   any browser automation.
5. Status updates (queued → running → terminal) flow back, and
   **CandidateOS** updates the application's `automationStatus` and
   attention state for operators.

## Ownership

| Concern                                  | Owner        |
| ---------------------------------------- | ------------ |
| Operator queue                           | CandidateOS |
| Operator attention / triage              | CandidateOS |
| Operator actions (approve, answer, etc.) | CandidateOS |
| Execution / workflow engine              | Autopilot    |
| Temporal workflows                       | Autopilot    |
| Browser automation                       | Autopilot    |

Rule of thumb:

- If it's **what the human sees and decides**, it's CandidateOS.
- If it's **how a run actually executes**, it's Autopilot.

## Key endpoints

### CandidateOS (operator-facing)

| Endpoint                                        | Purpose                                              |
| ----------------------------------------------- | ---------------------------------------------------- |
| `POST /api/applications/:id/automate`           | Start (or restart) automation for an application.    |
| `GET  /api/applications/:id/automation-status`  | Read current `automationStatus` for an application.  |
| `POST /api/applications/:id/verification-code`  | Submit an operator-supplied verification code.       |

### Autopilot (execution-facing)

| Endpoint                                   | Purpose                                               |
| ------------------------------------------ | ----------------------------------------------------- |
| `GET  /api/runs/:id/status`                | Read execution status for a single run.               |
| `POST /api/runs/:id/verification-code`     | Relay a verification code into the running workflow.  |

Verification codes are captured by the operator in CandidateOS and
relayed through to the active Autopilot run — CandidateOS does not
execute the code itself.

## Key environment variables

These are the variables that bridge the two systems. They are defined
inside each product repo's deployment configuration — this workspace
does not own them.

| Variable                          | Owner        | Purpose                                                   |
| --------------------------------- | ------------ | --------------------------------------------------------- |
| `AUTOPILOT_API_URL`               | CandidateOS  | Base URL CandidateOS uses to talk to Autopilot's API.     |
| `AUTOPILOT_API_KEY`               | CandidateOS  | Auth credential for CandidateOS → Autopilot calls.        |
| `NEXT_PUBLIC_AUTOPILOT_UI_URL`    | CandidateOS  | Public URL of Autopilot's UI, linked from operator views. |
| `TEMPORAL_ADDRESS`                | Autopilot    | Temporal frontend address used by Autopilot services.     |
| `TEMPORAL_NAMESPACE`              | Autopilot    | Temporal namespace used by Autopilot workflows/workers.   |

## What this document is not

- It is not a deployment doc. Each repo owns its own deploy config.
- It is not a source-of-truth for schemas. The canonical schemas live
  in the respective repos; this document just names the integration
  surface.
- It does not imply shared tooling. The two repos stay independent.
