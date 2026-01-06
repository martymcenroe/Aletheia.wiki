# Privacy

Aletheia's privacy policy and data handling practices.

---

## Our Commitment

Aletheia is designed with privacy as a core principle. We collect limited data for service operation and internal analytics, with automatic anonymization to protect user identity.

---

## Data Storage

### What We Store

Aletheia stores data in two locations with different purposes and retention policies.

#### Backend Storage (AWS)

| Data | Purpose | Retention | Anonymization |
|------|---------|-----------|---------------|
| Selected text | Analytics, service improvement | ≤30 days with user ID | User ID removed after ≤30 days |
| Page URL | Source attribution | ≤30 days with user ID | User ID removed after ≤30 days |
| Session ID | Request correlation | ≤30 days | Anonymized with user ID |
| Safety scores | Content filtering metrics | ≤30 days with user ID | User ID removed after ≤30 days |

**Planned additions:**
- Surrounding paragraph ([Issue #177](https://github.com/martymcenroe/Aletheia/issues/177))
- AI response ([Issue #178](https://github.com/martymcenroe/Aletheia/issues/178))

**Anonymization Process:** After no more than 30 days, your user identifier is permanently removed from all stored entries. The anonymized data (text, URL) may be retained for aggregate analytics but can no longer be linked to you.

#### Browser Extension Storage (Chrome/Firefox)

| Data | Purpose | Synced? | Control |
|------|---------|---------|---------|
| User preferences | Settings persistence | Chrome: May sync if signed in | Clear via extension settings |
| Allowlist sites | Site permissions | Chrome: May sync if signed in | Manage in extension popup |

**Note:** Chrome may sync extension storage if you're signed into Chrome with sync enabled. Firefox does not sync extension data by default. Check your browser sync settings for details.

---

## What We Don't Collect

- Browsing history beyond analyzed pages
- Keystrokes or form inputs
- Passwords or credentials
- Location data
- Device fingerprints
- Third-party tracking pixels

---

## Data Processing

### How Text is Analyzed

1. You select text and click "Explain with AI"
2. Selected text + surrounding paragraph + page URL sent to AWS
3. Selected text, URL, and safety scores stored with your session ID
4. AI generates etymology analysis
5. Response displayed to you (not currently stored - see [Issue #178](https://github.com/martymcenroe/Aletheia/issues/178))
6. **Within 30 days:** User ID removed, data anonymized

### Third-Party Services

| Service | Data Received | Their Commitment |
|---------|---------------|------------------|
| AWS Bedrock | Selected text, context | Text not used for model training |
| AWS Lambda | All request data | Processed per our retention policy |
| AWS DynamoDB | Stored analytics data | Encrypted at rest |
| AWS X-Ray | Performance metadata only | No user content traced |

---

## Limited Use Disclosure

The use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data/), including the Limited Use requirements.

We collect only **non-PII performance metadata** (latency, token counts) via AWS X-Ray for the sole purpose of improving extension stability. This telemetry:

- Contains **no user content** (no selected text, URLs, or AI responses)
- Contains **no personally identifiable information**
- Is used **exclusively** for debugging and performance optimization
- Is **not sold, shared, or used for advertising**

---

## GDPR Compliance

We are committed to GDPR compliance for EU users.

### Your Rights

| Right | How to Exercise |
|-------|-----------------|
| **Access** | Request your data via GitHub issue |
| **Erasure** | Request deletion via GitHub issue |
| **Portability** | Request export via GitHub issue |
| **Objection** | Uninstall extension; request deletion |

### Data Erasure Process

> **Status:** Data erasure process is being formalized. See [Issue #147](https://github.com/martymcenroe/Aletheia/issues/147) for progress.

To request data erasure before automatic anonymization:
1. Open an issue on GitHub with subject "GDPR Data Erasure Request"
2. Include your session ID (found in extension settings)
3. We will delete your data within 30 days

---

## Retention Summary

| Phase | Duration | Data State |
|-------|----------|------------|
| Active | 0-30 days | Full data with user ID |
| Anonymized | 30+ days | Text/URL retained, user ID removed |
| Deleted | On request | Complete erasure |

---

## Browser Storage vs. Backend Storage

| Aspect | Browser (Extension) | Backend (AWS) |
|--------|---------------------|---------------|
| **What** | Preferences, allowlist | Selected text, URLs, safety scores |
| **Where** | Local + Chrome Sync (if enabled) | AWS DynamoDB (us-east-1) |
| **Control** | Clear browser data | Request deletion via issue |
| **Retention** | Until you clear it | ≤30 days identified, then anonymized |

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
- Label it "privacy" for faster routing

---

## References

- [GDPR Data Erasure Process (Issue #147)](https://github.com/martymcenroe/Aletheia/issues/147)
- [AWS Bedrock Data Handling (Issue #148)](https://github.com/martymcenroe/Aletheia/issues/148)
- [Store surrounding paragraph (Issue #177)](https://github.com/martymcenroe/Aletheia/issues/177)
- [Store AI response (Issue #178)](https://github.com/martymcenroe/Aletheia/issues/178)

---

## Last Updated

**2026-01-06 11:12 CT** — Corrected data storage claims to match code reality. Surrounding paragraph and AI response are NOT currently stored (planned: #177, #178). Added safety scores to stored data list.

**2026-01-06 10:31 CT** — Added Limited Use Disclosure for AWS X-Ray telemetry per Chrome Web Store 2026 requirements.

**2026-01-04 19:10 CT** — Privacy policy established with 30-day retention, anonymization, and GDPR process.
