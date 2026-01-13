# Intelligent Multi-Service Orchestration

**Feature**: Intelligent Multi-Service Orchestration (Phases 1-4)
**Status**: ✅ Production Ready
**Date**: January 13, 2026
**Issues**: [#371](https://github.com/dannxevans/theo/issues/371), [#374](https://github.com/dannxevans/theo/issues/374)

---

## Overview

The Intelligent Multi-Service Orchestration system enables THEO to coordinate data from multiple services (calendar, weather, traffic, etc.) to provide contextual, actionable responses. Instead of requiring users to manually query each service separately, THEO can now understand complex, multi-faceted requests and intelligently orchestrate the necessary services to provide comprehensive answers.

### Key Capabilities

- **Intelligent Intent Detection**: LLM-powered analysis determines when orchestration is needed
- **Multi-Service Coordination**: Parallel execution of multiple service queries
- **Context-Aware Responses**: Synthesizes data from multiple sources into natural language
- **Action Proposals**: Suggests actions (calendar events, tasks) based on orchestrated data
- **Two-Step Confirmation**: User approval required before executing any actions
- **Multi-Turn Clarification**: Requests missing information and resumes orchestration seamlessly

### Example Queries

- *"Buy groceries at Asda tomorrow"* → Checks calendar availability + calculates route + creates calendar event
- *"Pick up sister at airport 2pm tomorrow"* → Checks calendar + calculates travel time with traffic + creates event
- *"Visit mum after work tomorrow"* → Identifies work end time + calculates route + creates visit event
- *"Find a good time for shopping when it's sunny this week"* → Analyzes calendar + weather forecast + recommends optimal slots

---

## Architecture Overview

### Four-Phase Orchestration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  User Query: "Buy groceries at Asda tomorrow"                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 1: Intent Reasoning & Orchestration Decision             │
│  ────────────────────────────────────────────────────────       │
│  Intent Reasoning Engine analyzes query:                        │
│  • Classifies intent: book_appointment                          │
│  • Extracts entities:                                           │
│    - activities: ["Buy groceries"]                              │
│    - locations: ["Asda"]                                        │
│    - datetimes: ["tomorrow"]                                    │
│  • Identifies service signals:                                  │
│    - calendar (relevance: 0.9)                                  │
│    - location (relevance: 0.8)                                  │
│  • Decision: orchestrate = true                                 │
│    Reason: "Shopping errand requires calendar availability      │
│             check + route planning + calendar event creation"   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 2: Service Planning & Context Gathering                  │
│  ────────────────────────────────────────────────────────       │
│  Orchestrator plans which services to query (LLM Call #1):      │
│  • calendar.get_upcoming_events(days_ahead=1)                   │
│  • location.calculate_route(origin="work", dest="Asda")         │
│                                                                  │
│  Executes queries in parallel:                                  │
│  • Calendar: Tomorrow 9am-5pm blocked (work), free after 5:30pm │
│  • Location: 15 min drive from work, store open until 10pm      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 3: Response Synthesis & Action Planning                  │
│  ────────────────────────────────────────────────────────       │
│  Orchestrator synthesizes response (LLM Call #2):               │
│  • Natural language: "Tomorrow you're free after 5:30pm. Asda   │
│    is 15 minutes from your work location. I can add 'Buy        │
│    groceries at Asda' to your calendar at 5:45pm."             │
│  • Proposes action:                                             │
│    {                                                             │
│      "action_type": "book_appointment",                         │
│      "title": "Buy groceries at Asda",                          │
│      "start_time": "2026-01-14T17:45:00",                       │
│      "location": "Asda Superstore, Manchester",                 │
│      "confirmation_message": "Add 'Buy groceries at Asda' to    │
│                                your calendar tomorrow at 5:45pm?"│
│    }                                                             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 4: User Confirmation & Action Execution                  │
│  ────────────────────────────────────────────────────────       │
│  Frontend displays confirmation card:                           │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 📅 Calendar Event                                         │ │
│  │                                                            │ │
│  │ Add 'Buy groceries at Asda' to your calendar tomorrow at  │ │
│  │ 5:45pm?                                                    │ │
│  │                                                            │ │
│  │ Details:                                                   │ │
│  │ • Title: Buy groceries at Asda                            │ │
│  │ • When: January 14, 2026 at 5:45 PM                       │ │
│  │ • Location: Asda Superstore, Manchester                   │ │
│  │                                                            │ │
│  │ [Approve] [Reject]                                         │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  User clicks [Approve]:                                         │
│  • Confirmation approved via API                                │
│  • Action router executes: M365 calendar.create_event()        │
│  • Event created successfully                                   │
│  • Response: "✓ Event added to your calendar"                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Intent Reasoning & Orchestration Decision

### Intent Reasoning Engine

**File**: `backend/core/intent_reasoning.py`

The Intent Reasoning Engine is the entry point for orchestration. It uses an LLM (via the "system" intent routing) to analyze user queries and determine:

1. **Intent Classification**: What is the user trying to do?
2. **Entity Extraction**: What locations, times, people, activities are mentioned?
3. **Service Signals**: Which services are relevant (calendar, weather, traffic, etc.) with confidence scores
4. **Orchestration Recommendation**: Should this query trigger multi-service orchestration?

#### Orchestration Decision Logic

The LLM decides `orchestrate: true/false` based on these criteria:

**Orchestrate = TRUE when query needs:**
- Conditional planning based on external factors (e.g., "when weather is nice")
- Coordinating multiple services for decision-making (e.g., calendar + weather + traffic)
- Contextual recommendations requiring multiple data sources
- Shopping/errand planning with location and time (e.g., "buy groceries tomorrow")
- Travel/arrival planning (e.g., "pick up sister at airport")
- Visiting people at specific locations (e.g., "go to mums tomorrow")

**Orchestrate = FALSE when query is:**
- Simple single-service request (e.g., "what's the weather")
- Straightforward action without timing/location coordination (e.g., "send email to John")
- No conditional factors or multi-service coordination needed

#### Example Output

```json
{
  "intent": "book_appointment",
  "confidence": 0.95,
  "reasoning": "User wants to schedule shopping errand with specific location and time",
  "entities": {
    "activities": ["Buy groceries"],
    "locations": ["Asda"],
    "datetimes": ["tomorrow"],
    "people": [],
    "items": ["groceries"]
  },
  "service_signals": [
    {
      "service": "calendar",
      "relevance": 0.9,
      "reason": "Need to check availability tomorrow"
    },
    {
      "service": "location",
      "relevance": 0.8,
      "reason": "Need route to Asda"
    }
  ],
  "orchestrate": true,
  "orch_reason": "Shopping errand requires calendar availability check + route planning to store + calendar event creation"
}
```

### Orchestration Trigger

**File**: `backend/core/orchestration/orchestrator.py` - `should_orchestrate()`

The Orchestrator's `should_orchestrate()` method receives the Intent Reasoning result and makes the final decision:

**LLM-First Approach:**
1. **Trust the LLM**: If `orchestration_recommended` field is present, use that decision
2. **Fallback to Heuristics**: Only if LLM didn't provide recommendation
   - 2+ high-relevance services (≥0.7) OR
   - 3+ complex entities (locations + datetimes + people)

**Special Cases:**
- **Ambiguous Queries**: Skip orchestration if single service and not appointment booking
- **Appointment Booking**: Force orchestration even if ambiguous (to find available slots)
- **Multi-Service Ambiguity**: Proceed with orchestration even if some details missing (orchestrator can handle via defaults)

---

## Phase 2: Service Planning & Context Gathering

### Service Planning (LLM Call #1)

**File**: `backend/core/orchestration/orchestrator.py` - `_plan_services()`

The orchestrator asks an LLM to create a service execution plan based on:
- User query
- Extracted entities (locations, times, people, activities)
- Available services (calendar, weather, traffic, etc.)
- Conversation history (if available)

#### Planning Prompt

The LLM receives:
- List of available services with their capabilities
- Extracted entities from Intent Reasoning
- User's original query
- Instructions to output JSON with service queries

#### Example Plan Output

```json
{
  "services_to_query": [
    {
      "service": "calendar",
      "method": "get_upcoming_events",
      "params": {
        "days_ahead": 1
      },
      "reason": "Check availability tomorrow for shopping"
    },
    {
      "service": "traffic",
      "method": "calculate_route",
      "params": {
        "destination": "Asda",
        "origin": "infer_from_calendar"
      },
      "reason": "Calculate travel time from work to store"
    }
  ],
  "reasoning": "Need to verify user is free tomorrow and calculate travel logistics"
}
```

### Context Gathering (Service Execution)

**File**: `backend/core/orchestration/orchestrator.py` - `_gather_context()`

The orchestrator executes the service plan:

1. **Parallel Execution**: Queries services concurrently for performance
2. **Service Registry**: Uses `actions.action_registry.ActionRegistry` to find service providers
3. **Error Handling**: Continues if some services fail (partial data is better than none)
4. **Context Building**: Aggregates results into structured data

#### Smart Location Inference

**File**: `backend/core/traffic_service.py` - `_infer_traffic_origin_from_calendar()`

When origin is `"infer_from_calendar"`:
1. Check current time and day of week
2. If during work hours (Mon-Fri 9am-5pm): Use work location from calendar
3. Otherwise: Use home location from user profile

#### Person Location Validation

**File**: `backend/core/orchestration/orchestrator.py` - `_validate_person_locations()`

For queries like "visit mum tomorrow":
1. Check if person's address is stored in memory
2. If unknown: **Trigger multi-turn clarification**
   - Store original query context
   - Return clarification question: "What is mum's address?"
   - Wait for user response
   - Store address as pinned memory fact
   - Resume orchestration with original query

#### Example Context

```python
{
  "calendar": {
    "events": [
      {
        "title": "Work",
        "start": "2026-01-14T09:00:00",
        "end": "2026-01-14T17:00:00",
        "location": "Office, Manchester"
      }
    ],
    "free_slots": [
      {"start": "2026-01-14T17:30:00", "end": "2026-01-14T22:00:00"}
    ]
  },
  "traffic": {
    "route": {
      "origin": "Office, Manchester",
      "destination": "Asda Superstore, Manchester",
      "duration_minutes": 15,
      "distance_km": 8.5,
      "traffic_delay_minutes": 3
    }
  }
}
```

---

## Phase 3: Response Synthesis & Action Planning

### Response Synthesis (LLM Call #2)

**File**: `backend/core/orchestration/orchestrator.py` - `_synthesize_response()`

The orchestrator asks an LLM to transform the raw service data into a natural language response.

#### Synthesis Prompt

Includes:
- Original user query
- Gathered context from services (calendar, traffic, weather, etc.)
- Instructions to provide helpful, contextual response
- Request to propose actions if appropriate (calendar events, tasks)

#### Action Proposal Format

The LLM can propose actions in the response using JSON structure:

```json
{
  "response_text": "Tomorrow you're free after 5:30pm. Asda is 15 minutes from your work location. I can add 'Buy groceries at Asda' to your calendar at 5:45pm.",
  "proposed_actions": [
    {
      "action_type": "book_appointment",
      "intent": "book_appointment",
      "title": "Buy groceries at Asda",
      "start_time": "2026-01-14T17:45:00",
      "end_time": "2026-01-14T18:45:00",
      "location": "Asda Superstore, Manchester",
      "description": "Shopping errand",
      "confirmation_message": "Add 'Buy groceries at Asda' to your calendar tomorrow at 5:45pm?"
    }
  ]
}
```

### Supported Action Types

**Calendar Actions:**
- `book_appointment`: Create calendar event
- `update_appointment`: Modify existing event
- `cancel_appointment`: Delete event

**Task Actions:**
- `create_task`: Add to-do item
- `complete_task`: Mark task done

**Email Actions:** (Not in Work mode)
- `compose_email`: Send email
- `read_email`: Read inbox

### Action Validation

Before proposing actions, the orchestrator validates:
- Required fields present (title, start_time for appointments)
- Valid datetime formats (ISO 8601)
- Confirmation message provided
- Action type matches intent

---

## Phase 4: User Confirmation & Action Execution

### Confirmation Creation

**File**: `backend/core/confirmation_manager.py`

When the orchestrator proposes actions, it creates confirmation records in the database:

**Table**: `action_confirmations`

```sql
CREATE TABLE action_confirmations (
    id INTEGER PRIMARY KEY,
    confirmation_id TEXT UNIQUE NOT NULL,  -- UUID
    user_id INTEGER NOT NULL,
    session_id INTEGER NOT NULL,
    turn_id INTEGER,
    intent TEXT NOT NULL,
    action_data TEXT NOT NULL,              -- JSON
    confirmation_message TEXT NOT NULL,
    status TEXT DEFAULT 'pending',          -- pending/approved/rejected/expired
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,          -- 5 minutes default
    responded_at TIMESTAMP,
    user_response TEXT
);
```

#### Confirmation Properties

- **Expiration**: 5 minutes by default (configurable)
- **One-time use**: Cannot re-approve after rejection
- **Status tracking**: pending → approved/rejected/expired
- **Audit trail**: Stores user response and timestamp

### Frontend Display

**File**: `frontend/src/components/ConfirmationCard.svelte`

The confirmation is displayed as an interactive card in the chat:

#### Card Types

**Calendar Event:**
```
┌─────────────────────────────────────────────────┐
│ 📅 Calendar Event                               │
│                                                  │
│ Add 'Buy groceries at Asda' to your calendar    │
│ tomorrow at 5:45pm?                             │
│                                                  │
│ Details:                                         │
│ • Title: Buy groceries at Asda                  │
│ • When: January 14, 2026 at 5:45 PM             │
│ • Duration: 1 hour                               │
│ • Location: Asda Superstore, Manchester          │
│                                                  │
│ [Approve] [Reject]                               │
└─────────────────────────────────────────────────┘
```

**Task:**
```
┌─────────────────────────────────────────────────┐
│ ✓ Task                                          │
│                                                  │
│ Add 'Buy milk' to your tasks?                   │
│                                                  │
│ Details:                                         │
│ • Task: Buy milk                                 │
│ • Due: Tomorrow                                  │
│                                                  │
│ [Approve] [Reject]                               │
└─────────────────────────────────────────────────┘
```

#### User Interaction Flow

1. **User sees confirmation card** in chat
2. **Clicks [Approve] or [Reject]**
3. **Frontend sends API request**: `POST /api/confirmations/{confirmation_id}/respond`
4. **Backend validates**: Check expiration, status, user_id
5. **If approved**: Execute action via ActionRouter
6. **Return result**: Success/failure message
7. **Frontend updates card**: Shows final status (✓ Approved / ✗ Rejected)

### Action Execution

**File**: `backend/routes/confirmation_routes.py` - `respond_to_confirmation()`

When user approves a confirmation:

1. **Validate confirmation**:
   - Check exists and not expired
   - Check status is 'pending'
   - Check user_id matches

2. **Execute action** via ActionRouter:
   - Route to appropriate provider (M365, tasks, etc.)
   - Handle provider-specific logic
   - Return success/failure

3. **Update confirmation record**:
   - Set status to 'approved' or 'rejected'
   - Store responded_at timestamp
   - Store user_response ('approved'/'rejected')

4. **Return result** to frontend:
   - Success: "✓ Event added to your calendar"
   - Failure: "✗ Failed to create event: [error message]"

#### Example Execution: Calendar Event

```python
# ActionRouter routes to M365Provider
action_data = {
    "action_type": "book_appointment",
    "title": "Buy groceries at Asda",
    "start_time": "2026-01-14T17:45:00",
    "end_time": "2026-01-14T18:45:00",
    "location": "Asda Superstore, Manchester"
}

result = action_router.execute_action(
    intent="book_appointment",
    action_data=action_data,
    user_id=1,
    mode="personal"
)

# Result:
{
    "status": "success",
    "message": "Event added to your calendar",
    "event_id": "AAMkAGI2..."
}
```

---

## Multi-Turn Clarification

### Use Case: Missing Person Addresses

When a query references a person without a known address (e.g., "visit mum tomorrow"):

**Flow:**

1. **Detection**: Orchestrator validates person locations during Phase 2
2. **Store Context**: Save original query + missing person name
3. **Request Clarification**: Return question "What is mum's address?"
4. **Wait for Response**: User provides address
5. **Store as Memory**: Save as pinned fact that doesn't decay
6. **Resume Orchestration**: Re-run with original query, now with address

**Implementation:**

```python
# Step 1: Detect missing location
validation_result = self._validate_person_locations(reasoning_result, user_id, user_query)

if validation_result:
    # Step 2: Store context
    self._store_clarification_context(
        user_id=user_id,
        session_id=session_id,
        original_query=user_query,
        missing_person=validation_result["missing_person"],
        location_ref=validation_result["location_ref"]
    )

    # Step 3: Return clarification question
    return OrchestrationResult(
        should_orchestrate=False,
        text="What is mum's address?",
        needs_clarification=True
    )

# Later, when user responds with address:
if self._is_address_response(user_query, reasoning_result):
    # Step 4: Store address
    self._store_person_address(user_id, person_name, address)

    # Step 5: Clear context
    self._clear_clarification_context(user_id, session_id)

    # Step 6: Resume with original query
    return self.orchestrate(original_query, user_id, session_id, resumed_reasoning)
```

### Memory Storage

Addresses are stored as **pinned facts** in the memory system:

```python
self.memory.store_memory(
    user_id=user_id,
    text=f"{person_name}'s address: {address}",
    memory_type="fact",
    pinned=True  # Never decays
)
```

This ensures:
- ✓ Address available for future queries
- ✓ No repeated clarification requests
- ✓ Survives memory compression/cleanup

---

## User Control & Settings

### Disable Agentic AI

**UI**: Settings → Health Monitor → Advanced → "Disable Agentic AI"

**Database**: `preferences.disable_agentic_mode`

When disabled:
- ✗ Orchestration skipped entirely
- ✓ Single-service queries still work
- ✓ Manual action intents work (e.g., "check my calendar")

### Intent Configuration

**UI**: Settings → Intents

Users can configure orchestration-triggering intents:
- `book_appointment`: Calendar event creation
- `weather`: Weather queries
- `routing`: Traffic/navigation
- `planning`: Multi-service planning

Each intent can be:
- Enabled/disabled
- Mapped to specific providers
- Configured with custom keywords

---

## Performance Metrics

### Latency Targets

- **Intent Reasoning**: <2 seconds (single LLM call)
- **Service Planning**: <2 seconds (LLM call + validation)
- **Context Gathering**: 1-3 seconds (parallel service queries)
- **Response Synthesis**: 2-4 seconds (LLM call + action validation)
- **Total**: ~7-11 seconds end-to-end

### Optimization Strategies

1. **Parallel Execution**: Service queries run concurrently
2. **Caching**: Intent Reasoning results cached (5 min TTL)
3. **Lightweight LLM**: Uses "system" intent (user-configured, typically fast model)
4. **Graceful Degradation**: Continues with partial data if services fail

### Token Usage

**Per Orchestration:**
- Intent Reasoning: ~400 tokens
- Service Planning: ~300 tokens
- Response Synthesis: ~500 tokens
- **Total**: ~1,200 tokens (0.0012 M)

**Cost Estimate** (with GPT-4o-mini @ $0.15/M tokens):
- Per orchestration: ~$0.00018
- 1,000 orchestrations: ~$0.18

---

## Error Handling

### Service Failures

When a service query fails:
1. Log error with context
2. Continue with partial data from successful services
3. Mention limitation in response: "Note: Weather data unavailable"

### LLM Failures

**Intent Reasoning Failure:**
- Fallback to keyword-based classification
- Use heuristics for orchestration decision

**Service Planning Failure:**
- Skip orchestration
- Route to standard single-service provider

**Response Synthesis Failure:**
- Return raw service data with basic formatting
- Skip action proposals

### Confirmation Expiry

- Confirmations expire after 5 minutes
- Frontend shows "Expired" status
- User must restart query to get new confirmation

---

## Testing

### Test Coverage

**File**: `backend/tests/core/test_orchestration.py`

- 222 test functions
- Coverage: Phase 1-4 complete
- Integration tests with mock services
- UAT scenarios validated

### UAT Scenarios

All scenarios passed in production testing:

1. ✓ Shopping with location and time
2. ✓ Person visit with address clarification
3. ✓ Multi-service weather-dependent planning
4. ✓ Traffic routing from work during work hours
5. ✓ Calendar event creation with confirmation
6. ✓ Ambiguous query with multi-turn clarification
7. ✓ Service failure graceful degradation

---

## Technical Reference

### Key Files

**Backend:**
- `backend/core/intent_reasoning.py` - Intent classification and orchestration decision
- `backend/core/orchestration/orchestrator.py` - Main orchestration engine
- `backend/core/confirmation_manager.py` - Action confirmation system
- `backend/core/router.py` - Request routing with orchestration integration
- `backend/core/traffic_service.py` - Traffic/routing service with location inference
- `backend/actions/action_registry.py` - Service provider registry
- `backend/routes/confirmation_routes.py` - Confirmation API endpoints

**Frontend:**
- `frontend/src/components/ConfirmationCard.svelte` - Interactive confirmation UI
- `frontend/src/components/Chat.svelte` - Chat interface with confirmation display

**Database:**
- `backend/migrations/001_add_action_tables.py` - Confirmation table schema

### API Endpoints

**Confirmation Management:**
- `POST /api/confirmations/{confirmation_id}/respond` - Approve/reject confirmation
- `GET /api/confirmations/{confirmation_id}` - Get confirmation details

**Debug/Testing:**
- `POST /api/debug/orchestration-test` - Test orchestration with sample query

### Database Tables

**action_confirmations:**
```sql
CREATE TABLE action_confirmations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    confirmation_id TEXT UNIQUE NOT NULL,
    user_id INTEGER NOT NULL,
    session_id INTEGER NOT NULL,
    turn_id INTEGER,
    intent TEXT NOT NULL,
    action_data TEXT NOT NULL,
    confirmation_message TEXT NOT NULL,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    responded_at TIMESTAMP,
    user_response TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (session_id) REFERENCES sessions(id)
);
```

---

## Future Enhancements

### Planned Improvements

1. **Background Monitoring**: Proactive suggestions based on calendar/weather changes
2. **Learning from Confirmations**: Track approval patterns to improve action proposals
3. **Multi-Action Workflows**: Chain multiple actions (e.g., book appointment + send email reminder)
4. **Natural Language Modification**: "Move it 30 minutes later" updates proposed action
5. **Conflict Detection**: Warn about calendar conflicts before creating events

### Community Contributions

See [Contributing Guide](Contributing.md) for how to extend the orchestration system.

---

## Troubleshooting

### Orchestration Not Triggering

**Check:**
1. "Disable Agentic AI" is OFF (Settings → Health Monitor → Advanced)
2. Query includes multiple services or complex entities
3. Intent Reasoning Engine is working (check logs for `[INTENT_REASONING]`)

### Confirmations Not Appearing

**Check:**
1. Frontend receiving confirmation data in orchestration response
2. ConfirmationCard component properly mounted
3. No JavaScript errors in browser console
4. Confirmation not expired (check `expires_at`)

### Action Execution Failures

**Check:**
1. M365 credentials configured (for calendar/email actions)
2. Action data has all required fields
3. Provider health status (Settings → Health Monitor)
4. Check logs for `[ACTION_ROUTER]` errors

---

## Related Documentation

- [AI-Powered Intent Reasoning Layer](AI-Powered-Intent-Reasoning-Layer.md)
- [Context-Aware Planning](Context-Aware-Planning.md)
- [Action Providers](Action-Providers.md)
- [Microsoft 365 Integration](Microsoft-365-Integration.md)
- [HERE Routing Integration](HERE-Routing-Integration.md)
- [Multi-Model Routing](Multi-Model-Routing.md)
- [Architecture Overview](Architecture.md)

---

**Last Updated**: January 13, 2026
**Maintained By**: THEO Development Team
