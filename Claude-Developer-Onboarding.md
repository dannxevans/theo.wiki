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

---

## 📊 Database Schema

### Key Tables

**`routing_preferences`**
```python
- user_id: str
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

### Migration System

**Important**: SQLAlchemy's `create_all()` handles initial table creation (migrations 001-008).
The `run_migrations.py` script only runs **ALTER TABLE** operations for schema changes (migrations 009+).

Current migrations in `run_migrations.py`:
- `009_add_fallback_provider_to_routing.py` - Adds fallback provider support
- `010_add_circuit_breaker_cooldown.py` - Adds circuit breaker cooldown columns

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
       "011_new_migration.py",  # Add here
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
| `backend/core/memory/store.py` | Main memory interface, delegates to specialized modules |
| `backend/core/memory/intents.py` | Routing preferences CRUD (primary + fallback providers) |
| `backend/core/memory/providers.py` | Health tracking, circuit breaker state management |
| `backend/core/memory/schema.py` | SQLAlchemy table definitions |
| `backend/routes/routing_routes.py` | Routing preferences API endpoints |
| `backend/routes/provider_routes.py` | Provider management API endpoints |
| `backend/migrations/run_migrations.py` | Migration runner (ALTER TABLE operations only) |
| `frontend/src/lib/api.js` | Centralized API client |
| `frontend/src/components/settings/RoutingSettings.svelte` | Routing rules UI |
| `frontend/src/components/settings/AIProvidersSettings.svelte` | Provider configuration UI |

---

## 🚀 Recent Major Features

### 1. Fallback Provider Support (Migration 009)
- Users can configure a fallback provider per intent
- Router automatically switches to fallback when primary is unhealthy
- UI: Primary + Fallback dropdowns in Routing Settings

**Key Files:**
- `backend/core/memory/intents.py` - Added `fallback_provider_id` parameter
- `backend/core/router.py` - Fallback selection logic
- `frontend/src/components/settings/RoutingSettings.svelte` - Fallback UI

### 2. Circuit Breaker Cooldown (Migration 010)
- Configurable cooldown period per provider (1-1440 minutes, default: 60)
- After cooldown, circuit breaker enters "half-open" state and retries
- Prevents permanent provider blacklisting

**Key Files:**
- `backend/core/memory/providers.py` - Cooldown tracking
- `backend/core/router.py` - Half-open state logic
- `frontend/src/components/settings/AIProvidersSettings.svelte` - Cooldown config

### 3. TTS Text Chunking
- OpenAI TTS has 4096 character limit
- Automatically chunks long text at sentence boundaries
- Concatenates audio chunks seamlessly

**Key Files:**
- `backend/voice/tts_openai.py` - `_chunk_text()` and updated `synthesize()`

### 4. Automatic Database Migrations
- Docker entrypoint now runs migrations on startup
- Skips migrations if database doesn't exist yet
- Migrations run automatically on AWS ECS deployments

**Key Files:**
- `backend/entrypoint.sh` - Checks for DB and runs migrations
- `backend/Dockerfile` - Uses entrypoint script

---

## 🐛 Common Gotchas

### 1. User ID: "local" vs "1"
- Local development uses `user_id = "local"`
- Production with auth uses `user_id = "1"` (or actual user ID)
- Router defaults to `"local"` if no user context

### 2. Routing Preferences Structure Change
- Old: `{intent: provider_id}`
- New: `{intent: {provider_id: "...", fallback_provider_id: "..."}}`
- Some older code may still expect string format

### 3. Migration System
- **DO NOT** add table creation migrations to `run_migrations.py`
- SQLAlchemy `create_all()` handles initial tables
- Only add **ALTER TABLE** migrations (009+)

### 4. Circuit Breaker State
- `circuit_breaker_open=True` doesn't mean permanent failure
- Check `circuit_breaker_opened_at` + `cooldown_minutes` for auto-retry
- Half-open state allows single retry after cooldown

### 5. AWS Database Persistence
- Database restored from S3 before container starts
- Migrations run AFTER S3 restore
- No S3 restore code in repo (handled at infrastructure level)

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

**Current Coverage**: ~27% (445 tests passing)

### Frontend Tests
Frontend tests were removed as of 2026-01-01 (were causing more issues than value).

---

## 🎨 Code Style

### Backend (Python)
- Follow PEP 8
- Use type hints where helpful
- Docstrings for public functions
- Keep functions focused and small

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
7. **Deploy**: Push to `jovial-elbakyan` → PR to `stage` → PR to `release`

---

## 🔗 Useful Links

- [Architecture Overview](Architecture.md)
- [API Reference](API-Reference.md)
- [Configuration Guide](Configuration.md)
- [Testing Guide](Testing-Guide.md)
- [AWS Deployment](AWS-ECS-Deployment.md)

---

**Last Updated**: 2026-01-01
**Maintained by**: Claude Code sessions
