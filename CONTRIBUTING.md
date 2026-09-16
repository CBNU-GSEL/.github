# Contributing to CBNU-GSEL

This file is the org-wide default. A repository with its own
`CONTRIBUTING.md` overrides this one for that repository.

## Before you open a PR

- Search open issues and PRs first; avoid duplicate work.
- Keep a PR scoped to one change. Split unrelated fixes into separate PRs.
- Match the target repository's existing tooling, formatting, and test
  commands rather than introducing new ones.

## Writing policy

These rules apply across CBNU-GSEL repositories. They describe what belongs
in each kind of writing, not a style to enforce by keyword-matching — reviewers
apply judgment, and no automation rejects a PR for wording, identifiers, or
examples that happen to match a banned term.

- **Code comments** — only for algorithms, non-obvious invariants, external
  contracts (API/protocol shapes you don't control), and compatibility
  constraints. Do not comment what the code already says through naming and
  structure.
- **Docstrings** — only for public API surfaces or semantics a caller cannot
  infer from the signature. Internal helpers don't need one unless their
  behavior is non-obvious.
- **Markdown documents** — one document, one purpose. If a README starts
  covering operator runbook steps and design rationale and a changelog, split
  it.
- **Commit messages** — a direct subject line describing the change. Add a
  body only when the reviewer needs context the diff doesn't already give
  them (why, not what).
- **Pull request descriptions** — use the PR template: `Summary`,
  `Validation`, and `Dependency`/`Deployment` only when applicable. Don't add
  other top-level sections; fold anything else into the closest of the three.

## Security-sensitive content

Never commit real credentials, tokens, kubeconfigs, private keys, internal
hostnames/addresses, or other infrastructure topology to any repository,
issue, PR, or comment — public or private. See a repository's own
`SECURITY.md` for specifics where one exists.

## Code of Conduct

Participation in any CBNU-GSEL repository is governed by the
[Code of Conduct](CODE_OF_CONDUCT.md).
