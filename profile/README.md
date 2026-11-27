<p align="center">
  <a href="https://vodr.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/banner-light.svg">
      <img alt="Vodr — The evidence layer for software and AI" src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://vodr.ai"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://vodr.ai/docs"><strong>Documentation</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://vodr.ai/download"><strong>Downloads</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://vodr.ai/security"><strong>Security</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:hello@vodr.ai"><strong>Contact</strong></a>
</p>

---

## Products

Every Vodr tool is standalone, local-first, and ships with explicit operational boundaries.

<table>
  <thead>
    <tr>
      <th align="center">Mark</th>
      <th align="left">Product</th>
      <th align="left">What It Does</th>
      <th align="left">Availability</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/warden.svg" width="20" height="20" alt="Vodr Warden" /></td>
      <td><a href="https://vodr.ai/warden"><strong>Vodr&nbsp;Warden</strong></a></td>
      <td>Standalone local offline Rust system-identity and change-verification engine (<code>SystemGraph</code>, property contracts, rename-vs-behavior diffs, verifiable evidence packets).</td>
      <td><a href="https://vodr.ai/warden">vodr.ai/warden</a><br /><sub>Inquiries:&nbsp;<a href="mailto:hello@vodr.ai">hello@vodr.ai</a></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/vigor.svg" width="20" height="20" alt="Vodr Vigor" /></td>
      <td><a href="https://vodr.ai/vigor"><strong>Vodr&nbsp;Vigor</strong></a></td>
      <td>Standalone local Rust code-context compiler and MCP server (external <code>SQLite + FTS5</code> index, 22 languages, 7 explicit evidence labels).</td>
      <td><a href="https://vodr.ai/vigor">vodr.ai/vigor</a><br /><sub>Inquiries:&nbsp;<a href="mailto:hello@vodr.ai">hello@vodr.ai</a></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/flowy.svg" width="20" height="20" alt="Vodr Flowy" /></td>
      <td><a href="https://vodr.ai/flowy"><strong>Vodr&nbsp;Flowy</strong></a></td>
      <td>Local Rust multi-agent CLI workspace with live terminals, structured workflow gates, and private <code>0600</code> recovery checkpoints.</td>
      <td><a href="https://vodr.ai/flowy">vodr.ai/flowy</a><br /><sub>Apache-2.0&nbsp;·&nbsp;Launch&nbsp;in&nbsp;prep</sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/ink.svg" width="20" height="20" alt="Vodr Ink" /></td>
      <td><a href="https://vodr.ai/ink"><strong>Vodr&nbsp;Ink</strong></a></td>
      <td>Free multi-format EPUB 3, DOCX, PDF, Markdown, HTML, and LaTeX converter — in-browser converter, Streamable HTTP MCP (<code>vodr.ai/ink/mcp</code>), and Chromium extension.</td>
      <td><a href="https://vodr.ai/ink">vodr.ai/ink</a><br /><sub>Web&nbsp;&amp;&nbsp;MCP&nbsp;live</sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/passport.svg" width="20" height="20" alt="Vodr Passport" /></td>
      <td><a href="https://vodr.ai/passport"><strong>Vodr&nbsp;Passport</strong></a></td>
      <td>Local static MCP release-evidence analyzer generating signed records, release diffs, and explicit coverage limits without executing target code.</td>
      <td><a href="https://vodr.ai/passport">vodr.ai/passport</a><br /><sub>In&nbsp;development&nbsp;·&nbsp;Live&nbsp;sample</sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/vodr-ai/.github/main/profile/assets/icons/surfer.svg" width="20" height="20" alt="Vodr Surfer" /></td>
      <td><a href="https://vodr.ai/surfer"><strong>Vodr&nbsp;Surfer</strong></a></td>
      <td>Zero-dependency macOS computer use and multi-engine Chrome/Safari MCP server (<code>33</code> local tools, Hardened Runtime Swift 6 helper, sensitive-app guards).</td>
      <td><a href="https://vodr.ai/surfer">vodr.ai/surfer</a><br /><sub>MIT&nbsp;·&nbsp;Launch&nbsp;in&nbsp;prep</sub></td>
    </tr>
  </tbody>
</table>

---

## Engineering & Release Standards

- **Local-first by default** — Desktop, CLI, and extension tools run on your machine with no mandatory accounts, source uploads, or product telemetry.
- **Direct, verifiable distribution** — Shipped directly through [vodr.ai](https://vodr.ai), MCP endpoints, and GitHub Releases (never through the Apple App Store or Chrome Web Store). Downloadable archives publish `SHA256SUMS` and, where supported, GitHub SLSA build-provenance attestations verifiable via `gh attestation verify`.
- **Explicit boundaries, zero hand-waving** — Static analyzers, code graphs, and local automation tools report what they observe alongside what they cannot prove. Review product-specific boundaries and non-claims at [vodr.ai/security](https://vodr.ai/security).

---

## Contact & Security Disclosure

| Channel | Contact | Scope |
| :--- | :--- | :--- |
| **Product Inquiries** | [`hello@vodr.ai`](mailto:hello@vodr.ai) | Technical briefings, Vodr Warden & Vodr Vigor availability, commercial inquiries |
| **General Support** | [`support@vodr.ai`](mailto:support@vodr.ai) | Setup, usage, and documentation questions ([vodr.ai/docs](https://vodr.ai/docs)) |
| **Security Reports** | [`security@vodr.ai`](mailto:security@vodr.ai) | Private vulnerability disclosure or GitHub Private Vulnerability Reporting ([vodr.ai/security](https://vodr.ai/security)) |

<sub>Do not open public issues containing secrets, credentials, exploits, or sensitive local paths.</sub>
