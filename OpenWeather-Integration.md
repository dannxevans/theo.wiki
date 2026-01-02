# OpenWeather Integration

THEO integrates with the **OpenWeather API** to provide real-time weather information through natural language queries and automated routines.

---

## Overview

The OpenWeather integration allows users to:
- **Query current weather** for any location worldwide
- **Resolve location aliases** like "home" and "work" from memory facts
- **Get conversational weather responses** formatted by an LLM
- **Include weather in routines** as part of multi-action workflows
- **Track API performance** with success rates and latency metrics

**Status**: ✅ Production-ready
**API Version**: OpenWeather Current Weather API v2.5
**Documentation**: https://openweathermap.org/current

---

## Architecture

### Components

```
┌─────────────────────────────────────────────────────────────┐
│                     User Query                               │
│          "What's the weather like at work?"                  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                Intent Classifier                             │
│         Detects "weather" intent from query                  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Router (core/router.py)                    │
│  • Extracts location from query                             │
│  • Resolves aliases (work → "Soapworks, Salford M5 3LZ")   │
│  • Strips postcode for OpenWeather API                      │
│  • Calls WeatherService                                     │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│          WeatherService (core/weather_service.py)            │
│  • Makes HTTP request to OpenWeather API                    │
│  • Parses JSON response                                     │
│  • Returns structured weather data                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                     LLM Formatter                            │
│  Converts raw data into friendly, conversational response   │
│  (Uses system LLM - lightweight model like GPT-3.5)         │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                     User Response                            │
│  "It's currently 3°C in Salford with clear skies. Dress    │
│   warmly for your commute!"                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Implementation Details

### WeatherService Class

**Location**: `backend/core/weather_service.py`

```python
class WeatherService:
    BASE_URL = "https://api.openweathermap.org/data/2.5/weather"

    def get_weather(location: str, units: str = "metric") -> Optional[Dict]:
        """
        Fetch current weather for a location.

        Args:
            location: City name or "city,country_code" (e.g., "London,UK")
            units: "metric" (°C), "imperial" (°F), or "standard" (K)

        Returns:
            {
                "location": "London, GB",
                "temperature": 15.2,
                "feels_like": 14.1,
                "humidity": 72,
                "description": "overcast clouds",
                "wind_speed": 3.5,
                "units": "metric"
            }
        """
```

**Key Features**:
- ✅ **Timeout handling**: 10-second timeout for API requests
- ✅ **Error handling**: Returns `None` on failure (401, 404, timeout, etc.)
- ✅ **Unit support**: Metric (Celsius), Imperial (Fahrenheit), Standard (Kelvin)
- ✅ **Structured output**: Consistent data format for downstream processing
- ✅ **Logging**: Detailed logs for debugging and monitoring

---

## Location Resolution

### Supported Patterns

The router extracts locations from natural language using regex patterns:

```python
location_patterns = [
    r'weather (?:in|for|at) ([^?]+)',
    r'temperature (?:in|for|at) ([^?]+)',
    r'forecast (?:in|for|at) ([^?]+)',
]
```

**Examples**:
- "What's the weather **for work**?" → Extracts "work"
- "Get weather forecast **in Salford**" → Extracts "Salford"
- "Temperature **at home**?" → Extracts "home"

### Alias Resolution

**Problem**: Users say "home" or "work" but OpenWeather needs city names.

**Solution**: Query memory facts to resolve aliases.

```python
# User asks: "What's the weather at work?"
location = "work"  # Extracted from query

# Query memory for Work Location (using integer user_id)
memories = memory.get_relevant_memories(user_id, "work location", max_results=5)
work_mem = next((m for m in memories if m.get('key') == 'Work Location'), None)

# Resolve: "work" → "Soapworks, Colgate Ln, Salford M5 3LZ"
location = work_mem.get('value')
```

**Supported Aliases**:
- **Home**: `home`, `my home`, `house`, `my house`
- **Work**: `work`, `my work`, `office`, `my office`

---

## Address Parsing for OpenWeather

### The Challenge

OpenWeather API expects **city names only** (e.g., "Salford", "London"), **NOT full addresses**.

**Examples**:
- ✅ `"Salford"` → Works
- ✅ `"London,UK"` → Works
- ❌ `"Soapworks, Colgate Ln, Salford M5 3LZ"` → Fails (too specific)
- ❌ `"8 Harefields Way, Wirral. CH494SB"` → Fails (includes postcode)

### The Solution

Extract the city name from full addresses by:
1. **Split by commas**: `"Soapworks, Colgate Ln, Salford M5 3LZ"` → `["Soapworks", "Colgate Ln", "Salford M5 3LZ"]`
2. **Reverse iterate**: Start from the last part (most likely to be city+postcode)
3. **Remove postcode**: Strip UK postcodes using regex `[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}`
4. **Validate**: Keep parts with meaningful text (>2 chars)

**Implementation** (`core/router.py:984-1004`):

```python
if location and ',' in location:
    parts = [p.strip() for p in location.split(',')]
    postcode_pattern = r'[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}'

    for part in reversed(parts):
        if not part:
            continue
        # Remove postcode from this part
        part_clean = re.sub(postcode_pattern, '', part).strip().rstrip('.')
        # If there's meaningful text left, this is the city
        if part_clean and len(part_clean) > 2:
            location = part_clean
            logging.info(f"[WEATHER] Extracted city '{location}' from full address")
            break
```

**Test Cases**:

| Input Address                             | Extracted City |
|-------------------------------------------|----------------|
| `"Soapworks, Colgate Ln, Salford M5 3LZ"` | `"Salford"`    |
| `"8 Harefields Way, Wirral. CH494SB"`     | `"Wirral"`     |
| `"Salford"`                               | `"Salford"`    |
| `"London,UK"`                             | `"London,UK"`  |

---

## LLM Formatting

### Why Use an LLM?

Raw weather data is functional but not conversational:

**Raw Format**:
```
Weather in Salford, GB:
• Temperature: 3°C (feels like 1°C)
• Conditions: Clear sky
• Humidity: 72%
• Wind Speed: 3.5 m/s
```

**LLM-Enhanced Format**:
```
It's currently 3°C in Salford with clear skies.
It feels a bit colder at 1°C due to the wind.
Dress warmly for your commute!
```

### Implementation

**Function**: `_generate_friendly_weather_response()` in `core/router.py:433-529`

**System Prompt**:
```
You are a friendly weather assistant. Your job is to present
weather information in a natural, conversational way.

Guidelines:
- Be concise and friendly
- Include temperature, conditions, and relevant details
- Add helpful suggestions (e.g., "bring an umbrella")
- Keep responses under 3 sentences
```

**User Prompt**:
```
User asked: "What's the weather for work?"

Weather data:
Weather in Salford, GB:
• Temperature: 3°C (feels like 1°C)
• Conditions: Clear sky
• Humidity: 72%
• Wind Speed: 3.5 m/s

Present this weather information in a friendly, natural way:
```

**Model Selection**:
1. Try configured **System Provider** (Settings → System Intent Provider)
2. Fall back to **System Fallback Provider** if unavailable
3. Fall back to **OpenAI** as last resort
4. If no LLM available, return raw weather data

---

## Configuration

### User Setup

1. **Get API Key**:
   - Sign up at https://openweathermap.org/
   - Navigate to **API Keys** section
   - Generate a new key (free tier: 1,000 calls/day)

2. **Add to THEO**:
   - Go to **Settings → Feature Providers**
   - Find **OpenWeather** section
   - Paste API key
   - Click **Save**

3. **Test**:
   - Type: "What's the weather in London?"
   - Should receive current weather data

### Storage

API keys are stored in the database under user preferences:

```python
prefs = memory.get_all(user_id)
api_key = prefs.get("feature_provider_openweather_api_key")
```

**Table**: `user_preferences`
**Key**: `feature_provider_openweather_api_key`
**Value**: User's OpenWeather API key (string)

---

## Usage Examples

### Direct Weather Query

**User**: "What's the weather in Manchester?"

**Flow**:
1. Intent classifier → `weather`
2. Extract location → `"Manchester"`
3. Call OpenWeather API → Get data for Manchester, GB
4. Format with LLM → "It's 12°C in Manchester with light rain..."

### Using Location Aliases

**Setup**:
- User has `Home Location = "8 Harefields Way, Wirral. CH494SB"` in memory facts

**User**: "What's the weather at home?"

**Flow**:
1. Intent classifier → `weather`
2. Extract location → `"home"`
3. Resolve alias → Query memory → `"8 Harefields Way, Wirral. CH494SB"`
4. Extract city → `"Wirral"` (strip postcode)
5. Call OpenWeather API → Get data for Wirral, GB
6. Format with LLM → "It's 8°C in Wirral with overcast clouds..."

### In Routines

**Routine Definition**:
```json
{
  "name": "Good Morning",
  "actions": [
    {
      "type": "weather",
      "description": "Get weather forecast for Work"
    }
  ]
}
```

**User**: "Good morning"

**Flow**:
1. Routine detector → Match "Good Morning" routine
2. Execute weather action → Resolve "Work" location → Call OpenWeather
3. Consolidate with other actions → Return combined response

See [[Routines]] for more details.

---

## Error Handling

### Missing API Key

**Response**:
```json
{
  "text": "Weather service is not configured. Please add your OpenWeather API key in Settings > Feature Providers.",
  "provider": "error",
  "model": null,
  "task_type": "weather",
  "fallback_reason": "missing_api_key"
}
```

### Missing Location

**Response**:
```json
{
  "text": "I can get the weather for you! Which location would you like to know about?",
  "provider": "weather",
  "model": null,
  "task_type": "weather",
  "fallback_reason": "missing_location"
}
```

### Invalid Location (404)

**Response**:
```json
{
  "text": "I couldn't fetch the weather for 'InvalidCity123'. Please check the location name and try again.",
  "provider": "weather",
  "model": null,
  "task_type": "weather",
  "fallback_reason": "weather_fetch_failed"
}
```

### API Timeout

**Response**:
```json
{
  "text": "I encountered an error fetching the weather: Request timed out",
  "provider": "error",
  "model": null,
  "task_type": "weather",
  "fallback_reason": "weather_error: Request timed out"
}
```

---

## Performance Monitoring

### Metrics Tracked

The router logs every OpenWeather API call to `feature_provider_usage` table:

```python
_log_feature_provider_usage(
    memory=memory,
    user_id=user_id,
    provider_type="openweather",
    success=True,
    latency_ms=234,
    error_message=None
)
```

**Tracked Data**:
- ✅ Success/failure status
- ✅ Latency in milliseconds
- ✅ Error messages (if failed)
- ✅ Timestamp of request
- ✅ User ID

**Analytics**:
- Calculate success rate: `(successful_calls / total_calls) × 100`
- Average latency: `mean(latency_ms)`
- Identify failing users/locations

See [[Provider Health Monitoring]] for more details.

---

## Testing

### Test Coverage

**File**: `backend/tests/core/test_weather_service.py`
**Coverage**: 100% of `WeatherService` class

**Test Cases**:
1. ✅ Successful weather fetch (metric units)
2. ✅ Successful weather fetch (imperial units)
3. ✅ Invalid API key (401)
4. ✅ Location not found (404)
5. ✅ Request timeout
6. ✅ Network errors
7. ✅ Malformed API response
8. ✅ Format weather response (metric)
9. ✅ Format weather response (imperial)
10. ✅ Format `None` response
11. ✅ Format empty dict response

### Integration Tests

**File**: `backend/tests/core/routines/test_location_resolution.py`

**Test Cases**:
1. ✅ End-to-end weather flow with location resolution
2. ✅ City extraction removes postcode
3. ✅ Weather pattern extracts location correctly
4. ✅ Weather patterns don't match routing queries

**Running Tests**:
```bash
cd backend
pytest tests/core/test_weather_service.py -v
pytest tests/core/routines/test_location_resolution.py::test_end_to_end_weather_location_resolution -v
```

---

## User ID Migration

### Resolution of String-to-Integer Migration (Migration 018)

**Status**: ✅ **RESOLVED** (January 2026)

In prior versions, memory facts were stored under string user IDs (e.g., `user_id="local"`), while authenticated requests used integer IDs (e.g., `user_id=1`). This inconsistency has been fully resolved through **Migration 018**, which:

1. ✅ Migrated all existing memory facts to use integer user IDs
2. ✅ Updated memory query methods to use `normalize_user_id()` for consistency
3. ✅ Ensured all code paths use integer user IDs uniformly

**Current Implementation** (`core/router.py`):
```python
# User ID is now consistently integer across the application
user_id = current_user.id  # e.g., 1 (integer)
memories = memory.get_relevant_memories(user_id, "home location", max_results=5)
```

**For Developers**: All memory operations now accept and expect integer user IDs. The `normalize_user_id()` utility function is available for any legacy code that needs conversion.

---

## API Reference

### OpenWeather Current Weather API

**Endpoint**: `https://api.openweathermap.org/data/2.5/weather`

**Parameters**:
- `q`: City name or "city,country_code" (e.g., "London,UK")
- `appid`: API key
- `units`: `metric`, `imperial`, or `standard`

**Response**:
```json
{
  "name": "London",
  "sys": {"country": "GB"},
  "main": {
    "temp": 15.2,
    "feels_like": 14.1,
    "humidity": 72
  },
  "weather": [
    {"description": "overcast clouds"}
  ],
  "wind": {
    "speed": 3.5
  }
}
```

**Rate Limits**:
- **Free tier**: 1,000 calls/day, 60 calls/minute
- **Paid tiers**: Up to 3,000,000 calls/day

**Documentation**: https://openweathermap.org/current

---

## Troubleshooting

### "Weather service is not configured"

**Cause**: No API key in user preferences.

**Solution**:
1. Go to Settings → Feature Providers
2. Add OpenWeather API key
3. Click Save

### "I couldn't fetch the weather for 'work'"

**Cause 1**: Work Location not in memory facts.

**Solution**:
1. Go to Settings → Memory Facts
2. Add `Work Location` with full address (e.g., "Soapworks, Salford M5 3LZ")
3. Try again

**Cause 2**: City name not recognized by OpenWeather.

**Solution**: Check spelling or try "City,CountryCode" format (e.g., "Salford,UK").

### Weather data is outdated

**Cause**: OpenWeather free tier updates every 10 minutes.

**Solution**: Upgrade to paid tier for real-time updates, or wait 10 minutes.

### "Request timed out"

**Cause**: Network issues or slow OpenWeather API response.

**Solution**:
1. Check internet connection
2. Try again (may be temporary)
3. Check OpenWeather status: https://status.openweathermap.org/

---

## Future Enhancements

**Planned Features**:
1. **Forecast support**: 5-day, 7-day forecasts
2. **Weather alerts**: Severe weather warnings
3. **Historical data**: Past weather for analytics
4. **Caching**: Cache results for 10 minutes (free tier update frequency)
5. **Multiple locations**: "Compare weather in London and Paris"
6. **Weather-based suggestions**: "Should I bring an umbrella?"

**Technical Improvements**:
1. **Async requests**: Non-blocking API calls
2. **Retry logic**: Automatic retries on transient failures
3. **Circuit breaker**: Prevent cascading failures
4. **Response compression**: Reduce bandwidth usage

---

## Related Documentation

- [[Routines]] - Using weather in multi-action workflows
- [[HERE Routing Integration]] - Traffic and routing integration
- [[Provider Health Monitoring]] - API performance tracking
- [[Memory System]] - How location facts are stored and retrieved
- [[Multi-Model Routing]] - How intents are classified and routed

---

**Last Updated**: January 2, 2026
