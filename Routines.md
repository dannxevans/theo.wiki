# Routines

**Status**: ✅ Production Ready
**Version**: 1.0
**Last Updated**: January 2, 2026

## Overview

Routines are user-defined workflows that bundle multiple actions together and execute them automatically with a single trigger phrase. Results from all actions are consolidated by a lightweight LLM into a single, cohesive response.

### Key Features

- 🎯 **Multi-Action Execution**: Combine weather, routing, calendar, email, and custom LLM actions
- 🤖 **Intelligent Consolidation**: Results are automatically consolidated into natural language
- 🔄 **Parallel Processing**: Actions execute sequentially with proper error handling
- 📍 **Location Resolution**: Automatically resolves "home" and "work" aliases from memory
- ⚡ **Real-Time Streaming**: Results stream to frontend via SSE

---

## Example Usage

### "Good Morning" Routine

**Trigger**: "good morning"

**Actions**:
1. Check today's calendar
2. Check emails (filter: important, unread only)
3. Summarize unread emails
4. Get weather forecast
5. Get motivational quote

**Result**:
```
Good morning, Danny!

Today's Overview (Friday, January 2)

Calendar: You've got Gym at 6:00 PM tonight.

Weather: It's cold out there - 4°C in Wirral but feels like freezing
with the wind. Scattered clouds. Definitely layer up.

Emails: You have 9 emails total (6 unread). Two need attention:
- Critical P1 incident from colleague about BetaLab
- Legal matter from solicitor needing dad's signature

Action Items: Check that P1 incident first, then follow up on legal
document when you get a chance.

Have a great day!
```

### "Commute Check" Routine

**Trigger**: "Commute Check"

**Actions**:
1. Get weather forecast for Work
2. Get route from Home to Work with live traffic
3. Get motivational quote for the drive

**Result**:
```
Commute Check: Home to Work
8 Harefields Way, Wirral → Soapworks, Salford

Current Conditions: 4°C (feels like 0°C), scattered clouds

Route Status: 66 km, 55 minutes. Traffic adding ~4 minutes.
M60 clockwise may get congested this afternoon.

Quote: "The only impossible journey is the one you never begin."
- Tony Robbins

Safe travels! 🚗
```

---

## Architecture

### System Flow

```
User Message → Detector → Executor → Consolidator → Response
     ↓             ↓          ↓            ↓            ↓
 "good morning"  Match    Run 5      Format      "Good morning,
                trigger   actions   results     Danny! ..."
```

### Components

#### 1. Detector (`core/routines/detector.py`)
- Matches user messages against routine triggers
- Case-insensitive, exact phrase matching
- Returns matched routine definition

#### 2. Executor (`core/routines/executor.py`)
- Executes actions sequentially
- Delegates to existing action handlers (calendar, email, etc.)
- Handles weather/routing with location resolution
- Tracks success/failure for each action
- **86.79% test coverage**

#### 3. Consolidator (`core/routines/consolidator.py`)
- Uses lightweight LLM (system intent) for efficiency
- Consolidates all action results into single response
- Gracefully handles partial failures
- Provides fallback text if LLM unavailable
- **100% test coverage**

---

## Action Types

### Calendar Actions
- `calendar_read` - Check calendar events
- `book_appointment` - Schedule event
- `update_appointment` - Modify event
- `cancel_appointment` - Delete event

### Email Actions
- `email_check` - Check emails (with filters)
- `email_summary` - Summarize unread emails
- `read_email` - Read specific emails
- `compose_email` - Draft new email
- `email_reply` - Reply to email
- `send_email` - Send email

### Location-Based Actions
- `weather` - Get weather forecast (supports location aliases)
- `route` - Get route with live traffic (supports location aliases)

### Custom Actions
- `custom_action` - Execute arbitrary LLM prompt

---

## Location Resolution

### Problem Solved

Users store locations as memory facts:
- `Home Location: "8 Harefields Way, Wirral. CH494SB"`
- `Work Location: "Soapworks, Colgate Ln, Salford M5 3LZ"`

Routines automatically resolve these aliases:
- **Weather**: "weather for work" → resolves to Salford
- **Routing**: "route from home to work" → resolves both locations

### Implementation

**Weather Handler** (`core/router.py:948-1004`):
1. Detects location aliases (home, work, office)
2. Queries memory facts with `user_id="local"`
3. Extracts **city name only** for OpenWeather API
4. Example: "Soapworks, Colgate Ln, Salford M5 3LZ" → "Salford"

**Routing Handler** (`core/router.py:1095-1194`):
1. Extracts origin/destination using improved regex
2. Resolves both location aliases from memory
3. Keeps **city + postcode** for HERE API
4. Example: "Salford M5 3LZ" (works better with HERE geocoding)

### Critical Fix: User ID Handling

**Issue**: Memory facts stored under `user_id="local"` (string), but authenticated requests pass `user_id=1` (integer).

**Solution**: Hardcoded `memory_user_id = "local"` in weather/routing handlers:

```python
# ✅ CORRECT - Memory facts are under "local"
memory_user_id = "local"
memories = memory.get_relevant_memories(memory_user_id, "home location")
```

**Impact**: Without this fix, location resolution silently fails. See [GitHub Issue](../dev-docs/github-issue-user-id-consistency.md) for long-term solution.

---

## API Integration

### OpenWeather API

**Requirements**:
- City names ONLY (e.g., "Salford", "Wirral")
- Format: `{city}` or `{city},{country_code}`
- Does NOT work with full addresses or postcodes

**Address Extraction**:
```python
# Input: "Soapworks, Colgate Ln, Salford M5 3LZ"
# Output: "Salford"

postcode_pattern = r'[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}'
part_clean = re.sub(postcode_pattern, '', part).strip()
```

### HERE API

**Requirements**:
- Full addresses OR city+postcode work well
- Format: `{street}, {city} {postcode}` or `{city} {postcode}`
- Robust geocoding handles variations

**Address Extraction**:
```python
# Input: "Soapworks, Colgate Ln, Salford M5 3LZ"
# Output: "Colgate Ln, Salford M5 3LZ" (last 2 parts)

if len(parts) >= 2 and postcode_detected:
    location = ", ".join(parts[-2:])
```

---

## Database Schema

### `user_routines` Table

```sql
CREATE TABLE user_routines (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id TEXT NOT NULL,                    -- User identifier
    name TEXT NOT NULL,                        -- Routine name
    triggers TEXT NOT NULL,                    -- JSON array of trigger phrases
    actions TEXT NOT NULL,                     -- JSON array of action definitions
    consolidation_prompt TEXT,                 -- Custom LLM consolidation prompt
    enabled INTEGER DEFAULT 1,                 -- 1=enabled, 0=disabled
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Action Definition Schema

```json
{
  "type": "weather",
  "description": "Get weather forecast for Work",
  "params": {},
  "customPrompt": null  // Only for custom_action type
}
```

### Routine Definition Example

```json
{
  "name": "Commute Check",
  "triggers": ["Commute Check", "commute check"],
  "consolidation_prompt": "Present the commute information in a friendly, concise format...",
  "actions": [
    {
      "type": "weather",
      "description": "Get weather forecast for Work",
      "params": {}
    },
    {
      "type": "route",
      "description": "Get route and traffic information from Home to Work",
      "params": {}
    },
    {
      "type": "custom_action",
      "description": "Give me a motivational quote for the drive",
      "customPrompt": "Give me a motivational quote for the drive"
    }
  ]
}
```

---

## REST API

### List Routines
```
GET /api/routines
Authorization: Bearer {token}
```

**Response**:
```json
{
  "routines": [
    {
      "id": 1,
      "name": "Good Morning",
      "triggers": ["good morning"],
      "actions": [...],
      "enabled": true,
      "created_at": "2026-01-01T10:00:00",
      "updated_at": "2026-01-02T08:00:00"
    }
  ]
}
```

### Create Routine
```
POST /api/routines
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Evening Wrap-up",
  "triggers": ["wrap up", "end of day"],
  "consolidation_prompt": "Summarize the day...",
  "actions": [
    {
      "type": "calendar_read",
      "description": "Tomorrow's calendar",
      "params": {"timeframe": "tomorrow"}
    }
  ]
}
```

### Update Routine
```
PUT /api/routines/{id}
Authorization: Bearer {token}
```

### Delete Routine
```
DELETE /api/routines/{id}
Authorization: Bearer {token}
```

### Execute Routine (Internal)
Routines execute automatically when user message matches a trigger phrase. No direct API endpoint.

---

## Testing

### Test Coverage

**Total**: 33 tests, all passing ✅

**Test Files**:
- `test_executor.py` - 16 tests (86.79% coverage)
  - Routine execution (success, failure, partial)
  - Action routing (weather, routing, calendar, email, custom)
  - Error handling and context preservation

- `test_consolidator.py` - 11 tests (100% coverage)
  - Result consolidation with LLM
  - Fallback handling when LLM fails
  - Custom prompt support

- `test_location_resolution.py` - 11 tests
  - User ID string vs integer issue
  - Address parsing for OpenWeather vs HERE
  - Regex pattern matching
  - End-to-end integration tests

### Running Tests

```bash
cd backend
python3 -m pytest tests/core/routines/ -v
```

### Example Test

```python
def test_execute_routine_success(simple_routine, mock_context):
    """Test successful routine execution."""
    with patch('core.router.route_request') as mock_route:
        mock_route.return_value = {
            "text": "Hello! How can I help you?",
            "provider": "openai",
            "model": "gpt-4"
        }

        result = execute_routine(simple_routine, mock_context)

    assert result["routine_name"] == "Test Routine"
    assert result["success_count"] == 1
    assert result["failure_count"] == 0
```

---

## Error Handling

### Action Failures

When an action fails:
1. Error is logged with full traceback
2. Action marked as `status: "failed"` with error message
3. Execution continues with remaining actions
4. Consolidator includes failure notice in response

**Example**:
```json
{
  "routine_name": "Morning Routine",
  "actions": [
    {
      "type": "weather",
      "status": "success",
      "result": {"text": "3°C in Salford..."}
    },
    {
      "type": "route",
      "status": "failed",
      "error": "Routing service unavailable"
    }
  ],
  "success_count": 1,
  "failure_count": 1,
  "partial_success": true
}
```

### Consolidation Failures

If LLM consolidation fails, fallback response is generated:

```python
if failure_count == len(actions):
    return "All actions failed. Please try again later."
elif failure_count > 0:
    return "Some actions completed: {successful_results_here}"
else:
    return "{all_successful_results_concatenated}"
```

---

## Frontend Integration

### UI Components

**File**: `frontend/src/components/settings/RoutinesSettings.svelte`

Features:
- Create/edit/delete routines
- Add/remove/reorder actions
- Set custom consolidation prompts
- Enable/disable routines
- Custom action highlighting (gradient background)

### Action Type Selector

```svelte
<select bind:value={action.type} on:change={() => updateActionType(index, action.type)}>
  <option value="calendar_read">Read Calendar</option>
  <option value="email_check">Check Emails</option>
  <option value="weather">Weather</option>
  <option value="route">Route/Traffic</option>
  <option value="custom_action">Custom Action</option>
</select>
```

### Custom Prompt Input

For `custom_action` type only:
```svelte
{#if action.type === "custom_action"}
  <input
    type="text"
    bind:value={action.customPrompt}
    placeholder="Enter custom prompt (e.g., 'Tell me a joke')"
    class="custom-prompt-input"
  />
{/if}
```

---

## Performance

### Consolidation LLM

Routines use the **system intent** for consolidation:
- **Model**: Lightweight (e.g., Haiku, GPT-4o-mini)
- **Latency**: ~500-1000ms
- **Cost**: Minimal (consolidation prompts are small)
- **Purpose**: Format action results, not heavy computation

### Execution Time

Typical routine execution:
- **Weather action**: 200-500ms
- **Routing action**: 300-700ms
- **Calendar action**: 100-300ms
- **Email action**: 200-500ms
- **Custom action**: 1000-3000ms (depends on LLM)
- **Consolidation**: 500-1000ms

**Total**: ~2-5 seconds for a 3-5 action routine

---

## Known Issues & Workarounds

### 1. User ID Inconsistency (CRITICAL)

**Issue**: Memory facts stored under `user_id="local"` (string), but authenticated users have numeric IDs.

**Impact**: Affects location resolution, preferences, memory facts across entire application.

**Workaround**: Hardcoded `memory_user_id = "local"` in weather/routing handlers.

**Long-term Fix**: See [GitHub Issue](../dev-docs/github-issue-user-id-consistency.md)

### 2. OpenWeather API Limitations

**Issue**: OpenWeather requires city names, not full addresses.

**Workaround**: Extract city by removing postcodes and street names.

**Limitation**: Works for UK addresses. International addresses may need different parsing logic.

### 3. Regex Pattern Fragility

**Issue**: Location extraction patterns may fail with unusual query formats.

**Solution**: Comprehensive test suite covers common variations. Add new patterns as edge cases discovered.

---

## Best Practices

### Creating Effective Routines

1. **Keep it focused**: 3-5 actions per routine is ideal
2. **Order matters**: Put critical actions first (they execute sequentially)
3. **Use descriptive names**: "Morning Briefing" better than "Routine 1"
4. **Customize consolidation**: Tailor the LLM prompt for best results

### Consolidation Prompts

**Good**:
```
"Present the weather and route information in a friendly,
conversational format. Include driving tips if weather is poor."
```

**Bad**:
```
"Show results"
```

### Action Descriptions

Use descriptions to customize queries:

**Weather**:
- ✅ "Get weather forecast for Work"
- ✅ "What's the weather at home"
- ❌ "Get weather forecast" (too generic)

**Routing**:
- ✅ "Get route and traffic from Home to Work"
- ✅ "Plan my commute"
- ❌ "Get route" (missing origin/destination)

---

## Troubleshooting

### Routine Not Triggering

**Check**:
1. Routine is enabled (`enabled = 1` in database)
2. Trigger phrase matches exactly (case-insensitive)
3. User is authenticated

**Logs**:
```bash
grep "ROUTINES" backend.log
```

### Location Not Resolving

**Check**:
1. Memory facts exist: `SELECT * FROM memories WHERE user_id = 'local' AND key LIKE '%Location'`
2. Capitalization: "Home Location" not "home location"
3. Query includes "home", "work", "office" keywords

**Test**:
```python
memory.get_relevant_memories("local", "home location", max_results=5)
```

### Weather Returns Generic Error

**Possible Causes**:
1. OpenWeather API key invalid
2. City name not recognized (check extraction logic)
3. Full address passed instead of city name

**Solution**: Check logs for actual location sent to OpenWeather API.

### Routing Fails

**Possible Causes**:
1. HERE API key invalid
2. Origin or destination not extracted from query
3. Locations not geocodable

**Solution**: Test geocoding directly via HERE API.

---

## Development

### Adding New Action Types

1. **Define action type** in `executor.py`:
```python
action_type_mapping = {
    "new_action": "new_intent",  # Map to intent
}
```

2. **Add action handler** in `executor.py`:
```python
elif action_type == "new_action":
    action_context = {
        "text": params.get("text", "Execute new_action"),
        "intent": intent,
        # ... other context
    }
```

3. **Add to frontend** in `RoutinesSettings.svelte`:
```javascript
{
  type: "new_action",
  label: "New Action",
  description: "Execute new action",
  defaultParams: {}
}
```

4. **Write tests** in `test_executor.py`:
```python
def test_execute_new_action(mock_context):
    result = _execute_action(
        action_type="new_action",
        params={},
        # ... context
    )
    assert result is not None
```

### Debugging

Enable detailed logging:
```python
logging.basicConfig(level=logging.INFO)
```

Logs include:
- `[ROUTINES] Executing routine '{name}' with {n} actions`
- `[ROUTINES] Executing action: {type}`
- `[ROUTINES] Action {type} completed successfully`
- `[ROUTINES] Action {type} failed: {error}`
- `[ROUTINES] Consolidating results: {success} succeeded, {failed} failed`

---

## Related Documentation

- [Architecture](Architecture.md) - Overall system design
- [Memory System](Memory-System.md) - How memory facts work
- [Multi-Model Routing](Multi-Model-Routing.md) - Intent classification
- [Microsoft 365 Integration](Microsoft-365-Integration.md) - Calendar/email actions
- [Testing Guide](Testing-Guide.md) - Running tests

---

## Changelog

### v1.0 (January 2, 2026)
- ✅ Initial release
- ✅ Support for 12+ action types
- ✅ Location resolution for weather/routing
- ✅ Intelligent consolidation with lightweight LLM
- ✅ 33 passing tests (86.79% executor coverage, 100% consolidator coverage)
- ✅ Comprehensive documentation

### Known Issues
- [ ] User ID inconsistency (see GitHub issue)
- [ ] International address parsing not tested
- [ ] No support for scheduled/time-triggered routines (manual trigger only)

---

## Future Enhancements

### Planned Features
- 🕐 **Scheduled Routines**: Execute at specific times (e.g., "8am daily")
- 🌍 **International Support**: Better address parsing for non-UK locations
- 🔁 **Conditional Logic**: "If calendar has meetings, then check traffic"
- 📊 **Analytics**: Track routine usage, success rates, execution times
- 🎨 **Routine Templates**: Pre-built routines for common use cases
- 🔗 **Routine Chaining**: One routine triggers another

### Technical Debt
- Fix user ID inconsistency (migrate "local" to actual user IDs)
- Add routine execution history/logs to database
- Implement routine versioning
- Add routine sharing between users

---

## Support

For issues or questions:
1. Check [Troubleshooting](#troubleshooting) section
2. Review [known issues](#known-issues--workarounds)
3. Check backend logs: `tail -f backend.log | grep ROUTINES`
4. Open GitHub issue with logs and routine definition
