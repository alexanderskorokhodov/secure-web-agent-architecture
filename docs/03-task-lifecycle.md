# Task lifecycle

## Canonical states

```text
created → queued → running_vps → completed
                         │
                         ├→ waiting_for_human → resumed_vps → running_vps
                         ├→ paused → resumed_vps
                         ├→ failed
                         └→ cancelled
```

`clarification_required` is a pre-task intake outcome. It does not allocate a
worker, container, browser session, or credential capability.

## State meanings

| State | Meaning |
|---|---|
| `created` | Task record exists but has not entered execution |
| `queued` | Accepted and waiting for a runner slot |
| `running_vps` | VPS browser runtime is active |
| `waiting_for_human` | A visible human step or typed approval is required |
| `resumed_vps` | Validated continuation was authorized |
| `paused` | Intentionally stopped before the next execution step |
| `completed` | Final answer and required artifacts are available |
| `failed` | Runtime, policy, evidence, review, or completion failure |
| `cancelled` | User/API cancellation or legacy manual-end mapping |

## Lifecycle rule

Executor success never directly writes `completed`. Every transition passes through
the shared lifecycle validator and the completion pipeline.

