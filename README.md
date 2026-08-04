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
