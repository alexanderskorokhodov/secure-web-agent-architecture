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

## LLM egress redaction

The browser may hold a real authenticated page on the VPS, but the provider
does not receive that page representation raw. Immediately before an LLM call,
the runtime creates a deep copy of the provider messages and applies a
fail-closed redaction boundary:

```mermaid
flowchart LR
    Browser["VPS DOM + page observation"] --> Messages["Internal provider messages"]
    Guard["Credential Guard"] --> Known["Known raw values, when available"]
    Messages --> Redactor["RuntimeRedactor"]
    Known --> Redactor
    Redactor --> Proxy["CredentialSafeLLMProxy"]
    Proxy --> Model["LLM sees masked representation"]
    Redactor --> Records["Redacted logs, events, and artifacts"]
```

The outbound redactor performs several complementary operations:

- replaces resolved raw values with `[REDACTED_CREDENTIAL]`;
- structurally masks values in credential-like controls such as username,
  email, password, token, OTP, and verification fields;
- removes URL query strings and redacts authorization and cookie headers;
- suppresses image content while Credential Guard or manual 2FA input is active.

This is an egress transformation, not a mutation of the live browser DOM. The
VPS browser keeps the real session so Credential Guard can complete a protected
fill, while the LLM receives only the masked page representation. Structural
form masking is important for zero-return credential insertion: the redactor may
not know the inserted value, but it can still hide the value in a sensitive
form control before the message leaves for the model provider.

The boundary protects credential and transport-secret material; it is not a
general-purpose scrubber for every possible piece of personal data on a page.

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
