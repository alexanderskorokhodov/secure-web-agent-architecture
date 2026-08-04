# Completion, evidence, and reports

## Completion pipeline

```text
Executor pass
  ↓
Artifact registration
  ↓
Reviewer validation
  ↓
Optional recovery/replan pass
  ↓
Judge validation
  ↓
Completion gate
  ↓
Final answer and report persistence
```

## Independent gates

The finalizer checks:

- non-empty answer;
- required output fields;
- evidence references;
- source policy;
- authentication state;
- safety and sensitive-action state;
- required artifacts and screenshots;
- reviewer verdict;
- judge verdict;
- deep frontier coverage;
- runtime and timeout conditions.

## Normalized result

The bounded result normalizer emits a field-level JSON projection with value,
state, confidence, and evidence references.

Coverage classification:

- `insufficient`: 0–10%;
- `partial`: above 10% through 50%;
- `success`: above 50%.

An evidence-backed useful partial answer may be published as
`completed_with_warnings` when partial answers are allowed and all independent
hard gates pass. The unresolved fields remain visible.

## Report publication

Markdown, screenshots, structured JSON, and PDF are presentation artifacts. They
cannot create evidence or override the canonical lifecycle decision.

For a terminal failed run, a diagnostic PDF may still be available. If report
validation rejects a hierarchical report, the rejected report and its PDF are not
published.

