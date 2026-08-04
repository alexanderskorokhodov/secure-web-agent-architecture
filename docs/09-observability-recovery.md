# Observability and recovery

## Authoritative records

- task row and lifecycle status;
- execution stages;
- append-only execution events;
- redacted runner trace;
- timeline projection;
- artifact registry;
- answer and completion metadata.

## Read projections

The dashboard can consume the same task through:

- status polling;
- result and artifact endpoints;
- timeline and details views;
- filtered execution events;
- authenticated SSE stream;
- compact semantic Activity projection.

Raw technical events remain available even when the UI compacts repeated low-level
actions into a single semantic activity span.

## Recovery rules

- A resume acknowledgement is correlated and idempotent.
- Stale or late acknowledgements are ignored and audited.
- Cancel wins over late runtime acknowledgements.
- Parked sessions have bounded TTL.
- Runtime timeouts preserve the latest valid evidence snapshot but remain
  canonical `failed` when the runtime gate fails.
- Temporary credential state is purged after terminal completion, failure, or
  cancellation.

