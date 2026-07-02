# Security

Aletheia treats security as architecture, not afterthought. Every layer — from the browser to the database — was designed with defense in depth, and every security decision is documented in an [Architecture Decision Record](https://github.com/martymcenroe/Aletheia/tree/main/docs/adrs).

> **Related:** For how these controls map to the OWASP Top 10 for LLM Applications, see **[OWASP LLM Top 10](OWASP-LLM-Top-10)**.

---

## Defense in Depth: 7 Security Layers

Requests pass through seven distinct security boundaries before reaching the AI model:

```
Browser Extension (CSP + minimal permissions)
    → HTTPS (TLS 1.3)
        → CloudFlare (DDoS mitigation + rate limiting)
            → Origin Secret (shared secret header validation)
                → JWT Authentication (HS256 token validation)
                    → Input Validation (server-side sanitization)
                        → AI Guardrails (content safety filtering)
```

| Layer | Technology | What It Stops |
|-------|------------|---------------|
| **1. Extension CSP** | Manifest V3 Content Security Policy | XSS, remote code injection |
| **2. Transport** | HTTPS (TLS 1.3) | Eavesdropping, man-in-the-middle |
| **3. Edge Protection** | CloudFlare Workers | DDoS, volumetric attacks, bot traffic |
| **4. Origin Lockdown** | Shared secret header (Secrets Manager) | Direct Lambda access, bypassing edge |
| **5. Authentication** | JWT (HS256) with dual-secret rotation | Unauthorized access, token forgery |
| **6. Input Validation** | Server-side sanitization + length limits | Injection attacks, prompt manipulation |
| **7. AI Guardrails** | Semantic content filtering + denylist | Misuse, harmful content generation |

---

## Reporting Vulnerabilities

### Private Reporting (Preferred)

Use GitHub's **Private Vulnerability Reporting**:

1. Go to [Security Advisories](https://github.com/martymcenroe/Aletheia/security)
2. Click "Report a vulnerability"
3. Fill out the form with details

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline

| Stage | Timeline |
|-------|----------|
| Acknowledgment | Within 48 hours |
| Initial Assessment | Within 1 week |
| Resolution | Within 30 days (severity dependent) |

---

## Security Measures

### Extension Security

| Measure | Implementation |
|---------|----------------|
| **Minimal Permissions** | Chrome: 7 permissions (`activeTab`, `tabs`, `scripting`, `contextMenus`, `storage`, `identity`, `notifications`). Firefox: 5 (`activeTab`, `tabs`, `scripting`, `contextMenus`, `storage`). No `<all_urls>`, no browsing history. |
| **Content Security Policy** | Strict Manifest V3 CSP — no inline scripts, no remote code execution |
| **No Dynamic Code** | Zero use of dynamic code evaluation or remote script loading |
| **Input Validation** | All user input validated and length-bounded before transmission |
| **Safe DOM Manipulation** | All UI rendering uses `textContent` and `createElement` — never raw HTML insertion |

### Authentication & Authorization

| Measure | Implementation |
|---------|----------------|
| **LinkedIn OAuth** | Industry-standard OAuth 2.0 flow via LinkedIn — no password storage |
| **JWT Tokens** | HS256 signed tokens with configurable expiry, validated on every request |
| **Dual-Secret Rotation** | Two signing secrets in AWS Secrets Manager — rotate one while the other validates |
| **Token Validation** | Sub-millisecond local validation (<1ms) — no network round-trip per request |
| **Feature-Flagged** | Auth can be toggled without redeployment via `AUTH_ENABLED` environment variable |

### Edge & Network Security

| Measure | Implementation |
|---------|----------------|
| **CloudFlare DDoS** | Enterprise-grade DDoS mitigation at the edge |
| **Rate Limiting** | 3 requests per 10 seconds per IP (CloudFlare) + per-user multi-window caps (hourly/daily/monthly) |
| **Origin Secret** | Lambda only accepts requests with a shared secret header injected by CloudFlare Worker |
| **No Direct Access** | Lambda Function URL is not publicly discoverable — CloudFlare Worker is the only entry point |

### Backend Security

| Measure | Implementation |
|---------|----------------|
| **Secret Management** | All secrets in AWS Secrets Manager — never in code, environment variables, or config files |
| **Input Sanitization** | Server-side validation of all request fields with strict schemas |
| **Daily Token Cap** | DynamoDB atomic counters prevent runaway usage (per-user, per-day) |
| **Anonymized Logging** | User IDs hashed via SHA-256 truncation before appearing in any log |
| **Minimal IAM** | Lambda execution role scoped to exactly the DynamoDB tables and Secrets Manager paths required |

### Billing Security

| Measure | Implementation |
|---------|----------------|
| **Stripe Webhooks** | Signature verification on all webhook events — replay attacks rejected |
| **Server-Side Only** | All billing logic runs server-side — no client-side price or tier manipulation |
| **Grace Period** | Failed payments trigger grace period, not immediate lockout — prevents billing weaponization |

### Development Security

| Measure | Implementation |
|---------|----------------|
| **Secret Scanning** | gitleaks pre-commit hook — blocks commits containing secrets |
| **Static Analysis** | ruff (Python) + ESLint with security rules (JavaScript) |
| **Type Checking** | mypy strict mode — catches type confusion vulnerabilities |
| **Dependency Scanning** | Dependabot enabled for Python, JavaScript, and GitHub Actions |
| **Code Review** | All changes require PR review before merge |
| **980+ Tests** | Comprehensive test suite covering auth, billing, rate limiting, GDPR erasure, and guardrails |

---

## Privacy Commitments

### Data Handling

- **Analysis data retention**: Analysis text and AI responses stored ≤30 days, then auto-deleted via DynamoDB TTL
- **Account data retention**: Profile and billing data retained until you delete your account via `DELETE /my-data`
- **Complete GDPR erasure**: `DELETE /my-data` removes data from all four tables, cancels Stripe subscriptions
- **No selling**: Data never sold or shared with third parties
- **No model training**: Neither AWS nor Anthropic uses your data for model training (Bedrock guarantee)

### What We Store

| Data | Retention | Location |
|------|-----------|----------|
| Selected text + AI response | ≤30 days (TTL) | AletheiaAgentState |
| Page URL, title, context | ≤30 days (TTL) | AletheiaAgentState |
| LinkedIn profile (name, email, picture) | Until account deletion | aletheia-users |
| Stripe customer/subscription IDs | Until account deletion | aletheia-users |
| Rate limit counters | Hours to days (TTL) | aletheia-token-cap |
| Coupon redemption records | Until account deletion | aletheia-coupons |

### Third-Party Services

| Service | Purpose | Data Sent |
|---------|---------|-----------|
| **CloudFlare** | Edge security, rate limiting, DNS | All request/response traffic (proxy) |
| **AWS Lambda** | Backend compute | Selected text, context, auth tokens |
| **AWS Bedrock** | AI analysis (Nova Micro, Claude Haiku 4.5, Claude Opus 4.6) | Selected text, surrounding context |
| **Anthropic (via Bedrock)** | Claude model provider | Selected text, surrounding context |
| **AWS DynamoDB** | Data storage | Analysis records, user profiles, rate limits, coupons |
| **AWS Secrets Manager** | Secret storage | None (secrets read by Lambda only) |
| **LinkedIn** | OAuth authentication | OAuth credentials; returns user PII |
| **Stripe** | Payment processing | Email (checkout pre-fill), subscription data |

See [Privacy Policy](Privacy) for complete details.

---

## Architecture Decision Records

Security decisions are documented as ADRs with full rationale, alternatives considered, and consequences:

| ADR | Decision |
|-----|----------|
| [10201](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10201-ADR-privacy-first-permissions.md) | Privacy-first minimal permissions (no `<all_urls>`) |
| [10204](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10204-ADR-defense-funnel.md) | Defense funnel architecture (layered security) |
| [10212](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10212-ADR-unified-v3-secure-dom.md) | Secure DOM manipulation (no raw HTML insertion) |
| [10216](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10216-ADR-cloudflare-migration.md) | CloudFlare migration (replaced CloudFront + WAF) |
| [10217](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10217-ADR-jwt-authentication.md) | JWT authentication (HS256, dual-secret rotation) |
| [10218](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10218-ADR-daily-token-cap.md) | Daily token cap (DynamoDB atomic counters) |
| [10219](https://github.com/martymcenroe/Aletheia/blob/main/docs/adrs/10219-ADR-auth-middleware-pattern.md) | Auth middleware pattern (decorator-based require_auth) |

---

## Scope

### In Scope

- The Aletheia browser extension (Chrome/Firefox)
- The AWS Lambda backend (Agent + Auth)
- The CloudFlare Worker (edge proxy)
- The Stripe billing integration
- This repository's code and configuration

### Out of Scope

- Third-party dependencies (report upstream)
- Social engineering attacks
- Denial of service attacks
- Physical security

---

## Acknowledgments

We appreciate responsible disclosure and will acknowledge security researchers who report valid vulnerabilities (with permission).

---

## Contact

For security concerns, use [Private Vulnerability Reporting](https://github.com/martymcenroe/Aletheia/security) or contact the repository owner via GitHub.

---

*Last updated: 2026-03-13 — Updated permissions list (7 Chrome / 5 Firefox), privacy commitments (analysis vs account retention), third-party services (added LinkedIn, Anthropic), GDPR erasure details, test count.*
