# Problem and requirements

## Product requirements

- Execute one-off web tasks from natural language.
- Keep the live browser on a controlled VPS.
- Support authenticated and public browsing.
- Allow human assistance without transferring a local browser session.
- Preserve useful partial results without presenting them as clean success.
- Make every material action observable through events, logs, or artifacts.

## Safety requirements

- Credentials remain inside a server-owned guarded path.
- `no_purchase` is enabled by default.
- Payment, booking, cancellation, final submit, messaging, uploads, and personal
  data changes require a separate typed approval flow.
- Human-only challenges are never solved through hidden automation.
- Source policy is checked on navigation and redirect chains.
- Timeouts remain truthful failures when the runtime gate is not satisfied.

## Engineering constraints

- Existing task and artifact APIs must remain compatible.
- Manual assistance is a normal product state, not an exception path.
- Quick and standard execution must remain bounded.
- Deep execution must explore required research branches without unbounded
  scrolling or graph growth.

