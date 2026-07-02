# Privacy

Aletheia's privacy policy and data handling practices.

**Canonical privacy policy:** [aletheia.study/privacy.html](https://aletheia.study/privacy.html)

> **Related:** For how Aletheia's data controls map to the OWASP LLM Top 10 (LLM02, LLM10), see **[OWASP LLM Top 10](OWASP-LLM-Top-10)**.

---

## Our Commitment

Aletheia is designed with privacy as a core principle. We collect only what is necessary to provide the service, and we are transparent about every detail.

---

## Data Collection

### Selection-Based Analysis

When you select text and choose "Explain with AI", the following is sent to our servers:

| Data | Purpose |
|------|---------|
| Selected text | AI analysis |
| Surrounding context (~2,000 chars) | Word sense disambiguation |
| Page URL | Source attribution |
| Page title | Context for analysis |
| Page metadata signals (noarchive) | Publisher preference detection |

### Full Page Analysis

When you click "Analyze Full Page", the extension extracts up to **10,000 characters** of article content from the current page. Before transmission, email addresses and phone numbers found in the text are **automatically redacted** to protect third-party privacy.

### Account Data (LinkedIn OAuth)

If you sign in with LinkedIn, we collect and store:

| Data | Purpose | Retention |
|------|---------|-----------|
| LinkedIn user ID | Account identifier | Until account deletion |
| Display name | UI display | Until account deletion |
| Email address | Account communication | Until account deletion |
| Profile picture URL | UI display | Until account deletion |

### Payment Data

If you subscribe to a paid plan, we store a **Stripe customer ID** and **subscription ID** to manage billing. Payment card details are handled entirely by Stripe and never touch our servers.

### Browser Extension Storage

The extension stores the following **locally on your device**:

| Data | Purpose | Lifetime |
|------|---------|----------|
| Refresh token | Persistent login | Until logout or browser data cleared |
| User ID + display name | Show logged-in state | Until logout |
| JWT + access token | Session authentication | Cleared on browser close |
| Domain allowlist | Site preferences | Until you change it |

---

## What We Don't Collect

- Browsing history across sites
- Keystrokes or form inputs
- Passwords or credentials
- Location data
- Device fingerprints
- Any data without your explicit action (clicking the extension or right-click menu)

---

## Data Processing

### How Text is Analyzed

1. You select text and click "Explain with AI" (or "Analyze Full Page")
2. Text + context + page URL + page title sent to AWS Bedrock
3. AI generates analysis using one of three models (see below)
4. Response displayed to you and stored with your analysis request
5. **After 30 days:** Analysis data automatically deleted

### AI Models

All models are accessed through **AWS Bedrock**, which guarantees your data is not used for model training:

| Model | Provider | Use |
|-------|----------|-----|
| Amazon Nova Micro | Amazon | Standard analysis |
| Claude Haiku 4.5 | Anthropic | Standard analysis |
| Claude Opus 4.6 | Anthropic | Deep poetic/literary analysis |

### Third-Party Services

| Service | Data Received | Their Commitment |
|---------|---------------|------------------|
| **AWS Bedrock** | Selected text, context | Not used for model training |
| **Anthropic (via Bedrock)** | Selected text, context | Not used for model training |
| **AWS DynamoDB** | All stored data | Encrypted at rest |
| **LinkedIn** | OAuth credentials; returns user PII | Standard OAuth 2.0 |
| **Stripe** | Email (checkout pre-fill), subscription data | PCI-compliant; we never see card numbers |
| **CloudFlare** | All request/response traffic (proxy) | Does not store request/response content |

---

## Data Retention

| Data Type | Retention | Mechanism |
|-----------|-----------|-----------|
| Analysis data (text, AI responses) | **30 days** | DynamoDB TTL auto-delete |
| Account data (profile, billing) | **Until account deletion** | Deleted via DELETE /my-data |
| Rate limit counters | Hours to days | DynamoDB TTL auto-delete |
| Coupon redemption records | Until account deletion | Cleaned up via DELETE /my-data |

We never sell your data or use it to train AI models.

---

## Limited Use Disclosure

The use of information received from Google APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data/), including the Limited Use requirements.

We collect only **non-PII performance metadata** (latency, token counts) via AWS X-Ray for the sole purpose of improving extension stability. This telemetry:

- Contains **no user content** (no selected text, URLs, or AI responses)
- Contains **no personally identifiable information**
- Is used **exclusively** for debugging and performance optimization
- Is **not sold, shared, or used for advertising**

---

## GDPR Compliance

### Your Rights

| Right | How to Exercise |
|-------|-----------------|
| **Erasure** | Call `DELETE /my-data` with your auth token, or request via GitHub issue |
| **Access** | Request your data via GitHub issue |
| **Objection** | Uninstall extension; request deletion |

### Data Erasure (DELETE /my-data)

The `DELETE /my-data` endpoint performs **complete erasure** across all systems:

1. Deletes all analysis records from `AletheiaAgentState`
2. Cancels active Stripe subscription (if any)
3. Deletes user profile from `aletheia-users` (name, email, picture, billing IDs)
4. Removes user ID from coupon redemption records
5. Deletes rate limit counters

After erasure, you must re-authenticate to use the extension.

---

## Children's Privacy

Aletheia is not directed at children under 13. We do not knowingly collect information from children.

---

## Changes to This Policy

We will notify users of significant privacy policy changes through:
- GitHub release notes
- Extension update notes
- Wiki page updates

---

## Contact

For privacy questions or data requests:
- Open an issue on [GitHub](https://github.com/martymcenroe/Aletheia/issues)
- Email: [support@aletheia.study](mailto:support@aletheia.study)
- Label issues "privacy" for faster routing

---

*Last updated: 2026-03-13 — Complete rewrite to reflect post-auth, multi-model, multi-provider architecture. See [audit 10817](https://github.com/martymcenroe/Aletheia/blob/main/docs/audits/10817-audit-privacy-policy-compliance.md) for the adversarial findings that prompted this update.*
