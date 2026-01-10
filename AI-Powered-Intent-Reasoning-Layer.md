# AI-Powered Intent Reasoning Layer

> **Intelligent, context-aware intent classification using LLM-powered reasoning with structured output**

The AI-Powered Intent Reasoning Layer is THEO's advanced intent classification system that uses a lightweight LLM to analyze user messages in context, providing rich entity extraction, service signals, and confidence scoring for superior conversation flow.

---

## 🎯 Overview

Traditional keyword-based intent classification breaks down in multi-turn conversations. THEO's reasoning layer solves this by:

1. **Context-Aware Analysis**: Includes up to 6 recent conversation turns for understanding follow-ups
2. **Rich Entity Extraction**: Extracts locations, datetimes, people, activities, items, and more
3. **Service Signals**: Identifies relevant services (calendar, weather, plex, etc.) for orchestration
4. **Confidence Scoring**: Returns 0.0-1.0 confidence scores with reasoning explanations
5. **Graceful Degradation**: Falls back to keyword classification if LLM unavailable

---

## 🧠 How It Works

### Architecture Flow

```
User Message
    ↓
[Check Conversation History]
    ↓
[Intent Reasoning Engine]
    ↓ (uses system provider)
[LLM Analysis with Context]
    ↓
[Structured JSON Output]
    ↓
├─ Intent (e.g., "weather", "plex", "general")
├─ Confidence (0.0-1.0)
├─ Entities (locations, datetimes, people, activities, etc.)
├─ Service Signals (which services are relevant)
├─ Clarification Question (if ambiguous)
└─ Reasoning (explanation)
    ↓
[Route to Appropriate Handler]
```

### Key Components

**1. Intent Reasoning Engine** (`backend/core/intent_reasoning.py`)
- Manages LLM-powered intent analysis
- Includes conversation history for context
- Handles caching and fallback strategies

**2. Router Integration** (`backend/core/router.py`)
- Fetches recent conversation turns from memory
- Passes conversation history to reasoning engine
- Uses reasoning results for provider selection

**3. System Provider** (Configurable via Settings → Routing → System)
- Uses lightweight LLM for fast, cost-effective reasoning
- Respects user's configured system provider
- Supports all major LLM providers (OpenAI, Anthropic, Google, etc.)

---

## 🚀 Features

### 1. Conversation Context Awareness

The reasoning engine analyzes messages **in the context of ongoing conversations**:

**Clarification Follow-ups** (maintains intent):
```
User: "What's the weather?"
THEO: "Which location would you like to know about?"
User: "London"
→ Intent: weather (continues original request)
```

**Conversational Responses** (switches to general):
```
User: "What should I watch on Plex?"
THEO: [Shows recently watched list]
User: "I'll finish Fallout - brilliant show"
→ Intent: general (conversational response, not a new query)
```

### 2. Rich Entity Extraction

Extracts structured entities from user messages:

```json
{
  "entities": {
    "locations": ["Sainsburys", "home", "Manchester"],
    "datetimes": ["tomorrow", "3pm", "next Tuesday"],
    "people": ["John", "my wife"],
    "activities": ["Lunch at Mums", "meeting"],
    "items": ["groceries", "milk", "bread"],
    "durations": ["an hour", "30 minutes"],
    "urls": ["https://example.com"]
  }
}
```

**Use Cases:**
- Calendar events: Extract full event description as activity
- Weather queries: Extract location from context
- Routing: Extract origin and destination
- Tasks: Extract task descriptions and due dates

### 3. Service Relevance Signals

Identifies which services might be relevant to the request:

```json
{
  "service_signals": [
    {
      "service": "calendar",
      "relevance": 0.85,
      "reason": "User asking about schedule"
    },
    {
      "service": "weather",
      "relevance": 0.60,
      "reason": "Mentioned outdoor activity"
    }
  ]
}
```

**Available Services:**
- calendar, location, weather, search, tasks, email, memory, plex

### 4. Ambiguity Handling

When a request lacks critical information, the reasoning engine asks for clarification:

```json
{
  "is_ambiguous": true,
  "clarification_question": "I can get the weather for you! Which location would you like to know about?",
  "intent": "weather",
  "confidence": 0.70
}
```

**THEO will:**
1. Return the clarification question to the user
2. Wait for the user's response
3. Re-analyze with conversation context
4. Maintain the original intent

### 5. Query vs Statement Distinction

The reasoning engine distinguishes between **action requests** and **conversational responses**:

**Queries** (action intent):
- "what should I watch?"
- "show me my calendar"
- "get the weather"

**Statements** (general intent):
- "I'll watch Fallout"
- "I'm watching a great show"
- "Fallout is brilliant"

---

## ⚙️ Configuration

### System Provider Selection

The reasoning engine uses the **system intent** routing configuration:

1. Navigate to **Settings → Routing**
2. Find the **"system"** intent
3. Select your preferred provider (e.g., OpenAI GPT-4o Mini, Anthropic Haiku)
4. Optional: Configure a fallback provider

**Recommended Providers:**
- **OpenAI GPT-4o Mini**: Fast, cost-effective, excellent at structured output
- **Anthropic Claude Haiku**: Extremely fast, low cost, good reasoning
- **Google Gemini 2.0 Flash**: Very fast, free tier available

### Performance Targets

The reasoning engine is designed for:
- **Latency**: <2 seconds per request
- **Token Usage**: <500 tokens per classification
- **Cost**: <$0.001 per request (with GPT-4o Mini)

### Caching Strategy

- **Cache TTL**: 5 minutes (300 seconds)
- **Cache Key**: MD5 hash of (text, mode, subtab)
- **Cache Invalidation**: Disabled when conversation history present
- **Cache Hit Rate**: ~40-60% for repetitive queries

---

## 🔧 Technical Details

### Reasoning Result Schema

```python
@dataclass
class IntentReasoningResult:
    # Core classification
    intent: str                          # Classified intent name
    confidence: float                    # 0.0-1.0 confidence score
    reasoning: str                       # Brief explanation of decision

    # Rich entity extraction
    entities: ExtractedEntities          # All entities from message

    # Service relevance signals
    service_signals: List[ServiceSignal] # Relevant services

    # Intent-specific parameters
    parameters: Dict[str, Any]           # Additional metadata

    # Ambiguity handling
    is_ambiguous: bool                   # Whether clarification needed
    clarification_question: Optional[str] # Question to ask user

    # Metadata
    token_count: int                     # Tokens used
    latency_ms: int                      # Processing time
    source: str                          # "reasoning" | "fallback" | "cache"

    # Provider attribution
    provider_id: Optional[str]           # Provider used
    provider_model: Optional[str]        # Model used
```

### Conversation History Format

Recent turns are passed to the reasoning engine in standard OpenAI format:

```python
[
  {"role": "user", "content": "What's the weather?"},
  {"role": "assistant", "content": "Which location would you like to know about?"},
  {"role": "user", "content": "London"}
]
```

**Limits:**
- Maximum 6 recent turns (last 3 exchanges)
- Oldest turns truncated if over 12,000 characters
- Most recent user message always preserved

### Prompt Engineering

The system prompt includes:

1. **Conversation Context Rules**: How to analyze follow-ups vs new queries
2. **Intent Distinctions**: Clear examples for each intent type
3. **Entity Extraction Examples**: Template patterns for extraction
4. **Query vs Statement Rules**: How to distinguish action requests from responses
5. **Service Availability**: List of services for signal generation

### Fallback Strategy

If the LLM reasoning fails (timeout, error, unavailable):

1. Falls back to **keyword-based classification** (`IntentClassifier`)
2. Uses basic regex for entity extraction
3. Generates simple service signals from keyword matching
4. Returns `source: "fallback"` for monitoring

---

## 🐛 Debugging

### Viewing Reasoning Traces

All reasoning results are stored in the database:

```sql
SELECT * FROM intent_reasoning_traces
WHERE user_id = 1
ORDER BY created_at DESC
LIMIT 10;
```

**Table Schema:**
```python
- id: int
- user_id: int
- session_id: str
- user_text: str
- intent: str
- confidence: float
- entities_json: str (JSON blob)
- service_signals_json: str (JSON blob)
- reasoning: str
- is_ambiguous: bool
- clarification_question: str (nullable)
- mode: str
- subtab: str
- provider_id: str
- provider_model: str
- token_count: int
- latency_ms: int
- source: str
- created_at: datetime
```

### Common Issues

**Issue: Intent reasoning always falls back to keywords**
- **Cause**: System provider not configured or unhealthy
- **Fix**: Check Settings → Routing → system intent has a healthy provider

**Issue: Clarification questions loop endlessly**
- **Cause**: Conversation history not being passed correctly
- **Fix**: Verify `memory.get_recent_turns()` returns conversation history

**Issue: Statements classified as action intents**
- **Cause**: LLM not following query vs statement rules
- **Fix**: Check system prompt includes updated conversation context rules

**Issue: High latency (>2 seconds)**
- **Cause**: Slow system provider or conversation history too long
- **Fix**: Use faster model (Haiku, GPT-4o Mini) or reduce history limit

---

## 📊 Performance Monitoring

### Key Metrics

Track these metrics in the database:

**Classification Accuracy:**
```sql
SELECT
  confidence,
  COUNT(*) as count
FROM intent_reasoning_traces
WHERE source = 'reasoning'
GROUP BY ROUND(confidence, 1)
ORDER BY confidence DESC;
```

**Latency Distribution:**
```sql
SELECT
  CASE
    WHEN latency_ms < 500 THEN '< 500ms'
    WHEN latency_ms < 1000 THEN '500-1000ms'
    WHEN latency_ms < 2000 THEN '1-2s'
    ELSE '> 2s'
  END as latency_bucket,
  COUNT(*) as count
FROM intent_reasoning_traces
WHERE source = 'reasoning'
GROUP BY latency_bucket;
```

**Fallback Rate:**
```sql
SELECT
  source,
  COUNT(*) as count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) as percentage
FROM intent_reasoning_traces
GROUP BY source;
```

### Expected Performance

- **Accuracy**: >90% confidence for clear queries
- **Latency**: <2s for 95th percentile
- **Fallback Rate**: <5% under normal operation
- **Cache Hit Rate**: 40-60% for typical usage

---

## 🚀 Future Enhancements

### Planned Features

1. **Multi-Intent Detection**: Detect and handle multiple intents in one message
   - Example: "What's the weather and show my calendar" → weather + calendar

2. **Intent History Learning**: Learn from user corrections to improve accuracy
   - Store user feedback when they rephrase or correct intent

3. **Cross-Session Context**: Maintain context across sessions for returning users
   - "Continue where we left off" → resume previous session intent

4. **Proactive Suggestions**: Suggest related actions based on extracted entities
   - Calendar event extracted → offer to add to calendar

5. **Intent Confidence Thresholds**: Configurable confidence thresholds per intent
   - High-risk actions (delete, cancel) require >0.90 confidence

---

## 🧪 Testing

### Unit Tests

Test coverage for intent reasoning:

```bash
# Run all intent reasoning tests
pytest backend/tests/test_intent_reasoning.py -v

# Test conversation context awareness
pytest backend/tests/test_intent_reasoning.py::test_conversation_context

# Test entity extraction
pytest backend/tests/test_intent_reasoning.py::test_entity_extraction

# Test service signals
pytest backend/tests/test_intent_reasoning.py::test_service_signals
```

### Integration Tests

Test end-to-end intent reasoning flow:

```bash
# Test multi-turn conversations
pytest backend/tests/test_router.py::test_multi_turn_weather_query

# Test query vs statement distinction
pytest backend/tests/test_router.py::test_plex_conversational_response

# Test clarification handling
pytest backend/tests/test_router.py::test_ambiguous_request_clarification
```

### Manual Testing Scenarios

**Scenario 1: Multi-turn weather query**
```
User: "What's the weather?"
THEO: "Which location would you like to know about?"
User: "London"
Expected: Weather for London (maintains weather intent)
```

**Scenario 2: Plex conversational response**
```
User: "What should I watch on Plex?"
THEO: [Shows recently watched list]
User: "I'll finish Fallout"
Expected: Conversational acknowledgment (switches to general intent)
```

**Scenario 3: Calendar event extraction**
```
User: "Add Lunch at Mums tomorrow at 3pm"
Expected:
- Intent: book_appointment
- Entities: activities=["Lunch at Mums"], datetimes=["tomorrow", "3pm"]
```

---

## 📝 Migration Notes

### From Keyword-Based Classification

The reasoning layer is **additive** and doesn't break existing functionality:

1. **Automatic Activation**: Enabled by default for all users
2. **Graceful Fallback**: Falls back to keyword classification if LLM fails
3. **No Configuration Required**: Uses existing system provider routing
4. **Backwards Compatible**: All existing intents work as before

### Database Migration

Intent reasoning traces are stored in a new table:

```bash
# Migration file
backend/migrations/033_add_intent_reasoning_traces.py

# Run migration
cd backend
python migrations/run_migrations.py
```

**Migration Creates:**
- `intent_reasoning_traces` table
- Indexes on `user_id`, `session_id`, `created_at`
- Foreign keys to `sessions` table

---

## 🔗 Related Documentation

- [[Multi-Model Routing]] - How THEO routes requests to providers
- [[Lightweight LLM System Intent]] - System provider configuration
- [[Memory System]] - Conversation history and context management
- [[Claude-Developer-Onboarding]] - Architecture overview for developers
- [[Test Results]] - Current test status and coverage

---

## 📚 References

### Code Locations

- **Intent Reasoning Engine**: `backend/core/intent_reasoning.py`
- **Router Integration**: `backend/core/router.py` (lines 928-997)
- **Database Operations**: `backend/core/memory/store.py` (store_reasoning_trace)
- **Database Schema**: `backend/migrations/033_add_intent_reasoning_traces.py`
- **Unit Tests**: `backend/tests/test_intent_reasoning.py`

### Key Functions

```python
# Intent reasoning
from core.intent_reasoning import IntentReasoningEngine

engine = IntentReasoningEngine(provider_registry, memory, user_id)
result = engine.reason(
    text="What's the weather?",
    mode="personal",
    subtab="conversation",
    user_id=1,
    conversation_history=[...]
)

# Store trace
memory.store_reasoning_trace(
    user_id=1,
    reasoning_result=result,
    session_id="session_123",
    mode="personal",
    subtab="conversation",
    user_text="What's the weather?"
)
```

---

## 🎓 Best Practices

### For Users

1. **Be Conversational**: The reasoning engine understands natural language
   - ✅ "What's the weather at home?"
   - ❌ "weather home"

2. **Provide Context**: Include relevant details in your message
   - ✅ "Add lunch with Sarah tomorrow at 3pm"
   - ❌ "Add lunch" (will ask for time)

3. **Use Memory Aliases**: Set up "home" and "work" locations in memory
   - ✅ "What's the weather at home?"
   - ❌ "What's the weather at 123 Main St, London, SW1A 1AA"

### For Developers

1. **Trust the Reasoning**: Use extracted entities instead of regex parsing
   ```python
   # ✅ Good: Use reasoning entities
   location = reasoning_result.entities.locations[0] if reasoning_result.entities.locations else None

   # ❌ Bad: Regex parsing
   match = re.search(r'weather (?:in|for|at) ([^?]+)', text)
   ```

2. **Check Confidence**: For high-risk actions, validate confidence scores
   ```python
   if reasoning_result.confidence < 0.85:
       return clarification_question
   ```

3. **Use Service Signals**: Coordinate multi-service requests
   ```python
   for signal in reasoning_result.service_signals:
       if signal.relevance > 0.7:
           # Trigger service
           pass
   ```

4. **Store Traces**: Always log reasoning results for debugging
   ```python
   memory.store_reasoning_trace(
       user_id=user_id,
       reasoning_result=result,
       session_id=session_id,
       mode=mode,
       subtab=subtab,
       user_text=text
   )
   ```

---

**Last Updated**: January 10, 2026

For questions or issues, see [[Troubleshooting]] or open a [GitHub Issue](https://github.com/dannxevans/theo/issues).
