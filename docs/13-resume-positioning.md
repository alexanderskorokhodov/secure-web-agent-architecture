# Resume positioning

## One-line description

Designed a secure VPS-based browser-agent platform that combines bounded LLM
tool execution, protected authentication, retained-session human handoff, and
evidence-backed completion.

## Resume bullets

- Designed a FastAPI control plane and isolated Docker execution plane for
  natural-language browser tasks with durable lifecycle and auditable events.
- Built a unified browser/authentication tool loop with typed capabilities,
  bounded side effects, policy preconditions, and explicit agent-versus-system
  ownership.
- Designed a server-owned Credential Guard so raw credentials stay outside model
  context, page observations, screenshots, logs, and API responses.
- Implemented a retained VPS Live View handoff for CAPTCHA, 2FA, and security
  checkpoints, with correlated idempotent resume validation in the same browser
  session.
- Added evidence-backed completion gates that combine contract coverage,
  artifacts, source policy, reviewer/judge checks, safety state, and deep-mode
  frontier coverage before a task can be marked complete.
- Designed bounded graph-first deep research using semantic branch admission,
  deduplication, provenance, and explicit partial-result reporting.

## Short project entry

**Secure Browser Agent — Architecture Case Study**  
Security-focused browser automation platform · FastAPI · Docker · Chromium ·
Browser Use · SQLite · SSE · Mermaid

Architected a private production-grade workflow for safe browser automation and
published the design as a documentation-only case study. The public repository
contains no production source, credentials, customer data, browser profiles, or
private runtime traces. A future React mock can demonstrate the flow entirely
with local synthetic fixtures.

## Interview framing

The strongest discussion points are the authority boundaries rather than the
browser clicks themselves:

1. Why `task.done` cannot directly produce `completed`.
2. Why the browser session stays on the VPS during human assistance.
3. How Credential Guard prevents raw secrets from entering model-visible state.
4. How typed approval differs from Resume after a human-only blocker.
5. How deep research is bounded by semantic coverage instead of scroll volume.
6. Why raw execution events and compact Activity are separate projections.

Use only bullets that match the work you can explain in an interview. This file
is a presentation aid, not a claim that the public repository contains the
private implementation.
