# Aletheia

> **Aletheia** (Greek: ἀλήθεια) — "truth" or "disclosure" — the state of not being hidden.

Aletheia is an AI-powered browser extension that helps users understand the historical context and etymology of words and phrases. It acts as a "Digital Etymologist," providing educational insights about language evolution and cultural context embedded in everyday terminology.

---

## Quick Links

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Installation and first steps |
| [User Guide](User-Guide) | How to use Aletheia |
| [Architecture](Architecture) | Technical system design |
| [Developer Guide](Developer-Guide) | Contributing and development |
| [Security](Security) | Security policy and practices |
| [FAQ](FAQ) | Frequently asked questions |

---

## Features

- **Etymology Analysis** — Understand the origins and evolution of words
- **Context-Aware** — Considers the surrounding text for disambiguation
- **Privacy-First** — Minimal permissions, limited data retention with automatic 30-day expiry
- **Multi-Browser** — Supports Chrome (Manifest V3) and Firefox (Manifest V2)
- **Educational Focus** — Designed to inform, not judge

---

## How It Works

1. **Select text** on any webpage
2. **Right-click** and choose "Explain with AI"
3. **View the analysis** in an overlay showing:
   - Signal indicator (educational context level)
   - Etymology gem (key historical insight)
   - Full context explanation

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Browser Extension (JavaScript) |
| **Backend** | AWS Lambda (Python 3.12) |
| **AI** | AWS Bedrock (Amazon Nova Micro) |
| **State** | AWS DynamoDB |
| **Security** | CloudFront + WAF |

---

## Project Status

Aletheia is currently in **active development**, targeting Chrome Web Store and Firefox Add-ons submission.

| Milestone | Status |
|-----------|--------|
| Core Extension | ✅ Complete |
| AWS Backend | ✅ Complete |
| Digital Etymologist | ✅ Complete |
| Security Hardening | ✅ Complete |
| Store Compliance | 🔄 In Progress |

---

## License

Aletheia is open source under the [MIT License](https://github.com/martymcenroe/Aletheia/blob/main/LICENSE).

---

## Links

- [GitHub Repository](https://github.com/martymcenroe/Aletheia)
- [Report a Security Vulnerability](https://github.com/martymcenroe/Aletheia/security)
- [Open Issues](https://github.com/martymcenroe/Aletheia/issues)

---

*Last updated: 2026-01-06 10:28 CT*
