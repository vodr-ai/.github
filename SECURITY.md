# Security Policy

Nordeast Productions LLC, doing business as Vodr ("Vodr"), minimizes remote processing, keeps local tools offline by default, separates user-selected providers from Vodr infrastructure, and publishes explicit scope limits at <https://vodr.ai/security>.

## Reporting a Vulnerability

**Do not open a public GitHub issue** with exploit details, secrets, credentials, private repository contents, or sensitive local paths.

Report suspected security vulnerabilities privately through either channel:

1. **GitHub Private Vulnerability Reporting** on the affected repository (`Security` -> `Advisories` -> `Report a vulnerability`)
2. **Email**: `security@vodr.ai`

Please include:

- The affected product name, exact version, release tag or commit SHA, and OS/architecture.
- The affected security boundary and observed impact.
- A minimal synthetic reproduction (never real keys, customer data, or private workspaces).

Do not access other users' data, disrupt hosted endpoints (such as `vodr.ai` or `vodr.ai/ink/mcp`), or publish sensitive details before Vodr has had a reasonable opportunity to investigate.

No bug bounty, response-time SLA, uptime guarantee, or third-party security certification (such as SOC 2 or ISO 27001) is offered or implied unless explicitly stated in a separate written agreement.

## Release Verification

Vodr distributes software directly via the Web (`vodr.ai`), MCP, and GitHub Releases — never through the Apple App Store or Chrome Web Store.

Where a repository publishes downloadable archives, verify checksums against the release `SHA256SUMS` file before unpacking or running them:

```sh
shasum -a 256 -c SHA256SUMS
```

Where GitHub artifact attestations are published for a release, optionally verify build provenance with:

```sh
gh attestation verify <downloaded-file> --repo vodr-ai/<repo>
```

For full product-specific boundaries and non-claims, see <https://vodr.ai/security> or the repository-level `SECURITY.md` when present.
