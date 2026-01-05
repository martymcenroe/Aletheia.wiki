# Privacy

Aletheia's privacy policy and data handling practices.

---

## Our Commitment

Aletheia is designed with privacy as a core principle. We collect the minimum data necessary to provide the service and do not monetize user data in any way.

---

## Data Collection

### What We Collect

| Data | When | Purpose | Retention |
|------|------|---------|-----------|
| Selected text | On analysis request | AI processing | In-memory only |
| Preferences | On settings change | User experience | Local storage only |

### What We Don't Collect

- ❌ Browsing history
- ❌ Pages visited
- ❌ Personal information
- ❌ Device fingerprints
- ❌ Location data
- ❌ Usage analytics

---

## Data Processing

### How Text is Analyzed

1. You select text and click "Explain with AI"
2. Text is sent to AWS Bedrock (Claude Haiku)
3. AI generates analysis
4. Response displayed in overlay
5. **No permanent storage** of your text

### Third-Party Services

| Service | Purpose | Privacy Commitment |
|---------|---------|-------------------|
| AWS Bedrock | AI processing | Text not used for training |
| AWS CloudFront | Request delivery | Standard AWS privacy |

---

## Your Data Rights

### Access

Your preferences are stored locally in your browser. Access them via the extension settings.

### Deletion

- Clear browser extension data to remove preferences
- Text selections are never stored permanently

### Portability

Settings are stored in standard browser extension storage format.

---

## Extension Permissions

We request only necessary permissions:

| Permission | Purpose | Access Level |
|------------|---------|--------------|
| `activeTab` | Read selected text | Current tab only, when you use the extension |
| `contextMenus` | Add menu option | System level, no data access |
| `storage` | Save preferences | Local only, never synced |

### What We Don't Request

- ❌ `<all_urls>` - No blanket site access
- ❌ `tabs` - No tab tracking
- ❌ `history` - No browsing history
- ❌ `cookies` - No cookie access
- ❌ `webRequest` - No request interception

---

## Children's Privacy

Aletheia is not directed at children under 13. We do not knowingly collect information from children.

---

## Changes to This Policy

We will notify users of significant privacy policy changes through:
- GitHub release notes
- Extension update notes

---

## Contact

For privacy questions, open an issue on [GitHub](https://github.com/martymcenroe/Aletheia/issues) or contact the repository owner.

---

## Last Updated

January 2026
