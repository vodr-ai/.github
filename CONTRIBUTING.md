# Contributing to Vodr

These guidelines apply across public `vodr-ai` repositories. Where a repository includes its own `CONTRIBUTING.md`, repository-specific rules take precedence.

## Before Opening a Pull Request

- For substantial changes, open an issue first describing the user-visible problem, proposed behavior, and compatibility impact.
- Keep pull requests focused on one change and backed by reproducible local verification.

## Pull Request Standards

1. **Local verification**: Run the repository's build, lint, and test commands locally. Paste the exact commands and observed results in your pull request description, and explicitly note anything you did not run.
2. **Zero secrets or local paths**: Never commit API keys, tokens, credentials, `.env` files, personal filesystem paths, private workspace logs, or real customer data. Use minimal synthetic fixtures.
3. **Documentation parity**: Update READMEs, reference documentation, and changelogs whenever user-facing commands, flags, defaults, permissions, or platform requirements change.
4. **License hygiene**: Submit only code you have the right to contribute under the repository's `LICENSE`. Preserve third-party notices and avoid adding incompatible licenses.

## Security Issues

Never submit vulnerabilities, exploit proofs-of-concept, or leaked credentials via public issues or pull requests. Follow [SECURITY.md](SECURITY.md) (GitHub Private Vulnerability Reporting or `security@vodr.ai`).

No support SLA or contributor agreement beyond the repository's `LICENSE` is implied by this document.
