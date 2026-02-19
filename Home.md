# Aletheia

> **Aletheia** (Greek: ἀλήθεια) — "truth" or "disclosure" — the state of not being hidden.

Aletheia is an AI-powered browser extension that reveals the hidden history behind everyday language. Select text on any webpage, right-click "Explain with AI", and get etymology-rich analysis powered by a privacy-first serverless backend.

**[Try it →](https://aletheia.study)** | **[View Source](https://github.com/martymcenroe/Aletheia)** | **[Privacy Policy](Privacy)**

---

## For Different Audiences

### Readers Who Care About Privacy

You shouldn't have to choose between useful AI tools and your privacy. Aletheia was built with [7 security layers](Security), [minimal browser permissions](Security#extension-security), and a 30-day data retention policy. We never sell data, we anonymize logs, and AWS Bedrock guarantees your text is never used for model training.

- [Privacy Policy](Privacy) — What we collect, how long we keep it, your rights
- [Security Architecture](Security) — 7 layers from browser to database
- [FAQ: Privacy & Security](FAQ#privacy--security) — Plain-language answers
- [20 Architecture Decision Records](https://github.com/martymcenroe/Aletheia/tree/main/docs/adrs) — Every security choice documented with rationale

### Publishers & Licensing Partners

Aletheia's context engine can enhance reader engagement for digital publishers. The architecture is designed for white-label integration: a stateless Lambda backend, configurable rate limiting, and tenant-aware authentication.

- [Architecture](Architecture) — CloudFlare → Lambda → Bedrock pipeline
- [API Reference](API-Reference) — RESTful endpoints for analysis, auth, billing, admin
- [Security](Security) — Enterprise-grade defense in depth with documented ADRs
- [Developer Guide](Developer-Guide) — 975+ tests, 12 pre-commit hooks, CI/CD pipeline

### Hiring Managers & Technical Evaluators

This project demonstrates production-grade engineering across the full stack: browser extension development (MV3), serverless architecture (Lambda + DynamoDB), edge computing (CloudFlare Workers), OAuth + JWT authentication, Stripe billing integration, and AI orchestration (LangGraph + Bedrock). Built using an [AI-as-Workforce methodology](https://github.com/martymcenroe/AssemblyZero) with multi-agent orchestration and adversarial code review.

- [Architecture](Architecture) — System design with C4 diagrams and data flow
- [ADRs](https://github.com/martymcenroe/Aletheia/tree/main/docs/adrs) — 20 architecture decision records showing design thinking
- [Security](Security) — Defense in depth across 7 layers
- [Developer Guide](Developer-Guide) — Test infrastructure, CI pipeline, code quality

---

## Quick Links

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Installation and first steps |
| [User Guide](User-Guide) | How to use Aletheia |
| [Architecture](Architecture) | Technical system design |
| [Developer Guide](Developer-Guide) | Contributing and development |
| [API Reference](API-Reference) | Backend API documentation |
| [Security](Security) | Security policy and practices |
| [Privacy](Privacy) | Privacy policy |
| [FAQ](FAQ) | Frequently asked questions |

---

## Features

- **Etymology Analysis** — Understand the origins and evolution of words
- **Context-Aware** — Considers the surrounding text for disambiguation
- **Privacy-First** — Minimal permissions, anonymized logging, no browsing history access
- **Multi-Browser** — Supports Chrome (Manifest V3) and Firefox (Manifest V2)
- **Educational Focus** — Designed to inform, not judge
- **JWT Authentication** — LinkedIn OAuth sign-in with sub-millisecond local validation
- **Tiered Subscriptions** — Free tier with generous limits, premium via Stripe
- **Rate Limiting** — Per-user multi-window caps (hourly, daily, monthly)
- **Admin Dashboard** — CloudWatch metrics, subscription management, ID resolution tools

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
| **Edge** | CloudFlare Workers (rate limiting, DDoS protection) |
| **Backend** | AWS Lambda (Python 3.12) — Agent + Auth |
| **AI** | AWS Bedrock (Anthropic Claude) |
| **State** | AWS DynamoDB (agent state, users, token cap, coupons) |
| **Auth** | LinkedIn OAuth → JWT (HS256) → Secrets Manager |
| **Billing** | Stripe (subscriptions, webhooks, checkout) |
| **Observability** | CloudWatch (EMF metrics, X-Ray, 14-day retention) |

---

## Project Status

Aletheia is in **active development**, targeting Chrome Web Store and Firefox Add-ons publication.

| Milestone | Status |
|-----------|--------|
| Core Extension | ✅ Complete |
| AWS Backend | ✅ Complete |
| Digital Etymologist | ✅ Complete |
| Security Hardening | ✅ Complete |
| CloudFlare Migration | ✅ Complete |
| LinkedIn OAuth | ✅ Complete |
| JWT Authentication | ✅ Complete |
| Tiered Rate Limiting | ✅ Complete |
| Stripe Billing | ✅ Complete |
| Observability (CloudWatch + Alerting) | ✅ Complete |
| Admin Dashboard | ✅ Complete |
| Store Submission | 🔄 In Progress |

---

## License

Aletheia is open source under the [MIT License](https://github.com/martymcenroe/Aletheia/blob/main/LICENSE).

---

## Links

- [GitHub Repository](https://github.com/martymcenroe/Aletheia)
- [aletheia.study](https://aletheia.study)
- [Report a Security Vulnerability](https://github.com/martymcenroe/Aletheia/security)
- [Open Issues](https://github.com/martymcenroe/Aletheia/issues)

---

*Built by [Marty McEnroe](https://github.com/martymcenroe) using the [AI-as-Workforce](https://github.com/martymcenroe/AssemblyZero) development paradigm.*

*Last updated: 2026-02-19*
