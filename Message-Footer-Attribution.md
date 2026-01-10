# Message Footer Attribution

THEO displays attribution footers below assistant messages to show which AI provider, model, and task type was used to generate each response.

## Overview

Every assistant message in THEO can display a footer showing:
- **Model Name**: The friendly name of the model (e.g., "Sonnet-4.5", "GPT-4o")
- **Provider Company**: The company that provides the model (e.g., "Anthropic", "OpenAI")
- **Task Type**: The intent or action that was performed (e.g., "General", "Coding", "Calendar")

**Example Footer**: `Sonnet-4.5 · Anthropic · Calendar`

## Footer Display Rules

The frontend (`Chat.svelte`) uses the `formatModelDisplay()` function to determine what footer to show:

### Messages WITHOUT Footers

Certain message types don't display footers:
- `provider === "memory"` - Responses resolved from memory cache
- `provider === "error"` - Error messages
- `provider === "action_router"` - Simple action confirmations

### Messages WITH Footers

All other assistant messages display footers based on their metadata.

## Response Format

Backend responses must include these fields for proper footer display:

```python
{
    "text": "The response content",
    "provider": "claude-sonnet",           # Provider ID from database
    "model": "claude-sonnet-4-5-20250929", # Model identifier
    "task_type": "general",                # Intent/action type
    "metadata": {
        # Optional: For LLM-enriched responses
        "llm_provider_name": "Sonnet-4.5",  # Friendly model name
        "llm_provider_type": "Anthropic"    # Company name
    }
}
```

## Footer Construction Methods

### Method 1: Standard LLM Responses

For direct LLM invocations (general chat, coding, research, etc.):

**Backend** (`core/router.py`):
```python
return {
    "text": llm_response,
    "provider": "claude-sonnet",           # Provider ID
    "model": "claude-sonnet-4-5-20250929", # Model ID
    "task_type": "general"                 # Intent
}
```

**Frontend Logic**:
1. Looks up provider ID in providers database
2. Extracts friendly name (e.g., "Sonnet-4.5") and type (e.g., "anthropic")
3. Maps type to company name (e.g., "anthropic" → "Anthropic")
4. Formats task type (e.g., "general" → "General")

**Displayed Footer**: `Sonnet-4.5 · Anthropic · General`

### Method 2: LLM-Enriched Action Responses

For action handlers that use LLM summarization (calendar enrichment, email digests, etc.):

**Backend** (`core/actions/calendar_handlers.py`):
```python
# Generate enriched summary using LLM
result = route_request(router_context)
llm_provider_id = result.get("provider")  # e.g., "claude-sonnet"

# Look up friendly name from database
provider_details = self.memory.get_provider(llm_provider_id)
friendly_name = provider_details.get("name")  # e.g., "Sonnet-4.5"
provider_type = provider_details.get("type")  # e.g., "anthropic"

# Map to company name
company_name = get_provider_company_name(provider_type)  # "Anthropic"

# Return with metadata
return {
    "text": enriched_summary,
    "provider": llm_provider_id,
    "model": result.get("model"),
    "task_type": "summarise_calendar",
    "metadata": {
        "llm_provider_name": friendly_name,   # "Sonnet-4.5"
        "llm_provider_type": company_name     # "Anthropic"
    }
}
```

**Frontend Logic**:
1. Checks for `metadata.llm_provider_name` and `metadata.llm_provider_type`
2. If both exist, uses them directly (skips database lookup)
3. Formats task type (e.g., "summarise_calendar" → "Summarise Calendar")

**Displayed Footer**: `Sonnet-4.5 · Anthropic · Summarise Calendar`

### Method 3: Action Router with LLM Processing

For action integrations that fetch external data and process it through the lightweight LLM (Plex, WHOOP, etc.):

**Backend** (`core/actions/plex_handlers.py`):
```python
# Fetch data from external service
items = plex_client.get_recently_watched(limit=5)

# Format data into summary
formatted_data = _format_recently_watched(items)

# Process through lightweight LLM
llm_result = self._process_with_llm(formatted_data, user_id)

# Build metadata
metadata = {
    "item_count": len(items),
    "service": "Plex",
    "sub_task": "Recently watched"
}

# Add LLM provider info from result
if llm_result.get("provider_name"):
    metadata["llm_provider_name"] = llm_result["provider_name"]
if llm_result.get("model"):
    metadata["llm_model"] = llm_result["model"]

return {
    "text": llm_result["text"],
    "provider": "action_router",  # Special provider for action integrations
    "model": None,
    "task_type": "plex",  # Lowercase service identifier
    "metadata": metadata
}
```

**`_process_with_llm()` Helper**:
```python
def _process_with_llm(self, raw_data: str, user_id: int) -> Dict:
    """Process raw data through lightweight LLM."""
    result = route_request({
        "text": prompt,
        "user_id": user_id,
        "force_intent": "system",  # Routes to lightweight LLM
        "memory": self.memory
    })

    # Extract provider name from metadata (NOT the provider ID!)
    provider_name = None
    if result.get("metadata"):
        provider_name = result["metadata"].get("provider_name")

    return {
        "text": result.get("text", raw_data),
        "provider_name": provider_name,  # e.g., "Haiku-4.5"
        "model": result.get("model")
    }
```

**Frontend Logic** (`Chat.svelte`):
```javascript
// Special handling for action_router responses
if (provider === "action_router") {
  if (taskType === "plex") {
    const processingModel = metadata?.llm_provider_name || "Sonnet-4.5";
    const service = metadata?.service || "Plex";
    const subTask = metadata?.sub_task || "Media";
    return `${processingModel} · ${service} · ${subTask}`;
  }

  if (taskType === "whoop") {
    const processingModel = metadata?.llm_provider_name || "Sonnet-4.5";
    return `${processingModel} · WHOOP · Live Data`;
  }

  return null; // Other action_router responses don't show footer
}
```

**Displayed Footers**:
- `Haiku-4.5 · Plex · Recently watched`
- `Sonnet-4.5 · Plex · On deck`
- `GPT-4o · Plex · Currently playing`
- `Haiku-4.5 · WHOOP · Live Data`

**Key Points**:
- `provider: "action_router"` signals special action integration handling
- `task_type` must be lowercase to match frontend conditionals
- `metadata.llm_provider_name` contains the friendly LLM name
- `metadata.service` and `metadata.sub_task` provide service-specific details
- Extract `provider_name` from `result["metadata"]["provider_name"]`, NOT `result["provider"]`

### Method 4: Special Providers

Some responses use specialized providers:

**Weather**:
```python
return {
    "text": weather_response,
    "provider": "weather",
    "model": "openweather",
    "task_type": "weather"
}
```
**Displayed Footer**: `OpenWeather · Weather`

## Provider Database Mapping

The `providers` table stores the mapping between provider IDs and friendly names:

```sql
-- Example provider records
INSERT INTO providers (id, name, type, model) VALUES
  ('claude-sonnet', 'Sonnet-4.5', 'anthropic', 'claude-sonnet-4-5-20250929'),
  ('claude-haiku', 'Haiku-4.5', 'anthropic', 'claude-haiku-4-5-20251001'),
  ('gpt-4o', 'GPT-4o', 'openai', 'gpt-4o-2024-11-20');
```

| Field | Purpose | Example |
|-------|---------|---------|
| `id` | Provider identifier used in backend | `claude-sonnet` |
| `name` | Friendly display name | `Sonnet-4.5` |
| `type` | Provider type for company mapping | `anthropic` |
| `model` | Full model identifier | `claude-sonnet-4-5-20250929` |

## Company Name Mapping

The `get_provider_company_name()` function maps provider types to company names:

```python
def get_provider_company_name(provider_type: str) -> str:
    """Map provider type to company display name."""
    company_mapping = {
        "openai": "OpenAI",
        "anthropic": "Anthropic",
        "google": "Google",
        "mistral": "Mistral",
        "grok": "xAI",
        "xai": "xAI",
    }
    return company_mapping.get(provider_type.lower(), provider_type.capitalize())
```

## Task Type Formatting

Task types are formatted by:
1. Capitalizing the first letter
2. Replacing underscores with spaces

**Examples**:
- `general` → `General`
- `coding` → `Coding`
- `read_calendar` → `Read Calendar`
- `summarise_calendar` → `Summarise Calendar`
- `important_email` → `Important Email`

## Implementation Examples

### Example 1: Simple Chat Response

```python
# Backend: core/router.py
def route_request(context):
    # ... LLM invocation ...
    return {
        "text": "Here's how to implement that feature...",
        "provider": "claude-sonnet",
        "model": "claude-sonnet-4-5-20250929",
        "task_type": "coding"
    }

# Frontend displays: "Sonnet-4.5 · Anthropic · Coding"
```

### Example 2: Calendar with Weather Enrichment

```python
# Backend: core/actions/calendar_handlers.py
def handle_read_calendar(self, user_text, session_id, user_id, context):
    # ... fetch events, enrich with weather ...

    # Use LLM to generate friendly summary
    summary, llm_provider_info = self._generate_enriched_summary(
        events, date_str, event_list, user_id
    )

    # Look up friendly provider name
    provider_details = self.memory.get_provider(llm_provider_info["id"])

    return {
        "text": summary,
        "provider": llm_provider_info["id"],
        "model": llm_provider_info["model"],
        "task_type": "summarise_calendar",
        "metadata": {
            "llm_provider_name": provider_details["name"],      # "Sonnet-4.5"
            "llm_provider_type": get_provider_company_name(
                provider_details["type"]
            )  # "Anthropic"
        }
    }

# Frontend displays: "Sonnet-4.5 · Anthropic · Summarise Calendar"
```

### Example 3: Proactive Notification

```python
# Backend: core/proactive/calendar_service.py
def _generate_notification(event, lead_time_minutes, memory_store, user_id):
    # Use LLM for summarization
    result = route_request(context)

    provider_id = result.get("provider")
    model = result.get("model")

    return notification_text, provider_id, model

# Backend: core/proactive/message_poster.py
def post_proactive_message(memory_store, user_id, message_type, content,
                           provider_id, model):
    # Post to turns table
    memory_store.save_turn(
        session_id=session_id,
        role="assistant",
        content=content,
        provider_id=provider_id,  # e.g., "claude-sonnet"
        model=model,               # e.g., "claude-sonnet-4-5-20250929"
        intent="proactive_notification",
        metadata={
            "proactive": True,
            "type": message_type  # e.g., "calendar_reminder"
        }
    )

# Frontend displays: "Sonnet-4.5 · Anthropic · Proactive Notification"
```

## Common Issues and Solutions

### Issue: Missing Footer

**Symptoms**: Message appears without any footer

**Causes**:
1. `provider` is set to `"action_router"`, `"memory"`, or `"error"`
2. `provider` or `model` fields are missing from response
3. Provider ID doesn't exist in database

**Solution**:
```python
# Ensure provider and model are set
result = {
    "text": response_text,
    "provider": actual_provider_id,  # NOT "action_router"
    "model": actual_model_id,
    "task_type": "your_task_type"
}
```

### Issue: Generic Provider Name

**Symptoms**: Footer shows ID instead of friendly name (e.g., "claude-sonnet · Anthropic · General")

**Causes**:
1. Provider not registered in `providers` table
2. `name` field in database is empty/missing

**Solution**:
```sql
-- Ensure provider has friendly name
UPDATE providers
SET name = 'Sonnet-4.5'
WHERE id = 'claude-sonnet';
```

### Issue: Wrong Provider Attribution

**Symptoms**: Footer shows wrong model (e.g., action uses one model but footer shows another)

**Causes**:
1. Using `route_request()` but not capturing provider/model from result
2. Hardcoding provider/model instead of using actual values

**Solution**:
```python
# WRONG: Hardcoded attribution
return {
    "text": llm_summary,
    "provider": "action_router",  # ❌ Wrong!
    "model": None
}

# CORRECT: Use actual provider from LLM call
result = route_request(context)
return {
    "text": result.get("text"),
    "provider": result.get("provider"),  # ✅ Correct!
    "model": result.get("model")
}
```

### Issue: Metadata Not Used

**Symptoms**: Calendar/email enrichment shows provider ID instead of friendly name

**Causes**:
1. `metadata.llm_provider_name` not set
2. `metadata.llm_provider_type` not set

**Solution**:
```python
# Look up friendly provider details
provider_details = self.memory.get_provider(llm_provider_id)

result["metadata"] = {
    "llm_provider_name": provider_details.get("name"),  # ✅ Required
    "llm_provider_type": get_provider_company_name(
        provider_details.get("type")
    )  # ✅ Required
}
```

## Frontend Display Logic

The complete frontend logic (`Chat.svelte`):

```javascript
function formatModelDisplay(provider, model, taskType, metadata = {}) {
  // Skip footer for special providers
  if (provider === "memory" || provider === "error" || provider === "action_router") {
    return null;
  }

  // Use metadata if available (for LLM-enriched responses)
  if (metadata?.llm_provider_name && metadata?.llm_provider_type) {
    const modelName = metadata.llm_provider_name;
    const providerType = metadata.llm_provider_type;
    const routing = taskType
      ? taskType.charAt(0).toUpperCase() + taskType.slice(1).replace(/_/g, " ")
      : "General";

    return `${modelName} · ${providerType} · ${routing}`;
  }

  // Special handling for weather provider
  if (provider === "weather") {
    if (model === "openweather") {
      return "OpenWeather · Weather";
    }
    return `${model} · Weather`;
  }

  // Standard LLM providers - look up in providers database
  // ... (database lookup logic) ...
}
```

## Testing Footer Display

### Manual Testing

1. **Test General Chat**:
   ```
   User: "What is Python?"
   Expected Footer: "Sonnet-4.5 · Anthropic · General"
   ```

2. **Test Calendar Enrichment**:
   ```
   User: "What's on my calendar today?"
   Expected Footer: "Sonnet-4.5 · Anthropic · Summarise Calendar"
   ```

3. **Test Coding Intent**:
   ```
   User: "Write a function to sort an array"
   Expected Footer: "Sonnet-4.5 · Anthropic · Coding"
   ```

4. **Test Proactive Notifications**:
   - Wait for calendar reminder
   - Expected Footer: "Sonnet-4.5 · Anthropic · Proactive Notification"

### Automated Testing

Check the response structure in tests:

```python
def test_calendar_enrichment_footer():
    result = calendar_handler.handle_read_calendar(
        user_text="What's on my calendar today?",
        session_id="test",
        user_id=1,
        context={}
    )

    # Verify metadata is set
    assert result["metadata"]["llm_provider_name"] == "Sonnet-4.5"
    assert result["metadata"]["llm_provider_type"] == "Anthropic"
    assert result["task_type"] == "summarise_calendar"
    assert result["provider"] == "claude-sonnet"
    assert result["model"] == "claude-sonnet-4-5-20250929"
```

## Best Practices

1. **Always Set Provider and Model**: Every assistant response should have these fields
2. **Use Database Lookup**: For LLM-enriched actions, look up friendly names from the database
3. **Set Metadata for Enrichment**: When using LLM for summarization, set `llm_provider_name` and `llm_provider_type`
4. **Don't Hardcode "action_router"**: Only use it for non-LLM action confirmations
5. **Test Footer Display**: Verify footers appear correctly in manual testing
6. **Keep Provider Database Updated**: Ensure all providers have friendly names configured

## Related Documentation

- [[Multi-Model Routing]] - How THEO routes requests to different providers
- [[AI Providers]] - Configuring AI providers and models
- [[Context Aware Planning]] - Calendar enrichment with weather/traffic
- [[Proactive Notifications]] - Background calendar and email monitoring

---

**Last Updated**: January 2, 2026
