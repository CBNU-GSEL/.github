# Contributing to CBNU-GSEL

Use the affected repository's contribution guide when it has one.

## Before opening a PR

- Search existing issues and PRs.
- Keep each PR scoped to one change.
- Use the repository's formatting, tooling, and validation commands.

## Writing policy

- Comments explain algorithms, non-obvious invariants, external contracts,
  or compatibility constraints. Do not restate the adjacent code.
- Docstrings document public APIs or non-obvious semantics.
- Give each Markdown document one purpose. Link to related documents
  instead of copying their content.
- Give commits a direct subject. Add a body only when context is needed
  beyond the subject and diff.
- PRs use `Summary` and `Validation`. Add `Dependency / Deployment` only
  when applicable. Include linked issues and whether the change closes or
  partially addresses them in `Summary`. Report checks and validation limits
  without repeating the diff or narrating review history.

Apply these rules through review. Do not use broad banned-word matching
that rejects identifiers, quoted text, or examples.

## Public-safe content

Never commit credentials, tokens, kubeconfigs, or private keys. Keep internal
hosts, addresses, topology, and non-public contacts out of public files,
issues, and PRs. Follow the repository's security policy for private
operational documentation.

Report suspected exposure through the
[security reporting route](https://github.com/CBNU-GSEL/.github/blob/main/SECURITY.md).
Participation follows the
[Code of Conduct](https://github.com/CBNU-GSEL/.github/blob/main/CODE_OF_CONDUCT.md).
