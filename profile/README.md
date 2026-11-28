<div align="center">
  <a href="https://bryfo.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bryfo/.github/main/profile/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bryfo/.github/main/profile/banner-light.svg" />
      <img alt="Bryfo — All your mail in one fast, private workspace." src="https://raw.githubusercontent.com/bryfo/.github/main/profile/banner-light.svg" width="100%" />
    </picture>
  </a>

  <br />

  <p>
    <a href="https://bryfo.com"><strong>Website</strong></a> ·
    <a href="https://app.bryfo.com"><strong>Bryfo Cloud</strong></a> ·
    <a href="https://github.com/bryfo/bryfo"><strong>Source Code</strong></a> ·
    <a href="https://github.com/bryfo/bryfo#quick-start-4-bootstrap-variables"><strong>Self-Host in 2 Minutes</strong></a> ·
    <a href="https://github.com/bryfo/bryfo/tree/main/docs"><strong>Documentation</strong></a> ·
    <a href="https://github.com/bryfo/bryfo/blob/main/README.zh-CN.md"><strong>简体中文</strong></a>
  </p>

  <p>
    <a href="https://github.com/bryfo/bryfo/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563eb?style=flat-square" alt="MIT License" /></a>
    <a href="https://github.com/bryfo/bryfo/releases"><img src="https://img.shields.io/github/v/release/bryfo/bryfo?style=flat-square&color=0f172a" alt="Latest Release" /></a>
    <a href="https://github.com/bryfo/bryfo/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/bryfo/bryfo/ci.yml?branch=main&style=flat-square&label=CI" alt="CI Status" /></a>
    <img src="https://img.shields.io/badge/Go-1.26-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.26" />
    <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  </p>
</div>

---

### What We Build

**Bryfo** ([`bryfo/bryfo`](https://github.com/bryfo/bryfo)) is an open-source, privacy-first email workspace engineered as a single Go binary paired with a React 19 PWA, PostgreSQL 17 (`pgvector`), and Valkey 8.

| Unified Mail Engine | AI Assistance Without Raw PII | Built for Self-Hosters & Teams |
| :--- | :--- | :--- |
| Connect Gmail, Outlook (`XOAUTH2`), Lark, QQ, iCloud, or any `IMAP/SMTP` server — or run managed mailboxes via the built-in **Stalwart v1.2.1** JMAP control plane. | Emails, phone numbers, national IDs, bank cards, OTPs, and API tokens are masked **before** leaving your server and restored seamlessly in streaming responses. | Ships 100% under the **MIT License**. Boot a hardened stack with **4 `.env` variables** and manage SSO, S3/R2 storage, AI models, and security policies live in `/admin`. |

### Explore the Flagship Repository

- **[`bryfo/bryfo`](https://github.com/bryfo/bryfo)** — Full-stack webmail workspace, bidirectional PII redaction engine, Streamable HTTP MCP server (`/mcp`), hybrid `pg_trgm` + `pgvector` search, and `/admin` control plane.
- **[Security Advisories](https://github.com/bryfo/bryfo/security/advisories/new)** — Private coordinated vulnerability disclosure.
