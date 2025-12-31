# December 31, 2025 Feature Release

**Release Date:** 2025-12-31
**Version:** v1.5.0
**Status:** ✅ Deployed

## Overview

This release introduces significant improvements to THEO's configurability, security, and user experience. The major themes are making action intents configurable, implementing session timeout security, and improving UI consistency.

## Issues Implemented

| Issue | Title | Status |
|-------|-------|--------|
| [#115](https://github.com/dannxevans/theo/issues/115) | Make hardcoded ACTION_INTENTS configurable | ✅ Complete |
| [#116](https://github.com/dannxevans/theo/issues/116) | User session persists without reauthentication after extended inactivity | ✅ Complete |
| [#117](https://github.com/dannxevans/theo/issues/117) | Configurable system-level LLM provider for lightweight tasks | ✅ Complete |
| [#118](https://github.com/dannxevans/theo/issues/118) | Voice Settings Page UI Inconsistency | ✅ Complete |

## Feature Highlights

### 🎯 Configurable Action Intents (#115, #117)

**What:** Action intents are now fully configurable through the database and UI.

**Key Changes:**
- Added `is_action` column to `intents` table
- Dynamic action intent routing based on database
- UI for managing action intents (edit keywords, priority, enable/disable)
- System intent for lightweight LLM tasks (#117)

**Benefits:**
- Customize action detection keywords without code changes
- Route lightweight tasks to cost-effective LLM providers
- Enable/disable specific actions per user
- Add custom action intents for future integrations

**Documentation:** [Configurable Action Intents](Configurable-Action-Intents.md)

---

### 🔒 Session Timeout and Inactivity Tracking (#116)

**What:** Automatic session expiration after configurable period of inactivity.

**Key Changes:**
- Added `last_activity_at` column to `auth_sessions` table
- Activity tracking on every authenticated request
- User-configurable timeout duration (default: 8 hours)
- Unique constraint on preferences table

**Benefits:**
- Enhanced security (auto-logout on unattended devices)
- Compliance with security best practices
- User control over session duration
- Activity-based session management

**Documentation:** [Session Timeout and Inactivity](Session-Timeout-and-Inactivity.md)

---

### 🎨 Voice Settings UI Improvements (#118)

**What:** Standardized Voice Settings page to match overall UI design.

**Key Changes:**
- Centered layout (`.tab-panel`)
- Dropdown for voice selection (replaced radio buttons)
- SVG icons (replaced emoji)
- Consistent form controls

**Benefits:**
- Improved usability and visual consistency
- Better mobile experience
- Professional appearance
- Easier voice selection

**Documentation:** [Voice Settings UI Improvements](Voice-Settings-UI-Improvements.md)

---

## Database Changes

### Schema Additions

1. **`intents.is_action`** (Boolean, default: False)
   - Distinguishes action intents from routing intents

2. **`auth_sessions.last_activity_at`** (DateTime)
   - Tracks session activity for timeout detection

3. **`preferences` unique constraint** (user_id, key)
   - Prevents duplicate preference entries

### Migration

**File:** `backend/migrations/007_configurable_intents_and_session_timeout.py`

**Includes:**
- Schema changes
- Default action intent seeding
- Data initialization

**Run migration:**
```bash
python3 backend/migrations/007_configurable_intents_and_session_timeout.py
```

---

## API Changes

### New Endpoints

#### Intents API
- `GET /api/intents` - Now includes `is_action` field
- `POST /api/intents` - Accepts `is_action` field
- `PUT /api/intents/<id>` - Can update `is_action`

#### Preferences API
- `GET /api/settings/preference/:key` - Get user preference
- `POST /api/settings/preference/:key` - Set user preference

### Modified Endpoints

#### Auth API
- `GET /api/auth/verify` - Now returns timeout reason:
  ```json
  {
    "valid": false,
    "reason": "inactivity_timeout"
  }
  ```

---

## Frontend Changes

### New UI Sections

#### Intents Settings Page
- **LLM Routing Intents** section
  - Create, edit, delete, enable/disable
  - Visible in Routing settings

- **Action Intents** section
  - Edit keywords and priority only
  - No delete option (system-defined)
  - Not shown in Routing settings

#### Routing Settings Page
- **System Intent** visible for provider selection
- Action intents filtered out (predefined routing)

### Updated Components

- `frontend/src/components/settings/IntentsSettings.svelte`
- `frontend/src/components/settings/RoutingSettings.svelte`
- `frontend/src/components/settings/VoiceSettings.svelte`
- `frontend/src/components/settings/AccountSettings.svelte`

### API Client Updates

**File:** `frontend/src/lib/api.js`

Added authentication headers to:
- `getIntents()`
- `getIntent(intentId)`
- `createIntent(intent)`
- `updateIntent(intentId, updates)`
- `deleteIntent(intentId)`
- `getRoutingRules()`
- `setRoutingRule(intent, providerId)`
- `deleteRoutingRule(intent)`

---

## Backend Changes

### Core Router

**File:** `backend/core/router.py`

- `provider_supports_intent()` - Now queries database for action intents
- `select_provider()` - Accepts `user_id` parameter
- Dynamic action intent routing

### Memory Store

**File:** `backend/core/memory/intents.py`

New methods:
- `get_action_intents(user_id)` - Retrieve enabled action intents
- Updated `seed_default_intents()` - Seeds action intents with `is_action=True`

**File:** `backend/core/memory/users.py`

New methods:
- `update_session_activity(session_id)` - Update last activity timestamp

**File:** `backend/core/memory/store.py`

New methods:
- `get_user_preference(user_id, key, default)` - Get preference with fallback
- `set_user_preference(user_id, key, value)` - Upsert preference

### Route Authentication

**File:** `backend/app.py`

Added `@app.before_request` handler:
```python
def set_user_id():
    """Extract user_id from auth token and set in Flask g object."""
    # Sets g.user_id for all authenticated requests
```

Updated routes:
- `backend/routes/intent_routes.py` - Use `g.user_id`
- `backend/routes/routing_routes.py` - Use `g.user_id`
- `backend/routes/auth_routes.py` - Session timeout logic

---

## Configuration

### Environment Variables

New configuration options:

```bash
# Session timeout (absolute expiry in days)
SESSION_EXPIRY_DAYS=7

# Default inactivity timeout (hours)
DEFAULT_SESSION_INACTIVITY_HOURS=8
```

### User Preferences

Users can now configure:
- **Session Timeout** (Settings → Account → THEO Account)
  - Default: 8 hours
  - Stored in database per user

---

## Testing

### New Test Files

1. **`tests/memory/test_intents_is_action.py`**
   - Intent CRUD with `is_action` field
   - `get_action_intents()` method
   - User isolation

2. **`tests/memory/test_session_timeout.py`**
   - Session activity tracking
   - Timeout detection
   - User preferences

3. **`tests/core/test_action_intent_routing.py`**
   - Action intent routing logic
   - Provider selection
   - Dynamic intent retrieval

4. **`tests/routes/test_intent_routes_auth.py`**
   - Intent API with authentication
   - User isolation

5. **`tests/routes/test_routing_routes_auth.py`**
   - Routing API with authentication
   - Preference management

### Running Tests

```bash
cd backend

# Run all new tests
pytest tests/memory/test_intents_is_action.py
pytest tests/memory/test_session_timeout.py
pytest tests/core/test_action_intent_routing.py
pytest tests/routes/test_intent_routes_auth.py
pytest tests/routes/test_routing_routes_auth.py

# Or run all tests
pytest tests/ -v
```

---

## Deployment

### AWS Deployment

1. **Push migration script:**
   ```bash
   git add backend/migrations/007_configurable_intents_and_session_timeout.py
   git commit -m "Add migration for configurable intents and session timeout"
   git push
   ```

2. **Deploy to AWS:**
   - ECS will automatically pull latest image
   - Run migration via ECS task or exec into container

3. **Run migration:**
   ```bash
   # Option 1: Via ECS Exec
   aws ecs execute-command --cluster theo-cluster \
     --task <task-id> \
     --container backend \
     --command "python3 backend/migrations/007_configurable_intents_and_session_timeout.py" \
     --interactive

   # Option 2: Via SSH to EC2 instance
   docker exec theo-backend python3 backend/migrations/007_configurable_intents_and_session_timeout.py
   ```

### Docker Deployment

```bash
# Rebuild and restart
docker-compose down
docker-compose build
docker-compose up -d

# Run migration
docker exec theo-backend python3 backend/migrations/007_configurable_intents_and_session_timeout.py
```

---

## Breaking Changes

### None ✅

All changes are **backward compatible**:
- New columns have default values
- Existing intents get `is_action=False` by default
- Existing sessions get `last_activity_at=created_at`
- No API breaking changes

---

## Upgrade Guide

### For End Users

1. **After upgrade:**
   - Log out and log back in (ensures fresh session)
   - Review action intents in Settings → General → Intents
   - Configure session timeout in Settings → Account

2. **Optional customization:**
   - Edit action intent keywords for better detection
   - Set system LLM provider in Routing settings
   - Adjust session timeout to your preference

### For Developers

1. **Pull latest code:**
   ```bash
   git pull origin main
   ```

2. **Run migration:**
   ```bash
   python3 backend/migrations/run_migrations.py
   ```

3. **Update dependencies (if changed):**
   ```bash
   cd backend && pip install -r requirements.txt
   cd frontend && npm install
   ```

4. **Run tests:**
   ```bash
   cd backend && pytest tests/ -v
   ```

---

## Known Issues

**None** - All features tested and working as expected.

---

## Future Enhancements

### Potential Improvements

1. **Action Intents:**
   - Custom action providers (plugins)
   - Action analytics and usage tracking
   - Intent priority learning

2. **Session Management:**
   - Device fingerprinting
   - IP-based validation
   - Session activity dashboard

3. **UI:**
   - Voice preview on hover
   - Intent import/export
   - Bulk intent editing

---

## Contributors

- **Development:** Claude Sonnet 4.5 (via Claude Code)
- **Project Owner:** Danny Evans (@dannxevans)

---

## Documentation

- [Configurable Action Intents](Configurable-Action-Intents.md)
- [Session Timeout and Inactivity](Session-Timeout-and-Inactivity.md)
- [Voice Settings UI Improvements](Voice-Settings-UI-Improvements.md)
- [Multi-Model Routing](Multi-Model-Routing.md)
- [Authentication](Authentication.md)
- [Testing Guide](Testing-Guide.md)

---

## Support

For issues or questions:
- **GitHub Issues:** https://github.com/dannxevans/theo/issues
- **Wiki:** https://github.com/dannxevans/theo/wiki
