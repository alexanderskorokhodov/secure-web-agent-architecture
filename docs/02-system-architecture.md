# System architecture

## Components

| Layer | Responsibility |
|---|---|
| Dashboard / API / external brain | Submit tasks, observe state, request cancel, resume, or read reports |
| Task intake | Resolve target, intent, semantics, source policy, output contract, and evidence requirements |
| FastAPI controller | Authentication, API wiring, task read models, lifecycle coordination |
| SQLite store | Tasks, lifecycle transitions, execution stages, append-only execution events |
| Queue worker | Atomic task claim, container ownership, runner monitoring, cleanup |
| Docker runner | Isolated browser execution, timeouts, live view, artifact mounting |
| Browser runtime | Browser Use agent, page observation, action dispatch, evidence checkpoints |
| Credential Guard | Task-scoped handle resolution and protected field filling |
| Reviewer / Judge / Finalizer | Quality checks, completion decision, report and artifact publication |

## Control and execution boundary

The controller owns lifecycle and authority. The runner owns browser execution.
The runner can produce a structured result, but the controller still validates
the lifecycle transition and applies the result only if it is legal.

## Isolation model

The browser container receives a read-only task bundle and a writable artifact
directory. The browser profile remains on the VPS. The controller does not expose
the Docker socket to the task container, and the task does not receive the host
filesystem.

See [system-context.mmd](../diagrams/system-context.mmd) and
[security-boundaries.mmd](../diagrams/security-boundaries.mmd).

