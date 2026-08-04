# Security boundaries

## Credential boundary

The task context contains credential handles and field metadata only:

```text
Task request
  ↓
Task-scoped temporary storage: raw values
  ↓
Credential Broker / Credential Guard
  ↓
Validated protected-input plan
  ↓
One guarded browser fill
```

Raw values are excluded from:

- LLM prompts;
- planner, reviewer, and judge context;
- page observation snapshots;
- tool results;
- logs and execution events;
- screenshots and artifacts;
- API responses.

## Browser-session boundary

The browser profile, cookies, local storage, and session state stay on the VPS.
There is no local Chrome handoff and no profile export/import flow.

## Action boundary

`no_purchase=true` blocks irreversible activity by default. If an action is
eligible for approval, the server creates an exact fingerprinted request bound to
the task, origin, browser session epoch, execution stage, policy, and expiry.

Approval is not authority for the LLM. It is a server-owned decision that must be
validated again immediately before dispatch.

## Challenge boundary

CAPTCHA, Cloudflare, Turnstile, 2FA, device confirmation, and security checkpoints
are visible manual states. The runtime retains the VPS browser and asks a human to
resolve the blocker in Live View.

