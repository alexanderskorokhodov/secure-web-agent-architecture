# Human handoff and retained Live View

## Normal flow

1. The runtime detects a visible human-only blocker.
2. It writes a redacted wait state and records a timeline/event entry.
3. The task becomes `waiting_for_human`.
4. The user opens the retained VPS Live View.
5. The user attempts to clear the blocker.
6. The user presses `resume`.
7. The controller creates an idempotent validation request.
8. The retained runtime passively validates the current browser state.
9. Only a matching successful acknowledgement moves the task to `resumed_vps`.
10. The same browser session continues the task.

HTTP `200` for Resume means “validation requested”, not “the blocker is gone”.

## Parked browser sessions

While waiting, the browser container may be parked with a bounded TTL. The worker
can continue with another queued task while a controller-owned monitor keeps the
original task attached to its browser context.

The session is never duplicated or transferred to a local browser.

## What the human does not authorize

Resume does not approve payment, booking, cancellation, final submission, message
sending, uploads, or personal-data changes. Those actions use a separate typed
sensitive-action approval flow.

