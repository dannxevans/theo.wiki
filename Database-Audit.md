# Database Audit

> **Admin-only feature for inspecting conversation history and debugging LLM responses**

**Status**: ✅ Complete (Issue #290)
**Added**: January 5, 2026
**Test Coverage**: 27 tests (100% passing)

---

## Overview

The Database Audit feature provides administrators with a comprehensive interface to inspect all conversation sessions, view individual turns, and debug unexpected LLM responses by examining the exact context sent to language models.

### Key Features

1. **Session Browser**: View all conversations with filtering and pagination
2. **Turn Inspector**: Examine individual conversation turns with full metadata
3. **Full Request Context**: See the complete message array sent to LLMs
4. **Statistics Dashboard**: Overall database metrics and usage patterns

---

## Access

**Location**: Settings → Health → Database Audit

**Requirements**:
- Admin authentication (user must have `is_admin=true`)
- Valid session token (API keys cannot access audit endpoints)

---

## Features

### 1. Session List

Browse all conversation sessions in the database.

**Filters**:
- **Mode**: Filter by work/personal mode
- **Date Range**: Filter by creation date (start/end)
- **User ID**: Filter by specific user
- **Limit/Offset**: Pagination controls (default 50/session, max 500)

**Display**:
- Session ID
- Title
- Mode (work/personal)
- Classification
- User ID
- Created/Updated timestamps
- Turn count

**Example Request**:
```bash
GET /api/audit/sessions?mode=work&limit=100&offset=0
```

**Example Response**:
```json
{
  "sessions": [
    {
      "id": "session-123",
      "title": "Planning meeting discussion",
      "mode": "work",
      "classification": null,
      "user_id": 1,
      "created_at": "2026-01-05T10:30:00",
      "updated_at": "2026-01-05T10:45:00",
      "turn_count": 12
    }
  ],
  "total": 150,
  "limit": 100,
  "offset": 0,
  "has_more": true
}
```

### 2. Turn Viewer

Inspect individual conversation turns for a specific session.

**Filters**:
- **Role**: Filter by user/assistant
- **Provider ID**: Filter by AI provider
- **Model**: Filter by model name
- **Limit/Offset**: Pagination (default 100/session, max 1000)

**Turn Data**:
- Turn ID
- Role (user/assistant)
- Content
- Provider ID
- Model name
- Intent classification
- Metadata (JSON)
- Planning metadata (JSON)
- Routine name and actions
- **Full Request Context** (JSON array of messages)

**Example Request**:
```bash
GET /api/audit/sessions/session-123/turns?role=assistant&limit=50
```

**Example Response**:
```json
{
  "session": {
    "id": "session-123",
    "title": "Planning meeting discussion",
    "mode": "work"
  },
  "turns": [
    {
      "id": 456,
      "session_id": "session-123",
      "role": "user",
      "content": "What's on my calendar tomorrow?",
      "created_at": "2026-01-05T10:30:00",
      "provider_id": null,
      "model": null,
      "intent": "calendar",
      "metadata": null,
      "planning_metadata": null,
      "routine_name": null,
      "routine_actions": null,
      "full_request_context": null
    },
    {
      "id": 457,
      "session_id": "session-123",
      "role": "assistant",
      "content": "You have a meeting at 9 AM...",
      "created_at": "2026-01-05T10:30:05",
      "provider_id": "claude-sonnet",
      "model": "claude-sonnet-4.5",
      "intent": "calendar",
      "metadata": {"tokens": 450},
      "planning_metadata": null,
      "routine_name": null,
      "routine_actions": null,
      "full_request_context": [
        {
          "role": "system",
          "content": "You are THEO, a helpful AI assistant..."
        },
        {
          "role": "user",
          "content": "What's on my calendar tomorrow?"
        }
      ]
    }
  ],
  "total": 12,
  "limit": 50,
  "offset": 0,
  "has_more": false
}
```

### 3. Full LLM Request Context

Every assistant turn captures the **complete message array** sent to the LLM, enabling precise debugging of unexpected responses.

**What's Captured**:
- System prompt (role: "system")
- Previous conversation context (all prior user/assistant pairs)
- Current user message (role: "user")

**Storage**:
- Stored as JSON in `turns.full_request_context` column
- Only populated for assistant turns (user turns are null)
- Captured in both streaming and non-streaming responses

**UI Display**:
- "View Full LLM Request" button shows message count
- Expandable panel with all messages
- Role-based color coding:
  - System: Yellow background
  - User: Secondary background
  - Assistant: Tertiary background
- Monospace formatting for message content

**Example Context**:
```json
[
  {
    "role": "system",
    "content": "You are THEO, a helpful AI assistant with access to calendar, email, and planning capabilities. Current mode: work."
  },
  {
    "role": "user",
    "content": "What's on my calendar tomorrow?"
  },
  {
    "role": "assistant",
    "content": "Let me check your calendar for tomorrow..."
  },
  {
    "role": "user",
    "content": "Can you reschedule the 9 AM meeting to 10 AM?"
  }
]
```

**Use Cases**:
- ✅ Debug why LLM gave unexpected response
- ✅ Verify system prompts are correct
- ✅ Identify missing conversation context
- ✅ Audit prompts being sent to LLMs
- ✅ Troubleshoot hallucinations or context issues
- ✅ Understand multi-turn conversation flow

### 4. Statistics Dashboard

Overall database metrics for monitoring and analysis.

**Stats Provided**:
- Total sessions count
- Total turns count
- Sessions by mode (work/personal breakdown)
- Turns by role (user/assistant breakdown)
- Turns by provider (usage by AI provider)
- Turns by model (usage by model)
- Turns by intent (intent classification distribution)

**Example Request**:
```bash
GET /api/audit/stats
```

**Example Response**:
```json
{
  "total_sessions": 234,
  "total_turns": 1847,
  "sessions_by_mode": {
    "work": 156,
    "personal": 78
  },
  "turns_by_role": {
    "user": 924,
    "assistant": 923
  },
  "turns_by_provider": {
    "claude-sonnet": 456,
    "gpt-4o": 234,
    "grok-2": 123
  },
  "turns_by_model": {
    "claude-sonnet-4.5": 456,
    "gpt-4o": 234,
    "grok-2": 123
  },
  "turns_by_intent": {
    "general": 678,
    "calendar": 123,
    "email": 89,
    "planning": 45
  }
}
```

---

## API Reference

### GET /api/audit/sessions

List all conversation sessions with optional filtering.

**Query Parameters**:
| Parameter | Type | Description | Default | Max |
|-----------|------|-------------|---------|-----|
| `limit` | integer | Number of sessions to return | 50 | 500 |
| `offset` | integer | Number of sessions to skip | 0 | - |
| `mode` | string | Filter by mode ("work" or "personal") | - | - |
| `start_date` | ISO datetime | Filter sessions created after this date | - | - |
| `end_date` | ISO datetime | Filter sessions created before this date | - | - |
| `user_id` | integer | Filter by user ID | - | - |

**Authentication**: Session token required (admin only)

**Returns**: JSON object with sessions array, total count, pagination info

**Status Codes**:
- `200 OK` - Success
- `400 Bad Request` - Invalid parameters
- `403 Forbidden` - Not admin
- `401 Unauthorized` - Invalid/missing token

### GET /api/audit/sessions/:session_id/turns

Get all turns for a specific session.

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `session_id` | string | Session ID to fetch turns for |

**Query Parameters**:
| Parameter | Type | Description | Default | Max |
|-----------|------|-------------|---------|-----|
| `limit` | integer | Number of turns to return | 100 | 1000 |
| `offset` | integer | Number of turns to skip | 0 | - |
| `role` | string | Filter by role ("user" or "assistant") | - | - |
| `provider_id` | string | Filter by provider ID | - | - |
| `model` | string | Filter by model name | - | - |

**Authentication**: Session token required (admin only)

**Returns**: JSON object with session info, turns array, total count, pagination info

**Status Codes**:
- `200 OK` - Success
- `400 Bad Request` - Invalid parameters
- `403 Forbidden` - Not admin
- `404 Not Found` - Session doesn't exist
- `401 Unauthorized` - Invalid/missing token

### GET /api/audit/stats

Get overall database statistics.

**Authentication**: Session token required (admin only)

**Returns**: JSON object with various database statistics

**Status Codes**:
- `200 OK` - Success
- `403 Forbidden` - Not admin
- `401 Unauthorized` - Invalid/missing token

---

## Technical Implementation

### Database Schema

**New Column** (`backend/core/memory/schema.py`):
```python
Column("full_request_context", Text, nullable=True)
```

**Migration 021** (`backend/migrations/021_add_full_request_context.py`):
```python
ALTER TABLE turns ADD COLUMN full_request_context TEXT
```

### Data Flow

1. **Router builds context**:
   ```python
   built = context.build(session_id, user_text)
   messages = built["messages"]
   system = built["system"]
   ```

2. **Router calls provider**:
   ```python
   response = provider.chat(system=system, messages=messages)
   ```

3. **Router captures full context**:
   ```python
   full_request_context = [{"role": "system", "content": system}] + messages

   result = {
       "text": response_text,
       "provider": "claude-sonnet",
       "model": "claude-sonnet-4.5",
       "full_request_context": full_request_context
   }
   ```

4. **Context manager extracts context**:
   ```python
   # In context.update()
   full_request_context = assistant_text.get("full_request_context")
   ```

5. **Stored to database**:
   ```python
   # In sessions.save_turn()
   full_request_context_json = json.dumps(full_request_context)
   ```

6. **Audit API returns context**:
   ```python
   # In audit_routes.get_session_turns()
   full_request_context = json.loads(row["full_request_context"])
   ```

7. **Frontend displays**:
   - Expandable "View Full LLM Request" button
   - Shows message count
   - Role-based color coding
   - Monospace formatted content

### Key Files

| File | Purpose | Lines |
|------|---------|-------|
| `backend/routes/audit_routes.py` | Audit API endpoints | 445 |
| `backend/core/memory/schema.py` | Database schema (column added) | - |
| `backend/migrations/021_add_full_request_context.py` | Migration script | 82 |
| `backend/core/memory/sessions.py` | save_turn() updated | - |
| `backend/core/memory/store.py` | MemoryStore wrapper updated | - |
| `backend/core/context.py` | Context extraction logic | - |
| `backend/core/router.py` | Full context capture (streaming + non-streaming) | - |
| `backend/routes/message_routes.py` | Streaming passthrough fix | - |
| `frontend/src/components/settings/DatabaseAuditSettings.svelte` | Audit UI | 774 |
| `backend/tests/routes/test_audit_routes.py` | Test suite | 823 |

---

## Testing

**Test Coverage**: 27 tests (100% passing)

**Test Suite** (`backend/tests/routes/test_audit_routes.py`):

1. **Session List Tests** (10 tests):
   - List all sessions
   - Filter by mode
   - Filter by date range
   - Filter by user ID
   - Pagination
   - Authorization checks

2. **Turn Viewer Tests** (11 tests):
   - List session turns
   - Filter by role
   - Filter by provider
   - Filter by model
   - Session not found handling
   - Authorization checks

3. **Statistics Tests** (4 tests):
   - Get overall stats
   - Verify counts
   - Verify breakdowns
   - Authorization checks

4. **Full Request Context Tests** (2 tests):
   - Verify context is returned in API
   - Verify context is stored correctly
   - Verify user turns have null context
   - Verify assistant turns have full context
   - Verify JSON parsing works correctly

**Run Tests**:
```bash
cd backend
pytest tests/routes/test_audit_routes.py -v
```

---

## Security Considerations

### Authentication

- All endpoints require admin authentication
- Uses `@require_auth(lambda: __import__('app').memory)` decorator
- Checks `is_admin(memory, user)` returns `True`
- API keys **cannot** access audit endpoints (session token only)

### Data Privacy

- Audit interface is read-only (no edit/delete endpoints)
- Full request context may contain sensitive user data
- Only admins can view conversation history
- No public API access

### Performance

- Pagination required for large datasets
- Defaults: 50 sessions, 100 turns per page
- Maximum limits: 500 sessions, 1000 turns per page
- Database indexes on created_at for efficient queries

---

## Common Use Cases

### 1. Debugging Unexpected LLM Response

**Scenario**: LLM gave a confusing or incorrect answer

**Steps**:
1. Navigate to Settings → Health → Database Audit
2. Find the session in the list
3. Click to view turns
4. Find the problematic assistant turn
5. Click "View Full LLM Request"
6. Examine:
   - System prompt: Is it correct?
   - Previous context: Was important info included?
   - Current message: Was it parsed correctly?

### 2. Verifying System Prompts

**Scenario**: Want to confirm system prompts are being sent correctly

**Steps**:
1. Have a conversation with THEO
2. Open Database Audit
3. Find the session
4. View any assistant turn's full request context
5. Check first message with role:"system"
6. Verify it matches expected system prompt

### 3. Auditing Provider Usage

**Scenario**: Want to see which providers are being used most

**Steps**:
1. Navigate to Database Audit
2. Click "Statistics" tab
3. View "Turns by Provider" breakdown
4. View "Turns by Model" breakdown
5. Analyze usage patterns

### 4. Investigating Context Issues

**Scenario**: LLM seems to have forgotten previous context

**Steps**:
1. Find the session
2. View the turns leading up to the issue
3. Check each assistant turn's full_request_context
4. Verify previous user/assistant pairs are included
5. Identify where context was lost

---

## Limitations

### Current Limitations

1. **Read-only interface**: No ability to edit or delete turns
2. **Main conversations only**: Weather/traffic/calendar intents don't capture context (acceptable - less complex responses)
3. **Storage overhead**: Large conversations create large JSON blobs
4. **Session token only**: API keys cannot access audit endpoints

### Future Enhancements

See [prompt-caching-implementation-plan.md](https://github.com/dannxevans/theo/blob/main/dev-docs/prompt-caching-implementation-plan.md) for related cost optimization:

- Prompt caching integration (track cache metrics in audit view)
- Token counting and cost calculation
- Export functionality (CSV, JSON)
- Search within conversation content
- Advanced filtering (by token count, cost, etc.)

---

## Related Documentation

- [API Reference](API-Reference.md) - All THEO API endpoints
- [Architecture](Architecture.md) - System architecture overview
- [Testing Guide](Testing-Guide.md) - Running and writing tests
- [Claude Developer Onboarding](Claude-Developer-Onboarding.md) - Quick start for AI developers

---

**Last Updated**: January 5, 2026
