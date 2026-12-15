# Contributing to DrishtiNet

Start in the repository the change belongs to. Its own instructions take priority over these defaults. Use this repository for changes to the organization profile, guides and shared templates.

## Before you start

- Search existing issues and pull requests. Add new evidence to an existing report when possible.
- For a bug, describe how to reproduce it with synthetic data. Include the expected result, the actual result and the version.
- For a larger change, open a proposal with the user problem and one way to measure success. Agree on scope before writing code.
- Follow the [security policy](https://github.com/DrishtiNet/.github/blob/main/SECURITY.md) for vulnerabilities. Never post real captures, secrets or personal data.

## Propose a change

1. Branch from the default branch in your fork or a repository you can write to. Use a short name such as `docs/report-example` or `fix/empty-state`.
2. Keep the change focused. Add a regression test for a fix when practical. For documentation, preview the rendered Markdown and follow each changed link.
3. Run the checks documented by the repository. Record what passed and what you could not test.
4. Open a pull request against the default branch. Link the issue, explain the effect and include sanitized evidence. When using AI assistance, review the entire diff and verify the result yourself.

## Review and merge

Ask a teammate to review when available. Check correctness, privacy, tests and compatibility. Resolve review conversations and wait for applicable checks before merging. Prefer a squash merge for a single logical change.

Maintainers should request independent review for changes to permissions, data handling or release workflows. Defer sensitive changes when a reviewer is unavailable.

See the [code of conduct](https://github.com/DrishtiNet/.github/blob/main/CODE_OF_CONDUCT.md) for collaboration expectations.
