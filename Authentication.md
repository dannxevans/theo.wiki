# THEO Authentication System

## Overview

THEO includes a comprehensive authentication system designed for both interactive web use and programmatic API access. The system supports session-based authentication for the web UI and API key authentication for integrations like Siri Shortcuts, automation tools, and external applications.

## Features

- **Login/Logout**: Secure session-based authentication for web UI
- **API Key Authentication**: Generate and manage API keys for programmatic access (*Issue #239*)
- **Password Management**: Change password functionality in Settings
- **Default Admin Account**: Pre-configured `admin` user for first-time setup
- **Password Reset**: Command-line utility for recovering lost passwords
- **Configurable Session Timeout**: User-configurable session duration (default 7 days)
- **Automatic Inactivity Logout**: Sessions expire after configured timeout period (*Issue #116*)
- **Secure Password Hashing**: bcrypt for passwords, API keys with SHA-256
- **Dual Authentication**: Supports both session tokens and API keys on all protected endpoints
- **One-Time Key Display**: API keys shown only once for security

## Authentication Methods

THEO supports two authentication methods that work across all protected endpoints:

### 1. Session Token Authentication (Web UI)

Used by the web interface for interactive sessions.

**Format**: `Authorization: Bearer <session_token>`

**Characteristics**:
- Issued on login via `/api/auth/login`
- Expires after configured timeout (default 7 days)
- Tracks inactivity and expires after period of no use
- Invalidated on logout
- Tied to user account

### 2. API Key Authentication (Programmatic Access)

Used for Siri Shortcuts, automation, and external integrations.

**Format**: `Authorization: Bearer theo_<64_hex_characters>`

**Characteristics**:
- Generated in Settings → Account → API Keys
- Never expires (until manually revoked)
- Not tied to session timeout
- Format: `theo_` prefix + 64 hexadecimal characters
- Displayed only once upon creation
- Stored as bcrypt hash in database

**Example API Key**:
```
theo_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
```

## Using API Keys

### Siri Shortcuts Integration

1. **Create an API key** in Settings → Account → API Keys
2. **Save the key** immediately (displayed only once)
3. **Configure your Siri Shortcut**:
   - URL: `https://your-theo-instance.com/api/stream/your-session-id?text=<your message>`
   - Method: GET
   - Headers:
     - `Authorization`: `Bearer theo_your_api_key_here`

Example Siri Shortcut request:
```
GET /api/stream/default?text=What's%20the%20weather%20today?
Authorization: Bearer theo_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
```

### curl Example

```bash
# Using API Key
curl -H "Authorization: Bearer theo_a1b2c3d4..." \
  https://your-theo-instance.com/api/chat \
  -d '{"session_id": "default", "text": "Hello THEO"}'
```

### Python Example

```python
import requests

API_KEY = "theo_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2"
headers = {"Authorization": f"Bearer {API_KEY}"}

response = requests.post(
    "https://your-theo-instance.com/api/chat",
    headers=headers,
    json={"session_id": "default", "text": "What's the weather today?"}
)
```

## API Endpoints

### API Key Management

#### POST /api/api-keys
Create a new API key.

**Request**:
```json
{
  "name": "Siri Shortcuts"
}
```

**Response** (200 OK):
```json
{
  "key": "theo_a1b2c3d4...",
  "name": "Siri Shortcuts",
  "created_at": "2024-01-03T14:23:45Z"
}
```

⚠️ **Security Note**: The `key` field is displayed only once. Save it securely.

---

#### GET /api/api-keys
List all API keys for the authenticated user.

**Response** (200 OK):
```json
{
  "keys": [
    {
      "id": 1,
      "name": "Siri Shortcuts",
      "created_at": "2024-01-03T14:23:45Z",
      "last_used_at": "2024-01-03T15:30:12Z"
    }
  ]
}
```

---

#### DELETE /api/api-keys/:id
Revoke an API key.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "API key revoked successfully"
}
```

---

For session authentication endpoints (login, logout, verify, change-password), see previous Authentication.md documentation.

## Security

### Password Security

Passwords are hashed using **bcrypt** with automatic salt generation.

### API Key Security

API keys are:
1. **Generated** using `secrets.token_hex(32)` (cryptographically secure)
2. **Prefixed** with `theo_` for easy identification
3. **Hashed** using bcrypt before storage
4. **Displayed once** upon creation
5. **Verified** using constant-time comparison

**Key Format**: `theo_` + 64 hexadecimal characters

**Storage**: Only bcrypt hash stored in database, never the raw key

## Troubleshooting

### API Key not working

- Verify key format starts with `theo_`
- Check key hasn't been revoked
- Ensure correct Authorization header format
- Check backend logs for authentication errors

### Can't create API keys

- Must be logged in with session token (not API key)
- API key creation requires active web session

## Code References

### Backend

- **Authentication module**: `backend/auth/password.py`
- **API key routes**: `backend/routes/api_key_routes.py`
- **Auth routes**: `backend/routes/auth_routes.py`

### Frontend

- **Account settings**: `frontend/src/components/Settings.svelte` (Account tab)
- **API functions**: `frontend/src/lib/api.js`
