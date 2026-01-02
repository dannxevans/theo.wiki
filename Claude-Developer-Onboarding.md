# Claude Developer Onboarding

> **Quick reference guide for Claude Code sessions to understand THEO's architecture and common development patterns**

## 🎯 Quick Context

THEO is a self-hosted AI assistant with:
- **Backend**: Flask/Python (port 1066)
- **Frontend**: Svelte/Vite (port 5174/8080)
- **Database**: SQLite with migration system
- **Deployment**: Docker + AWS ECS

**Core Philosophy**: Multi-provider routing with intelligent fallback and circuit breaker patterns.

---

## 🏗️ Architecture Overview

### Key Components

```
backend/
├── app.py                    # Flask application entry point
├── core/
│   ├── router.py            # Provider routing & selection logic
│   ├── user_utils.py        # User ID normalization utilities
│   ├── ai_providers/        # Provider implementations
│   └── memory/              # Database operations (delegation pattern)
│       ├── store.py         # Main memory interface (delegates to modules)
│       ├── schema.py        # SQLAlchemy table definitions
│       ├── intents.py       # Routing preferences CRUD
│       ├── providers.py     # Provider health tracking
│       └── sessions.py      # Conversation management
├── routes/                  # API endpoints (blueprints)
├── migrations/              # Database migrations
│   └── run_migrations.py    # Migration runner
└── voice/                   # TTS/STT providers

frontend/
├── src/
│   ├── lib/
│   │   └── api.js          # Backend API client
│   ├── components/         # Svelte components
│   │   └── settings/       # Settings UI components
│   └── stores/             # Svelte stores (state management)
```

### Architecture Patterns

#### 1. **Memory Delegation Pattern**
The `MemoryStore` class (`backend/core/memory/store.py`) delegates operations to specialized modules:
- `IntentOperations` → routing preferences
- `ProviderOperations` → health tracking
- `SessionOperations` → conversation management
- `MemoryOperations` → structured memories

#### 2. **Provider Routing with Fallback**
Flow: `router.py` → Check primary provider health → If unhealthy, use fallback → If both fail, auto-select

#### 3. **Circuit Breaker Pattern**
- Opens after 5 consecutive failures
- Configurable cooldown period (default: 60 minutes)
- Automatically retries after cooldown (half-open state)
- Tracked in `provider_metadata` table

#### 4. **User ID Normalization Pattern**
All user_id values are normalized to integers using `normalize_user_id()` from `core.user_utils`:
- Handles legacy "local" strings → converts to user_id=1
- Handles None → defaults to user_id=1
- Handles string integers → converts to int
- Provides backwards compatibility during migration

---

## 📊 Database Schema

### Key Tables

**`routing_preferences`**
```python
- user_id: Integer  # Changed from String in Migration 018
- intent: str
- provider_id: str
- fallback_provider_id: str (nullable)
- updated_at: datetime
```

**`provider_metadata`**
```python
- provider_id: str (PK)
- cost_per_1k_input_tokens: int
- cost_per_1k_output_tokens: int
- circuit_breaker_open: bool
- circuit_breaker_opened_at: datetime (nullable)
- circuit_breaker_cooldown_minutes: int (default: 60)
- health_status: str
- last_success_at: datetime
- last_failure_at: datetime
```

**`users`**
```python
- id: Integer (PK, autoincrement)
- username: String
- password_hash: String
- is_admin: Boolean
- created_at: datetime
```

### Migration System

**Important**: SQLAlchemy's `create_all()` handles initial table creation (migrations 001-008).
The `run_migrations.py` script only runs **ALTER TABLE** operations for schema changes (migrations 009+).

Current migrations in `run_migrations.py`:
- `009_add_fallback_provider_to_routing.py` - Adds fallback provider support
- `010_add_circuit_breaker_cooldown.py` - Adds circuit breaker cooldown columns
- `018_standardize_user_id_to_integer.py` - **CRITICAL**: Migrates all user_id columns from String to Integer

**Migration 018 (January 2026)**: User ID Standardization
- Converted 15 tables from String user_id to Integer user_id
- Migrated all "local" string values to user_id=1 (admin user)
- Automatic backup, transaction-based, with integrity checks
- Introduced `normalize_user_id()` utility for backwards compatibility

---

## 🔧 Common Development Tasks

### Adding a Database Column

1. **Update schema** in `backend/core/memory/schema.py`:
   ```python
   Column("new_column", String, nullable=True)
   ```

2. **Create migration** `backend/migrations/NNN_description.py`:
   ```python
   def run_migration():
       cursor.execute("""
           ALTER TABLE table_name
           ADD COLUMN new_column TEXT DEFAULT NULL
       """)
   ```

3. **Add to migration runner** `backend/migrations/run_migrations.py`:
   ```python
   migration_files = [
       "009_...",
       "010_...",
       "018_...",
       "NNN_new_migration.py",  # Add here
   ]
   ```

4. **Update operations** in relevant `backend/core/memory/*.py` file

### Adding an API Endpoint

1. **Create/update route** in `backend/routes/`:
   ```python
   @blueprint.route("/endpoint", methods=["POST"])
   def endpoint_handler():
       data = request.json
       return jsonify({"result": "success"})
   ```

2. **Register blueprint** in `backend/app.py` (if new file)

3. **Add to API client** in `frontend/src/lib/api.js`:
   ```javascript
   export async function newEndpoint(data) {
     const response = await fetch(`${API_BASE}/api/endpoint`, {
       method: "POST",
       headers: getAuthHeaders(),
       body: JSON.stringify(data)
     });
     return response.json();
   }
   ```

### Adding a UI Feature

1. **Update Svelte component** in `frontend/src/components/`
2. **Import API function** from `lib/api.js`
3. **Handle state** with Svelte reactive statements or stores
4. **Add styles** (scoped in component or `src/styles/`)

---

## 🎯 Key Files Reference

| File | Purpose |
|------|---------|
| `backend/core/router.py` | Provider selection logic, circuit breaker checks, fallback handling |
| `backend/core/user_utils.py` | User ID normalization (DEFAULT_USER_ID, normalize_user_id()) |
| `backend/core/memory/store.py` | Main memory interface, delegates to specialized modules |
| `backend/core/memory/intents.py` | Routing preferences CRUD (primary + fallback providers) |
| `backend/core/memory/providers.py` | Health tracking, circuit breaker state management |
| `backend/core/memory/schema.py` | SQLAlchemy table definitions |
| `backend/routes/routing_routes.py` | Routing preferences API endpoints |
| `backend/routes/provider_routes.py` | Provider management API endpoints |
| `backend/migrations/run_migrations.py` | Migration runner (ALTER TABLE operations only) |
| `backend/migrations/018_standardize_user_id_to_integer.py` | User ID migration to Integer type |
| `frontend/src/lib/api.js` | Centralized API client |
| `frontend/src/components/settings/RoutingSettings.svelte` | Routing rules UI |
| `frontend/src/components/settings/AIProvidersSettings.svelte` | Provider configuration UI |

---

## 🚀 Recent Major Features

### 1. User ID Standardization (Migration 018) - January 2026
Fixed critical inconsistency where user_id was stored as both String and Integer across different tables.

**Changes:**
- All user_id columns now use Integer type consistently
- Legacy "local" string values migrated to user_id=1 (admin user)
- Introduced `normalize_user_id()` utility for backwards compatibility
- 15 tables migrated: preferences, memories, intents, routing_preferences, etc.

**Migration Safety:**
- Automatic backup before changes
- Transaction-based with rollback on failure
- Database integrity verification
- Row count verification (no data loss)

**Key Files:**
- `backend/migrations/018_standardize_user_id_to_integer.py` - Migration script
- `backend/core/user_utils.py` - Normalization utilities (DEFAULT_USER_ID, normalize_user_id())
- All `backend/core/memory/*.py` files - Updated to use normalize_user_id()

**Usage Pattern:**
```python
from core.user_utils import normalize_user_id, DEFAULT_USER_ID

# Normalize user_id from any source (handles "local", None, integers, string integers)
user_id = normalize_user_id(request_user_id)

# Use DEFAULT_USER_ID constant instead of hardcoded "local" or 1
preferences = memory.get_all(DEFAULT_USER_ID)
```

### 2. Context-Aware Planning (Issue #160) - January 2026
Enriches calendar events with real-time weather and traffic data, plus LLM summarization.

**Features:**
- Weather enrichment via OpenWeather API (temperature, conditions)
- Traffic estimates via HERE API (duration, delays from home/work locations)
- Smart LLM summarization using System provider for natural language responses
- Dynamic attribution showing which AI model was used for summarization

**Flow:**
1. User asks: "What's on my calendar tomorrow?"
2. System fetches calendar events from M365
3. For each event with location:
   - Parse city from full address (e.g., "Colgate Ln, Salford, England, M5 3LZ, GB" → "Salford, GB")
   - Fetch weather forecast for event time
   - Calculate traffic from home/work location to event location
4. Pass enriched events to System LLM provider (respects routing preferences)
5. LLM generates conversational summary with practical advice
6. Display with proper attribution (e.g., "via Grok-4 · xAI · Summarise calendar")

**Key Files:**
- `backend/core/planning_service.py` - Enrichment orchestration, location fact retrieval
- `backend/core/weather_service.py` - OpenWeather integration
- `backend/core/traffic_service.py` - HERE routing API integration
- `backend/core/actions/calendar_handlers.py` - Calendar query handling, LLM summarization
- `backend/core/actions/helpers.py` - Event formatting with weather/traffic icons
- `backend/core/provider_registry.py` - `get_system_provider()` for routing preferences
- `frontend/src/components/Chat.svelte` - Display formatting with metadata support

**Database Dependencies:**
- `memories` table with `type='fact'` for home/work locations (stored with integer user_id)
- `routing_preferences` table with `task_category='system'` for LLM routing
- `service_providers` table for M365 integration
- Settings: OpenWeather API key, HERE API key

**Example Output:**
```
You've got Work at 9:00 AM on Colgate Ln in Salford, then Gym at 6:00 PM.
It'll be chilly (~6.6°C) with scattered clouds this morning, so dress warm,
and your drive is about 56 minutes with ~5 minutes of traffic delay—leave
a little extra time to be safe.

via Grok-4 · xAI · Summarise calendar
```

### 3. Fallback Provider Support (Migration 009)
- Users can configure a fallback provider per intent
- Router automatically switches to fallback when primary is unhealthy
- UI: Primary + Fallback dropdowns in Routing Settings

**Key Files:**
- `backend/core/memory/intents.py` - Added `fallback_provider_id` parameter
- `backend/core/router.py` - Fallback selection logic
- `frontend/src/components/settings/RoutingSettings.svelte` - Fallback UI

### 4. Circuit Breaker Cooldown (Migration 010)
- Configurable cooldown period per provider (1-1440 minutes, default: 60)
- After cooldown, circuit breaker enters "half-open" state and retries
- Prevents permanent provider blacklisting

**Key Files:**
- `backend/core/memory/providers.py` - Cooldown tracking
- `backend/core/router.py` - Half-open state logic
- `frontend/src/components/settings/AIProvidersSettings.svelte` - Cooldown config

### 5. TTS Text Chunking
- OpenAI TTS has 4096 character limit
- Automatically chunks long text at sentence boundaries
- Concatenates audio chunks seamlessly

**Key Files:**
- `backend/voice/tts_openai.py` - `_chunk_text()` and updated `synthesize()`

### 6. Automatic Database Migrations
- Docker entrypoint now runs migrations on startup
- Skips migrations if database doesn't exist yet
- Migrations run automatically on AWS ECS deployments

**Key Files:**
- `backend/entrypoint.sh` - Checks for DB and runs migrations
- `backend/Dockerfile` - Uses entrypoint script

---

## 🐛 Common Gotchas

### 1. User ID Handling (CRITICAL - RESOLVED)
**✅ FIXED in Migration 018 (January 2026)**

All user_id columns are now Integer type. Use the normalization utilities for backwards compatibility:

```python
from core.user_utils import normalize_user_id, DEFAULT_USER_ID

# Always normalize user_id from external sources
user_id = normalize_user_id(context.get("user_id"))

# Use DEFAULT_USER_ID constant (value: 1) for admin/local user
preferences = memory.get_all(DEFAULT_USER_ID)
```

**Legacy Behavior (Pre-Migration 018):**
- Memory/Facts storage used `user_id = "local"` (string)
- API context passed `user_id = 1` (integer)
- This caused query failures when types didn't match

**Current Behavior (Post-Migration 018):**
- All tables use Integer user_id
- `normalize_user_id()` handles any legacy "local" strings
- DEFAULT_USER_ID = 1 (admin user, formerly "local")

### 2. Provider Class Names vs Import Paths
- **Import path**: `from providers.gemini import GoogleProvider` (NOT GeminiProvider)
- **Provider types**: `google`, `openai`, `anthropic`, `grok` (lowercase in configs)
- **Class names**: `GoogleProvider`, `OpenAIProvider`, `AnthropicProvider`, `GrokProvider`
- **Always check**: Look at actual provider files before importing

### 3. Provider API Patterns
- **Correct method**: `provider.chat(system=..., messages=[...])`
- **NOT**: `provider.generate()` (doesn't exist on all providers)
- **Pattern to follow**: Look at email handlers for correct LLM usage patterns
- **API keys**: Extract from config dict: `api_key = config.get("api_key")`, don't pass entire dict

### 4. Routing Preferences Structure Change
- Old: `{intent: provider_id}`
- New: `{intent: {provider_id: "...", fallback_provider_id: "..."}}`
- Some older code may still expect string format

### 5. Migration System
- **DO NOT** add table creation migrations to `run_migrations.py`
- SQLAlchemy `create_all()` handles initial tables
- Only add **ALTER TABLE** migrations (009+)

### 6. Circuit Breaker State
- `circuit_breaker_open=True` doesn't mean permanent failure
- Check `circuit_breaker_opened_at` + `cooldown_minutes` for auto-retry
- Half-open state allows single retry after cooldown

### 7. AWS Database Persistence
- Database restored from S3 before container starts
- Migrations run AFTER S3 restore
- No S3 restore code in repo (handled at infrastructure level)

### 8. Frontend Display Formatting
- Backend sends `provider`, `model`, `task_type`, `metadata`
- Frontend `formatModelDisplay()` parses these to create display strings
- For custom displays, add metadata fields (e.g., `llm_provider_name`, `llm_provider_type`)
- Frontend checks metadata first before falling back to pattern matching

### 9. Intent Classification False Positives
- Planning intent keywords require both time AND location indicators
- Exclusion patterns prevent false matches on farewells and work statements
- Use regex with word boundaries to avoid matching "am" in "I am"
- Example: "I am going to continue testing tomorrow. Good night." should NOT trigger planning

---

## 🧪 Testing

### Backend Tests
```bash
cd backend
pytest                           # Run all tests
pytest -v                        # Verbose output
pytest tests/memory/             # Specific directory
pytest --cov=core --cov-report=html  # Coverage report
```

**Test Structure:**
- `tests/memory/test_intents.py` - Routing preferences tests
- `tests/memory/test_providers.py` - Provider health tests
- `tests/routes/test_routing_routes.py` - Routing API tests
- `tests/test_user_utils.py` - User ID normalization tests

**Current Coverage**: ~67% (667 tests passing, 1 skipped)

**Test Matrix**: Tests run on Python 3.9, 3.10, 3.11, and 3.12 in CI/CD

### Frontend Tests
Frontend tests were removed as of 2026-01-01 (were causing more issues than value).

---

## 🎨 Code Style

### Backend (Python)
- Follow PEP 8
- Use type hints where helpful
- Docstrings for public functions
- Keep functions focused and small
- Always normalize user_id using `normalize_user_id()`

### Frontend (JavaScript/Svelte)
- Use `async/await` for API calls
- Destructure props in components
- Use reactive statements (`$:`) for computed values
- Keep components focused and reusable

---

## 📝 Workflow for New Features

1. **Plan**: Identify files to change (schema, routes, UI)
2. **Database**: Update schema + create migration if needed
3. **Backend**: Add/update operations in `memory/` modules
4. **Routes**: Add/update API endpoints
5. **Frontend**: Update API client + components
6. **Test**: Write backend tests (pytest)
7. **Deploy**: Push to dev branch → PR to `stage` → PR to `main` → Deploy to AWS

---

## 🔗 Useful Links

- [Architecture Overview](Architecture.md)
- [API Reference](API-Reference.md)
- [Configuration Guide](Configuration.md)
- [Testing Guide](Testing-Guide.md)
- [AWS Deployment](AWS-ECS-Deployment.md)
- [Memory System](Memory-System.md)
- [Authentication](Authentication.md)

---

## 💡 Lessons Learned & Best Practices

### Investigation Before Implementation
1. **Check the database first**: Use SQLite queries to see how data is actually stored
   - Example: User ID migration revealed String/Integer inconsistency across tables
2. **Look at existing patterns**: Find similar implementations before writing new code
   - Email handlers show correct LLM usage patterns
   - Check imports in existing files before assuming class names
3. **Read actual provider code**: Don't assume method names or signatures
   - Providers use `.chat()`, not `.generate()`
   - API keys must be extracted from config dicts

### Debugging Workflow
1. **Read log messages carefully**: They often contain the exact error
   - "Got 0 fact memories" → check user_id parameter normalization
   - "cannot import name" → check actual class name in provider file
2. **Verify assumptions**: If something isn't working, check your assumptions
   - Which provider is being used? (Check routing preferences)
   - What data exists? (Query the database)
3. **Follow the data flow**: Trace through the entire path
   - User query → Intent classification → Action handler → Provider → Response formatting

### Code Organization
1. **Return tuples for complex data**: When a function needs to return both data and metadata
   - Example: `return (summary_text, provider_info)` instead of just text
2. **Initialize variables early**: Prevent "referenced before assignment" errors
   - Set `llm_provider_info = None` before conditional blocks
3. **Use metadata for UI customization**: Don't overload existing fields
   - Add `metadata.llm_provider_name` instead of changing `provider` field meaning

### Testing Strategy
1. **Fix errors one at a time**: Don't batch changes - run tests between fixes
2. **Read test expectations**: Failed assertions show what behavior is expected
3. **Check for variable scope issues**: Initialization in wrong scope is common error
4. **Test database migrations**: Use conftest.py to run migrations before integration tests

### Attribution & Transparency
1. **Only show AI attribution when AI was actually used**:
   - LLM summarization → "via Grok-4 · xAI · Summarise calendar"
   - No LLM (direct action) → "via Action Router · Read calendar"
2. **Map provider types to company names**: Create explicit mappings
   - "grok" → "xAI", "openai" → "OpenAI", etc.
3. **Use metadata for custom displays**: Frontend can check metadata before pattern matching

### Performance Considerations
1. **Don't make assumptions about API costs**: Check with user before using expensive APIs
2. **Respect routing preferences**: Use configured System provider, not first available
3. **Cache when appropriate**: Calendar events cache reduces API calls

### Feature Implementation Patterns
1. **Check existing code before claiming features don't exist**:
   - Use `Grep` to search for function names, handlers, and patterns
   - Feature may be implemented but not registered in router
   - Example: `handle_email_reply` existed but wasn't in `action_router.py` handler_map
2. **Use route_request for all LLM calls**: Don't manually instantiate providers
   - Respects user's routing preferences
   - Works with all provider types (not just OpenAI)
   - Consistent with rest of codebase
   - Example: Calendar enrichment, email reply, proactive notifications
3. **Smart context detection**: Check conversation history for related metadata
   - Proactive notifications store email IDs in turn metadata (`source_ids`)
   - Can detect recent notifications and use their data (last 10 turns)
   - Better UX: "reply to the email" works without requiring subject quotes

### Message Footer Attribution
1. **Backend must set metadata for frontend display**:
   - Frontend checks `metadata.llm_provider_name` and `metadata.llm_provider_type` first
   - Falls back to provider ID lookup if metadata missing
   - Example: Calendar enrichment sets both metadata fields for proper footer
2. **Look up friendly names from database**:
   - Provider ID (e.g., "claude-sonnet") needs to be mapped to friendly name (e.g., "Sonnet-4.5")
   - Use `memory.get_provider(provider_id)` to get full provider details
   - Company names come from `get_provider_company_name()` mapping function
3. **Route request returns "provider" not "provider_id"**:
   - Common bug: accessing `result.get("provider_id")` returns None
   - Correct: `result.get("provider")` contains the provider ID
   - Always check actual return structure before assuming field names

### Planning Intent False Positives
1. **Be restrictive with pattern matching**: Overly broad keywords trigger false positives
   - Bad: Match isolated words like "am", "to", "at"
   - Good: Require context like time with digits ("3pm", "2 am") or complete phrases
2. **Require complete context**: Partial matches cause bad UX
   - Planning needs BOTH location AND time to be useful
   - Use exclusion patterns for farewells ("good night", "goodbye")
   - Use exclusion patterns for work statements ("continue...tomorrow", "work on...tomorrow")
3. **Use regex patterns for precision**: More control than simple substring matching
   - `\b(tomorrow|today|tonight)\b` uses word boundaries to prevent "today" matching "today's"
   - `\d+\s*(am|pm)\b` requires digit before am/pm to avoid "I am" false positives

### System Intent ("Lightweight LLM")
1. **It's a routing configuration, not a specific model**:
   - User configures which provider handles "system" intent
   - Can be any model: Haiku (speed), Sonnet (quality), GPT-4o (balanced)
   - Common misconception: thinking it's hardcoded to a small model
2. **Use force_intent="system" for internal tasks**:
   - Prevents infinite loops (internal prompts don't re-trigger intent classification)
   - Respects user's system intent routing preferences
   - Session isolation: Use unique session IDs like "email_reply_generation"
3. **Document clearly to prevent confusion**:
   - Term "lightweight" refers to task complexity, not model size
   - User chooses the model based on their speed/cost/quality priorities
   - Same credentials as other providers, no separate setup needed

### User ID Migration Best Practices
1. **Always use normalize_user_id()**: Even after migration, for backwards compatibility
   - Handles edge cases like None, legacy code passing strings
   - Future-proof against potential data inconsistencies
2. **Use DEFAULT_USER_ID constant**: Don't hardcode 1 or "local"
   - Single source of truth in `user_utils.py`
   - Makes intent clear in code: "default user" vs magic number
3. **Test migrations thoroughly**:
   - Create backups automatically before migration
   - Verify row counts match before/after
   - Run database integrity checks
   - Test rollback functionality

### Routines & Location-Based Actions
1. **Always test with live APIs before deploying**:
   - Don't assume address formats work across different geocoding APIs
   - OpenWeather requires city names ONLY (e.g., "Salford", not "Salford M5 3LZ")
   - HERE API works with full addresses OR city+postcode
   - Test each API with multiple address variations
2. **Regex patterns need comprehensive testing**:
   - Pattern `[^t]+?` seems logical but fails in practice (stops at first 't')
   - Pattern `from\s+(.+?)\s+to\s+(.+?)` works for "from X to Y"
   - Always test patterns with real-world query variations
   - Create test suite with examples: `test_location_resolution.py`
3. **Address parsing is complex and UK-specific**:
   - Current implementation: UK postcodes `[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}`
   - Weather: Remove postcode completely → "Salford"
   - Routing: Keep city+postcode → "Salford M5 3LZ"
   - International addresses may need different parsing logic
4. **Log everything for debugging**:
   - `logging.info()` at each transformation step is CRITICAL
   - Log: alias detection, memory lookup results, address extraction, API calls
   - Example: `[WEATHER] Resolved 'work' → 'Soapworks, Colgate Ln, Salford M5 3LZ'`
5. **Routines use system intent for consolidation**:
   - Respects user's lightweight LLM configuration
   - `force_intent = "system"` prevents infinite loops
   - Consolidation is fast (500-1000ms) and cheap
   - Falls back to simple text concatenation if LLM fails

### Chat Controls (UI Features)
1. **Optimistic UI updates improve perceived performance**:
   - Update button state immediately (e.g., highlight thumbs up)
   - Send API request in background
   - Revert on failure, persist on success
   - Better UX than waiting for API response
2. **Accessibility must be built-in, not added later**:
   - Use semantic HTML (`<button>` not `<div onclick>`)
   - Add `aria-label`, `aria-pressed`, `title` attributes
   - Support keyboard navigation (Tab, Enter, Escape)
   - Test with screen reader (VoiceOver, NVDA)
3. **Copy to clipboard has fallback for older browsers**:
   - Modern: `navigator.clipboard.writeText()`
   - Fallback: `document.execCommand('copy')` with hidden textarea
   - Always provide user feedback (tooltip, toast)

### Test Coverage Best Practices
1. **Mock at the right level**:
   - Mock `core.router.route_request` not `core.routines.executor.route_request`
   - Functions imported inside other functions need module-level mocking
   - Test end-to-end flows when possible (executor → router → service)
2. **Test both success AND failure paths**:
   - Success: routine completes, all actions succeed
   - Partial: some actions succeed, some fail
   - Total failure: all actions fail
   - LLM consolidation failures
3. **Document complex test cases**:
   - Add comments explaining WHY test exists
   - Link to GitHub issues for regression tests
   - Example: `# Tests fix for user_id String→Integer migration`

---

**Last Updated**: 2026-01-02
**Maintained by**: Claude Code sessions
