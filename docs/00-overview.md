# Overview

## The problem

Browser agents are easy to demonstrate and difficult to operate safely. A useful
production system must coordinate navigation, authentication, evidence, policy,
human assistance, recovery, and truthful result reporting in one execution model.

The central design question is:

> How can an LLM operate a browser while the system retains authority over
> secrets, irreversible actions, lifecycle transitions, and completion truth?

## The approach

The platform separates three concerns:

1. **Control plane** — accepts tasks, validates contracts, owns lifecycle and
   APIs, queues work, and stores authoritative events.
2. **Execution plane** — runs Chromium and Browser Use in an isolated Docker
   container with a VPS-resident browser profile.
3. **Safety and evidence plane** — guards credentials, detects manual blockers,
   enforces source/action policy, records evidence, and decides whether a result
   is complete.

## Core invariant

The model can propose a safe next capability. It cannot independently:

- read raw credentials;
- bypass CAPTCHA, Cloudflare, Turnstile, 2FA, or security checks;
- approve an irreversible action;
- change canonical task status;
- declare success without the completion gate.

## Runtime modes

The platform has a legacy Browser Use orchestration path and a newer task-oriented
unified tool-loop path. The public design focuses on the common contracts and
boundaries, so the documentation remains valid across both modes.

