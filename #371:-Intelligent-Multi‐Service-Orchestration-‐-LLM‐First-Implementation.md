# Issue #371: Intelligent Multi-Service Orchestration - LLM-First Implementation

**Status:** Implemented

**Priority:** High

**Created:** 2026-01-11

**Branch:** modest-swanson

## Core Philosophy

**Let LLMs make decisions, code executes them.**

THEO is simplistic code + interface. The real thinking power is in the LLM. We leverage the Lightweight LLM System to:
- Decide which services to query
- Synthesize gathered data into natural responses
- Propose actions for user confirmation
- Generate follow-up questions

Code handles:
- Validation (does this service exist? are params valid?)
- Execution (calling APIs, database queries)
- Caching (don't re-ask LLM for same decision)
- Error handling (retry logic, timeouts)

## Critical Infrastructure (DO NOT HARDCODE)

### 1. Intent Reasoning Engine (LEVERAGE THIS!)

**Location:** `backend/core/intent_reasoning.py`

**Already extracts everything we need for orchestration!**
- `ServiceSignal` objects with relevance scores (0.0-1.0) for 8 services
- `ExtractedEntities`: locations, datetimes, people, activities, items, durations, urls
- Conversation context awareness (up to 6 recent turns)
- Ambiguity detection with `is_ambiguous` flag and `clarification_question`
- 5-minute cache (40-60% hit rate)

**Services detected:**
- calendar, location, weather, search, tasks, email, memory, plex

**CRITICAL:** The Intent Reasoning Engine ALREADY does the heavy lifting for orchestration:
- It tells us which services are relevant via `ServiceSignal.relevance`
- It extracts entities we need for service calls
- It detects when clarification is needed
- It provides conversation context

**We should use this instead of duplicating LLM calls!**

### 2. Lightweight LLM System Intent

**Already exists!** User configures **Settings → Routing → System intent** to select their lightweight LLM.

**How to use:**
```python
from core.router import route_request

# Route to user's configured lightweight LLM
context = {
    "text": "Your prompt here",
    "user_id": user_id,
    "session_id": session_id,
    "force_intent": "system",  # Use lightweight LLM
    "memory": memory
}
result = route_request(context)
response_text = result["text"]
```

**Currently used by:**
- Intent Reasoning Engine
- Weather/Routing formatting
- Web fetch summarization
- Email reply generation
- Calendar/Task/WHOOP/Plex handlers

### 2. User Facts from Memory

```python
# Get all user facts (name, address, Home Location, etc.)
user_facts = memory.get_all(user_id)

# Get semantically relevant memories
memories = memory.get_relevant_memories(user_id, query_text, max_results=7)
```

### 3. Existing Services

| Service | Read | Write | Implementation |
|---------|------|-------|----------------|
| Calendar | ✅ | ✅ | `backend/actions/m365_provider.py` |
| Email | ✅ | ✅ | `backend/actions/m365_provider.py` |
| Tasks | ✅ | ✅ | `backend/actions/m365_provider.py` |
| Weather | ✅ | ❌ | `backend/core/weather_service.py` |
| Traffic | ✅ | ❌ | `backend/core/traffic_service.py` |
| Web Fetch | ✅ | ❌ | `backend/core/web_fetch_service.py` |
| Memory | ✅ | ✅ | `backend/core/memory/storage.py` |
| WHOOP | ✅ | ❌ | `backend/services/whoop_client.py` |
| Plex | ✅ | ✅ | `backend/services/plex_client.py` |

## REVISED LLM-First Orchestration Flow (Using Intent Reasoning)

### Step 0: Intent Reasoning (Already Happens in Router!)

**Router already calls `IntentReasoningEngine.reason()` which returns:**
```python
IntentReasoningResult(
    intent="general",
    confidence=0.92,
    entities=ExtractedEntities(
        locations=["home"],
        datetimes=["this weekend"],
        people=[],
        activities=["grocery shopping"],
        items=["groceries"],
        durations=[],
        urls=[]
    ),
    service_signals=[
        ServiceSignal(service="weather", relevance=0.85, reason="User wants good weather"),
        ServiceSignal(service="calendar", relevance=0.75, reason="Need to check weekend availability")
    ],
    is_ambiguous=False,
    clarification_question=None
)
```

**We get this for FREE from the router!** No need for Step 1 LLM call.

### Step 1: Orchestration Decision (Code Logic)

**Simple heuristic using Intent Reasoning data:**
```python
def should_orchestrate(reasoning_result: IntentReasoningResult) -> bool:
    """
    Decide if orchestration is needed based on Intent Reasoning output.

    Criteria:
    - 2+ high-relevance services (relevance >= 0.7)
    - OR complex entities (3+ locations/datetimes/people)
    - OR specific intents: planning, coordination
    """
    high_relevance_services = [
        s for s in reasoning_result.service_signals
        if s.relevance >= 0.7
    ]

    entity_count = (
        len(reasoning_result.entities.locations) +
        len(reasoning_result.entities.datetimes) +
        len(reasoning_result.entities.people)
    )

    # Need 2+ services OR complex entities
    return len(high_relevance_services) >= 2 or entity_count >= 3
```

**No LLM call needed!** Use data we already have.

### Step 2: Service Planning (LLM - Single Call)

**NOW we use Lightweight LLM, but with Intent Reasoning context:**

```
User query: "{user_query}"
User facts: {name: "Danny", home_location: "Salford, UK"}

Intent Reasoning Analysis:
- Detected services: {service_signals formatted}
- Extracted entities: {entities formatted}

Available service methods:
- calendar: get_upcoming_events(days_ahead), check_availability(date)
- weather: get_forecast(location)
- traffic: get_route(origin, destination)
[etc...]

Based on the Intent Reasoning analysis above, plan which SPECIFIC METHODS to call and with what parameters.

Respond with JSON:
{
  "services_to_query": [
    {"service": "weather", "method": "get_forecast", "params": {"location": "Salford, UK"}},
    {"service": "calendar", "method": "get_upcoming_events", "params": {"days_ahead": 3}}
  ]
}

IMPORTANT:
- Use extracted entities for parameters (locations, datetimes, etc.)
- Only query services with relevance >= 0.7
- Resolve location aliases: "home" → user's home_location
```

**Optimization:** This leverages Intent Reasoning to reduce LLM context size!

### Step 3: Handle Clarification (If Needed)

**If Intent Reasoning detected ambiguity:**
```python
if reasoning_result.is_ambiguous and reasoning_result.clarification_question:
    # Return clarification immediately, don't proceed to gathering
    return {
        "text": reasoning_result.clarification_question,
        "needs_clarification": True,
        "provider": reasoning_result.provider_id,
        "model": reasoning_result.provider_model,
        "task_type": "clarification"
    }
```

**Multi-turn handling:** Next user message will have conversation context, Intent Reasoning will understand it's a follow-up.

### Step 4: Context Gathering (Code Executes)

```python
# Code executes the LLM's plan
for service_request in llm_response["services_to_query"]:
    service = service_request["service"]
    method = service_request["method"]
    params = service_request["params"]

    # Resolve location aliases (home → actual address)
    if "location" in params and params["location"] == "home":
        params["location"] = user_facts.get("Home Location")

    # Execute service call
    result = execute_service(service, method, params, user_id)
    gathered_data[service] = result
```

**Error Handling:** Individual service failures don't block orchestration. Log errors and continue with available data.

### Step 5: Context Synthesis & Response Generation (LLM)

**Prompt to Lightweight LLM:**
```
User query: "{user_query}"
User facts: {name: "Danny", Home Location: "Salford, UK"}

Gathered context:
- Calendar: [{"title": "Team meeting", "start": "2026-01-12 10:00"}, ...]
- Weather: {"location": "Salford", "forecast": "Sunny, 18°C", ...}

Instructions:
1. Generate a natural, conversational response
2. Use the user's name: "{name}"
3. Synthesize the data (don't dump raw JSON)
4. If proposing actions, return them in the JSON format below

Respond with JSON:
{
  "response": "Your conversational response here",
  "proposed_actions": [
    {
      "type": "calendar_create",
      "summary": "Brief human-readable description",
      "params": {"title": "...", "start": "...", "end": "..."}
    }
  ]
}

If no actions needed, proposed_actions should be an empty array.
```

### Step 6: Action Confirmation & Execution (Code)

```python
# Parse LLM response
llm_json = json.loads(llm_response["text"])
response_text = llm_json["response"]
proposed_actions = llm_json["proposed_actions"]

# Create confirmations for write operations
confirmations = []
for action in proposed_actions:
    conf = confirmation_manager.create_confirmation(
        user_id=user_id,
        session_id=session_id,
        action_type=action["type"],
        action_params=action["params"],
        summary=action["summary"]  # LLM-generated, not template
    )
    confirmations.append(conf)

# Return response + confirmations to user
return {
    "text": response_text,
    "confirmations": confirmations
}
```

### Step 7: Message Footer Attribution

**CRITICAL:** Orchestration responses must include proper attribution metadata!

**Response format:**
```python
return {
    "text": synthesized_response,
    "provider": "orchestration",  # New provider type
    "model": synthesis_provider_model,  # From synthesis LLM
    "task_type": "orchestration",
    "metadata": {
        "llm_provider_name": "GPT-4o Mini",  # From provider lookup
        "llm_provider_type": "openai",
        "services_used": ["calendar", "weather"],  # For debugging
        "orchestration_complete": True
    },
    "confirmations": confirmations
}
```

**Footer will display:** "GPT-4o Mini · OpenAI · Orchestration"

**Database entry needed:**
```sql
INSERT INTO providers (id, name, type, model, enabled)
VALUES ('orchestration', 'Orchestration', 'theo', 'multi-service', 1);
```

This ensures proper attribution in the UI per THEO's Message Footer Attribution pattern.

### Step 8: Multi-Turn Conversation

User responds with clarification or follow-up → Entire flow can trigger again with updated context.

**Example:**
- User: "I need to buy groceries when the weather is nice"
- THEO (Step 2 LLM): Clarifying question - "Which location?"
- User: "At home"
- THEO (Step 3-4): *Gathers weather for Salford, checks calendar* → "Saturday afternoon looks perfect - sunny and 18°C. You're free from 2pm-5pm."

## Implementation Plan

### Phase 1: Service Registry & Orchestrator Core (3-4 hours)

**File:** `backend/core/orchestration/service_registry.py`

```python
"""
Service capability registry for LLM prompts.
Defines what THEO can do so LLM can make informed decisions.
"""

SERVICE_REGISTRY = {
    "calendar": {
        "description": "User's calendar events and availability",
        "methods": {
            "get_upcoming_events": {
                "params": {"days_ahead": "int"},
                "returns": "List of events with title, start, end"
            },
            "check_availability": {
                "params": {"date": "YYYY-MM-DD"},
                "returns": "Free/busy status"
            }
        },
        "read_only": True
    },
    "weather": {
        "description": "Weather forecasts",
        "methods": {
            "get_forecast": {
                "params": {"location": "string (or 'home' or 'work')"},
                "returns": "Temperature, conditions, forecast"
            }
        },
        "read_only": True
    },
    # ... define all services
}

def get_service_capabilities_prompt() -> str:
    """
    Generate LLM-friendly description of available services.
    Used in Step 2 (Service Planning).
    """
    lines = []
    for service_name, service_info in SERVICE_REGISTRY.items():
        lines.append(f"- {service_name}: {service_info['description']}")
        for method_name, method_info in service_info["methods"].items():
            params_str = ", ".join(f"{k}: {v}" for k, v in method_info["params"].items())
            lines.append(f"  - {method_name}({params_str}) → {method_info['returns']}")
    return "\n".join(lines)
```

**File:** `backend/core/orchestration/orchestrator.py`

```python
"""
LLM-first orchestration engine.
Uses Lightweight LLM System to make all decisions.
"""

import json
import logging
from typing import Dict, Any, List
from core.router import route_request
from core.confirmation_manager import ConfirmationManager
from .service_registry import get_service_capabilities_prompt, SERVICE_REGISTRY
from .service_executor import execute_service

class Orchestrator:
    def __init__(self, memory):
        self.memory = memory
        self.confirmation_manager = ConfirmationManager(memory)

    async def orchestrate(
        self,
        user_query: str,
        user_id: int,
        session_id: int,
        conversation_history: List[Dict[str, str]] = None
    ) -> Dict[str, Any]:
        """
        Main orchestration workflow.

        Returns:
            {
                "text": "Conversational response",
                "confirmations": [list of pending confirmations],
                "metadata": {...}
            }
        """

        # Step 1: Orchestration Decision
        needs_orchestration = await self._should_orchestrate(
            user_query, conversation_history, user_id, session_id
        )

        if not needs_orchestration:
            logging.info("[ORCHESTRATOR] Query doesn't need orchestration")
            return {"skip_orchestration": True}

        # Step 2: Service Planning
        service_plan, clarifying_questions = await self._plan_services(
            user_query, user_id, session_id, conversation_history
        )

        # If LLM needs clarification, return questions to user
        if clarifying_questions:
            return {
                "text": clarifying_questions[0],  # Ask first question
                "needs_clarification": True,
                "metadata": {"orchestration_stage": "planning"}
            }

        # Step 3: Context Gathering (Code executes LLM's plan)
        gathered_context = await self._gather_context(
            service_plan, user_id
        )

        # Step 4: Synthesis & Response Generation
        response_data = await self._synthesize_response(
            user_query, user_id, session_id, gathered_context, conversation_history
        )

        # Step 5: Action Confirmation
        confirmations = []
        for action in response_data.get("proposed_actions", []):
            conf = self.confirmation_manager.create_confirmation(
                user_id=user_id,
                session_id=session_id,
                action_type=action["type"],
                action_params=action["params"],
                summary=action["summary"]
            )
            confirmations.append(conf)

        return {
            "text": response_data["response"],
            "confirmations": confirmations,
            "metadata": {
                "services_used": list(gathered_context.keys()),
                "orchestration_complete": True
            }
        }

    async def _should_orchestrate(
        self, user_query: str, conversation_history: List, user_id: int, session_id: int
    ) -> bool:
        """Step 1: LLM decides if orchestration is needed."""

        # Build recent conversation context
        recent_turns = (conversation_history or [])[-3:]
        conv_text = "\n".join([
            f"{turn['role']}: {turn['content']}"
            for turn in recent_turns
        ])

        prompt = f"""User query: "{user_query}"
Recent conversation:
{conv_text}

Does this query need multi-service orchestration (gathering data from multiple sources like calendar + weather, or calendar + traffic)?

Simple queries like "what's the weather" or "check my calendar" do NOT need orchestration - they use a single service.

Respond with JSON:
{{
  "needs_orchestration": true/false,
  "reasoning": "brief explanation"
}}"""

        context = {
            "text": prompt,
            "user_id": user_id,
            "session_id": session_id,
            "force_intent": "system",  # Lightweight LLM
            "memory": self.memory
        }

        result = route_request(context)
        response_text = result.get("text", "").strip()

        try:
            llm_json = json.loads(response_text)
            needs_orch = llm_json.get("needs_orchestration", False)
            logging.info(f"[ORCHESTRATOR] Decision: {needs_orch} - {llm_json.get('reasoning')}")
            return needs_orch
        except json.JSONDecodeError:
            logging.warning(f"[ORCHESTRATOR] Failed to parse LLM response: {response_text}")
            return False

    async def _plan_services(
        self, user_query: str, user_id: int, session_id: int, conversation_history: List
    ) -> tuple:
        """Step 2: LLM plans which services to query."""

        # Get user facts
        user_facts = self.memory.get_all(user_id)
        facts_summary = {
            "name": user_facts.get("name"),
            "home_location": user_facts.get("Home Location"),
            "work_location": user_facts.get("Work Location")
        }

        # Get service capabilities
        service_caps = get_service_capabilities_prompt()

        prompt = f"""User query: "{user_query}"
User facts: {json.dumps(facts_summary)}

Available services (read-only):
{service_caps}

Plan which services to query and with what parameters. Respond with JSON:
{{
  "services_to_query": [
    {{"service": "calendar", "method": "get_upcoming_events", "params": {{"days_ahead": 7}}}},
    {{"service": "weather", "method": "get_forecast", "params": {{"location": "home"}}}}
  ],
  "clarifying_questions": []
}}

If you need clarification before planning, add questions to clarifying_questions array and leave services_to_query empty.

IMPORTANT: Only suggest services that exist in the list above. Use "home" or "work" as location aliases when appropriate."""

        context = {
            "text": prompt,
            "user_id": user_id,
            "session_id": session_id,
            "force_intent": "system",
            "memory": self.memory
        }

        result = route_request(context)
        response_text = result.get("text", "").strip()

        try:
            llm_json = json.loads(response_text)
            service_plan = llm_json.get("services_to_query", [])
            clarifying_q = llm_json.get("clarifying_questions", [])

            logging.info(f"[ORCHESTRATOR] Service plan: {len(service_plan)} services")
            return service_plan, clarifying_q
        except json.JSONDecodeError:
            logging.error(f"[ORCHESTRATOR] Failed to parse service plan: {response_text}")
            return [], []

    async def _gather_context(
        self, service_plan: List[Dict], user_id: int
    ) -> Dict[str, Any]:
        """Step 3: Code executes the LLM's service plan."""

        gathered = {}
        user_facts = self.memory.get_all(user_id)

        for service_req in service_plan:
            service_name = service_req["service"]
            method = service_req["method"]
            params = service_req["params"]

            # Resolve location aliases
            if "location" in params:
                if params["location"] == "home":
                    params["location"] = user_facts.get("Home Location", "home")
                elif params["location"] == "work":
                    params["location"] = user_facts.get("Work Location", "work")

            try:
                result = execute_service(service_name, method, params, user_id, self.memory)
                gathered[service_name] = result
                logging.info(f"[ORCHESTRATOR] ✓ {service_name}.{method}()")
            except Exception as e:
                logging.error(f"[ORCHESTRATOR] ✗ {service_name}.{method}(): {e}")
                gathered[service_name] = {"error": str(e)}

        return gathered

    async def _synthesize_response(
        self,
        user_query: str,
        user_id: int,
        session_id: int,
        gathered_context: Dict[str, Any],
        conversation_history: List
    ) -> Dict[str, Any]:
        """Step 4: LLM synthesizes gathered data into natural response."""

        user_facts = self.memory.get_all(user_id)
        user_name = user_facts.get("name", "there")

        # Format gathered context for LLM
        context_summary = []
        for service_name, data in gathered_context.items():
            if "error" in data:
                context_summary.append(f"- {service_name}: [error: {data['error']}]")
            else:
                context_summary.append(f"- {service_name}: {json.dumps(data, indent=2)}")
        context_text = "\n".join(context_summary)

        prompt = f"""User query: "{user_query}"
User name: "{user_name}"

Gathered context:
{context_text}

Instructions:
1. Generate a natural, conversational response
2. Address the user by name: "{user_name}"
3. Synthesize the data (don't dump raw JSON)
4. Be concise but complete
5. If proposing actions (calendar create, email send, etc.), include them in proposed_actions array

Respond with JSON:
{{
  "response": "Your conversational response here",
  "proposed_actions": [
    {{
      "type": "calendar_create",
      "summary": "Human-readable action description",
      "params": {{"title": "...", "start": "...", "end": "..."}}
    }}
  ]
}}

If no actions needed, use empty array: "proposed_actions": []"""

        context = {
            "text": prompt,
            "user_id": user_id,
            "session_id": session_id,
            "force_intent": "system",
            "memory": self.memory
        }

        result = route_request(context)
        response_text = result.get("text", "").strip()

        try:
            llm_json = json.loads(response_text)
            return llm_json
        except json.JSONDecodeError:
            logging.error(f"[ORCHESTRATOR] Failed to parse synthesis: {response_text}")
            # Fallback: return raw text as response
            return {
                "response": response_text,
                "proposed_actions": []
            }
```

**File:** `backend/core/orchestration/service_executor.py`

```python
"""
Executes service calls based on LLM's plan.
Bridges between LLM decisions and actual service implementations.
"""

import logging
from typing import Dict, Any

def execute_service(
    service_name: str,
    method: str,
    params: Dict[str, Any],
    user_id: int,
    memory
) -> Dict[str, Any]:
    """
    Execute a service method with given parameters.

    Args:
        service_name: "calendar", "weather", "traffic", etc.
        method: Method name (e.g., "get_upcoming_events")
        params: Method parameters as dict
        user_id: User ID
        memory: MemoryStore instance

    Returns:
        Service response as dict

    Raises:
        ValueError: If service/method doesn't exist
        Exception: If service call fails
    """

    if service_name == "calendar":
        return _execute_calendar(method, params, user_id, memory)
    elif service_name == "weather":
        return _execute_weather(method, params, user_id, memory)
    elif service_name == "traffic":
        return _execute_traffic(method, params, user_id, memory)
    elif service_name == "email":
        return _execute_email(method, params, user_id, memory)
    elif service_name == "tasks":
        return _execute_tasks(method, params, user_id, memory)
    elif service_name == "web_fetch":
        return _execute_web_fetch(method, params, user_id, memory)
    elif service_name == "memory":
        return _execute_memory(method, params, user_id, memory)
    elif service_name == "whoop":
        return _execute_whoop(method, params, user_id, memory)
    elif service_name == "plex":
        return _execute_plex(method, params, user_id, memory)
    else:
        raise ValueError(f"Unknown service: {service_name}")

def _execute_calendar(method: str, params: Dict, user_id: int, memory):
    """Execute calendar service methods."""
    from actions.m365_provider import M365Provider

    user_facts = memory.get_all(user_id)
    m365 = M365Provider(memory, user_id)

    if method == "get_upcoming_events":
        days_ahead = params.get("days_ahead", 7)
        events = m365.get_upcoming_events(days_ahead=days_ahead)
        return {"events": events[:10]}  # Limit to 10 for LLM context

    elif method == "check_availability":
        date = params.get("date")
        # Implementation: check for conflicts on given date
        events = m365.get_events_on_date(date)
        return {"date": date, "free": len(events) == 0, "event_count": len(events)}

    else:
        raise ValueError(f"Unknown calendar method: {method}")

def _execute_weather(method: str, params: Dict, user_id: int, memory):
    """Execute weather service methods."""
    from core.weather_service import WeatherService

    user_facts = memory.get_all(user_id)
    api_key = user_facts.get("feature_provider_openweather_api_key")

    if not api_key:
        return {"error": "Weather API key not configured"}

    if method == "get_forecast":
        location = params.get("location")
        weather_service = WeatherService(api_key)
        data = weather_service.get_weather(location)

        if data:
            return {
                "location": data["location"],
                "temperature": data["temperature"],
                "conditions": data["description"],
                "humidity": data["humidity"]
            }
        else:
            return {"error": f"Could not fetch weather for {location}"}

    else:
        raise ValueError(f"Unknown weather method: {method}")

def _execute_traffic(method: str, params: Dict, user_id: int, memory):
    """Execute traffic service methods."""
    from core.traffic_service import TrafficService

    user_facts = memory.get_all(user_id)
    api_key = user_facts.get("feature_provider_here_api_key")

    if not api_key:
        return {"error": "Traffic API key not configured"}

    if method == "get_route":
        origin = params.get("origin")
        destination = params.get("destination")

        traffic_service = TrafficService(api_key)
        data = traffic_service.get_traffic_estimate(origin, destination)

        if data:
            return {
                "origin": origin,
                "destination": destination,
                "distance_km": data.get("distance"),
                "duration_minutes": data.get("duration"),
                "traffic_delay_minutes": data.get("traffic_delay", 0)
            }
        else:
            return {"error": f"Could not fetch route from {origin} to {destination}"}

    else:
        raise ValueError(f"Unknown traffic method: {method}")

# ... implement other service executors similarly
```

### Phase 2: Router Integration (1-2 hours)

**Modify:** `backend/core/router.py`

Add orchestration check:

```python
from core.orchestration.orchestrator import Orchestrator

def route_request(context: dict, stream: bool = False):
    # ... existing code ...

    # Check if orchestration is needed (after intent reasoning)
    if not force_intent and reasoning_result:
        orchestrator = Orchestrator(memory)
        orch_result = await orchestrator.orchestrate(
            user_query=text,
            user_id=context.get("user_id"),
            session_id=context.get("session_id"),
            conversation_history=conversation_history
        )

        if not orch_result.get("skip_orchestration"):
            return orch_result

    # ... continue with normal routing ...
```

### Phase 3: Testing (2-3 hours)

**File:** `backend/tests/core/test_orchestration.py`

Test scenarios:
1. Shopping with weather: "I need to buy groceries when the weather is nice"
2. Meeting planning: "Schedule coffee with Alice next week"
3. Airport travel: "I need to get to the airport by 2pm tomorrow"
4. Clarification handling: LLM asks follow-up questions
5. Service failures: Individual services fail gracefully
6. No orchestration needed: Simple queries skip orchestration

### Phase 4: Documentation & Cleanup (1 hour)

- Update CLAUDE.MD with orchestration architecture
- Add example prompts to documentation
- Code cleanup and logging

## Total Estimate: 5-7 hours (Reduced!)

**Why less time?**
- No need for orchestration decision LLM call (use Intent Reasoning result)
- Intent Reasoning already gives us service signals and entities
- Clarification handling already built-in
- Simpler flow with fewer LLM calls

## Success Criteria

✅ **LLM-Driven Decisions**
- [ ] Intent Reasoning extracts service signals and entities (FREE!)
- [ ] Code logic decides orchestration using Intent Reasoning data
- [ ] Lightweight LLM System plans which specific service methods to call
- [ ] Lightweight LLM System synthesizes data into natural responses
- [ ] Intent Reasoning generates clarification questions (FREE!)

✅ **No Hardcoding**
- [ ] Uses "system" intent for lightweight LLM routing
- [ ] User facts from memory.get_all()
- [ ] Service registry extensible (easy to add new services)

✅ **Conversational Intelligence**
- [ ] Uses user's name in responses
- [ ] Handles multi-turn conversations
- [ ] Asks clarifying questions when needed

✅ **Action Workflow**
- [ ] Proposed actions use LLM-generated summaries
- [ ] Actions routed through confirmation manager
- [ ] Multi-action confirmations supported

✅ **Reliability**
- [ ] Individual service failures don't block responses
- [ ] All tests pass at 100%
- [ ] Graceful degradation

## Key Optimizations from Wiki Learning

| Before Wiki Reading | After Wiki Reading |
|---------------------|-------------------|
| Separate LLM call for orchestration decision | Use Intent Reasoning `service_signals` (FREE!) |
| Separate LLM call for entity extraction | Use Intent Reasoning `entities` (FREE!) |
| Custom clarification logic | Use `is_ambiguous` + `clarification_question` (FREE!) |
| Build conversation context ourselves | Intent Reasoning already has 6 turns |
| 3-4 LLM calls per orchestration | **2 LLM calls total** (planning + synthesis) |
| No message attribution | Proper footer with provider/model/task type |
| Hardcoded relevance threshold (0.6) | Use Intent Reasoning's ML-based scores |

## Example Flow

**User:** "I need to buy groceries this weekend when the weather is nice"

**Step 1 (LLM):**
```json
{"needs_orchestration": true, "reasoning": "Requires both weather and calendar data"}
```

**Step 2 (LLM):**
```json
{
  "services_to_query": [
    {"service": "weather", "method": "get_forecast", "params": {"location": "home"}},
    {"service": "calendar", "method": "get_upcoming_events", "params": {"days_ahead": 7}}
  ],
  "clarifying_questions": []
}
```

**Step 3 (Code):** Executes service calls, resolves "home" → "Salford, UK"

**Step 4 (LLM):**
```json
{
  "response": "Hi Danny! Looking at the weekend weather in Salford, Saturday afternoon looks perfect - sunny and 18°C. I checked your calendar and you're free from 2pm-5pm. That would be a great time for grocery shopping!",
  "proposed_actions": []
}
```

**Result:** Natural, conversational response with user's name, synthesized context, no raw data dumps.

---

**Ready for implementation!**
