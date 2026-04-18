# Run status contract

This document defines the cross-repo vocabulary used to describe the
state of an automation run. Both **CandidateOS** (`candidateos/` →
`dejspice/dejdash`) and **Autopilot** (`autopilot/` →
`dejspice/agentic-job`) must agree on these values. Each repo remains
independently owned; this file is the shared reference.

There are two orthogonal concepts:

- `automationStatus` — where the run is in its lifecycle.
- `attentionReasons` — why, if at all, a human operator needs to
  intervene.

A run can have an `automationStatus` without requiring attention, and
(during transient conditions) can have an attention reason that maps to
a non-terminal status.

## `automationStatus`

| Value                   | Meaning                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `none`                  | No automation has been kicked off for this application.                 |
| `queued`                | Automation has been accepted and is waiting to start.                   |
| `running`               | A worker is actively executing the workflow.                            |
| `verification_required` | The workflow is paused, waiting for a verification code (e.g. OTP).     |
| `needs_input`           | The workflow is paused, waiting for operator-supplied input.            |
| `answer_review`         | The workflow produced an answer that needs operator review/approval.    |
| `applied`               | Terminal success — the application was submitted / applied.             |
| `failed`                | Terminal failure — the workflow attempted and was unable to complete.   |
| `error`                 | Terminal failure due to an unexpected system error (infra, crash, etc). |
| `skipped`               | The run was intentionally skipped and will not be retried as-is.        |

### Semantics notes

- `failed` vs `error`: `failed` is a modeled business outcome
  (e.g. the target site rejected the application). `error` is an
  unexpected system-level problem (crash, timeout, infra). Operator
  follow-up differs between the two.
- `verification_required`, `needs_input`, and `answer_review` are
  **paused-but-healthy** states. They are not failures.
- `skipped` is a deliberate operator/system decision, not a failure.
- Terminal states: `applied`, `failed`, `error`, `skipped`.

## `attentionReasons`

`attentionReasons` is a (possibly multi-valued) signal used by
CandidateOS to surface a run to an operator.

| Value                     | Meaning                                                                           |
| ------------------------- | --------------------------------------------------------------------------------- |
| `automation_stalled`      | The run is not progressing within expected bounds while `queued` or `running`.    |
| `verification_required`   | The run is blocked on an operator-supplied verification code.                     |
| `needs_input`             | The run is blocked on operator-supplied input.                                    |
| `answer_review`           | The run produced an answer that requires operator review.                         |
| `automation_failed`       | The run ended in `failed` or `error` and requires operator triage.                |

### Relationship to `automationStatus`

| `automationStatus`      | Typical `attentionReasons`                               |
| ----------------------- | -------------------------------------------------------- |
| `none`                  | *(none)*                                                 |
| `queued`                | may get `automation_stalled` if it sits too long         |
| `running`               | may get `automation_stalled` if progress halts           |
| `verification_required` | `verification_required`                                  |
| `needs_input`           | `needs_input`                                            |
| `answer_review`         | `answer_review`                                          |
| `applied`               | *(none)*                                                 |
| `failed`                | `automation_failed`                                      |
| `error`                 | `automation_failed`                                      |
| `skipped`               | *(none)*                                                 |

## Transitions

Allowed transitions. Any transition not listed should be treated as a
bug and investigated.

```
none             → queued

queued           → running
queued           → automation_stalled   (attention reason, not a status change)

running          → verification_required
running          → needs_input
running          → answer_review
running          → applied
running          → failed
running          → error
running          → automation_stalled   (attention reason, not a status change)

verification_required → running
needs_input           → running
answer_review         → running
answer_review         → applied

failed           → (terminal)
error            → (terminal)
applied          → (terminal)
skipped          → (terminal)
```

Required transitions called out by the integration contract:

- `none → queued`
- `queued → running`
- `running → verification_required`
- `running → applied`
- `running → failed`
- `queued → automation_stalled` (as an attention reason while status
  remains `queued` or `running`)
- `running → automation_stalled` (as an attention reason while status
  remains `queued` or `running`)

### Ownership of transitions

- **Autopilot** is the source of truth for moving between execution
  states (`queued`, `running`, `verification_required`, `needs_input`,
  `answer_review`, `applied`, `failed`, `error`).
- **CandidateOS** is the source of truth for **`none`** (pre-run) and
  for derived **`attentionReasons`** like `automation_stalled`.
- `skipped` may be produced by either side depending on who decided
  not to proceed (operator action in CandidateOS vs. pre-flight check
  in Autopilot). Both sides must accept it as terminal.

## Compatibility rule

Adding a new status or attention reason is a **contract change** and
must be coordinated across both repos. Consumers on each side should
treat unknown values as non-terminal and defer to the other side's
canonical reading rather than erroring.
