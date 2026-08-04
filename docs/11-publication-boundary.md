# Public publication boundary

## Publish

- architecture diagrams;
- lifecycle and API concepts;
- tool ownership tables;
- synthetic TaskContract examples;
- redacted event schemas;
- failure-mode analysis;
- trade-offs and roadmap;
- screenshots made from synthetic data;
- a React mock with no backend access.

## Keep private

- production implementation;
- deployment configuration;
- real credentials and provider keys;
- browser profiles and cookies;
- customer or target-site data;
- private prompts and raw model output;
- unredacted logs, traces, and benchmark runs;
- internal hostnames, IPs, task IDs, and storage paths.

## Publication checklist

Before pushing a public repository:

1. Start a fresh Git repository instead of copying the current `.git` directory.
2. Inspect every file and every generated asset.
3. Run secret scanning locally and enable GitHub secret protection.
4. Replace all real URLs and identities with `example.test` or synthetic names.
5. Check screenshots at full resolution, including browser tabs and system chrome.
6. Confirm that no prompt, response, trace, or JSON includes raw private data.
7. Add the public/private boundary to the README.

