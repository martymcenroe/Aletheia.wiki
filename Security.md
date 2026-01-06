# Security

Aletheia's security policy and practices.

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
| Minimal Permissions | No `<all_urls>`, only `activeTab` |
| Content Security Policy | Strict CSP in Manifest V3 |
| Input Validation | All user input validated |
| No Remote Code | No `eval()` or remote scripts |

### Backend Security

| Measure | Implementation |
|---------|----------------|
| HTTPS Only | All API communication encrypted |
| WAF Protection | AWS WAF for request filtering |
| Rate Limiting | CloudFront rate limits |
| Input Sanitization | Server-side validation |

### Development Security

| Measure | Implementation |
|---------|----------------|
| Secret Scanning | Gitleaks pre-commit hook |
| Dependency Scanning | Dependabot enabled |
| Code Review | Required for all PRs |

---

## Privacy Commitments

### Data Handling

- **Limited retention**: User data stored ≤30 days, then user ID removed (anonymized)
- **Anonymization**: After 30 days, data cannot be linked to you
- **No selling**: Data never sold or shared with third parties
- **GDPR compliant**: Erasure requests honored within 30 days

### What We Store

| Data | Retention | Anonymization |
|------|-----------|---------------|
| Selected text | ≤30 days | User ID removed |
| Surrounding paragraph | ≤30 days | User ID removed |
| Page URL | ≤30 days | User ID removed |

### Third-Party Services

| Service | Purpose | Data Sent |
|---------|---------|-----------|
| AWS Bedrock | AI analysis | Selected text, context |
| AWS DynamoDB | Analytics storage | All request data |
| CloudFront | CDN/Security | Request metadata |

See [Privacy Policy](Privacy) for complete details.

AWS Bedrock commitment: User prompts are NOT used for model training.

---

## Scope

### In Scope

- The Aletheia browser extension (Chrome/Firefox)
- The AWS Lambda backend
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

*Last updated: 2026-01-04 19:10 CT*
