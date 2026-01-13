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
│   ├── intent_reasoning.py  # AI-powered intent classification (NEW)
│   ├── intent_classifier.py # Fallback keyword-based classification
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

#### 5. **AI-Powered Intent Reasoning Layer** (NEW - January 2026)
LLM-powered intent classification with conversation context awareness:
- Uses system provider (lightweight LLM) for fast, cost-effective reasoning
- Analyzes messages in context of up to 6 recent conversation turns
- Extracts rich entities (locations, datetimes, people, activities, items)
- Generates service signals for orchestration
- Distinguishes between queries ("what should I watch?") and statements ("I'll watch Fallout")
- Falls back to keyword classification if LLM unavailable
- Stores reasoning traces in `intent_reasoning_traces` table for debugging

**Key Flow:**
```
User Message → Fetch conversation history → Intent Reasoning Engine
→ LLM Analysis → Structured JSON → Route to handler
```

**See:** [[AI-Powered Intent Reasoning Layer]] for complete documentation

#### 6. **Intelligent Multi-Service Orchestration** (NEW - January 2026, Phases 1-4 Complete)
LLM-first orchestration engine that coordinates multiple services to answer complex queries:
- **Phase 1**: Intent Reasoning determines when orchestration is needed
- **Phase 2**: LLM plans which services to query → executes queries in parallel
- **Phase 3**: LLM synthesizes natural language response → proposes actions
- **Phase 4**: User confirmation UI → action execution via ActionRouter

**Example Flow:**
```
"Buy groceries at Asda tomorrow"
→ Intent: book_appointment, orchestrate: true
→ Plan: Query calendar (availability) + traffic (route to store)
→ Execute: Parallel service calls
→ Synthesize: "You're free after 5:30pm. Asda is 15 min from work."
→ Propose: Create calendar event "Buy groceries at Asda" at 5:45pm
→ User approves → Event created via M365
```

**Key Features:**
- Multi-turn clarification (e.g., "What is mum's address?" → stores as pinned fact → resumes orchestration)
- Smart location inference (routes from work during work hours based on calendar)
- Person address validation and storage
- Geographic bias (UK-focused geocoding via HERE Maps)
- Two-step confirmation with expiry (5 minutes default)

**Key Files:**
- `backend/core/orchestration/orchestrator.py` - Main orchestration engine
- `backend/core/confirmation_manager.py` - Action confirmation system
- `frontend/src/components/ConfirmationCard.svelte` - Confirmation UI
- `backend/migrations/001_add_action_tables.py` - Confirmation table schema

**See:** [[Intelligent Multi-Service Orchestration]] for complete documentation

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

**`action_confirmations`** (Migration 001 - Orchestration Phase 4)
```python
- id: Integer (PK, autoincrement)
- confirmation_id: String (UUID, unique)
- user_id: Integer (FK → users.id)
- session_id: Integer (FK → sessions.id)
- turn_id: Integer (nullable)
- intent: String  # book_appointment, create_task, etc.
- action_data: Text (JSON)  # Full action details
- confirmation_message: String
- status: String (default: 'pending')  # pending/approved/rejected/expired
- created_at: datetime
- expires_at: datetime  # 5 minutes default
- responded_at: datetime (nullable)
- user_response: String (nullable)  # 'approved' or 'rejected'
```

**`work_mode_ip_config`** (Migration 030)
```python
- id: Integer (PK, autoincrement)
- enabled: Boolean (default: False)
- allowed_ranges: Text (JSON array of CIDR strings)
- created_at: datetime
- updated_at: datetime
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

**Migration 030 (January 2025)**: Work Mode IP Restrictions
- Added `work_mode_ip_config` table for IP-based access control
- Supports CIDR notation for IPv4 and IPv6 ranges
- Admin-only configuration, Personal Mode unaffected
- See [[Work Mode IP Restrictions]] for details

**Migration 032 (January 2026)**: Web Fetch Cache
- Added `web_fetch_cache` table for caching web content
- Per-user caching with 1-hour TTL
- Indexed on `user_id`, `url_hash`, and `expires_at` for performance
- See [[Web Fetch Integration]] for details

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

### 1. Perplexity Search Integration (Issue #317) - January 7, 2026 🔍

Real-time web search with citations, UK-focused results, and intelligent inline citation display.

**Features:**
- **Web Search Provider**: Perplexity AI Sonar models with real-time web access
- **Citation System**: Inline clickable badges (e.g., `caa`, `motorglide`) replacing citation numbers
- **UK Regional Bias**: Automatic `country: "GB"` parameter for UK-focused results
- **Collapsible Sources**: "🔗 Sources (N)" section with full URLs and domain titles
- **Search Intent Detection**: Automatic routing based on keywords ("search for", "latest news", etc.)
- **Clean Queries**: No system prompt injection in search mode for objective results

**Implementation Details:**
- **Backend**: `backend/providers/perplexity.py` - Full provider with streaming support
- **Citation Extraction**: Automatic from API response in both streaming and non-streaming modes
- **Intent Classification**: `backend/core/intent_classifier.py` - 0.90 confidence for search keywords
- **Frontend Rendering**: DOM manipulation after markdown parsing to replace `[1]` → `domain` badges
- **CSS Styling**: Grey background (#e5e7eb), monospace font, no underline, no blue links

**Citation Display Flow:**
1. Perplexity API returns response with `citations` array of URLs
2. Backend extracts citations from streaming chunks or direct response
3. Router includes citations in `metadata` field of response
4. Frontend `renderMarkdown()` function processes text after markdown parsing
5. Citation numbers `[1]`, `[2]` replaced with clickable domain badges
6. Sources section rendered below message with collapsible details

**Key Files:**
- `backend/providers/perplexity.py` - Provider implementation (318 lines)
- `backend/migrations/028_add_perplexity_support.py` - Migration script
- `backend/tests/providers/test_perplexity.py` - 28 provider tests
- `backend/tests/core/test_intent_classifier_search.py` - 26 intent tests
- `frontend/src/components/Chat.svelte` - Citation rendering and CSS
- `backend/core/router.py` - Metadata inclusion for citations
- `backend/routes/message_routes.py` - Streaming metadata passthrough

**Configuration:**
```python
# Provider config
{
    "id": "sonar-small",
    "name": "Sonar-Small",  # Displayed in footer
    "type": "perplexity",
    "model": "sonar",  # or full model name
    "search_mode": True,  # Default
    "api_key": "pplx-...",
}
```

**Test Coverage:**
- 28 provider tests (instantiation, chat, streaming, search, auth)
- 26 intent classification tests (keywords, questions, patterns)
- 5 memory/CRUD tests
- Total: 934 tests passing ✅

**Risk Assessment:**
- Data Location: United States
- Risk Level: MEDIUM
- Suitable for OFFICIAL: Yes (with data protection considerations)

### 2. Streaming TTS (Issue #268) - January 3, 2026 ⚡
Implemented streaming audio playback for Text-to-Speech, reducing audio latency from 25+ seconds to 2-3 seconds (10x improvement).

**Changes:**
- Added `synthesize_stream()` method to `OpenAITTSProvider`
- New `/api/voice/tts/stream` endpoint using Flask's `stream_with_context()`
- Frontend MediaSource Extensions integration for progressive audio playback
- Automatic fallback to buffered mode for unsupported browsers
- 8 comprehensive tests added (100% passing)

**Technical Implementation:**
```python
# Backend: OpenAI SDK streaming API
with self.client.audio.speech.with_streaming_response.create(
    model=self.model,
    voice=voice,
    input=text,
    speed=speed,
    response_format=output_format
) as response:
    for audio_chunk in response.iter_bytes(chunk_size=4096):
        yield audio_chunk
```

**Frontend Integration:**
- `MediaSourceAudioStreamer.js` - Progressive playback with MediaSource API
- Buffers audio chunks as they arrive
- Starts playback after first chunk (~2-3 seconds)
- Seamless streaming without gaps

**Key Files:**
- `backend/voice/tts_openai.py` - Streaming implementation (lines 190-279)
- `backend/routes/voice_routes.py` - `/tts/stream` endpoint (lines 175-254)
- `frontend/src/lib/MediaSourceAudioStreamer.js` - Progressive playback
- `frontend/src/components/VoiceControls.svelte` - UI integration
- `backend/tests/voice/test_tts_streaming.py` - Test suite (8 tests)
- `dev-docs/streaming-tts-implementation-summary.md` - Technical documentation
- `dev-docs/progressive-tts-chunking-future-enhancement.md` - Future improvements

**Performance:**
- **Before**: 25-30 seconds to first audio
- **After**: 2-3 seconds to first audio
- **Improvement**: 10x faster perceived latency
- **Cost**: Identical to buffered mode ($15/1M characters)

**CodeQL Security:**
- Added suppressions for false positives (AI response tokens logged, not credentials)
- Proper error handling with Flask framework delegation

### 2. WHOOP Fitness Integration - January 5, 2026 🏃
Integrated WHOOP fitness trackers for health and recovery insights with natural language queries and proactive notifications.

**Features:**
- **Sleep Queries**: Performance, efficiency, time in bed, wake time
- **Recovery Queries**: Recovery score, HRV, resting HR, SpO2, skin temp
- **Workout Queries**: Sport type, strain, duration, heart rate, calories
- **Proactive Notifications**: Automated stress/recovery alerts, sleep summaries, workout summaries
- **Routines Integration**: WHOOP actions available in automated workflows

**Technical Implementation:**
```python
# WHOOP Client with automatic token refresh
class WHOOPClient:
    BASE_URL = 'https://api.prod.whoop.com/developer/v2'

    def get_latest_sleep() -> Dict
    def get_latest_recovery() -> Dict  # V2 API with HRV
    def get_latest_workout() -> Dict

# Factory with automatic token management
class WHOOPClientFactory:
    def get_client(user_id) -> WHOOPClient
    # Automatically refreshes expired tokens
```

**Duration Extraction with Fallbacks:**
```python
# Multiple fallback strategies for robust data extraction
1. Check score.total_in_bed_time_milli or score.duration_milli
2. Check top-level total_in_bed_time_milli or duration_milli
3. Calculate from start/end timestamps
4. Default to 0 if all methods fail
```

**LLM Processing:**
All query responses processed through lightweight LLM (system intent):
- Converts technical data to conversational summaries
- Maintains medical guardrails (observational language only)
- Concise 2-3 sentence responses
- Fallback to raw data if LLM fails

**Routines Integration:**
Three WHOOP actions available for automated workflows:
- `whoop_sleep` → "How did I sleep last night?"
- `whoop_recovery` → "How recovered am I?"
- `whoop_workout` → "How was my last workout?"

**Medical Guardrails:**
- Observational language only (no medical advice)
- No diagnosis or treatment recommendations
- Privacy-first with encrypted token storage
- User-controlled access revocation

**Key Files:**
- `backend/core/actions/whoop_handlers.py` - Query handlers with LLM processing
- `backend/services/whoop_client.py` - WHOOP API v2 client with token refresh
- `backend/auth/whoop_oauth.py` - OAuth flow (per-user database config)
- `backend/core/proactive/whoop_stress_service.py` - Stress/recovery notifications
- `backend/core/proactive/whoop_sleep_service.py` - Sleep summaries
- `backend/core/proactive/whoop_workout_service.py` - Workout summaries
- `backend/core/routines/executor.py` - Routines integration (lines 162-164, 275-303)
- `frontend/src/components/settings/WHOOPSettings.svelte` - OAuth UI
- `frontend/src/components/settings/RoutinesSettings.svelte` - WHOOP actions (lines 100-118)
- `frontend/src/components/Chat.svelte` - Footer attribution with processing model (lines 65-88)

**OAuth Configuration:**
- Per-user credentials stored in database preferences
- Client ID, Client Secret, Redirect URI configurable per user
- Scopes: read:recovery, read:sleep, read:workout, read:cycles

**Test Coverage:**
- Routine executor tests for all 3 WHOOP actions (100% passing)
- Integration tests: 812 passed, 1 skipped

**Example Query:**
```
User: "How did I sleep last night?"

System:
1. Fetches latest sleep from WHOOP API v2
2. Extracts performance (85%), efficiency (92%), duration (8.0 hours)
3. Processes through lightweight LLM with medical guardrails
4. Returns: "You slept well last night with 85% performance and 92%
   efficiency over 8 hours. Your recovery metrics look solid!"

Footer: "Sonnet-4.5 · WHOOP · Live Data"
```

### 3. User ID Standardization (Migration 018) - January 2026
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

### 3. Plex Media Server Integration (Migration 031 - January 2026)

**Purpose:** Natural language queries for Plex library, viewing history, and playback.

**How it Works:**
1. User asks Plex-related question (e.g., "What was I watching?")
2. Intent classifier detects Plex keywords (confidence: 0.90)
3. PlexHandlers fetches data from Plex Media Server API
4. Raw data processed through lightweight LLM for conversational summary
5. Response includes proper footer attribution

**Implementation Pattern (Action Router + LLM):**
```python
# 1. Fetch data from external service
items = plex_client.get_recently_watched(limit=5)

# 2. Format data into summary
formatted_data = _format_recently_watched(items)

# 3. Process through lightweight LLM
llm_result = self._process_with_llm(formatted_data, user_id)

# 4. Build metadata with service info
metadata = {
    "item_count": len(items),
    "service": "Plex",
    "sub_task": "Recently watched",
    "llm_provider_name": llm_result["provider_name"]  # e.g., "Haiku-4.5"
}

# 5. Return with action_router provider
return {
    "text": llm_result["text"],
    "provider": "action_router",  # Special handling
    "task_type": "plex",  # Lowercase for frontend matching
    "metadata": metadata
}
```

**Key Files:**
- `backend/core/actions/plex_handlers.py` - Query routing, data processing, LLM integration
- `backend/services/plex_client.py` - Plex Media Server API client
- `backend/auth/plex_oauth.py` - OAuth PIN flow with Plex.tv
- `backend/core/memory/plex.py` - Credentials, settings, notification tracking
- `backend/core/intent_classifier.py` - Plex keyword detection
- `frontend/src/components/Chat.svelte` - Special footer formatting for action_router
- `frontend/src/components/settings/PlexSettings.svelte` - OAuth connection UI

**Database Schema:**
- `plex_credentials` - OAuth tokens, server URL, validation status
- `plex_settings` - Notification preferences, quiet hours
- `plex_notification_tracking` - Deduplication for proactive notifications

**Example Queries:**
- "What was I watching?" → Recently watched (last 5 items)
- "What should I watch next?" → On deck recommendations
- "What am I watching now?" → Currently playing sessions

**Example Output:**
```
You've been watching The Office Season 1 and Inception recently.

via Haiku-4.5 · Plex · Recently watched
```

**Footer Pattern:**
- Extract `provider_name` from `result["metadata"]["provider_name"]` (NOT `result["provider"]`)
- Use `provider: "action_router"` to signal special handling
- Frontend checks `taskType === "plex"` for custom formatting
- Format: `{AI Provider} · {Service} · {Action}`

**Routines Integration:**
- `plex_recently_watched` - Check viewing history
- `plex_on_deck` - Get watch recommendations

**Test Coverage:** 48 tests (86.99% handlers, 98.39% memory)
- See `tests/core/actions/test_plex_handlers.py`
- See `tests/core/memory/test_plex_memory.py`
- See `tests/routes/test_plex_routes.py`

**Related Documentation:** [[Plex Integration]], [[Message Footer Attribution]]

### 4. Web Fetch Integration (Migration 032 - January 2026)

**Purpose:** Securely fetch and summarize web content with SSRF protection and intelligent caching.

**How it Works:**
1. User sends message with HTTPS URL (e.g., "https://example.com/article")
2. Intent classifier detects `web_fetch` intent (confidence: 0.95 with keyword, 0.80 URL only)
3. Router calls WebFetchService with rate limit and security checks
4. Service validates URL (HTTPS-only, blocks private IPs)
5. Checks cache for existing content (1-hour TTL per user)
6. Fetches and extracts content if cache miss
7. Processes through system LLM for conversational summary
8. Returns formatted response to user

**Implementation Pattern (Direct Router Handler):**
```python
# In router.py - web_fetch intent handling
if intent == "web_fetch":
    from core.web_fetch_service import WebFetchService
    import re

    # Extract URLs from message
    url_pattern = r'https?://[^\s<>"{}|\\^`\[\]]+'
    urls = re.findall(url_pattern, text)

    # Initialize service
    web_service = WebFetchService(memory)

    # Fetch content (single or multiple URLs)
    result = web_service.fetch_url(urls[0], user_id)  # Single URL
    # OR
    multi_result = web_service.fetch_urls(urls, user_id)  # Multiple URLs

    # Format for LLM
    formatted_content = web_service.format_response(result["content"], url)

    # Process through system LLM for natural response
    llm_result = route_request({
        "text": f"User asked: {text}\n\nFetched content:\n{formatted_content}",
        "force_intent": "system",  # Use lightweight LLM
        "memory": memory,
        "user_id": user_id
    })

    return {
        "text": llm_result["text"],
        "provider": llm_result["provider"],
        "task_type": "web_fetch",
        "metadata": {"urls": urls, "cached": result.get("cached", False)}
    }
```

**Security Controls (SSRF Prevention):**
```python
# Blocked IP ranges
BLOCKED_IP_RANGES = [
    '10.0.0.0/8',        # Private networks
    '172.16.0.0/12',     # Private networks
    '192.168.0.0/16',    # Private networks
    '127.0.0.0/8',       # Loopback
    '169.254.0.0/16',    # Link-local & Cloud metadata (AWS/GCP)
]

# Domain resolution and IP blocking
ip = socket.gethostbyname(domain)
if ip in any_blocked_range:
    return False, "Access to private network addresses is not allowed."

# HTTPS-only enforcement
if parsed.scheme != 'https':
    return False, "Only HTTPS URLs are supported for security reasons."
```

**Content Extraction (BeautifulSoup):**
```python
# Remove unwanted elements
for tag in ['script', 'style', 'iframe', 'nav', 'footer', 'aside']:
    element.decompose()

# Extract from main content containers
for selector in ['article', 'main', '[role="main"]', '.content']:
    main_content = soup.find(selector)

# Clean and format text
lines = [line.strip() for line in content_text.split('\n') if line.strip()]
content_text = '\n'.join(lines)
```

**Key Files:**
- `backend/core/web_fetch_service.py` - Core fetching, caching, extraction logic
- `backend/core/router.py` - Web fetch intent routing (lines 1324-1468)
- `backend/core/intent_classifier.py` - URL pattern detection (lines 447-465)
- `backend/migrations/032_add_web_fetch_cache.py` - Cache table creation
- `backend/scripts/cleanup_web_cache.py` - Expired cache cleanup script
- `backend/requirements.txt` - beautifulsoup4==4.12.3, lxml==5.1.0

**Database Schema:**
```sql
CREATE TABLE web_fetch_cache (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    url TEXT NOT NULL,
    url_hash TEXT NOT NULL,       -- SHA-256 hash for fast lookup
    title TEXT,
    content TEXT NOT NULL,
    metadata TEXT,                 -- JSON: {word_count, content_length}
    fetched_at DATETIME NOT NULL,
    expires_at DATETIME NOT NULL,  -- fetched_at + 1 hour
    content_hash TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Performance indexes
CREATE INDEX idx_web_fetch_cache_user_id ON web_fetch_cache(user_id);
CREATE INDEX idx_web_fetch_cache_url_hash ON web_fetch_cache(url_hash);
CREATE INDEX idx_web_fetch_cache_expires_at ON web_fetch_cache(expires_at);
```

**Rate Limiting:**
- 50 requests per hour per user
- Tracked in `feature_provider_usage_logs` with `provider_type='web_fetch'`
- Error: "Rate limit exceeded: 50 requests per 1 hour(s)"

**Configuration (web_fetch_service.py):**
```python
REQUEST_TIMEOUT = 10                    # seconds
MAX_CONTENT_SIZE = 5 * 1024 * 1024     # 5MB
CACHE_TTL_SECONDS = 3600               # 1 hour
RATE_LIMIT_MAX_REQUESTS = 50
RATE_LIMIT_WINDOW_HOURS = 1
```

**Example Queries:**
- "https://example.com/article" → Fetch and summarize
- "What does this article say? https://..." → Extract and answer question
- "Compare: https://site1.com https://site2.com" → Fetch both and compare

**Example Output:**
```
The article discusses three main approaches to AI safety: constitutional AI,
reinforcement learning from human feedback (RLHF), and interpretability research.
Each method has distinct advantages and limitations...

via GPT-4o-mini · Web Fetch
```

**Test Coverage:** 28 tests covering:
- URL validation (HTTPS, private IP blocking, localhost blocking)
- Content fetching (timeout, network errors, size limits)
- Caching (hit/miss scenarios)
- Rate limiting (under/at/over limit)
- Content extraction (HTML parsing, metadata)
- Multi-URL support (parallel fetching, partial failures)
- Response formatting (single/multi-URL)

**Maintenance:**
Run cache cleanup script daily via cron:
```bash
# Crontab entry
0 2 * * * /usr/bin/python3 /path/to/backend/scripts/cleanup_web_cache.py
```

**Related Documentation:** [[Web Fetch Integration]], [[Lightweight LLM System Intent]], [[Security Best Practices]]

### 5. Fallback Provider Support (Migration 009)
- Users can configure a fallback provider per intent
- Router automatically switches to fallback when primary is unhealthy
- UI: Primary + Fallback dropdowns in Routing Settings

**Key Files:**
- `backend/core/memory/intents.py` - Added `fallback_provider_id` parameter
- `backend/core/router.py` - Fallback selection logic
- `frontend/src/components/settings/RoutingSettings.svelte` - Fallback UI

### 6. Circuit Breaker Cooldown (Migration 010)
- Configurable cooldown period per provider (1-1440 minutes, default: 60)
- After cooldown, circuit breaker enters "half-open" state and retries
- Prevents permanent provider blacklisting

**Key Files:**
- `backend/core/memory/providers.py` - Cooldown tracking
- `backend/core/router.py` - Half-open state logic
- `frontend/src/components/settings/AIProvidersSettings.svelte` - Cooldown config

### 7. TTS Text Chunking
- OpenAI TTS has 4096 character limit
- Automatically chunks long text at sentence boundaries
- Concatenates audio chunks seamlessly

**Key Files:**
- `backend/voice/tts_openai.py` - `_chunk_text()` and updated `synthesize()`

### 8. Automatic Database Migrations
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

**Last Updated**: 2026-01-10
**Maintained by**: Claude Code sessions

---

## 🆕 Recent Updates (January 2026)

### API Key Authentication (Issue #239)

**What Changed**: Added API key system for Siri Shortcuts and programmatic access.

**Key Files**:
- `backend/routes/api_key_routes.py` - API key CRUD endpoints
- `backend/auth/password.py` - Dual authentication (@require_auth decorator)
- `frontend/src/components/Settings.svelte` - API key management UI

**Database**:
```sql
CREATE TABLE api_keys (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    key_hash TEXT NOT NULL,      -- bcrypt hash
    name TEXT NOT NULL,
    created_at TIMESTAMP,
    last_used_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**API Key Format**: `theo_<64_hex_characters>`

**Authentication Flow**:
1. `@require_auth()` decorator checks Authorization header
2. If starts with `theo_` → API key authentication path
3. Otherwise → Session token authentication path
4. Both work on all protected endpoints

**Important**: 
- API keys displayed only once upon creation
- Stored as bcrypt hashes (never plaintext)
- Last used timestamp updated on each use
- Create/delete only via session token (not API key)


### User Management System (Issue #219)

**What Changed**: Added comprehensive multi-user support with role-based access control and complete data isolation.

**Key Files**:
- `backend/routes/user_management_routes.py` - User CRUD endpoints (admin only)
- `backend/routes/auth_routes.py` - Login, logout, password change
- `backend/routes/memory_routes.py` - Updated with `@require_auth` decorator
- `backend/auth/password.py` - Password hashing, validation, session management
- `backend/migrations/029_add_user_name_email.py` - User profile fields
- `frontend/src/routes/Login.svelte` - Login UI
- `frontend/src/routes/UserManagement.svelte` - Admin user management UI

**Database**:
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    name TEXT,                    -- Added in Migration 029
    email TEXT,                   -- Added in Migration 029
    is_admin BOOLEAN DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE auth_sessions (
    token TEXT PRIMARY KEY,
    user_id INTEGER NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Authentication Flow**:
1. User submits credentials to `/api/auth/login`
2. Password validated against bcrypt hash
3. Session token generated (UUID) and stored with expiration
4. Token returned to frontend, stored in localStorage
5. All protected routes check `Authorization: Bearer <token>` header
6. `@require_auth` decorator validates token and sets `request.current_user`

**Data Isolation**:
All user data is scoped via `user_id` foreign keys:
- Memories (facts, preferences, goals, context)
- Chat sessions and turns
- API keys
- Intents and routing preferences
- Feature providers (M365, WHOOP credentials)
- System settings and mode configurations
- Proactive notification settings
- Session folders and routines

**Password Security**:
- Bcrypt hashing with automatic salt
- Strength requirements:
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one digit
  - At least one special character
- Change password requires current password verification

**User Roles**:
- **Admin**: Full access including user management page
- **Standard User**: Access to own data only, cannot manage users

**Test User Cleanup**:
Automatic cleanup removes test users on deployment:
- Located in `backend/db_backup.py` → `cleanup_test_users_silent()`
- Runs after migrations during app startup
- Removes users matching: `testuser_*`, `testuser`, `voicetest_user`
- Safely handles missing tables for backwards compatibility
- Cleans up all related data (sessions, API keys, memories, etc.)

**Important Patterns**:
```python
# Protected route with authentication
@memory_bp.route("/memories", methods=["GET"])
@require_auth(lambda: MemoryStore(Config.DATABASE_URL))
def list_memories():
    user_id = request.current_user['id']
    memories = memory.list_memories(user_id)
    return jsonify(memories)

# Admin-only route
@user_mgmt_bp.route("/users", methods=["GET"])
@require_auth(lambda: MemoryStore(Config.DATABASE_URL))
def list_users():
    if not request.current_user.get('is_admin'):
        return jsonify({'error': 'Admin access required'}), 403
    # ... admin logic
```

**Testing**:
- All 1170 tests passing (100% success rate)
- 18 memory route tests updated with auth fixtures
- 13 voice route tests updated with auth fixtures  
- Password strength validation tests
- User CRUD operation tests

**Migration Path**:
- Existing installations: Default user (ID: 1) is admin
- New installations: Default admin created automatically
- Migration 029 adds name/email columns without breaking changes


### Context-Aware Planning

**What Changed**: Planning service with weather, traffic, calendar enrichment.

**Key Files**:
- `backend/core/planning_service.py` - Activity analysis and enrichment
- `backend/core/actions/planning_handlers.py` - Planning action handler
- `backend/core/weather_service.py` - OpenWeather API integration
- `backend/core/traffic_service.py` - HERE Maps traffic API
- `backend/routes/planning_routes.py` - Planning API endpoints

**Intent Detection**:
Planning intent now requires **explicit** request language (as of latest update):
- "Let's plan a trip"
- "Can you help me schedule..."
- "I need to plan..."

**No longer triggers** on casual conversation:
- ❌ "I'm going to the gym tomorrow" (too casual)
- ✅ "Let's plan my gym visit tomorrow" (explicit)

This change reduced false positives from planning intent detection.

**Planning Flow**:
1. User requests planning with explicit language
2. `planning_service.analyze_activity()` extracts location/time
3. Fetch enrichment data (weather, traffic, calendar conflicts)
4. Create confirmation with enriched context
5. User approves → Calendar event created with all context

### Empty Message Filtering

**What Changed**: Anthropic provider now filters empty messages.

**Why**: Siri shortcuts sometimes sent empty content arrays causing API errors.

**Fix** (`backend/providers/anthropic.py`):
```python
# Both chat() and stream_chat() methods:
for m in messages:
    if not m.get("content") or not m.get("content").strip():
        continue  # Skip empty messages
```

### Planning Intent Detection Improvements

**What Changed**: Made planning intent detection more conservative.

**Before** (too broad):
```python
planning_keywords = ["going to", "heading to", "visiting", ...]
# Triggered on: "I'm going to the gym" ❌
```

**After** (explicit only):
```python
explicit_planning_patterns = [
    r'\b(plan|schedule|organize|set up)\s+',
    r'\b(let\'?s|can you|help me)\s+(plan|schedule)',
    r'\bi need a plan',
]
# Only triggers on explicit requests ✅

### Microsoft 365 Tasks Integration (Issue #291)

**What Changed**: Full integration with Microsoft To Do API for task management.

**Key Files**:
- `backend/actions/m365_provider.py` - Added 5 task methods (read, create, update, complete, delete)
- `backend/core/actions/task_handlers.py` - Task-specific action handlers with LLM summarization
- `backend/core/intent_classifier.py` - Task intent patterns with false positive prevention
- `backend/core/action_router.py` - Registered task handlers
- `backend/core/router.py` - Added TASK_INTENTS hardcoded list (workaround for Issue #216)
- `backend/core/confirmation_manager.py` - Task confirmation workflow
- `backend/core/routines/executor.py` - Added 5 task actions for routines
- `frontend/src/components/settings/RoutinesSettings.svelte` - Task action UI options

**OAuth Scope**: Added `Tasks.ReadWrite` to M365 OAuth SCOPES list in `backend/auth/m365_oauth.py`

**Natural Language Triggers**:
- "Add a task: Call Mom tomorrow"
- "Today's tasks"
- "This week's tasks"
- "Mark 'Brendan - Gym' as complete"

**Output Format**: Routes through lightweight LLM for summarization
```
"You have 1 task due this week. You need to get to the gym with Brendan, due January 7th, 2026."
via Action Router · Read tasks week
```

**Critical Fixes Required**:

1. **DateTime Parsing Issue** - Microsoft returns 7-decimal timestamps, Python supports only 6:
```python
# backend/core/actions/task_handlers.py (lines 20-63)
def parse_m365_task_datetime(date_str: str) -> datetime:
    """Parse Microsoft To Do datetime strings which can have 7 decimal places."""
    # Truncate fractional seconds to 6 digits: 2026-01-07T00:00:00.0000000
    if len(fractional) > 6:
        fractional = fractional[:6]
```

2. **Invalid $select Parameter** - Microsoft To Do API doesn't support $select (unlike Calendar/Email APIs):
```python
# backend/actions/m365_provider.py (lines 758-761)
# Note: Microsoft To Do API doesn't support $select parameter
params = {"$top": 100}  # NO $select like Calendar/Email
```

3. **Routing to ActionRouter** - Task intents not in database yet, need hardcoded list:
```python
# backend/core/router.py (lines 1322-1329)
TASK_INTENTS = ["read_tasks", "read_tasks_today", "read_tasks_week",
                "create_task", "complete_task", "update_task", "delete_task"]
all_action_intents = action_intents + TASK_INTENTS
```

**Confirmation Flow**:
```python
# backend/core/actions/task_handlers.py (lines 388-402)
return {
    "text": f"{confirmation_msg}\n\nI've created a confirmation request.",
    "provider": "action_router",
    "model": None,
    "task_type": "create_task",
    "metadata": {
        "confirmation_id": confirmation["confirmation_id"],
        "action_id": confirmation["action_id"],
        "requires_confirmation": True,
        "confirmation_message": confirmation_msg,
        "expires_at": expires_at,
        "action_type": "create_task",
        "action_category": "task"
    }
}
```

**Routines Integration**:
Tasks are available in automated workflows with 5 action types:
- `tasks_read` - Show all tasks
- `tasks_today` - Show tasks due today
- `tasks_week` - Show tasks due this week
- `create_task` - Create a new task
- `complete_task` - Mark task as complete

Example "Good Morning" routine can now include task summary alongside calendar, weather, and email.

**Database Schema**: Uses existing `m365_tokens` table, no new tables required.

**LLM Summarization**:
- Routes through lightweight LLM provider for friendly task summaries
- Fallback to basic format if LLM API call fails
- Consistent with email handler behavior

**Important Notes**:
- Microsoft To Do API has different parameter support than Calendar/Email APIs (no $select)
- 7-decimal timestamp format requires custom parsing helper
- Task intents currently hardcoded in router.py until database migration (Issue #216)
- All task operations require M365 connection with Tasks.ReadWrite scope
```

**Location**: `backend/core/intent_classifier.py` lines 309-322

### Voice Provider Singleton Pattern

**What Changed**: Voice routes now use app-level provider_registry singleton.

**Problem**: Creating new ProviderRegistry instances caused "API key not configured" errors.

**Solution** (`backend/routes/voice_routes.py`):
```python
# BEFORE (broken):
registry = ProviderRegistry(memory)  # New instance

# AFTER (fixed):
from app import provider_registry  # Use singleton
```

### Database Audit Feature (Issue #290) - January 5, 2026

**What Changed**: Admin-only interface to inspect all conversation sessions and turns, plus full LLM request context capture for debugging.

**Key Files**:
- `backend/routes/audit_routes.py` - Audit API endpoints (NEW - 445 lines)
- `backend/core/memory/schema.py` - Added `full_request_context` column
- `backend/migrations/021_add_full_request_context.py` - Migration (NEW)
- `frontend/src/components/settings/DatabaseAuditSettings.svelte` - Audit UI (NEW - 774 lines)
- `backend/core/router.py` - Captures full request context in streaming and non-streaming responses
- `backend/routes/message_routes.py` - Passes through full_request_context in streaming case

**Features**:
1. **Session List**: View all conversations with filtering (mode, date range, user), pagination
2. **Turn Viewer**: Inspect individual conversation turns with full metadata
3. **Full LLM Request Context**: Expandable view of exact message array sent to LLM
4. **Statistics Dashboard**: Database stats (sessions, turns, providers, models, intents)

**Full Request Context Capture**:
Every assistant turn now stores the complete message array sent to the LLM:
```python
full_request_context = [
  {"role": "system", "content": "You are THEO..."},
  {"role": "user", "content": "Previous message"},
  {"role": "assistant", "content": "Previous response"},
  {"role": "user", "content": "Current message"}
]
```

**Data Flow**:
1. Router builds: `context.build(session_id, user_text)` → `messages`
2. Router captures: `full_request_context = [{"role": "system", "content": system_prompt}] + messages`
3. Returns in response dict: `{"text": ..., "full_request_context": full_request_context}`
4. Context manager extracts: `full_request_context = assistant_text.get("full_request_context")`
5. Stored as JSON: `sessions.save_turn(..., full_request_context=context)`
6. Audit API returns: `json.loads(row["full_request_context"])`
7. Frontend displays: Expandable panel with role-based color coding

**Access Control**: All endpoints require `is_admin(memory, user)` - admin-only feature

**Use Cases**:
- Debug unexpected LLM responses by viewing exact context sent
- Verify system prompts are correct
- Identify missing conversation context
- Audit prompts being sent to LLMs
- Troubleshoot hallucinations or context issues

### Testing Updates

**Current Status**:
- **779 tests passing** (100%)  ← Updated from 752
- Coverage: 51%

**Recent Test Additions**:
1. **Database Audit tests** - 27 total (25 audit routes + 2 full_request_context)
2. Planning handler tests - Updated to expect `None` for missing location/time
3. Voice route tests - Updated mocking for singleton pattern
4. Message route tests - Updated for empty text validation
5. API key route tests - 9 new tests for API key CRUD

**Test Structure**:
```
backend/tests/
├── routes/
│   ├── test_audit_routes.py        # Database audit tests (27 tests)
│   ├── test_api_key_routes.py      # API key CRUD tests
│   ├── test_voice_routes.py        # Voice TTS/STT tests
│   ├── test_message_routes.py      # Chat endpoint tests
│   └── ...
├── core/
│   └── actions/
│       ├── test_planning_handlers.py  # Planning tests
│       └── ...
└── conftest.py                      # Shared fixtures
```

**Key Fixtures**:
- `auth_headers` - Authorization header with valid session token
- `test_user` - Default test user (id=1)
- `auth_token` - Valid auth token string

### Deployment Notes

**AWS IAM Permissions**: ECS deployment requires:
```json
{
  "Effect": "Allow",
  "Action": [
    "ecs:DescribeTaskDefinition",
    "ecs:RegisterTaskDefinition", 
    "ecs:UpdateService"
  ],
  "Resource": "*"
}
```

Note: Task definition operations require `Resource: "*"` (AWS limitation).

### Debug Logging

**Siri Shortcuts**: Added debug logging to streaming endpoint:
```python
# backend/routes/message_routes.py:58
logging.info(f"[STREAM] Received - text: '{text}', params: {dict(request.args)}")
```

Check logs when troubleshooting Siri integration issues.

---

## ⚡ Quick Commands

### Reset Everything
```bash
# Backend
cd backend
rm theo.db
python app.py  # Creates fresh DB with migrations

# Frontend  
cd frontend
rm -rf node_modules package-lock.json
npm install
```

### Run Specific Tests
```bash
cd backend

# API key tests
pytest tests/routes/test_api_key_routes.py -v

# Planning tests
pytest tests/core/actions/test_planning_handlers.py -v

# All route tests
pytest tests/routes/ -v

# With coverage
pytest --cov=routes --cov=core --cov-report=html
```

### Check Recent Changes
```bash
# Last 10 commits
git log --oneline -10

# Recent file changes
git diff HEAD~5 --stat

# Who changed what
git blame backend/core/intent_classifier.py
```

---

## 🔍 Debugging Tips

### API Key Issues

1. **Check format**: Must start with `theo_`
2. **Check hash**: Stored as bcrypt in `api_keys` table
3. **Check logs**: `[AUTH]` prefix shows authentication flow
4. **Test endpoint**: `curl -H "Authorization: Bearer theo_xxx" http://localhost:1066/api/chat`

### Planning Intent False Positives

1. **Check patterns**: `backend/core/intent_classifier.py` lines 309-322
2. **Test classification**: Add logging to `classify()` method
3. **Verify triggers**: Should only fire on explicit "plan", "schedule", "organize"

### Empty Message Errors

1. **Check Anthropic provider**: Lines 45-46, 110-111 in `backend/providers/anthropic.py`
2. **Check content filtering**: Should skip messages with empty/whitespace content
3. **Inspect request**: Look for `[STREAM]` logs showing received parameters

### Voice Issues

1. **Check singleton**: `voice_routes.py` should import `from app import provider_registry`
2. **Verify OpenAI config**: Provider registry must have OpenAI provider with API key
3. **Test directly**: `curl http://localhost:1066/api/voice/tts/test`

---

## 📝 Common Patterns

### Adding a New Route

1. Create blueprint file in `backend/routes/`
2. Add `@require_auth()` decorator for protected endpoints
3. Register blueprint in `backend/app.py`
4. Create tests in `backend/tests/routes/`
5. Update API Reference wiki

### Adding a New Migration

1. Create `backend/migrations/migration_XXX_description.py`
2. Implement `run_migration(cursor)` function
3. Migration runs automatically on app startup
4. Test with fresh database

### Adding a New Intent

1. Add keywords to `backend/core/intent_classifier.py`
2. Add intent to `INTENT_PROVIDER_MAPPING` in `backend/core/router.py`
3. Test classification with various inputs
4. Update documentation

---

**Last Updated**: January 5, 2026

