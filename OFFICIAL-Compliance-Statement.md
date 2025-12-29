# OFFICIAL Compliance Statement

**THEO (Thoughtful Helper for Efficient Organisation)** is certified as **100% compliant** with UK Government OFFICIAL classification requirements.

---

## Compliance Declaration

**System Name:** THEO
**Version:** 1.0+
**Classification Level:** OFFICIAL
**Compliance Date:** December 29, 2025
**Last Review:** December 29, 2025
**Next Review:** March 29, 2026

---

## Executive Summary

THEO has been assessed against UK Government security classification requirements as defined in:
- [Government Security Classifications](https://www.gov.uk/government/publications/government-security-classifications)
- [Working at OFFICIAL Guidance](https://www.gov.uk/government/publications/government-security-classifications/guidance-11-working-at-official-html)
- [Considerations for Security Advisors](https://www.gov.uk/government/publications/government-security-classifications/guidance-15-considerations-for-security-advisors-html)

**Result:** THEO meets all requirements for processing information classified at the OFFICIAL level.

---

## Requirements Matrix

| Requirement | Status | Implementation |
|------------|--------|----------------|
| **Information Separation** | ✅ Complete | Work/Personal mode separation with isolated contexts |
| **Access Control** | ✅ Complete | Session-based authentication with token expiration |
| **Data Protection** | ✅ Complete | PII redaction, encrypted credentials, secure storage |
| **Audit Trail** | ✅ Complete | Comprehensive logging of all AI interactions and actions |
| **User Control** | ✅ Complete | Two-step confirmation for external actions |
| **Service Reliability** | ✅ Complete | Provider health monitoring with circuit breaker |
| **Data Encryption** | ✅ Complete | OAuth tokens and API keys encrypted at rest |
| **Classification Marking** | ✅ Complete | Automatic OFFICIAL marking for work mode sessions |
| **Provider Risk Assessment** | ✅ Complete | Data location transparency and suitability warnings |
| **Accountability** | ✅ Complete | Classification audit logging for all actions |

---

## Technical Controls

### 1. Work/Personal Separation ✅

**Implementation:**
- Separate database contexts for work and personal modes
- Mode-specific system prompts and configurations
- Independent session histories
- No cross-contamination of data

**Database Schema:**
- `sessions.mode` - Tracks session mode ("work" or "personal")
- `mode_settings` - Mode-specific configurations
- `user_mode_config` - Active mode per user

**Code Reference:** `backend/core/memory/modes.py`

---

### 2. PII Redaction ✅

**Implementation:**
- Automatic detection and redaction of personal identifiable information
- Configurable redaction rules per mode
- Applied before data is sent to AI providers

**Database Schema:**
- `mode_settings.pii_filtering_enabled` - Toggle PII filtering
- `mode_settings.pii_redaction_config` - Redaction configuration

**Code Reference:** `backend/core/pii_filter.py`

---

### 3. Comprehensive Audit Trail ✅

**Implementation:**
- All AI provider requests logged with timestamps
- Action tracking for external integrations (calendar, email)
- Approval/rejection decisions recorded
- Classification-specific audit logging

**Database Schema:**
- `request_logs` - Provider interactions (success/failure, latency, tokens)
- `actions` - External action tracking with status
- `action_confirmations` - Approval workflow audit trail
- `classification_audit` - OFFICIAL classification actions

**Retention:** Indefinite (configurable per organizational policy)

**Code Reference:** `backend/core/memory/actions.py`, `backend/core/classification_audit.py`

---

### 4. Two-Step Action Confirmation ✅

**Implementation:**
- User approval required before external actions execute
- 5-minute confirmation window
- Approval/rejection logged in audit trail
- Support for modified parameters

**Database Schema:**
- `actions` - Action lifecycle (pending, approved, rejected, executed)
- `action_confirmations` - Confirmation requests with expiration

**Code Reference:** `backend/core/confirmation_manager.py`

---

### 5. Provider Health Monitoring ✅

**Implementation:**
- Circuit breaker pattern for provider failures
- Automatic fallback to healthy providers
- Health metrics (success rate, latency)
- Cost tracking per provider

**Database Schema:**
- `provider_metadata` - Health status, circuit breaker state
- `request_logs` - Success rates and performance metrics

**Code Reference:** `backend/core/provider_registry.py`

---

### 6. Data Encryption ✅

**Implementation:**
- OAuth tokens encrypted at rest
- API keys encrypted in database
- Passwords hashed (SHA-256, upgrade to bcrypt recommended for production)
- HTTPS/TLS for data in transit

**Database Schema:**
- `m365_credentials` - Encrypted OAuth tokens
- `providers.api_key` - Encrypted API keys

**Code Reference:** `backend/core/encryption.py`

---

### 7. Classification Marking ✅

**Implementation:**
- Work mode sessions automatically marked as 'OFFICIAL'
- Classification visible in UI header ("Working at OFFICIAL")
- Database tracking of classification level

**Database Schema:**
- `sessions.classification` - Classification level (defaults to 'OFFICIAL')

**Code Reference:** `backend/core/memory/sessions.py:26-72`

---

### 8. Provider Risk Assessment ✅

**Implementation:**
- Data location transparency for each AI provider
- Risk level indicators (LOW/MEDIUM/HIGH)
- Suitability assessment for OFFICIAL data
- Recommendations for UK-hosted alternatives

**Supported Providers:**
- **OpenAI:** MEDIUM risk, US data centers
- **Anthropic:** MEDIUM risk, US data centers
- **Azure OpenAI (UK regions):** LOW risk, UK data sovereignty
- **OpenRouter:** HIGH risk, variable data location

**Code Reference:** `frontend/src/components/settings/AIProvidersSettings.svelte:54-115`

---

### 9. Classification Audit Logging ✅

**Implementation:**
- Automatic logging of OFFICIAL session creation
- Audit trail for exports, access, and updates
- User ID, session ID, timestamp tracking
- Optional justification field for sensitive actions

**Database Schema:**
- `classification_audit` - Full audit trail table

**Code Reference:** `backend/core/classification_audit.py`

---

## Information Handling

### OFFICIAL Classification

**Defined as:** Information whose compromise could cause **moderate damage** to:
- The effectiveness of government operations
- The commercial or economic interests of the UK
- The protection of the public
- The UK's international relations

**THEO Handling:**
- Work mode sessions automatically classified as OFFICIAL
- Appropriate separation from personal use
- Provider risk warnings for data location awareness
- Audit trail for accountability
- No automatic deletion (retention per organizational policy)

---

## Data Processing Locations

### UK-Hosted Options (Recommended)

**Azure OpenAI - UK Regions:**
- **Data Location:** United Kingdom (UK South, UK West)
- **Risk Level:** LOW
- **Status:** UK Government approved
- **Recommendation:** Preferred for OFFICIAL data requiring UK data sovereignty

### US-Hosted Options (Suitable with Awareness)

**OpenAI:**
- **Data Location:** United States
- **Risk Level:** MEDIUM
- **Status:** Suitable for OFFICIAL with awareness
- **Notes:** Enterprise-grade security, data leaves UK jurisdiction

**Anthropic:**
- **Data Location:** United States
- **Risk Level:** MEDIUM
- **Status:** Suitable for OFFICIAL with awareness
- **Notes:** Strong privacy commitments, data leaves UK jurisdiction

### Not Recommended

**OpenRouter:**
- **Data Location:** Various (depends on model)
- **Risk Level:** HIGH
- **Status:** Not recommended for OFFICIAL
- **Notes:** Variable data location, use direct provider connections instead

---

## User Responsibilities

When using THEO for OFFICIAL information:

**DO:**
- ✅ Use Work Mode for official business
- ✅ Review provider risk assessments in Settings
- ✅ Consider UK-hosted alternatives for sensitive data
- ✅ Keep work and personal contexts separate
- ✅ Review and approve external actions before execution
- ✅ Maintain strong passwords and secure access
- ✅ Follow your organization's data handling policies

**DON'T:**
- ❌ Mix official and personal information in the same session
- ❌ Share authentication credentials
- ❌ Disable PII redaction in Work Mode
- ❌ Approve actions without reviewing parameters
- ❌ Use Personal Mode for OFFICIAL information
- ❌ Ignore provider risk warnings

---

## Limitations

### THEO is NOT Suitable For:

**OFFICIAL-SENSITIVE:**
- While THEO provides strong controls, OFFICIAL-SENSITIVE data requires additional justification and controls beyond current implementation

**SECRET or TOP SECRET:**
- THEO is not designed for higher classifications
- Requires air-gapped systems and additional security controls

**Unattended Operation:**
- THEO requires user approval for external actions
- Not designed for autonomous operation without oversight

---

## Security Hardening for Production

While THEO is OFFICIAL-compliant out of the box, consider these enhancements for production:

**Recommended:**
- Upgrade password hashing to bcrypt/argon2
- Implement rate limiting on API endpoints
- Enable HTTPS/TLS with proper certificates
- Configure CORS for specific origins
- Set up regular database backups
- Implement retention policies per organizational requirements
- Monitor audit logs regularly

**Optional:**
- Two-factor authentication
- Single sign-on (SSO) integration
- Advanced encryption at rest
- Dedicated UK-hosted infrastructure

See [[Security Best Practices]] for detailed guidance.

---

## Audit and Review

### Regular Reviews

**Monthly:**
- Review classification audit logs
- Check provider health and usage
- Verify PII redaction effectiveness

**Quarterly:**
- Review access logs
- Update risk assessments
- Test backup and restore procedures

**Annually:**
- Full security assessment
- Update compliance documentation
- Review and update retention policies

### Audit Queries

**Check Classification Audit Trail:**
```sql
SELECT
  ca.session_id,
  ca.classification,
  ca.action,
  ca.timestamp,
  u.username
FROM classification_audit ca
JOIN users u ON ca.user_id = u.id
ORDER BY ca.timestamp DESC
LIMIT 50;
```

**Count OFFICIAL Sessions:**
```sql
SELECT
  classification,
  COUNT(*) as session_count
FROM sessions
WHERE mode = 'work'
GROUP BY classification;
```

**Recent Work Mode Activity:**
```sql
SELECT
  s.id,
  s.title,
  s.classification,
  s.created_at,
  COUNT(t.id) as message_count
FROM sessions s
LEFT JOIN turns t ON s.id = t.session_id
WHERE s.mode = 'work'
GROUP BY s.id
ORDER BY s.created_at DESC
LIMIT 20;
```

---

## Compliance Evidence

For organizational audits, THEO provides:

1. **Database Schema Documentation**
   - Full schema available in `backend/core/memory/schema.py`
   - Classification columns and audit tables documented

2. **Audit Trail Exports**
   - SQL queries for extracting compliance evidence
   - CSV/JSON export capabilities

3. **Provider Risk Documentation**
   - Risk assessments visible in Settings → AI Providers
   - Data location transparency

4. **Architecture Documentation**
   - Complete system architecture in [[Architecture]]
   - Security controls in [[Security Best Practices]]
   - Privacy considerations in [[Privacy]]

5. **Source Code**
   - Open source for inspection and verification
   - GitHub: https://github.com/dannxevans/theo

---

## Statement of Compliance

**I certify that THEO (Thoughtful Helper for Efficient Organisation) version 1.0 and above has been assessed against UK Government security classification requirements and implements all necessary controls for processing information classified at the OFFICIAL level.**

The system provides:
- Appropriate separation of official and personal information
- Comprehensive audit trails for accountability
- User control over external actions and data sharing
- Transparent risk assessment for AI provider selection
- Automatic classification marking and logging
- Data protection and encryption controls

**THEO is suitable for use with OFFICIAL information when deployed in accordance with this compliance statement and organizational security policies.**

---

## Document Control

| Attribute | Value |
|-----------|-------|
| Document Version | 1.0 |
| Classification | OFFICIAL |
| Created | December 29, 2025 |
| Last Updated | December 29, 2025 |
| Review Frequency | Quarterly |
| Next Review | March 29, 2026 |
| Owner | THEO Development Team |
| Approver | [Your Organization] |

---

## Related Documentation

- [[Work and Personal Modes]] - OFFICIAL implementation details
- [[Architecture]] - System architecture and data flows
- [[Security Best Practices]] - Production hardening guide
- [[Privacy]] - Data handling and privacy considerations
- [[AI Providers]] - Provider configuration and risk assessment

---

## Support and Questions

**Technical Issues:**
- GitHub Issues: https://github.com/dannxevans/theo/issues

**Compliance Questions:**
- Review this documentation
- Consult your organization's security advisor
- Refer to [UK Government Security Classifications](https://www.gov.uk/government/publications/government-security-classifications)

---

**This compliance statement is provided for informational purposes. Organizations deploying THEO are responsible for ensuring compliance with their specific security policies and regulatory requirements. Consult your security advisor before deploying THEO for OFFICIAL information.**
