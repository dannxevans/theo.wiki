# Lightweight LLM (System Intent)

The "lightweight LLM" is THEO's internal mechanism for using AI models for behind-the-scenes tasks like summarization, email generation, and content formatting. It's implemented through the **`system` intent** in THEO's routing configuration.

## What is the Lightweight LLM?

The lightweight LLM is **not a separate model** - it's a routing preference that determines which AI provider should handle internal system tasks. When you configure a provider for the "system" intent, you're telling THEO which model to use for:

- Calendar event summarization
- Email reply generation
- Proactive notification formatting
- Email digest creation
- Internal content transformations

## Why "Lightweight"?

The term "lightweight" refers to:

1. **Task Complexity**: These are simpler, more structured tasks compared to general conversation
2. **Cost Optimization**: You can use faster, cheaper models (like GPT-4o-mini or Claude Haiku) for these tasks
3. **Performance**: Internal tasks benefit from quick responses rather than deep reasoning
4. **Background Operation**: These tasks happen automatically without user-facing delays

**Important**: "Lightweight" is about the **use case**, not the model itself. You can configure any provider (Sonnet, GPT-4o, Haiku, etc.) for the system intent - the choice is yours.

## How It Works

### System Intent Routing

When THEO needs to generate internal content, it uses `force_intent="system"` to route the request:

```python
# Example: Calendar enrichment summary
router_context = {
    "text": prompt,
    "session_id": "calendar_enrichment",
    "memory": memory_store,
    "user_id": str(user_id),
    "force_intent": "system",  # Use system intent routing
    "system_message": system_prompt
}

result = route_request(router_context)
```

The router then:
1. Checks for a provider configured for the "system" intent
2. Uses that provider to generate the content
3. Falls back to a default if no system provider is configured

### Configuration

You configure the lightweight LLM by setting which provider should handle the "system" intent:

**Via Settings UI**:
1. Go to Settings → Routing
2. Find the "System" intent
3. Select your preferred provider (e.g., "Haiku-4.5" for speed, "Sonnet-4.5" for quality)
4. Optionally configure a fallback provider

**Via Database**:
```sql
-- Set GPT-4o-mini as the system intent provider
UPDATE routing
SET provider_id = 'gpt-4o-mini'
WHERE user_id = 'local' AND intent = 'system';

-- Set fallback provider
UPDATE routing
SET fallback_provider_id = 'claude-haiku'
WHERE user_id = 'local' AND intent = 'system';
```

## Use Cases

### 1. Calendar Event Summarization

When you ask "What's on my calendar today?" and events have weather/traffic data:

```python
# backend/core/actions/calendar_handlers.py
router_context = {
    "text": prompt,  # "Generate friendly summary of events with weather..."
    "force_intent": "system",
    "system_message": "You are a calendar assistant..."
}

result = route_request(router_context)
```

**Output**: "Good morning, Danny! You've got work at Soapworks in Salford at 9 AM—expect cold weather (0.6°C)..."

**Why lightweight?**: Simple summarization task, doesn't need deep reasoning

### 2. Email Reply Generation

When you reply to an email:

```python
# backend/core/actions/email_handlers.py
router_context = {
    "text": "Generate professional reply: I will look at this in the morning",
    "force_intent": "system",
    "system_message": "You are an email assistant..."
}

result = route_request(router_context)
```

**Output**: "Hi [Name],\n\nThank you for your email. I'll review this in the morning and get back to you.\n\nBest regards,\nDanny"

**Why lightweight?**: Structured email generation, follows template patterns

### 3. Proactive Calendar Notifications

When the background scheduler sends calendar reminders:

```python
# backend/core/proactive/calendar_service.py
router_context = {
    "text": prompt,  # Event details + "Generate friendly reminder..."
    "session_id": "proactive_summarization",
    "force_intent": "system"
}

result = route_request(router_context)
```

**Output**: "Hey Danny, just a heads up - your Team Meeting is starting at 2:00 PM in 15 minutes. It's in Conference Room A."

**Why lightweight?**: Notification formatting, predictable structure

### 4. Email Digest Summarization

When batching non-urgent emails:

```python
# backend/core/proactive/email_service.py
router_context = {
    "text": "Summarize these 5 emails into a digest...",
    "force_intent": "system"
}

result = route_request(router_context)
```

**Output**: "📬 Email Digest: You received 5 new emails including updates from Marketing Team and John's project status..."

**Why lightweight?**: List summarization, simple formatting

## Provider Selection Strategy

### Recommended Configurations

**Cost-Optimized Setup**:
```
System Intent: GPT-4o-mini or Claude Haiku
Fallback: Claude Haiku or GPT-3.5-turbo
```
- Fast responses
- Low cost per request
- Suitable for most internal tasks

**Quality-Focused Setup**:
```
System Intent: Claude Sonnet or GPT-4o
Fallback: GPT-4o-mini
```
- Higher quality summaries
- Better at complex formatting
- More expensive but more reliable

**Balanced Setup**:
```
System Intent: Claude Haiku
Fallback: Claude Sonnet
```
- Good speed and quality
- Falls back to better model if needed
- Anthropic-only stack

### Selection Criteria

| Factor | Lightweight Model | General Model |
|--------|------------------|---------------|
| **Speed** | Fast (< 1s) | Moderate (1-3s) |
| **Cost** | Low ($0.001/1k) | Medium ($0.01/1k) |
| **Task Type** | Structured, templated | Open-ended, creative |
| **User Visibility** | Background | Direct response |
| **Complexity** | Simple summarization | Deep reasoning |

## Implementation Details

### Force Intent Parameter

The `force_intent` parameter bypasses normal intent classification:

```python
# WITHOUT force_intent (normal flow):
context = {
    "text": "What's the weather like?",
    "session_id": session_id,
    "user_id": user_id
}
# Router classifies intent → "weather"

# WITH force_intent (system tasks):
context = {
    "text": "Generate email reply...",
    "force_intent": "system"  # Skip classification, use system routing
}
# Router uses system intent directly
```

**Why?**: Prevents infinite loops and ensures internal tasks use the right model

### Routing Fallback Chain

When routing a system intent request:

1. **Primary**: Check routing table for system intent provider
   ```sql
   SELECT provider_id FROM routing
   WHERE user_id = 'local' AND intent = 'system'
   ```

2. **Fallback**: Check fallback provider for system intent
   ```sql
   SELECT fallback_provider_id FROM routing
   WHERE user_id = 'local' AND intent = 'system'
   ```

3. **Default**: Use general provider as last resort
   - Looks for any enabled provider
   - Prevents total failure

### Session Isolation

System intent requests use isolated sessions:

```python
"session_id": "calendar_enrichment"  # Not the user's chat session
"session_id": "proactive_summarization"
"session_id": "email_reply_generation"
```

**Why?**:
- Keeps internal prompts out of user conversation history
- Prevents context pollution
- Allows independent provider selection

## Configuration Examples

### Example 1: Use Haiku for All Internal Tasks

```sql
-- Set Haiku as system provider
UPDATE routing
SET provider_id = 'claude-haiku',
    fallback_provider_id = 'claude-sonnet'
WHERE user_id = 'local' AND intent = 'system';
```

**Result**: All calendar summaries, email replies, and notifications use Haiku for speed

### Example 2: Use GPT-4o-mini for Cost Savings

```sql
-- Set GPT-4o-mini as system provider
UPDATE routing
SET provider_id = 'gpt-4o-mini',
    fallback_provider_id = 'gpt-4o'
WHERE user_id = 'local' AND intent = 'system';
```

**Result**: Minimize API costs while maintaining quality

### Example 3: Match Your Primary Provider

If you use Sonnet for general chat, you might want consistency:

```sql
-- Use same provider for system tasks
UPDATE routing
SET provider_id = 'claude-sonnet',
    fallback_provider_id = 'claude-haiku'
WHERE user_id = 'local' AND intent = 'system';
```

**Result**: Consistent quality and style across all responses

## Common Misconceptions

### ❌ Misconception 1: "Lightweight LLM is a specific model"
**Reality**: It's a **routing configuration**, not a model. You choose which model to use.

### ❌ Misconception 2: "System tasks always use a small/cheap model"
**Reality**: You can configure **any provider** for system intent (Sonnet, GPT-4o, etc.)

### ❌ Misconception 3: "Lightweight LLM only works with OpenAI"
**Reality**: Works with **all providers** - Anthropic, OpenAI, Google, Mistral, xAI

### ❌ Misconception 4: "I need separate API keys for lightweight LLM"
**Reality**: Uses the **same provider credentials** as your other intents

### ❌ Misconception 5: "System intent is hidden/internal only"
**Reality**: It's a **regular intent** you can configure in Settings → Routing

## Troubleshooting

### Issue: "Missing LLM provider configuration for system intent"

**Cause**: No provider configured for system intent

**Solution**:
```sql
-- Check current configuration
SELECT intent, provider_id, fallback_provider_id
FROM routing
WHERE user_id = 'local' AND intent = 'system';

-- Set a provider
UPDATE routing
SET provider_id = 'claude-sonnet'
WHERE user_id = 'local' AND intent = 'system';
```

### Issue: System tasks failing but general chat works

**Cause**: System intent provider has expired/invalid credentials

**Solution**:
1. Check provider credentials: Settings → AI Providers
2. Verify API key is valid
3. Test with a different provider for system intent

### Issue: Poor quality calendar summaries

**Cause**: Using a model not good at structured summarization

**Solution**: Switch to a better model for system intent:
```sql
UPDATE routing
SET provider_id = 'claude-sonnet'  -- Better at summaries
WHERE user_id = 'local' AND intent = 'system';
```

### Issue: Slow internal task responses

**Cause**: Using a slow/expensive model for system intent

**Solution**: Switch to a faster model:
```sql
UPDATE routing
SET provider_id = 'claude-haiku'  -- Much faster
WHERE user_id = 'local' AND intent = 'system';
```

## Best Practices

### 1. Separate System and General Providers

Use different providers for different purposes:
```
General/Coding: Sonnet-4.5 (quality)
System: Haiku-4.5 (speed)
Research: GPT-4o (deep thinking)
```

### 2. Configure Fallbacks

Always set a fallback provider:
```sql
UPDATE routing
SET provider_id = 'claude-haiku',
    fallback_provider_id = 'claude-sonnet'
WHERE intent = 'system';
```

### 3. Monitor Costs

Track system intent usage:
```sql
SELECT
    provider_id,
    COUNT(*) as requests,
    AVG(latency_ms) as avg_latency
FROM provider_requests
WHERE intent = 'system'
GROUP BY provider_id;
```

### 4. Test Different Models

Try different providers to find the best balance:
- Run calendar summaries with Haiku
- Compare quality vs. Sonnet
- Measure response times
- Check API costs

### 5. Use Model-Specific Strengths

Match model to task:
- **Haiku**: Quick notifications, simple formatting
- **Sonnet**: Complex summaries, nuanced content
- **GPT-4o-mini**: Cost-sensitive deployments
- **GPT-4o**: When quality is critical

## Performance Comparison

Real-world examples from THEO usage:

| Task | Haiku | Sonnet | GPT-4o-mini | GPT-4o |
|------|-------|--------|-------------|--------|
| Calendar summary (5 events) | 0.8s | 1.2s | 1.0s | 1.5s |
| Email reply generation | 0.6s | 0.9s | 0.7s | 1.1s |
| Proactive notification | 0.5s | 0.8s | 0.6s | 1.0s |
| Email digest (10 emails) | 1.2s | 1.8s | 1.4s | 2.1s |

**Cost per 1000 system tasks** (approximate):
- Haiku: $0.40
- GPT-4o-mini: $0.60
- Sonnet: $4.00
- GPT-4o: $8.00

## Code Examples

### Calendar Enrichment

```python
# Generate friendly calendar summary
def _generate_enriched_summary(events, date_str, event_list, user_id):
    prompt = f"""Generate a friendly, conversational summary of events.

Events: {event_list}
Enrichment data: {enrichment_details}

Keep it concise (2-3 sentences)."""

    router_context = {
        "text": prompt,
        "session_id": "calendar_enrichment",
        "memory": memory_store,
        "user_id": str(user_id),
        "force_intent": "system",
        "system_message": "You are a calendar assistant..."
    }

    result = route_request(router_context)
    return result.get("text")
```

### Email Reply

```python
# Generate email reply body
def _generate_reply_body(user_request, original_email, user_id):
    prompt = f"""Generate professional email reply.

User request: {user_request}
Original from: {original_email['from']}
Subject: {original_email['subject']}"""

    router_context = {
        "text": prompt,
        "force_intent": "system",
        "system_message": "You are an email assistant..."
    }

    result = route_request(router_context)
    return result.get("text")
```

### Proactive Notification

```python
# Format calendar reminder
def _generate_notification(event, lead_time_minutes):
    prompt = f"""Generate brief calendar reminder.

Event: {event['subject']}
Starts: {start_time} (in {lead_time_minutes} minutes)
Location: {event['location']}"""

    context = {
        "text": prompt,
        "session_id": "proactive_summarization",
        "force_intent": "system"
    }

    result = route_request(context)
    return result.get("text")
```

## Related Documentation

- [[Multi-Model Routing]] - How THEO routes requests to different providers
- [[AI Providers]] - Configuring AI provider credentials
- [[Message Footer Attribution]] - How provider attribution works
- [[Context Aware Planning]] - Calendar enrichment with weather/traffic
- [[Proactive Notifications]] - Background monitoring features

---

**Last Updated**: January 2, 2026

**Key Takeaway**: The "lightweight LLM" is simply the provider you configure for the "system" intent. It's called "lightweight" because these tasks are simpler than general conversation, but you choose which model to use - it could be Haiku for speed, Sonnet for quality, or any other provider that fits your needs.
