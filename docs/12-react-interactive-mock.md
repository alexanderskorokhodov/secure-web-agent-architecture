# React interactive mock specification

The future demo should be a static React application backed by local fixture
data. It must not call the production API or require credentials.

## Suggested screens

### 1. Task inbox

Show several synthetic tasks with statuses:

- queued;
- running_vps;
- waiting_for_human;
- completed_with_warnings;
- failed.

### 2. Task workspace

Use a three-column layout:

- left: lifecycle and task summary;
- center: compact Activity timeline;
- right: architecture inspector with current owner, tool, policy, and evidence.

### 3. Live View mock

Render a synthetic browser frame. When the scenario reaches a CAPTCHA or 2FA
checkpoint, show the user a “Resolve blocker” interaction and then a Resume
button. Resume should animate validation before returning to the agent loop.

### 4. Tool-loop inspector

Animate:

```text
observe → update facts → evaluate → select tool → execute → record
```

Display the difference between agent-callable and system-owned capabilities.

### 5. Completion inspector

Show reviewer, judge, artifact, evidence, policy, and frontier gates changing from
pending to pass/fail. The mock should demonstrate that `task.done` alone does not
complete a task.

## Mock scenarios

1. Public page: completes without authentication.
2. Normal login: Credential Guard fills protected fields invisibly.
3. CAPTCHA: task waits for human, then resumes in the same session.
4. Sensitive action: typed approval is requested and remains separate from Resume.
5. Deep research: frontier branches are explored and evidence is merged.
6. Partial result: useful evidence is published with visible warnings.

## Implementation boundary

The React app should consume only synthetic fixtures such as the files in
`examples/`. It should have no environment variable containing an API token and
no production backend URL.

