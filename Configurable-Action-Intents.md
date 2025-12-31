# Configurable Action Intents

**Related Issues:** #115, #117
**Date Implemented:** 2025-12-31
**Status:** ✅ Completed

## Overview

This feature makes action intents (calendar, email, tasks, etc.) and the system LLM provider fully configurable through the database and UI, replacing hardcoded arrays in `router.py`.

## Problem Statement

Previously, action intents were hardcoded in `router.py` as:

```python
ACTION_INTENTS = [
    "calendar_view", "calendar_create", "email_inbox",
    "email_search", "email_compose", "email_reply",
    "contact_lookup", "task_management"
]
```

This meant:
- **Issue #115:** Couldn't add/modify action intents without code changes
- **Issue #117:** System-level LLM provider for lightweight tasks was hardcoded
- No way for users to customize keywords or priorities for action detection
- Required redeployment to change action routing behavior

## Solution

### Database Schema Changes

Added `is_action` column to the `intents` table:

```sql
ALTER TABLE intents ADD COLUMN is_action BOOLEAN DEFAULT 0;
```

This distinguishes:
- **Action Intents** (`is_action=True`): Route to action providers (M365, etc.)
- **Routing Intents** (`is_action=False`): Route to LLM providers (OpenAI, Anthropic, etc.)
- **System Intent** (`is_action=False`): Special intent for lightweight background tasks

### Default Action Intents

The system now seeds these default action intents:

| Intent ID | Name | Description | is_action |
|-----------|------|-------------|-----------|
| `calendar_view` | View Calendar | View upcoming calendar events and appointments | ✅ True |
| `calendar_create` | Create Calendar Event | Create new calendar events and appointments | ✅ True |
| `email_inbox` | View Inbox | View recent emails from inbox | ✅ True |
| `email_search` | Search Emails | Search emails by sender, subject, or content | ✅ True |
| `email_compose` | Compose Email | Compose and send new emails | ✅ True |
| `email_reply` | Reply to Email | Reply to or forward emails | ✅ True |
| `contact_lookup` | Lookup Contact | Find contact information | ✅ True |
| `task_management` | Manage Tasks | View, create, and manage tasks | ✅ True |
| `system` | System | Lightweight background tasks (email summarization, etc.) | ❌ False |

### Dynamic Action Intent Routing

The router now dynamically retrieves action intents from the database:

```python
def provider_supports_intent(provider_cfg, intent: str, memory=None, user_id="local") -> bool:
    # Get action intents dynamically from database
    action_intents = []
    if memory:
        try:
            action_intents = memory.get_action_intents(user_id)
        except Exception as e:
            logging.warning(f"Failed to get action intents: {e}")
            action_intents = []

    if intent in action_intents:
        # Action intents can only be handled by action providers (not LLM providers)
        return False

    # LLM providers can handle routing intents
    return True
```

## UI Changes

### Intents Settings Page

The Intents settings page now has two sections:

#### 1. LLM Routing Intents
- User-defined intents for routing to different LLM providers
- Can create, edit, delete, enable/disable
- Includes fields: name, description, keywords, priority
- Shows in the Routing settings page

#### 2. Action Intents
- System-defined intents for action providers
- Can **Edit** and **Enable/Disable** only (no Delete)
- Keywords and priority can be customized to improve detection
- **Does NOT appear** in Routing settings (predefined routing)

#### 3. System Intent
- Hidden from Intents page
- Visible in Routing page for configuring system LLM provider
- Used for lightweight background tasks (Issue #117)

### Routing Settings Page

The Routing settings page:
- Shows only LLM Routing Intents (filters out `is_action=True`)
- Allows mapping each intent to a specific provider
- Action intents have predefined routing to action providers

## API Changes

All intent endpoints now support the `is_action` field:

### `GET /api/intents`
Returns all intents with `is_action` field:

```json
[
  {
    "id": "calendar_view",
    "name": "View Calendar",
    "description": "View upcoming calendar events",
    "keywords": "calendar, schedule, appointments",
    "priority": 95,
    "enabled": true,
    "is_action": true
  },
  {
    "id": "general",
    "name": "General Conversation",
    "keywords": "",
    "priority": 0,
    "enabled": true,
    "is_action": false
  }
]
```

### `POST /api/intents`
Create intent with `is_action` field:

```json
{
  "id": "custom_action",
  "name": "Custom Action",
  "description": "My custom action",
  "keywords": "custom",
  "priority": 90,
  "enabled": true,
  "is_action": true
}
```

### `PUT /api/intents/<intent_id>`
Update intent including `is_action`:

```json
{
  "keywords": "updated keywords",
  "priority": 95,
  "is_action": false
}
```

## Backend Changes

### Memory Store Methods

Added `get_action_intents(user_id)` method:

```python
def get_action_intents(self, user_id):
    """Get all enabled action intents for a user."""
    with self._get_connection() as conn:
        rows = conn.execute(
            select(self.intents.c.id)
            .where(self.intents.c.user_id == user_id)
            .where(self.intents.c.is_action == True)
            .where(self.intents.c.enabled == True)
        ).fetchall()
        return [row.id for row in rows]
```

### Router Changes

Updated `select_provider()` to accept `user_id`:

```python
def select_provider(intent: str, memory: Optional[MemoryStore],
                   forced_provider: Optional[str] = None,
                   user_id: str = "local"):
    # Pass user_id to provider_supports_intent
    provider_cfg = select_provider(intent, memory, forced, user_id)
```

## Configuration

### System LLM Provider (Issue #117)

Users can now configure which provider handles system-level tasks:

1. Go to **Settings → General → Routing**
2. Find "System" intent
3. Select preferred provider (e.g., GPT-4o Mini for cost savings)

This controls which LLM is used for:
- Email content summarization
- Calendar event extraction
- Other lightweight background tasks

## Migration

### Migration Script

**File:** `backend/migrations/007_configurable_intents_and_session_timeout.py`

The migration:
1. Adds `is_action` column to `intents` table
2. Seeds default action intents and system intent
3. Updates existing intents with correct `is_action` values

### Running Migration

```bash
cd backend
python3 migrations/007_configurable_intents_and_session_timeout.py
```

Or use the migration runner:

```bash
python3 migrations/run_migrations.py
```

## Benefits

1. **Customizable Action Detection:** Adjust keywords and priorities for action intents
2. **Cost Optimization:** Route lightweight tasks to cheaper LLM providers (Issue #117)
3. **User Control:** Enable/disable specific actions without code changes
4. **Extensibility:** Add custom action intents for new integrations
5. **Multi-User Support:** Each user can have different action intent configurations

## Use Cases

### Example 1: Customizing Email Keywords

```python
# Default keywords
"inbox, check email, show emails, recent messages, what's in my inbox"

# User customization
"inbox, emails, mail, messages, unread, check mail"
```

### Example 2: System Provider Optimization

Route system tasks to cost-effective provider:
- Email summarization → GPT-4o Mini
- Complex queries → Claude Opus 4.5

### Example 3: Disabling Specific Actions

Disable calendar actions if M365 calendar not needed:

```python
memory.update_intent(user_id, "calendar_view", enabled=False)
memory.update_intent(user_id, "calendar_create", enabled=False)
```

## Testing

Comprehensive tests added in:
- `tests/memory/test_intents_is_action.py` - Intent CRUD with is_action
- `tests/core/test_action_intent_routing.py` - Action intent routing logic
- `tests/routes/test_intent_routes_auth.py` - Intent API endpoints

Run tests:

```bash
cd backend
pytest tests/memory/test_intents_is_action.py
pytest tests/core/test_action_intent_routing.py
pytest tests/routes/test_intent_routes_auth.py
```

## Related Documentation

- [Multi-Model Routing](Multi-Model-Routing.md)
- [Action Providers](Action-Providers.md)
- [Microsoft 365 Integration](Microsoft-365-Integration.md)
- [Memory System](Memory-System.md)

## Future Enhancements

- Custom action providers (plugins)
- Action intent analytics and usage tracking
- Intent priority learning based on user behavior
- Bulk intent import/export
