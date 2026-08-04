# Unified agent tool loop

## The loop

```text
Observe page
  ↓
Update TaskContract facts and evidence
  ↓
Evaluate completion
  ↓
Select a registered capability
  ↓
Run owner and safety preconditions
  ↓
Execute one bounded action
  ↓
Record observations, evidence, and audit event
  ↓
Repeat or finalize
```

Authentication is a conditional capability in this loop. It is not a provider-
specific preflight gate that must understand every site before ordinary browser
reasoning can begin.

## Agent-callable capabilities

### Browser

- `browser.navigate`
- `browser.search`
- `browser.search_assist`
- `browser.click`
- `browser.fill_public`
- `browser.scroll`
- `browser.wait`
- `browser.extract`
- `browser.screenshot`
- `browser.open_tab`
- `browser.back`

### Authentication

- `auth.inspect`
- `auth.open_login`
- `auth.submit_credentials`
- `auth.verify_session`

### Completion

- `task.done`

## System-owned capabilities

- `credential_guard.resolve_handle`
- `credential_guard.fill_secret`
- `approval.request`
- `manual_handoff.open`
- `manual_handoff.validate_resume`
- `artifact.save`
- `audit.emit`

Each capability has typed input/output, ownership, preconditions, side-effect
classification, bounded retry behavior, and an audit event. The model can request
guarded credential submission, but it never receives the raw value.

