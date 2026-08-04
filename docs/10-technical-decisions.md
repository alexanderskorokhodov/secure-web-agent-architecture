# Technical decisions and trade-offs

## 1. VPS browser instead of local handoff

Keeping browser state on the VPS simplifies security, session continuity, and
recovery. The trade-off is that human assistance requires a Live View rather than
direct local Chrome control.

## 2. System-owned secrets instead of model-visible credentials

This reduces secret leakage and makes credential use auditable. The trade-off is a
more explicit Credential Guard and protected-input protocol.

## 3. Contract-driven completion instead of `done.success`

This prevents plausible but incomplete answers from being reported as success.
The trade-off is a longer finalization pipeline with reviewer, judge, artifact,
and evidence checks.

## 4. Graph-first deep exploration

The bounded research graph prevents raw DOM and repeated navigation from becoming
unbounded working memory. The trade-off is that deep mode requires semantic
normalization and frontier bookkeeping.

## 5. Raw events plus compact Activity

Technical debugging needs the raw event stream, while users need semantic
milestones. Keeping both projections avoids making the UI the source of truth.

## 6. Additive compatibility

New evidence, graph, PDF, SSE, and tool metadata are additive. Existing lifecycle,
handoff, task, and artifact contracts remain readable.

