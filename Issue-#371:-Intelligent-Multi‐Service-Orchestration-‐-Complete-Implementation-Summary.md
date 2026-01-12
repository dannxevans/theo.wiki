# Issue #371: Intelligent Multi-Service Orchestration - Complete Implementation Summary

**Status**: Phase 1-3 Complete - Phase 4-5 Planned 📋

**Date**: January 12, 2026

**Branch**: [modest-swanson](https://github.com/dannxevans/theo/tree/modest-swanson) (includes failed phase 4) & [Agentic-Ph3](https://github.com/dannxevans/theo/tree/Agentic-Ph3) (phase 3 stable)

**Commits**: 5cca799 → ae795c2

---

## References

* [Initial Requirements](https://github.com/dannxevans/theo/issues/371)
* [Phase 3 Implementation Notes](https://github.com/dannxevans/theo/wiki/%23371-Phase-3:-Orchestration-Intents-%E2%80%90-Implementation-Notes)
* [LLM-First Implementation](https://github.com/dannxevans/theo/wiki/%23371:-Intelligent-Multi%E2%80%90Service-Orchestration-%E2%80%90-LLM%E2%80%90First-Implementation)
* [Requirements Checklist](https://github.com/dannxevans/theo/wiki/%23371-Requirements-Checklist)

---

## Executive Summary

Issue #371 implements **Agentic AI** capabilities in THEO, enabling intelligent multi-service orchestration where THEO can coordinate data from multiple services (calendar, weather, traffic, etc.) to provide contextual, actionable responses instead of requiring users to manually query each service separately.

**Key Achievement**: THEO can now answer complex queries like *"Find a good time for shopping when it's sunny this week"* by:
1. Analyzing user intent and identifying relevant services
2. Querying calendar for availability and weather for forecasts (in parallel)
3. Synthesizing a natural language response with recommendations
4. Optionally proposing actions (e.g., creating calendar events) for user approval

**User Control**: Full enable/disable toggle in Settings → Health Monitor → Advanced → "Disable Agentic AI"

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Phase 1: Service Registry & Orchestrator Core](#phase-1-service-registry--orchestrator-core)
3. [Phase 2: Service Planning & Context Gathering](#phase-2-service-planning--context-gathering)
4. [Phase 3: Orchestration Intent System](#phase-3-orchestration-intent-system)
5. [Enable/Disable Agentic AI](#enabledisable-agentic-ai)
6. [User Experience](#user-experience)
7. [Performance Metrics](#performance-metrics)
8. [Phase 4: Action Confirmation & Execution (Planned)](#phase-4-action-confirmation--execution-planned)
9. [Phase 5: Enhancements (Planned)](#phase-5-enhancements-planned)
10. [Testing & Validation](#testing--validation)
11. [Technical Reference](#technical-reference)

---

## Architecture Overview

### Three-Phase Orchestration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  User Query: "Find a good time for shopping when it's sunny"   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 1: Intent Reasoning (Intent Reasoning Engine)            │
│  - Analyzes query using LLM                                      │
│  - Extracts entities (activities, locations, datetimes)         │
│  - Identifies service signals (calendar: 0.9, weather: 0.8)     │
│  - Decides: should_orchestrate = true                           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 2: Service Planning (Orchestrator - Planning)            │
│  - LLM generates service query plan                              │
│  - Queries: calendar.get_upcoming_events(days_ahead=7)          │
│           weather.get_forecast(location="home")                 │
│  - Executes queries in parallel                                 │
│  - Returns: {calendar: [...events...], weather: {...forecast}}  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 3: Response Synthesis (Orchestrator - Synthesis)         │
│  - LLM transforms raw data into natural language                │
│  - Response: "Saturday at 10:30am looks perfect. You're free    │
│    before your gym at 2pm, and forecast shows clear skies."     │
│  - Optional: Proposes action (create calendar event)            │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 4: User Confirmation (Planned)                           │
│  - Displays: "Add 'Shopping' to your calendar?"                 │
│  - Buttons: [Approve] [Reject]                                  │
│  - On Approve: Creates calendar event via M365                  │
└─────────────────────────────────────────────────────────────────┘
```

### Key Components

**Backend:**
- `backend/core/orchestration/orchestrator.py` - Core orchestration engine
- `backend/actions/action_registry.py` - Service provider registry
- `backend/core/intent_reasoning.py` - Intent classification with orchestration recommendations
- `backend/core/router.py` - Request routing with orchestration decision logic

**Frontend:**
- Settings → Intents - View/configure orchestration intents
- Settings → Routing Rules - Configure which LLMs handle planning/synthesis
- Settings → Health Monitor → Advanced - Enable/disable Agentic AI

---

## Phase 1: Service Registry & Orchestrator Core

**Commit**: `5cca799`
**Objective**: Establish foundation for multi-service orchestration

### What Was Built

#### 1. Action Provider Registry
**File**: `backend/actions/action_registry.py`

Central registry for all action providers (M365, weather, traffic, etc.):
- Discovers providers dynamically from `backend/actions/` directory
- Provides capability-based lookup (e.g., "read_calendar", "get_weather")
- Supports OAuth providers with automatic token refresh

**Key Methods**:
```python
load_providers(user_id)                    # Load all available providers
get_providers_by_capability(capability)    # Find providers supporting specific action
```

#### 2. Orchestrator Core
**File**: `backend/core/orchestration/orchestrator.py`

Main orchestration engine with three-phase architecture:
- **Decision Phase**: `should_orchestrate()` - Determines if orchestration needed
- **Execution Phase**: `orchestrate()` - Coordinates service queries
- **Pattern Matching**: Safety net for common scheduling queries

**Orchestration Triggers**:
- **LLM-based**: Intent Reasoning Engine recommends orchestration
- **Pattern-based**: Queries matching "find a time", "when should I", etc.
- **Entity-based**: Activities + vague datetimes (e.g., "this week")

#### 3. Router Integration
**File**: `backend/core/router.py` (lines ~1028-1108)

Added orchestration check before normal routing:
```python
if reasoning_result and not skip_orchestration:
    orch_decision = orchestrator.should_orchestrate(reasoning_result)
    if orch_decision.should_orchestrate:
        orch_result = orchestrator.orchestrate(...)
        return orch_result
```

**Infinite Loop Prevention**: `_skip_orchestration` flag prevents recursive orchestration.

### Integration Points

**Works With**:
- Intent Reasoning Engine (#363) - Provides service signals and entities
- Action Router - Uses existing M365, weather, traffic providers
- Memory System - Stores user facts (home location, preferences)

**Dependencies**:
- M365 integration for calendar queries
- OpenWeather API for weather data
- HERE Maps API for traffic/routing

---

## Phase 2: Service Planning & Context Gathering

**Commit**: `04613fa`
**Objective**: Implement LLM-first service planning and parallel data gathering

### What Was Built

#### 1. LLM-Powered Service Planning
**Method**: `_plan_services()` (orchestrator.py:333-450)

Uses LLM to generate structured service query plan:

**Input**: User query + Intent Reasoning output
```json
{
  "query": "Find a good time for shopping when it's sunny",
  "entities": ["shopping", "this week"],
  "service_signals": {"calendar": 0.9, "weather": 0.8}
}
```

**LLM Output**: JSON service plan
```json
{
  "services_to_query": [
    {
      "service": "calendar",
      "method": "get_upcoming_events",
      "params": {"days_ahead": 7}
    },
    {
      "service": "weather",
      "method": "get_forecast",
      "params": {"location": "home"}
    }
  ],
  "reasoning": "Need calendar to find free slots and weather to identify sunny days"
}
```

**Why LLM Planning**: Enables dynamic, context-aware service selection instead of hardcoded rules.

#### 2. Parallel Service Execution
**Method**: `_gather_service_data()` (orchestrator.py:452-600)

Executes service queries in parallel using Python's `concurrent.futures`:
```python
with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    futures = {executor.submit(execute_query, svc): svc for svc in services}
    for future in concurrent.futures.as_completed(futures):
        # Collect results as they complete
```

**Performance**: Multiple services queried simultaneously, reducing total time.

#### 3. Context Enrichment
**Method**: `_resolve_location_alias()` (orchestrator.py:1157-1202)

Resolves location aliases using memory:
- "home" → "8 Harefields Way, Wirral. CH494SB"
- "work" → Stored work address
- "favorite cafe" → Stored location

**Why**: Enables natural language queries without explicit addresses.

#### 4. Message Footer Attribution
**Commit**: `59c0950` (Phase 2 follow-up)

Added model attribution to orchestration responses:
```
via GPT-5.2 · OpenAI · Orchestration
```

Shows which model synthesized the response (not which planned it).

### User Experience Improvements

**Before Phase 2**:
- User: "Find time for shopping when sunny"
- System: *Uses hardcoded service selection*
- Response: May query wrong services or miss context

**After Phase 2**:
- User: "Find time for shopping when sunny"
- System: *LLM intelligently selects calendar + weather*
- Response: *Considers availability and weather in synthesis*
- Footer: Shows which LLM synthesized the response

---

## Phase 3: Orchestration Intent System

**Commit**: `ae795c2`
**Objective**: Make orchestration LLM routing configurable via UI

### What Was Built

#### 1. Intent Categorization System
**Migration**: `033_add_category_to_intents.py`

Added `category` field to intents table:
- `"user"` - User-defined intents (fully editable)
- `"action"` - Action intents (hidden from routing UI)
- `"orchestration"` - System orchestration intents (read-only, routable)

**Why**: Allows orchestration intents to appear in UI without being editable.

#### 2. Two New System Intents
**Function**: `seed_orchestration_intents()` (backend/core/memory/intents.py:465-532)

Created dedicated orchestration intents:

**`system_orchestration_planning`**
- Purpose: Phase 2 service planning (which services to query)
- Priority: 95 (high system priority)
- Default Routing: GPT-4o-mini (primary), Claude Haiku (fallback)

**`system_orchestration_synthesis`**
- Purpose: Phase 3 response synthesis (convert data to natural language)
- Priority: 95 (high system priority)
- Default Routing: GPT-4o-mini (primary), Claude Haiku (fallback)

**Why Two Intents**: Users may want different models for:
- Planning: Fast, cheap (GPT-4o-mini)
- Synthesis: High quality (GPT-5.2 or Claude Sonnet)

#### 3. Orchestrator Routing Updates
**File**: `backend/core/orchestration/orchestrator.py`

Changed from hardcoded "system" intent to new orchestration intents:
```python
# Planning (line 366):
"force_intent": "system_orchestration_planning"

# Synthesis (line 1336):
"force_intent": "system_orchestration_synthesis"
```

**Impact**: Orchestrator respects user-configured routing preferences.

#### 4. Frontend UI Updates

**Intents Settings Page** (IntentsSettings.svelte:419-448)
- New "Orchestration Intents" section
- Read-only cards with "System" badge
- Link to Routing Rules for configuration

**Routing Rules Page** (RoutingSettings.svelte:54)
- Shows orchestration intents in routing dropdown
- Users can select Primary and Fallback providers
- Changes take effect immediately

### Performance Optimization

**Tested Configurations**:

| Configuration | Intent Reasoning | Planning | Synthesis | Total |
|--------------|------------------|----------|-----------|-------|
| All Sonnet 4.5 | 12.4s | 1.8s | 5.5s | ~20.5s |
| Haiku + 4o-mini + Sonnet | 2.7s | 2.0s | 5.4s | ~10.4s |
| **Haiku + 4o-mini + GPT-5.2** | **2.2s** | **1.9s** | **3.2s** | **~7.6s** |

**Recommended Configuration** (63% faster):
- Intent Reasoning (System intent): Claude Haiku 4.5
- Orchestration Planning: GPT-4o-mini
- Orchestration Synthesis: GPT-5.2

---

## Enable/Disable Agentic AI

**Added**: January 12, 2026
**Location**: Settings → Health Monitor → Advanced → "Disable Agentic AI"

### Purpose

Allows users to completely disable orchestration and multi-service coordination, reverting THEO to pre-#371 behavior (standard single-LLM routing).

### Implementation

**Backend** (router.py:1035-1041):
```python
# Check if agentic AI is disabled (user preference)
user_id_for_pref = normalize_user_id(context.get("user_id"))
agentic_disabled = memory.get_user_preference(user_id_for_pref, "agentic_ai_disabled", "false") == "true"

if agentic_disabled:
    logging.info("[ROUTER] Agentic AI disabled by user preference - skipping orchestration")
    skip_orchestration = True
```

**Frontend** (HealthMonitorSettings.svelte:769-781):
- Checkbox in Advanced section
- Loads preference on mount via `getUserPreference("agentic_ai_disabled")`
- Saves via `setUserPreference()` when toggled
- Shows description explaining what gets disabled

**Preference Storage**:
- Key: `agentic_ai_disabled`
- Type: String ("true" or "false")
- Default: "false" (agentic AI enabled)
- Scope: Per-user

### Behavior When Disabled

**With Agentic AI Disabled**:
- ❌ No orchestration triggered
- ❌ No multi-service coordination
- ❌ No pattern-based orchestration triggers
- ✅ Standard LLM routing works normally
- ✅ All other THEO features work (memory, voice, etc.)

**With Agentic AI Enabled** (default):
- ✅ Orchestration triggers for complex queries
- ✅ Multi-service coordination
- ✅ Contextual, actionable responses

**Log Message**: `[ROUTER] Agentic AI disabled by user preference - skipping orchestration`

---

## User Experience

### Example Orchestration Flows

#### Example 1: Find Optimal Time (Weather + Calendar)

**User Query**: *"Find a good time for shopping when it's sunny this week"*

**System Process**:
1. **Intent Reasoning**: Detects scheduling + weather dependency → `should_orchestrate: true`
2. **Service Planning**: Decides to query calendar (7 days) + weather (home location)
3. **Context Gathering**: Queries both services in parallel (~0.8s)
4. **Synthesis**: Generates natural response with specific recommendation

**Response**:
```
Saturday January 17th at 10:30am looks perfect. You're free before your
gym session at 2pm, and the forecast shows bright conditions with scattered
clouds - good lighting for shopping.

via GPT-5.2 · OpenAI · Orchestration
```

**Total Time**: ~7.6 seconds (with optimal configuration)

#### Example 2: Contextual Planning (Calendar + Weather + Traffic)

**User Query**: *"When should I leave for the airport tomorrow?"*

**System Process**:
1. Queries calendar for "airport" event
2. Queries traffic for route to airport
3. Queries weather for driving conditions
4. Synthesizes recommendation with departure time

**Response**:
```
Your flight is at 2pm tomorrow. With current traffic patterns, I recommend
leaving by 11:30am. The M53 to M56 typically takes 45 minutes, plus allow
30 minutes for parking and check-in. Weather looks clear - no delays expected.

via GPT-5.2 · OpenAI · Orchestration
```

#### Example 3: Standard Query (No Orchestration)

**User Query**: *"What's the weather today?"*

**System Process**:
1. **Intent Reasoning**: Single service query → `should_orchestrate: false`
2. **Standard Routing**: Routes to weather intent → weather provider

**Response**:
```
Currently 9°C in Wirral with scattered clouds. Feels like 6°C.
Humidity at 87%, winds 5 m/s from the west.

via Weather · OpenWeather
```

**Total Time**: ~1-2 seconds (no orchestration overhead)

---

## Performance Metrics

### Orchestration Performance

**Typical Complex Query**: *"Find a good time for shopping when sunny"*

| Phase | Default (Sonnet) | Optimized (Mixed) | Improvement |
|-------|------------------|-------------------|-------------|
| Intent Reasoning | 12.4s | 2.2s | 82% faster |
| Service Planning | 1.8s | 1.9s | ~same |
| Context Gathering | 0.8s | 0.8s | ~same |
| Response Synthesis | 5.5s | 3.2s | 42% faster |
| **Total** | **20.5s** | **7.6s** | **63% faster** |

### Service Query Performance

**Parallel Execution** (ThreadPoolExecutor, max_workers=5):
- Calendar query: ~150ms
- Weather query: ~180ms
- Traffic query: ~200ms

**Total Parallel Time**: ~200ms (vs ~530ms sequential)

### LLM Token Usage

**Typical Orchestration**:
- Intent Reasoning: ~800 input, ~150 output
- Service Planning: ~1200 input, ~200 output
- Response Synthesis: ~2500 input, ~200 output

**Total Tokens**: ~5050 tokens per orchestration

---

## Phase 4: Action Confirmation & Execution (Planned)

**Status**: Not Implemented (Phase 4 in progress had issues, reverted to Phase 3)
**Objective**: Enable users to approve/reject orchestration-proposed actions

### Planned Features

#### 1. Action Proposal System
When orchestration synthesis proposes an action:
```json
{
  "response": "Saturday at 10:30am looks perfect...",
  "proposed_actions": [
    {
      "type": "create_calendar_event",
      "summary": "Shopping",
      "params": {
        "subject": "Shopping",
        "start_time": "2026-01-17T10:30:00",
        "end_time": "2026-01-17T12:00:00",
        "location": "Wirral",
        "description": "Good weather expected"
      }
    }
  ]
}
```

#### 2. Frontend Confirmation Cards
Display approval card in chat:
```
┌─────────────────────────────────────────────┐
│ 📅 CALENDAR Approval                        │
├─────────────────────────────────────────────┤
│ Add 'Shopping' to your calendar?            │
│                                             │
│ Saturday, January 17 at 10:30am - 12:00pm  │
│ Location: Wirral                           │
│                                             │
│ [✓ Approve]  [× Reject]                    │
│                                             │
│ Expires in 23 hours                         │
└─────────────────────────────────────────────┘
```

#### 3. Two-Step Execution Flow
1. User sees confirmation card
2. Clicks "Approve"
3. Backend creates calendar event via M365 provider
4. Success message displayed: "✓ Shopping added to your calendar"

#### 4. LLM-Generated Action Titles
Use lightweight LLM to generate polished titles:
- ❌ Before: `"{'subject': 'Shopping', 'start_time': '2026-01-17T10:30:00'}"`
- ✅ After: `"Shopping on Saturday morning"`

### Implementation Plan

**Backend**:
1. Orchestrator creates confirmation requests (not database entries yet)
2. Returns confirmations in metadata
3. Router transforms confirmations to frontend-compatible format
4. On approval: Create action in database and execute via action router

**Frontend**:
1. Check for `metadata.requires_confirmation` in messages
2. Display confirmation card with Approve/Reject buttons
3. Call `/api/confirmations/{id}/approve` on approval
4. Update message state (show "✓ Approved" badge)

**Estimated Effort**: 3-4 hours

### Why Phase 4 Was Reverted

Phase 4 implementation had issues:
- Confirmations created in database immediately (wrong - should wait for approval)
- Frontend not displaying confirmation cards (metadata format mismatch)
- Complexity introduced without proper testing

**Decision**: Revert to stable Phase 3, re-implement Phase 4 with proper planning.

---

## Phase 5: Enhancements (Planned)

**Status**: Not Started
**Objective**: Optimize performance and user experience

### Planned Enhancements

#### 1. Streaming Synthesis Responses
**Problem**: Users wait 3-5s for full synthesis with no feedback.

**Solution**: Stream synthesis tokens as generated:
```
Saturday January 17th at 10:30am looks perfect. You're free before your...
[tokens streaming in real-time]
```

**Impact**: Perceived latency reduced, better UX.

#### 2. Service Result Caching
**Problem**: Repeated queries (e.g., "what's the weather") hit API each time.

**Solution**: Cache service results with TTL:
- Weather forecasts: 10 minutes
- Traffic routes: 5 minutes
- Calendar events: 2 minutes (or invalidate on create/update)

**Impact**: Instant responses for repeated queries, reduced API costs.

#### 3. Batch Title Generation
**Problem**: Each proposed action requires separate LLM call for title (~0.6s each).

**Solution**: Generate all titles in single LLM call:
```json
[
  {"action": "Shopping event", "title": "Shopping on Saturday morning"},
  {"action": "Gym session", "title": "Gym workout at 2pm"}
]
```

**Impact**: 3 actions: 1.8s → 0.6s (67% faster)

#### 4. Parallel Planning + Synthesis
**Problem**: Planning → Gathering → Synthesis is sequential.

**Solution**: Start planning next turn while synthesizing current turn.

**Impact**: Potential 1-2s reduction in total time.

#### 5. Smart Service Selection
**Problem**: LLM sometimes selects unnecessary services.

**Solution**: Add confidence thresholds and service relevance scoring.

**Impact**: Fewer unnecessary API calls, faster responses.

### Expected Total Impact

**Current** (Phase 3): ~7.6s for complex orchestration
**Phase 5 Target**: ~4-5s with all optimizations (35-40% improvement)

---

## Testing & Validation

### Manual UAT Performed (Phase 1-3)

#### Phase 1 Tests
✅ Orchestration triggers for scheduling queries
✅ Pattern-based triggers work ("find a time")
✅ Entity-based triggers work (activities + vague dates)
✅ Router integrates orchestration correctly
✅ Infinite loop prevention works (`_skip_orchestration`)

#### Phase 2 Tests
✅ Service planning generates correct queries
✅ Parallel service execution works
✅ Location alias resolution works ("home" → address)
✅ Message footer shows synthesis model
✅ Error handling for failed service queries

#### Phase 3 Tests
✅ Orchestration intents seeded on startup
✅ Intents display in UI (Orchestration Intents section)
✅ Intents appear in Routing Rules
✅ Routing preferences respected (tested multiple models)
✅ Fallback providers work
✅ Performance optimization verified (7.6s vs 20.5s)

#### Enable/Disable Tests
✅ Checkbox appears in Health Monitor → Advanced
✅ Preference loads correctly on mount
✅ Preference saves when toggled
✅ Orchestration disabled when preference = "true"
✅ Orchestration enabled when preference = "false"
✅ Log message appears when disabled

### Backend Test Status

**Current**: 779/779 tests passing (100%)

**Orchestration-Specific Tests**: Not yet written
**Phase 4 Tests**: N/A (not implemented)

**Recommended Tests** (Future):
- [ ] Test `should_orchestrate()` decision logic
- [ ] Test service planning with various inputs
- [ ] Test parallel service execution
- [ ] Test location alias resolution
- [ ] Test orchestration intent seeding
- [ ] Test routing preference application
- [ ] Test agentic AI disable/enable

---

## Technical Reference

### Key Files Modified

**Backend**:
- `backend/core/orchestration/orchestrator.py` (new, ~1700 lines)
- `backend/actions/action_registry.py` (new, ~200 lines)
- `backend/core/router.py` (added orchestration check, ~80 lines)
- `backend/core/memory/intents.py` (added orchestration seeding, ~70 lines)
- `backend/core/memory/store.py` (added delegation method, ~5 lines)
- `backend/app.py` (added seeding call, ~2 lines)

**Frontend**:
- `frontend/src/components/settings/IntentsSettings.svelte` (added section, ~30 lines)
- `frontend/src/components/settings/RoutingSettings.svelte` (filter change, ~1 line)
- `frontend/src/components/settings/HealthMonitorSettings.svelte` (added checkbox, ~40 lines)

**Migrations**:
- `backend/migrations/033_add_category_to_intents.py` (new)

### Database Schema Changes

**Intents Table**:
```sql
ALTER TABLE intents ADD COLUMN category VARCHAR DEFAULT 'user';
-- Values: 'user', 'action', 'orchestration'
```

**Preferences Table** (existing):
```sql
-- No schema changes, uses existing preferences system
-- Key: 'agentic_ai_disabled', Value: 'true'/'false'
```

### Configuration Options

**User-Configurable**:
- Primary provider for orchestration planning (Settings → Routing Rules)
- Fallback provider for orchestration planning
- Primary provider for orchestration synthesis
- Fallback provider for orchestration synthesis
- Enable/disable Agentic AI (Settings → Health Monitor → Advanced)

**System Defaults**:
- Planning: GPT-4o-mini (primary), Claude Haiku (fallback)
- Synthesis: GPT-4o-mini (primary), Claude Haiku (fallback)
- Agentic AI: Enabled by default

### API Endpoints

**Existing Endpoints Used**:
- `GET /api/settings/preference/agentic_ai_disabled` - Get preference
- `POST /api/settings/preference/agentic_ai_disabled` - Set preference
- `GET /api/intents` - List intents (includes orchestration intents)
- `GET /api/routing-preferences` - Get routing rules (includes orchestration)

**No New Endpoints**: Phase 1-3 uses existing API infrastructure.

---

## Known Issues & Limitations

### Issue 1: GPT-4o-mini Intent Reasoning Reliability
**Problem**: GPT-4o-mini sometimes doesn't return `should_orchestrate` field.

**Workaround**: Use Claude Haiku or Gemini Flash for System intent.

**Status**: Not blocking, but should be addressed.

### Issue 2: No Streaming Synthesis Yet
**Problem**: 3-5 second synthesis with no visual feedback.

**Impact**: User sees loading spinner for full duration.

**Planned**: Phase 5 streaming implementation.

### Issue 3: Phase 4 Not Implemented
**Problem**: Orchestration can't propose actions yet.

**Impact**: Users get information but no actionable next steps.

**Planned**: Proper Phase 4 implementation with two-step confirmation.

---

## Migration Guide

### For Existing Installations

**Automatic**:
1. Migration `033_add_category_to_intents.py` runs on app startup
2. Orchestration intents seeded automatically
3. Default routing configured (GPT-4o-mini + Claude Haiku)
4. System works immediately, no user action needed

**Manual** (Optional):
1. Go to Settings → Routing Rules
2. Configure preferred models for orchestration planning and synthesis
3. Test with query like "Find a good time for shopping when sunny"

### For New Installations

All setup handled automatically on first run:
- Default intents seeded
- Orchestration intents seeded
- Default routing configured
- Ready to use immediately

---

## References

**GitHub Issue**: [#371 - Intelligent Multi-Service Orchestration V2](https://github.com/dannxevans/theo/issues/371)

**Related Issues**:
- [#363 - AI-Powered Intent Reasoning Layer](https://github.com/dannxevans/theo/issues/363)

**Branch**: `modest-swanson`

**Commits**:
- Phase 1: `5cca799` - Service Registry & Orchestrator Core
- Phase 2: `04613fa` - Service Planning & Context Gathering
- Phase 2b: `59c0950` - Message Footer Attribution
- Phase 3: `ae795c2` - Orchestration Intent System

**Documentation**:
- `/dev-docs/371-phase-3-orchestration-intents.md` - Phase 3 detailed notes
- `/dev-docs/371-phase-4-action-confirmations.md` - Phase 4 implementation (reverted)
- `/dev-docs/371-phase-4-fixes-needed.md` - Phase 4 issues that led to revert

---

## Completion Status

### Completed ✅
- [x] Phase 1: Service Registry & Orchestrator Core
- [x] Phase 2: Service Planning & Context Gathering
- [x] Phase 2b: Message Footer Attribution
- [x] Phase 3: Orchestration Intent System
- [x] Enable/Disable Agentic AI Control
- [x] UAT Testing (Phase 1-3)
- [x] Performance Optimization
- [x] Documentation

### Planned 📋
- [ ] Phase 4: Action Confirmation & Execution (needs re-implementation)
- [ ] Phase 5: Streaming Synthesis
- [ ] Phase 5: Service Result Caching
- [ ] Phase 5: Batch Title Generation
- [ ] Phase 5: Parallel Planning + Synthesis
- [ ] Comprehensive Backend Tests (orchestration-specific)

---

**Last Updated**: January 12, 2026
**Author**: Claude Sonnet 4.5 (AI Assistant)
**Document Version**: 1.0
