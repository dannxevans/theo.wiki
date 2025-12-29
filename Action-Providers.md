# Action Providers

Action providers enable THEO to interact with external services like Microsoft 365, Google Workspace, and other integrations.

---

## 🔌 Overview

Action providers allow THEO to:

- **Read and send emails** via Microsoft 365
- **Manage calendar events** (create, update, delete)
- **Access external APIs** for data and actions
- **Execute workflows** across multiple services

---

## 📋 Available Providers

### Microsoft 365

Full integration with Microsoft Graph API:

**Capabilities:**
- ✅ **Calendar**: Read, create, update, delete events
- ✅ **Email**: Read inbox, send emails, reply
- ✅ **OAuth 2.0**: Secure authentication with token refresh
- ⏳ **Teams**: Send messages (future)
- ⏳ **OneDrive**: File operations (future)

**Documentation**: [[Microsoft 365 Integration]]

### Google Workspace (Future)

Planned integration:

- Gmail operations
- Google Calendar
- Google Drive
- Google Meet scheduling

### Custom Providers

Build your own action providers:

- REST API integrations
- Database operations
- File system access
- Custom workflows

---

## ⚙️ Configuring Action Providers

### Microsoft 365 Setup

**1. Azure AD App Registration:**

See [[Microsoft 365 Integration]] for detailed setup.

**2. Add to THEO:**

Navigate to **Settings → Service Providers**:

```
Provider Type: Microsoft 365
Client ID: your-azure-app-id
Client Secret: your-azure-secret
Tenant ID: your-azure-tenant-id
```

**3. Authorize:**

Click **"Connect Microsoft 365"** and complete OAuth flow.

**4. Verify:**

Check connection status shows **"Connected ✓"**

---

## 🎯 Action Workflow

### Two-Step Confirmation

All external actions require user approval:

```
1. User: "Schedule a meeting tomorrow at 2pm"
2. THEO: Detects calendar intent
3. THEO: Creates confirmation request
4. User: Sees approval widget in chat
5. User: Clicks "Approve" or "Reject"
6. THEO: Executes action if approved
7. THEO: Returns result or cancellation
```

### Approval Widget

Confirmation requests show:

```
┌─────────────────────────────────────┐
│ Create Calendar Event               │
├─────────────────────────────────────┤
│ Subject: Team Meeting               │
│ Start: Dec 30, 2025 2:00 PM        │
│ End: Dec 30, 2025 3:00 PM          │
│ Location: Conference Room A         │
├─────────────────────────────────────┤
│ [Approve] [Reject]                  │
└─────────────────────────────────────┘
```

User can:
- **Approve**: Execute the action
- **Reject**: Cancel with optional reason
- **Ignore**: Expires after 5 minutes

### Action Types

**Calendar:**
- `calendar_create`: Create new event
- `calendar_update`: Modify existing event
- `calendar_delete`: Remove event

**Email:**
- `email_read`: Fetch inbox messages
- `email_send`: Send new email
- `email_reply`: Reply to message

---

## 🔒 Security & Permissions

### OAuth Scopes

Microsoft 365 required scopes:

```
Calendars.ReadWrite: Manage calendar events
Mail.ReadWrite: Read and send email
Mail.Send: Send email as user
User.Read: Basic profile information
```

### Permission Model

- **User consent**: Required on first connection
- **Token storage**: Encrypted in database
- **Auto-refresh**: Tokens refreshed automatically
- **Revocation**: User can disconnect anytime

### Data Access

Action providers can:
- ✅ Access data with user permission
- ✅ Perform actions on user's behalf
- ❌ Access data without OAuth consent
- ❌ Perform actions without confirmation

---

## 📊 Monitoring Actions

### Action History

View past actions at **Settings → Service Providers → Action History**:

```
Dec 29, 2025 3:45 PM
calendar_create → Success
Created "Team Standup" event

Dec 29, 2025 2:15 PM
email_send → Success
Sent email to john@example.com
```

### Failed Actions

Failed actions show:

```
Dec 29, 2025 1:30 PM
calendar_create → Failed
Error: Event conflicts with existing meeting
```

Retry or cancel failed actions.

---

## 🔧 Advanced Configuration

### Custom Action Handlers

Create custom providers (developers):

```python
# backend/actions/custom_provider.py
from actions.base import ActionProvider

class CustomProvider(ActionProvider):
    def execute_action(self, action_type, parameters):
        if action_type == "custom_action":
            return self.handle_custom_action(parameters)

    def handle_custom_action(self, params):
        # Your custom logic
        return {"success": True, "result": "..."}
```

Register in action registry:

```python
# backend/actions/action_registry.py
from actions.custom_provider import CustomProvider

registry.register("custom", CustomProvider)
```

### Webhook Integration (Future)

Receive events from external services:

```
POST /api/webhooks/m365/calendar
→ THEO notifies user of meeting changes
```

---

## 🐛 Troubleshooting

### OAuth Connection Failed

**Symptom**: "Failed to connect Microsoft 365"

**Solutions:**
1. Verify Azure app credentials correct
2. Check redirect URI matches exactly
3. Ensure required scopes configured
4. Try disconnecting and reconnecting
5. Check Azure app is not disabled

### Token Expired

**Symptom**: Actions fail with "Unauthorized"

**Solutions:**
1. Token should auto-refresh (check logs)
2. Manually disconnect and reconnect
3. Verify refresh token not revoked
4. Check token expiration in database

### Action Always Rejected

**Symptom**: Confirmations immediately rejected

**Solutions:**
1. Check confirmation expiration (5 min default)
2. Verify no JavaScript errors in console
3. Test with fresh session
4. Check action parameters valid

### Calendar Event Not Created

**Symptom**: Approval succeeds but event missing

**Solutions:**
1. Check M365 permissions include Calendars.ReadWrite
2. Verify calendar exists in account
3. Check for conflicting events
4. Review action logs for errors
5. Test in M365 web interface

---

## 📖 Related Documentation

- [[Microsoft 365 Integration]] - Detailed M365 setup
- [[Configuration]] - Service provider configuration
- [[Architecture]] - Action system architecture
- [[API Reference]] - Action and confirmation endpoints

---

## 🔗 Code References

**Backend:**
- `backend/actions/base.py` - Abstract action provider
- `backend/actions/m365_provider.py` - M365 implementation
- `backend/actions/action_registry.py` - Provider registry
- `backend/core/actions/` - Action handler modules
- `backend/routes/confirmation_routes.py` - Confirmation API

**Frontend:**
- `frontend/src/components/ConfirmationWidget.svelte`

---

**Last Updated**: December 29, 2025
