# Multi-Model Routing

THEO's intelligent routing system automatically directs user requests to the most appropriate AI model based on intent classification, health monitoring, and user preferences.

---

## 🎯 Overview

Multi-model routing allows THEO to leverage different AI models for different tasks:

- **Coding tasks** → Anthropic Claude (better at code)
- **Research tasks** → OpenAI GPT (better at web research)
- **General chat** → Any available model
- **Specialized tasks** → User-defined routing rules

---

## 🧠 How It Works

### 1. Intent Classification

When a user sends a message, THEO:

1. **Analyzes the text** for keywords and patterns
2. **Matches against defined intents** (coding, research, general, etc.)
3. **Scores each intent** based on keyword matches
4. **Selects the highest-scoring intent** (with priority-based tie-breaking)

**Example:**
```
User: "How do I write a Python function to parse JSON?"
Keywords matched: "write", "Python", "function"
Intent detected: coding (priority: 50)
```

### 2. Provider Selection

Once the intent is classified, THEO selects a provider:

```
Priority Order:
1. Forced provider (user override via UI)
2. User routing rule (intent → specific provider)
3. Intent default provider
4. Health-based fallback (if primary unhealthy)
5. Any available provider
```

### 3. Request Execution

The selected provider processes the request:

```python
# Build context
context = {
    'system_prompt': get_system_prompt(mode, subtab),
    'memories': get_relevant_memories(user_id, query),
    'history': get_conversation_history(session_id),
}

# Call provider
response = provider.chat(
    messages=build_messages(context, user_message),
    stream=True
)
```

---

## ⚙️ Configuring Routing

### Defining Intents

Navigate to **Settings → Intents**:

1. Click **"Create Intent"**
2. Fill in details:
   - **Name**: Short identifier (e.g., "coding")
   - **Keywords**: Comma-separated list (e.g., "code, debug, function, class")
   - **Priority**: 0-100 (higher = wins ties)
   - **Description**: Human-readable description
3. Click **"Save"**

**Intent Types:**

THEO supports two types of intents:

1. **LLM Routing Intents** (`is_action=False`)
   - Route to LLM providers (OpenAI, Anthropic, etc.)
   - Fully customizable via Settings → Intents
   - Examples: `general`, `coding`, `research`

2. **Action Intents** (`is_action=True`) - *New in v1.5.0*
   - Route to action providers (M365, Calendar, Email)
   - Keywords can be customized, but routing is predefined
   - Examples: `calendar_view`, `email_inbox`, `task_management`

**Built-in LLM Routing Intents:**
- `general` - Default fallback intent
- `coding` - Code-related queries
- `research` - Research and information gathering
- `system` - Lightweight background tasks (email summarization, etc.)

**Built-in Action Intents:** (*Issues #115, #117*)
- `calendar_view` - View upcoming calendar events
- `calendar_create` - Create new calendar events
- `email_inbox` - View recent emails from inbox
- `email_search` - Search emails by sender/subject/content
- `email_compose` - Compose and send new emails
- `email_reply` - Reply to or forward emails
- `contact_lookup` - Find contact information
- `task_management` - View, create, and manage tasks

**System Intent:** (*Issue #117*)

The `system` intent routes lightweight background tasks (email summarization, calendar extraction) to a cost-effective LLM provider:
- Visible in **Settings → Routing** (not in Intents list)
- Configure which provider handles system tasks
- Useful for routing to cheaper models like GPT-4o Mini

### Customizing Action Intents

Action intents have predefined routing to their respective action providers, but you can still customize their keyword triggers:

Navigate to **Settings → Intents**:

1. Find the action intent you want to customize (e.g., `calendar_view`, `email_inbox`)
2. Click **"Edit"**
3. Update the **Keywords** field to match your preferred trigger words
4. Click **"Save"**

**Example customizations:**
```
calendar_view: "calendar, schedule, meetings, events, appointments"
email_inbox: "email, inbox, messages, mail, unread"
task_management: "tasks, todos, to-do, checklist, reminders"
```

**Note**: You cannot change the provider routing for action intents - they always route to their designated action provider (M365, Email, etc.). Only LLM routing intents can have custom provider routing rules.

### Creating Routing Rules

Navigate to **Settings → Routing**:

1. Click **"Add Routing Rule"**
2. Select:
   - **Intent**: Which intent to route (LLM routing intents only)
   - **Provider**: Which AI provider to use
3. Click **"Save"**

**Example Rules:**
```
coding → anthropic-sonnet-4.5
research → openai-gpt-4
general → anthropic-sonnet-4.5
system → openai-gpt-4o-mini (cost-effective for background tasks)
```

### Forcing a Provider

To override routing for a single message:

1. Click the **provider dropdown** in chat interface
2. Select a specific provider
3. Send your message
4. Provider selection resets to automatic for next message

---

## 🔍 Intent Classification Algorithm

### Keyword Matching

```python
def classify_intent(text, intents):
    text_lower = text.lower()
    scores = {}

    for intent in intents:
        score = 0
        for keyword in intent.keywords:
            if keyword.lower() in text_lower:
                score += 1

        if score > 0:
            scores[intent.name] = {
                'score': score,
                'priority': intent.priority
            }

    # Sort by score, then priority
    return select_best_intent(scores)
```

### Context-Aware Matching

THEO considers:

- **Exact keyword matches** (case-insensitive)
- **Multiple keyword matches** (higher score)
- **Priority levels** for tie-breaking
- **Conversation context** (upcoming feature)

### Fallback Behavior

If no intent matches:

1. Use `general` intent
2. Select default provider
3. Log classification miss for improvement

---

## 🏥 Health-Based Routing

THEO monitors provider health and automatically falls back when issues occur.

### Health Metrics

Each provider tracks:

```python
{
    'success_rate': 0.95,      # 95% of requests succeed
    'avg_latency_ms': 1200,    # Average response time
    'total_requests': 150,     # Total calls made
    'circuit_state': 'closed'  # Circuit breaker status
}
```

### Circuit Breaker States

**CLOSED (Normal):**
- Provider is healthy
- All requests routed normally
- Metrics continuously monitored

**OPEN (Broken):**
- Too many failures detected
- No requests sent to provider
- Automatic fallback to backup

**HALF_OPEN (Testing):**
- Testing if provider recovered
- Limited requests allowed
- Transitions to CLOSED if successful

### Automatic Fallback

When primary provider fails:

```
Request → Primary (OPEN) → Skip
       → Secondary (CLOSED) → Success
```

View provider health: **Settings → Health Monitor**

---

## 📊 Routing Analytics

### Viewing Routing Decisions

Enable debug mode to see routing decisions:

1. Navigate to **Settings → General**
2. Enable **"Debug Mode"**
3. Routing info appears in chat:

```
[DEBUG] Intent: coding (score: 3, priority: 50)
[DEBUG] Provider: anthropic-sonnet-4.5
[DEBUG] Latency: 1.2s
```

### Monitoring Provider Usage

Track which providers handle which requests:

- **Settings → Health Monitor** - Real-time metrics
- **Provider stats** - Success rates, latency, costs
- **Request logs** - Historical provider usage

---

## 🎓 Best Practices

### Intent Design

1. **Use specific keywords**
   - Good: "debug", "error", "exception", "trace"
   - Bad: "help", "thing", "do"

2. **Avoid keyword overlap**
   - Separate "code" and "research" intents clearly
   - Use priority to handle overlaps

3. **Set appropriate priorities**
   - Critical intents (email, calendar): 80-100
   - Common intents (coding): 40-60
   - Fallback (general): 0-20

### Routing Configuration

1. **Match strengths to intents**
   - Claude → Coding, analysis, reasoning
   - GPT → Research, creativity, conversation

2. **Consider cost vs. quality**
   - Expensive models for critical tasks
   - Cheaper models for general chat

3. **Monitor and adjust**
   - Check success rates regularly
   - Adjust routing based on performance

### Testing Changes

After updating intents or routing:

1. Test with sample queries
2. Check debug output
3. Verify correct provider selected
4. Monitor health metrics

---

## 🔧 Advanced Configuration

### Custom Intent Priorities

Priority recommendations:

```
100: Critical system intents (confirmations)
80-90: Important actions (email, calendar)
50-70: Task-specific (coding, research)
20-40: Conversational intents
0-10: Fallback intents (general)
```

### Multi-Keyword Strategies

**Broad matching:**
```
Intent: coding
Keywords: code, function, class, method, debug, error
```

**Narrow matching:**
```
Intent: python_coding
Keywords: python, py, pandas, numpy, django, flask
```

### Provider Fallback Chains

Configure multiple providers for redundancy:

```
Primary: anthropic-sonnet-4.5
Fallback 1: anthropic-haiku
Fallback 2: openai-gpt-4
```

---

## 🐛 Troubleshooting

### Wrong Provider Selected

**Symptom**: Messages routed to incorrect provider

**Solutions:**
1. Check intent keywords include your query terms
2. Verify routing rule exists for the intent
3. Enable debug mode to see classification
4. Increase priority of correct intent
5. Check for keyword overlap between intents

### No Intent Matched

**Symptom**: All messages use "general" intent

**Solutions:**
1. Add more keywords to intents
2. Check keywords are spelled correctly
3. Make keywords more generic (not too specific)
4. Review query text for unusual phrasing

### Provider Always Unhealthy

**Symptom**: Circuit breaker constantly OPEN

**Solutions:**
1. Check API key is valid
2. Verify network connectivity
3. Check provider API status
4. Review error logs for details
5. Test with simple query

### Routing Inconsistent

**Symptom**: Same query routes to different providers

**Solutions:**
1. Check for multiple intents with same score
2. Set clear priority differences
3. Reduce keyword overlap
4. Force provider for consistency

---

## 📖 Related Documentation

- [[Configuration]] - Intent and routing configuration
- [[AI Providers]] - Adding and managing providers
- [[Architecture]] - Router implementation details
- [[API Reference]] - Streaming and provider endpoints

---

## 🔗 Code References

**Router Implementation:**
- `backend/core/router.py` - Intent classification logic
- `backend/core/provider_registry.py` - Provider management
- `backend/routes/session_routes.py` - Streaming endpoint

**Frontend:**
- `frontend/src/components/Chat.svelte` - Provider selection UI
- `frontend/src/components/settings/IntentsSettings.svelte` - Intent management
- `frontend/src/components/settings/RoutingSettings.svelte` - Routing rules

---

**Last Updated**: December 29, 2025
