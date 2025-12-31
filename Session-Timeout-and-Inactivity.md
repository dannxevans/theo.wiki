# Session Timeout and Inactivity Tracking

**Related Issue:** #116
**Date Implemented:** 2025-12-31
**Status:** ✅ Completed

## Overview

This feature enforces session timeout based on inactivity, preventing user sessions from persisting indefinitely without reauthentication. Users are automatically logged out after a configurable period of inactivity.

## Problem Statement

Previously:
- User sessions persisted forever once created
- No automatic logout after extended periods of inactivity
- Security risk: unattended sessions could be accessed
- No per-user customization of session timeout duration

## Solution

### Database Schema Changes

#### 1. Add `last_activity_at` to Auth Sessions

```sql
ALTER TABLE auth_sessions ADD COLUMN last_activity_at DATETIME;
```

This tracks when the session was last used, enabling inactivity detection.

#### 2. Add Unique Constraint to Preferences

```sql
CREATE TABLE preferences_new (
    user_id TEXT NOT NULL,
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, key)
);
```

Ensures each user can only have one value per preference key (prevents duplicate session_timeout settings).

### Configuration

#### Default Values

**File:** `backend/config.py`

```python
class Config:
    # Session timeout configuration
    SESSION_EXPIRY_DAYS = int(os.getenv("SESSION_EXPIRY_DAYS", "7"))  # Absolute expiry (default: 7 days)
    DEFAULT_SESSION_INACTIVITY_HOURS = int(os.getenv("DEFAULT_SESSION_INACTIVITY_HOURS", "8"))  # Default inactivity timeout
```

#### Per-User Preferences

Users can customize their session timeout via the UI:
- **Settings → Account → THEO Account**
- Default: 8 hours
- Stored in `preferences` table as `session_timeout`

### Implementation

#### Session Creation

When a session is created, `last_activity_at` is initialized:

```python
def create_auth_session(self, user_id):
    """Create a new auth session."""
    session_id = secrets.token_urlsafe(32)
    now = datetime.utcnow()

    conn.execute(
        insert(self.auth_sessions).values(
            id=session_id,
            user_id=user_id,
            created_at=now,
            last_activity_at=now  # Initialize activity timestamp
        )
    )

    return session_id
```

#### Session Activity Tracking

Each API request updates the session activity:

```python
def update_session_activity(self, session_id):
    """Update last activity timestamp for a session."""
    with self._get_connection() as conn:
        conn.execute(
            update(self.auth_sessions)
            .where(self.auth_sessions.c.id == session_id)
            .values(last_activity_at=datetime.utcnow())
        )
```

#### Inactivity Timeout Check

**File:** `backend/routes/auth_routes.py`

```python
@auth_bp.route("/verify", methods=["GET"])
def verify_session():
    token = request.headers.get('Authorization', '').replace('Bearer ', '')
    session = memory.get_auth_session(token)

    if not session:
        return jsonify({"valid": False})

    # Check absolute expiry (7 days by default)
    created_at = datetime.fromisoformat(session["created_at"])
    now = datetime.utcnow()
    absolute_expiry = timedelta(days=Config.SESSION_EXPIRY_DAYS)

    if (now - created_at) > absolute_expiry:
        memory.delete_auth_session(token)
        return jsonify({"valid": False, "reason": "session_expired"})

    # Check inactivity timeout (user-configurable, default 8 hours)
    user_id = session["user_id"]
    timeout_hours_str = memory.get_user_preference(user_id, "session_timeout", str(Config.DEFAULT_SESSION_INACTIVITY_HOURS))
    timeout_hours = int(timeout_hours_str)

    last_activity = session.get("last_activity_at") or session.get("created_at")
    inactivity_threshold = timedelta(hours=timeout_hours)

    if last_activity and (now - datetime.fromisoformat(last_activity)) > inactivity_threshold:
        memory.delete_auth_session(token)
        return jsonify({"valid": False, "reason": "inactivity_timeout"})

    # Update last activity timestamp
    memory.update_session_activity(token)

    return jsonify({
        "valid": True,
        "user_id": session["user_id"],
        "username": session.get("username")
    })
```

## User Interface

### Account Settings

Users can configure session timeout:

1. Navigate to **Settings → Account → THEO Account**
2. Find **Session Timeout** setting
3. Set desired timeout (in hours)
4. Preference is saved to database and takes effect immediately

**Default Value:** 8 hours

### Logout Behavior

When a session expires due to inactivity:
- User is automatically redirected to login page
- Session is deleted from database
- Clear error message: "Session expired due to inactivity"

## API Changes

### `GET /api/auth/verify`

Updated response includes timeout reason:

```json
{
  "valid": false,
  "reason": "inactivity_timeout"
}
```

Possible reasons:
- `session_expired` - Absolute expiry exceeded (7 days)
- `inactivity_timeout` - No activity for configured period

### `POST /api/settings/preference/:key`

Set session timeout preference:

```bash
curl -X POST http://localhost:1066/api/settings/preference/session_timeout \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"value": "12"}'
```

### `GET /api/settings/preference/:key`

Get session timeout preference:

```bash
curl http://localhost:1066/api/settings/preference/session_timeout \
  -H "Authorization: Bearer <token>"

# Response
{
  "value": "12"
}
```

## Security Improvements

### Before
- ❌ Sessions never expired
- ❌ Unattended devices could access user data indefinitely
- ❌ No way to enforce security policy

### After
- ✅ Automatic logout after inactivity
- ✅ User-configurable timeout duration
- ✅ Activity tracking on every request
- ✅ Absolute expiry (7 days maximum)
- ✅ Session cleanup on timeout

## Migration

### Migration Script

**File:** `backend/migrations/007_configurable_intents_and_session_timeout.py`

The migration:
1. Adds `last_activity_at` column to `auth_sessions`
2. Initializes `last_activity_at` to `created_at` for existing sessions
3. Adds unique constraint to `preferences` table

### Running Migration

```bash
cd backend
python3 migrations/007_configurable_intents_and_session_timeout.py
```

Or use the migration runner:

```bash
python3 migrations/run_migrations.py
```

## Environment Variables

Configure default timeouts via environment:

```bash
# Absolute session expiry (days)
export SESSION_EXPIRY_DAYS=7

# Default inactivity timeout (hours)
export DEFAULT_SESSION_INACTIVITY_HOURS=8
```

## Testing

Comprehensive tests added in:
- `tests/memory/test_session_timeout.py` - Session timeout and activity tracking

### Test Coverage

1. **Session Creation:** Verify `last_activity_at` is initialized
2. **Activity Updates:** Test `update_session_activity()` method
3. **Inactivity Detection:** Verify sessions expire after timeout
4. **User Preferences:** Test per-user session timeout settings
5. **Unique Constraint:** Ensure no duplicate preferences

Run tests:

```bash
cd backend
pytest tests/memory/test_session_timeout.py -v
```

## Use Cases

### Example 1: Shared Computer

User works on a shared computer:
- Sets session timeout to 1 hour
- Steps away from desk
- Session automatically expires after 1 hour
- Next person cannot access their account

### Example 2: Personal Device

User on personal device:
- Sets session timeout to 24 hours
- Can work throughout the day without re-authentication
- Still protected by absolute 7-day expiry

### Example 3: High-Security Environment

Organization enforces strict security:
- Set `DEFAULT_SESSION_INACTIVITY_HOURS=1` (1 hour)
- All users default to 1-hour timeout
- Users can extend up to 24 hours if needed

## Frontend Implementation

### Activity Tracking

Frontend updates session activity on:
- Page load
- Settings changes
- Message sending
- Any authenticated API request

### Auth Header

**File:** `frontend/src/lib/api.js`

```javascript
function getAuthHeaders() {
  const token = getAuthToken();
  return token ? { "Authorization": `Bearer ${token}` } : {};
}

// All API calls include auth headers
export async function getIntents() {
  const response = await fetch(`${API_BASE}/api/intents`, {
    headers: getAuthHeaders()
  });
  return response.json();
}
```

### Logout on Inactivity

Frontend checks `/api/auth/verify` periodically:

```javascript
async function verifySession() {
  const response = await fetch(`${API_BASE}/api/auth/verify`, {
    headers: getAuthHeaders()
  });

  const data = await response.json();

  if (!data.valid) {
    if (data.reason === 'inactivity_timeout') {
      alert('Session expired due to inactivity. Please log in again.');
    }
    logout();
  }
}
```

## Performance Considerations

### Activity Update Frequency

- Updates occur on every authenticated request
- Database write per request is minimal overhead
- SQLite handles concurrent updates efficiently

### Cleanup

Old sessions are cleaned up when:
1. User explicitly logs out
2. Session fails verification (deleted immediately)
3. Can add periodic cleanup job if needed

## Related Documentation

- [Authentication](Authentication.md)
- [Security Best Practices](Security-Best-Practices.md)
- [Configuration](Configuration.md)
- [Memory System](Memory-System.md)

## Future Enhancements

- Periodic cleanup job for expired sessions
- Session activity analytics
- IP-based session validation
- Device fingerprinting
- "Remember me" option for extended sessions
- Admin dashboard for session monitoring
