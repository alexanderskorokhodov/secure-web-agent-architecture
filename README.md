# Secure Browser Agent — Architecture Case Study

Public documentation for a secure VPS-based browser-agent platform.

The production implementation is private. This repository intentionally contains
only architecture, lifecycle contracts, security boundaries, technical decisions,
Mermaid diagrams, and synthetic examples that can be safely shared publicly.

## What this case study demonstrates

- FastAPI control plane with a durable task lifecycle
- Isolated Docker browser runners on a VPS
- TaskContract-driven execution and evidence requirements
- A unified browser/auth/completion tool loop
- Server-owned Credential Guard for protected input
- Retained VPS Live View human handoff
- Typed approval for sensitive actions
- Evidence-backed completion gates
- Bounded graph-first deep research
- Auditable execution events, artifacts, and recovery

## Architecture at a glance

```mermaid
flowchart LR
    User["User / Dashboard"] --> API["Task API"]
    API --> Contract["TaskContract"]
    Contract --> Queue["Durable queue"]
    Queue --> Runner["Isolated VPS runner"]
    Runner --> Browser["Chromium + Browser Use"]
    Browser --> Evidence["Evidence + artifacts"]
    Evidence --> Gate["Completion gate"]
    Gate --> Result["Truthful result"]
```

## Task lifecycle

The executor cannot mark a task complete by itself. Every terminal result passes
through lifecycle validation and the evidence-backed completion gate.

```mermaid
stateDiagram-v2
    [*] --> created
    created --> queued
    queued --> running_vps
    running_vps --> waiting_for_human
    waiting_for_human --> resumed_vps
    resumed_vps --> running_vps
    running_vps --> paused
    paused --> resumed_vps
    running_vps --> completed
    running_vps --> failed
    running_vps --> cancelled
    waiting_for_human --> failed
    waiting_for_human --> cancelled
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

See the editable source in [lifecycle.mmd](diagrams/lifecycle.mmd).

## End-to-end task sequence

This sequence shows how a task moves from intake to an isolated browser runner,
including guarded authentication, human handoff, evidence collection, and final
completion checks.

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant I as Intake
    participant Q as Queue
    participant W as Worker
    participant R as Runner
    participant B as Browser Agent
    participant G as Credential Guard
    participant H as Live View
    participant F as Finalizer

    U->>A: Submit task
    A->>I: Build TaskContract
    I-->>A: Safe task context + handles
    A->>Q: Enqueue
    Q->>W: Atomic claim
    W->>R: Start isolated container
    R->>B: Start bounded browser loop
    loop Observe / decide / execute
        B->>B: Observe page and update evidence
        alt Normal login required
            B->>G: Request guarded credential fill
            G-->>B: Protected input completed
        else Human-only challenge
            B->>H: Retain browser and request human help
            U->>H: Resolve blocker
            U->>R: Resume
            R->>B: Passive validation and continuation
        end
    end
    B->>F: Candidate result
    F->>F: Reviewer + judge + completion gates
    F-->>A: Answer, artifacts, and lifecycle result
```

See the editable source in [task-sequence.mmd](diagrams/task-sequence.mmd).

## Human handoff and protected actions

Resume after CAPTCHA or 2FA is a continuation signal. It is deliberately
separate from typed approval for irreversible actions such as payment, booking,
final submit, or messaging.

```mermaid
flowchart TB
    Model["LLM / agent"] --> Proposal["Typed capability proposal"]
    Proposal --> Policy["Server policy + preconditions"]
    Secrets["Credential Guard"] --> Fill["Protected field fill"]
    Human["Human in VPS Live View"] --> Resume["Resume validation"]
    Human --> Approval["Typed sensitive approval"]
    Policy --> Dispatch["Bounded dispatch"]
    Fill --> Dispatch
    Resume --> Dispatch
    Approval --> Dispatch
    Dispatch --> Browser["VPS browser session"]
    Browser --> Evidence["Events + evidence"]
    Evidence --> Gate["Completion gate"]
```

See the editable source in [security-boundaries.mmd](diagrams/security-boundaries.mmd).

## Credential redaction before the LLM call

The live page stays on the VPS, but its outbound representation is sanitized
before it reaches the model provider. Known credential values are replaced with
`[REDACTED_CREDENTIAL]`; credential-like form fields are masked structurally,
including values inserted through the zero-return Credential Guard path.

```mermaid
flowchart LR
    Page["VPS page / DOM"] --> Snapshot["Internal observation"]
    Snapshot --> Redactor["LLM egress redaction"]
    Guard["Credential Guard"] --> Redactor
    Redactor --> SafePayload["Masked provider payload"]
    SafePayload --> LLM["LLM"]
```

The real browser DOM is not rewritten. This keeps the session usable while
ensuring the model sees a redacted representation. See the full [credential
redaction boundary](docs/05-security-boundaries.md).

## Agent tool loop

The model proposes one bounded capability at a time; the system owns secrets,
policy checks, lifecycle transitions, handoff validation, and finalization.

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as Capability registry
    participant P as Policy layer
    participant B as VPS browser
    participant E as Evidence store

    A->>C: Select typed capability
    C->>P: Check owner and preconditions
    P-->>C: Allow, deny, or request human
    C->>B: Execute one bounded action
    B-->>E: Observation, artifact, and event
    E-->>A: Compact result and next facts
    A->>A: Evaluate, repeat, or request completion
```

The complete editable diagrams are in the [diagrams directory](diagrams/).

## Read this in five minutes

1. [System overview](docs/00-overview.md)
2. [Architecture](docs/02-system-architecture.md)
3. [Unified agent loop](docs/04-unified-agent-tool-loop.md)
4. [Security boundaries](docs/05-security-boundaries.md)
5. [Completion and evidence](docs/08-completion-evidence.md)

## Interactive mock roadmap

The documentation is designed to be paired with a separate React mock. The mock
will show a synthetic task moving through the browser loop, human handoff,
evidence collection, and finalization without connecting to a real backend.

See [React interactive mock specification](docs/12-react-interactive-mock.md).

For resume-ready project framing, see [Resume positioning](docs/13-resume-positioning.md).

## Public/private boundary

This repository does not include production source code, browser profiles,
credentials, customer data, raw prompts, private logs, deployment secrets, or
unredacted runtime traces.

## Status

Architecture case study and portfolio documentation. It is not an installable
runtime or an open-source distribution of the production agent.
