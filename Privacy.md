# Privacy

Privacy considerations and data handling practices for THEO.

---

## 📊 Data Collection

### What THEO Stores

**User Data:**
- Username and password (hashed)
- Session tokens
- User preferences

**Conversation Data:**
- Chat sessions
- Messages (user and assistant)
- Session metadata (timestamps, mode)

**Memory Data:**
- Facts, preferences, goals, context
- Relevance scores
- Pin status

**Configuration:**
- AI provider configurations (excluding API keys in plaintext)
- Intent definitions
- Routing rules
- Mode settings

**Integration Data:**
- Microsoft 365 OAuth tokens (encrypted)
- Email and calendar event metadata
- Service provider credentials

**System Data:**
- Logs (access, errors, audit events)
- Health metrics
- Usage statistics

### What THEO Doesn't Store

- Payment information (no monetization)
- Biometric data
- Location tracking (beyond IP logs)
- Third-party analytics cookies
- Advertising data

---

## 🔒 Data Storage

### Local Storage

**SQLite Database:**
- Location: `backend/theo.db`
- Encryption: None by default
- Backups: Local or S3

**Browser localStorage:**
- Voice settings (voice, speed, auto-read)
- UI preferences (theme, sidebar state)
- Session tokens
- Cached configuration

### Cloud Storage (Optional)

**AWS S3:**
- Database backups only
- Encrypted at rest (AES-256)
- Access controlled via IAM
- Lifecycle policies for retention

**No third-party analytics:**
- No Google Analytics
- No tracking pixels
- No advertising networks

---

## 🌐 Data Sharing

### Third-Party Services

**AI Providers:**

THEO sends your messages to AI providers (OpenAI, Anthropic) for processing.

**What's shared:**
- Your message text
- Conversation history (for context)
- System prompts
- Relevant memories

**Provider policies:**
- [OpenAI Privacy Policy](https://openai.com/privacy)
- [Anthropic Privacy Policy](https://www.anthropic.com/privacy)

**Data retention:**
- OpenAI: 30 days for abuse monitoring
- Anthropic: Check their current policy

**Opt-out:**
- OpenAI allows API data opt-out
- Check provider settings

**Microsoft 365 (Optional):**

If you connect M365:
- THEO accesses calendar/email via Graph API
- Data stays in your M365 account
- Access controlled by OAuth scopes
- Tokens stored encrypted in THEO database

**What's not shared:**
- THEO doesn't sync M365 data to external servers
- Calendar/email content only accessed on-demand
- No bulk exports or backups of M365 data

---

## 👤 User Rights

### Access Your Data

**Export conversations:**

1. Navigate to **Settings → Sessions**
2. Click on a session
3. Click **"Export"**
4. Choose JSON or Markdown format

**Export memories:**

```bash
# Via SQLite CLI
sqlite3 backend/theo.db "SELECT * FROM memories WHERE user_id=1;" -csv > my_memories.csv
```

### Modify Your Data

**Update information:**
- Edit memories in Settings → Memory
- Update account details in Settings → Account
- Modify configurations in Settings

**Correct inaccuracies:**
- Delete incorrect memories
- Edit message history (future feature)

### Delete Your Data

**Delete specific data:**
- Individual memories: Settings → Memory → Delete
- Individual sessions: Sidebar → Delete
- Integration data: Settings → Service Providers → Disconnect

**Delete all data:**

```bash
# Warning: This is permanent!
sqlite3 backend/theo.db "DELETE FROM users WHERE id=YOUR_ID;"
sqlite3 backend/theo.db "VACUUM;"
```

Or simply delete the entire database:

```bash
rm backend/theo.db
```

### Data Portability

**Export formats:**
- JSON (structured, machine-readable)
- Markdown (human-readable)
- CSV (for memories)
- SQL dump (complete database)

**Export all data:**

```bash
# Full database dump
sqlite3 backend/theo.db .dump > my_theo_data.sql
```

---

## 🔐 Data Security

### Encryption

**At Rest:**
- Database: Not encrypted by default (SQLite limitation)
- S3 Backups: AES-256 server-side encryption
- Passwords: SHA-256 hashed (upgrade to bcrypt recommended)
- OAuth tokens: Encrypted in database
- API keys: Stored encrypted

**In Transit:**
- Use HTTPS in production
- TLS 1.2+ for external API calls
- Secure WebSocket connections (wss://)

**Recommendations:**

For sensitive deployments:

```bash
# Encrypt database at rest
sudo apt-get install ecryptfs-utils
sudo mount -t ecryptfs /path/to/data /path/to/data

# Or use full disk encryption (LUKS)
```

### Access Control

**Authentication:**
- Session-based authentication
- Token expiration (7 days default)
- Password requirements (configurable)

**Authorization:**
- Single-user or small team deployment
- Admin-only settings access
- No public API endpoints (authentication required)

---

## 📜 Privacy by Design

### Minimal Data Collection

THEO only collects data necessary for:
- Providing conversational AI features
- Maintaining conversation context
- Enabling integrations (M365, etc.)
- System operation and debugging

### User Control

**You control:**
- What memories to create
- What integrations to connect
- What data to export
- What data to delete
- Which AI providers to use

**Defaults:**
- No data shared with third parties (except AI providers)
- No analytics or tracking
- No automatic data collection beyond usage
- Local storage by default

### Transparency

**Open source:**
- Code is open for inspection
- Database schema documented
- API endpoints documented
- Data flows documented in [[Architecture]]

---

## 🌍 International Considerations

### GDPR (EU)

If serving EU users:

**Compliance features:**
- ✅ Right to access (export)
- ✅ Right to deletion (delete account)
- ✅ Data portability (export formats)
- ✅ Minimal data collection
- ⚠️ Privacy policy needed
- ⚠️ Consent management needed
- ⚠️ Data processing agreements needed

**Recommendations:**
1. Add privacy policy
2. Add cookie consent banner
3. Document data processing
4. Review AI provider compliance
5. Consider EU hosting

### CCPA (California)

If serving California residents:

**Requirements:**
- Disclose data collection practices
- Allow opt-out of data sales (N/A - no sales)
- Provide data access and deletion
- Non-discrimination for privacy choices

---

## 🔍 Audit & Transparency

### Data Access Logging

**Enable audit logs:**

```python
# backend/config.py
AUDIT_LOGGING = True

# Logs to audit.log:
# - Login attempts
# - Data exports
# - Configuration changes
# - Integration authorizations
# - Failed authentication
```

### Data Retention

**Current retention:**
- Conversations: Indefinite (until manually deleted)
- Memories: Indefinite (until manually deleted)
- Logs: 90 days (default)
- Backups: 30 days (S3 lifecycle)

**Configurable retention:**

```python
# Future feature
RETENTION_POLICY = {
    'sessions': timedelta(days=365),
    'logs': timedelta(days=90),
    'memories': None  # Indefinite
}
```

---

## 🛡️ Privacy Best Practices

### For Users

**Do:**
- ✅ Change default password immediately
- ✅ Use strong, unique passwords
- ✅ Regularly review and delete old memories
- ✅ Export data periodically for backup
- ✅ Review connected integrations
- ✅ Use HTTPS in production
- ✅ Keep software updated

**Don't:**
- ❌ Share your account credentials
- ❌ Store highly sensitive data in memories
- ❌ Connect untrusted integrations
- ❌ Use default passwords in production
- ❌ Disable HTTPS

### For Administrators

**Do:**
- ✅ Implement HTTPS/TLS
- ✅ Enable backups
- ✅ Monitor access logs
- ✅ Upgrade password hashing
- ✅ Review security best practices
- ✅ Keep dependencies updated
- ✅ Document privacy policy

**Don't:**
- ❌ Store API keys in code
- ❌ Commit `.env` files
- ❌ Disable authentication
- ❌ Run as root user
- ❌ Ignore security updates

---

## 📞 Privacy Contact

For privacy concerns or questions:

- **GitHub Issues**: [Report privacy issues](https://github.com/dannxevans/theo/issues)
- **Email**: See README for contact information

**Response time:**
- Critical privacy issues: 24-48 hours
- General questions: 3-5 business days

---

## 📖 Related Documentation

- [[Security Best Practices]] - Security hardening
- [[Authentication]] - Auth system details
- [[Architecture]] - Data flows and storage
- [[Database Backups]] - Backup procedures

---

## 📝 Privacy Policy Template

For production deployment, consider adding:

```
Privacy Policy for THEO

Last Updated: [Date]

1. Information We Collect
   - Account information (username, password)
   - Conversation history
   - User-defined memories
   - Integration credentials (encrypted)

2. How We Use Information
   - To provide AI assistance
   - To maintain conversation context
   - To enable integrations
   - To improve service quality

3. Information Sharing
   - AI providers (OpenAI, Anthropic) for processing
   - Microsoft 365 (if connected) for integrations
   - No advertising or analytics services

4. Data Security
   - Encrypted connections (HTTPS)
   - Password hashing
   - Encrypted OAuth tokens
   - Regular security updates

5. Your Rights
   - Access your data
   - Export your data
   - Delete your data
   - Disconnect integrations

6. Data Retention
   - Conversations: Until deleted
   - Logs: 90 days
   - Backups: 30 days

7. Contact
   [Your contact information]
```

---

**Last Updated**: December 29, 2025

**Note**: This is a self-hosted application. As the host, you are responsible for compliance with applicable privacy laws and regulations. Consult legal counsel for production deployments.
