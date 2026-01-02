# HERE Routing Integration

THEO integrates with the **HERE Routing API v8** to provide real-time traffic estimates, route planning, and geocoding through natural language queries and automated routines.

---

## Overview

The HERE integration allows users to:
- **Get traffic estimates** between two locations with current delay information
- **Plan routes** with distance and duration calculations
- **Resolve location aliases** like "home" and "work" from memory facts
- **Geocode addresses** automatically to coordinates
- **Predict future traffic** with departure time specifications
- **Get conversational routing responses** formatted by an LLM
- **Include routing in routines** as part of multi-action workflows
- **Track API performance** with success rates and latency metrics

**Status**: ✅ Production-ready
**API Version**: HERE Routing API v8.16.0
**Documentation**: https://developer.here.com/documentation/routing-api/8.16.0/dev_guide/index.html

---

## Architecture

### Components

```
┌─────────────────────────────────────────────────────────────┐
│                     User Query                               │
│       "Get route and traffic from Home to Work"              │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                Intent Classifier                             │
│         Detects "routing" intent from query                  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Router (core/router.py)                    │
│  • Extracts origin/destination from query                   │
│  • Resolves aliases (home → "8 Harefields Way, Wirral")    │
│  • Keeps city+postcode for HERE API                         │
│  • Calls TrafficService                                     │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│         TrafficService (core/traffic_service.py)             │
│  • Geocodes addresses to coordinates (if needed)            │
│  • Makes HTTP request to HERE Routing API                   │
│  • Parses JSON response                                     │
│  • Returns structured route/traffic data                    │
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
│  "Your commute from Wirral to Salford is 66 km and will    │
│   take 55 minutes. There's a 4-minute traffic delay."      │
└─────────────────────────────────────────────────────────────┘
```

---

## Implementation Details

### TrafficService Class

**Location**: `backend/core/traffic_service.py`

```python
class TrafficService:
    BASE_URL = "https://router.hereapi.com/v8/routes"
    GEOCODE_URL = "https://geocode.search.hereapi.com/v1/geocode"

    def get_traffic_estimate(
        origin: str,
        destination: str,
        departure_time: Optional[datetime] = None,
        transport_mode: str = "car"
    ) -> Optional[Dict]:
        """
        Get traffic estimate between two points.

        Args:
            origin: Coordinates "lat,lon" or address string
            destination: Coordinates "lat,lon" or address string
            departure_time: Optional future departure time
            transport_mode: "car", "truck", "pedestrian", "bicycle"

        Returns:
            {
                "origin": "53.3811,-3.0634",
                "destination": "53.4808,-2.2426",
                "transport_mode": "car",
                "distance_meters": 66234,
                "distance_km": 66.23,
                "duration_seconds": 3300,
                "duration_minutes": 55,
                "duration_in_traffic_seconds": 3540,
                "duration_in_traffic_minutes": 59,
                "traffic_delay_seconds": 240,
                "traffic_delay_minutes": 4,
                "departure_time": "2024-01-15T08:00:00"
            }
        """
```

**Key Features**:
- ✅ **Automatic geocoding**: Converts addresses to coordinates
- ✅ **Traffic prediction**: Future departure times for traffic forecasting
- ✅ **Multiple transport modes**: Car, truck, pedestrian, bicycle
- ✅ **Traffic delay calculation**: Difference between base time and traffic time
- ✅ **Timeout handling**: 5-second timeout for API requests
- ✅ **Error handling**: Returns `None` on failure
- ✅ **Logging**: Detailed logs for debugging

---

## Location Resolution

### Supported Patterns

The router extracts origin and destination from natural language:

#### Pattern 1: "from X to Y"

```python
from_to_pattern = r'from\s+(.+?)\s+to\s+(.+?)(?:\?|$|\.)'
```

**Examples**:
- "Get route **from Home to Work**" → Origin: "home", Destination: "work"
- "Traffic **from Manchester to London**" → Origin: "manchester", Destination: "london"
- "Route **from Wirral to Salford**?" → Origin: "wirral", Destination: "salford"

#### Pattern 2: "to Y" (destination only)

```python
to_only_pattern = r'(?:route|traffic|directions|navigate|drive|commute)\s+(?:to|for)\s+(.+?)(?:\?|$|\.)'
```

**Examples**:
- "Route **to work**" → Destination: "work" (origin assumed from current location)
- "Traffic **to London**" → Destination: "london"
- "Directions **to the office**" → Destination: "the office"

### Alias Resolution

**Problem**: Users say "home" or "work" but HERE needs addresses or coordinates.

**Solution**: Query memory facts to resolve aliases.

```python
# User asks: "Get route from home to work"
origin = "home"
destination = "work"

# Query memory for Home Location
memories = memory.get_relevant_memories("local", "home location", max_results=5)
home_mem = next((m for m in memories if m.get('key') == 'Home Location'), None)
origin = home_mem.get('value')  # → "8 Harefields Way, Wirral. CH494SB"

# Query memory for Work Location
memories = memory.get_relevant_memories("local", "work location", max_results=5)
work_mem = next((m for m in memories if m.get('key') == 'Work Location'), None)
destination = work_mem.get('value')  # → "Soapworks, Colgate Ln, Salford M5 3LZ"
```

**Supported Aliases**:
- **Home**: `home`, `my home`, `house`, `my house`
- **Work**: `work`, `my work`, `office`, `my office`

⚠️ **Critical**: Memory facts are stored under `user_id="local"` (string), not the numeric user ID. See [User ID Inconsistency Issue](#user-id-inconsistency).

---

## Address Parsing for HERE API

### The Challenge

Unlike OpenWeather, HERE API can handle:
- ✅ **City names**: "Salford", "Wirral"
- ✅ **City + Postcode**: "Salford M5 3LZ", "Wirral CH494SB"
- ✅ **Full addresses**: "Soapworks, Colgate Ln, Salford M5 3LZ"
- ✅ **Coordinates**: "53.4808,-2.2426"

**Best Practice**: Keep **city + postcode** for more accurate geocoding.

### The Solution

Extract city+postcode from full addresses:

1. **Detect postcode**: Use regex `[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}`
2. **If postcode found**: Take last 2 parts (e.g., "Salford M5 3LZ")
3. **If no postcode**: Return as-is

**Implementation** (`core/router.py:1177-1197`):

```python
def extract_city_for_routing(location: str) -> str:
    """Extract city+postcode for HERE API (keeps postcode unlike weather)."""
    if not location or ',' not in location:
        return location

    parts = [p.strip() for p in location.split(',')]
    postcode_pattern = r'[A-Z]{1,2}\d{1,2}\s?\d?[A-Z]{2}'

    if len(parts) >= 2:
        last_part = parts[-1]
        if re.search(postcode_pattern, last_part):
            # Keep city + postcode (last 2 parts)
            city_with_postcode = ', '.join(parts[-2:]) if len(parts) >= 2 else last_part
            return city_with_postcode

    return location
```

**Test Cases**:

| Input Address                             | Extracted Location           |
|-------------------------------------------|------------------------------|
| `"Soapworks, Colgate Ln, Salford M5 3LZ"` | `"Colgate Ln, Salford M5 3LZ"` (last 2 parts) |
| `"8 Harefields Way, Wirral, CH494SB"`     | `"Wirral, CH494SB"`          |
| `"Wirral. CH494SB"`                       | `"Wirral. CH494SB"`          |
| `"Salford"`                               | `"Salford"`                  |

---

## Geocoding

### Automatic Geocoding

The `TrafficService` automatically geocodes addresses to coordinates:

```python
def _ensure_coordinates(self, location: str) -> Optional[str]:
    """
    Ensure location is in coordinate format, geocode if necessary.

    Args:
        location: Either "lat,lon" coordinates or address string

    Returns:
        Coordinates as "lat,lon" or None if geocoding fails
    """
    # Check if already coordinates (format: "52.5308,13.3847")
    parts = location.split(",")
    if len(parts) == 2:
        try:
            float(parts[0].strip())
            float(parts[1].strip())
            return location.strip()  # Already coordinates
        except ValueError:
            pass

    # Need to geocode
    return self._geocode_location(location)
```

**Flow**:
1. User provides: `"Salford M5 3LZ"`
2. Check if coordinates: ❌ Not valid floats
3. Call HERE Geocoding API: `"Salford M5 3LZ"` → `"53.4808,-2.2426"`
4. Use coordinates for routing

### HERE Geocoding API

**Endpoint**: `https://geocode.search.hereapi.com/v1/geocode`

**Parameters**:
- `q`: Address string (e.g., "Salford M5 3LZ")
- `apikey`: HERE API key
- `limit`: Number of results (default: 1)

**Response**:
```json
{
  "items": [
    {
      "position": {
        "lat": 53.4808,
        "lng": -2.2426
      }
    }
  ]
}
```

**Accuracy**: HERE geocoding is highly accurate for UK postcodes.

---

## Traffic Delay Calculation

### How It Works

HERE API returns:
- **`baseDuration`**: Time without traffic (free-flow)
- **`duration`**: Actual time with current/predicted traffic

**Traffic Delay** = `duration` - `baseDuration`

**Example**:
```python
{
  "baseDuration": 3300,  # 55 minutes (free-flow)
  "duration": 3540,      # 59 minutes (with traffic)
  # Traffic delay = 3540 - 3300 = 240 seconds = 4 minutes
}
```

**Implementation** (`core/traffic_service.py:122-132`):

```python
if "baseDuration" in summary:
    base_duration = summary["baseDuration"]
    actual_duration = summary["duration"]
    traffic_delay = actual_duration - base_duration

    traffic_info.update({
        "duration_in_traffic_seconds": actual_duration,
        "duration_in_traffic_minutes": round(actual_duration / 60, 1),
        "traffic_delay_seconds": traffic_delay,
        "traffic_delay_minutes": round(traffic_delay / 60, 1),
    })
```

**User Experience**:
- **No traffic**: "Your commute is 55 minutes."
- **With traffic**: "Your commute is 59 minutes. There's a 4-minute traffic delay."

---

## Departure Time Prediction

### Future Traffic Forecasting

Users can specify departure times for traffic prediction:

**Query**: "What's traffic to work at 8 AM tomorrow?"

**Implementation**:
```python
from datetime import datetime

departure_time = datetime(2024, 1, 15, 8, 0, 0)

traffic_service.get_traffic_estimate(
    origin="8 Harefields Way, Wirral",
    destination="Soapworks, Salford M5 3LZ",
    departure_time=departure_time
)
```

**API Request**:
```
GET https://router.hereapi.com/v8/routes
?origin=53.3811,-3.0634
&destination=53.4808,-2.2426
&transportMode=car
&departureTime=2024-01-15T08:00:00
&return=summary
&apikey=YOUR_API_KEY
```

**Response Includes**:
- Traffic prediction for that specific time
- Historical traffic patterns
- Real-time incident data (if available)

**Current Limitation**: Not yet exposed in natural language interface. Future enhancement planned.

---

## Transport Modes

### Supported Modes

HERE API supports multiple transport modes:

| Mode              | Use Case                          | Speed Calculation    |
|-------------------|-----------------------------------|----------------------|
| `car`             | Default driving mode              | Car speed limits     |
| `truck`           | Heavy goods vehicles              | Truck restrictions   |
| `pedestrian`      | Walking directions                | Walking speed (~5 km/h) |
| `bicycle`         | Cycling routes                    | Cycling speed (~15 km/h) |
| `publicTransport` | Public transit (planned)          | Transit schedules    |

**Example**:
```python
traffic_service.get_traffic_estimate(
    origin="Wirral",
    destination="Salford",
    transport_mode="bicycle"
)
# Returns cycling route: 66 km, ~4.5 hours
```

**Current Limitation**: Only `car` mode exposed in natural language. Future enhancement to support "cycling to work" or "walking to office".

---

## LLM Formatting

### Why Use an LLM?

Raw routing data is functional but not conversational:

**Raw Format**:
```
Traffic Estimate (car):
• From: 53.3811,-3.0634
• To: 53.4808,-2.2426
• Distance: 66.23 km
• Duration (with traffic): 59 minutes
• Traffic Delay: +4 minutes
```

**LLM-Enhanced Format**:
```
Your commute from Wirral to Salford is 66 km and will take 59 minutes.
There's currently a 4-minute delay due to traffic. Consider leaving
a bit earlier!
```

### Implementation

**Function**: `_generate_friendly_routing_response()` in `core/router.py` (similar to weather)

**System Prompt**:
```
You are a helpful navigation assistant. Your job is to present
route and traffic information in a natural, conversational way.

Guidelines:
- Be concise and helpful
- Include distance, duration, and traffic delays
- Add helpful suggestions (e.g., "leave earlier", "expect delays")
- Keep responses under 3 sentences
```

**Model Selection**: Same as weather (System Provider → Fallback → OpenAI)

---

## Configuration

### User Setup

1. **Get API Key**:
   - Sign up at https://developer.here.com/
   - Create a new project
   - Generate API key
   - Enable **Routing API v8** and **Geocoding API**

2. **Add to THEO**:
   - Go to **Settings → Feature Providers**
   - Find **HERE** section
   - Paste API key
   - Click **Save**

3. **Test**:
   - Type: "Get route from London to Manchester"
   - Should receive route and traffic data

### Storage

API keys are stored in the database under user preferences:

```python
prefs = memory.get_all(user_id)
api_key = prefs.get("feature_provider_here_api_key")
```

**Table**: `user_preferences`
**Key**: `feature_provider_here_api_key`
**Value**: User's HERE API key (string)

---

## Usage Examples

### Direct Route Query

**User**: "Get route from London to Manchester"

**Flow**:
1. Intent classifier → `routing`
2. Extract locations → Origin: "London", Destination: "Manchester"
3. Geocode both addresses → Coordinates
4. Call HERE Routing API → Get route data
5. Format with LLM → "Your route is 323 km and takes 3.5 hours..."

### Using Location Aliases

**Setup**:
- User has `Home Location = "8 Harefields Way, Wirral. CH494SB"` in memory facts
- User has `Work Location = "Soapworks, Colgate Ln, Salford M5 3LZ"` in memory facts

**User**: "Get route and traffic from home to work"

**Flow**:
1. Intent classifier → `routing`
2. Extract locations → Origin: "home", Destination: "work"
3. Resolve aliases:
   - `"home"` → `"8 Harefields Way, Wirral. CH494SB"`
   - `"work"` → `"Soapworks, Colgate Ln, Salford M5 3LZ"`
4. Extract city+postcode:
   - `"Wirral. CH494SB"`
   - `"Salford M5 3LZ"`
5. Geocode both → Coordinates
6. Call HERE Routing API → Get route + traffic data
7. Format with LLM → "Your commute is 66 km, 59 minutes with 4-minute delay..."

### In Routines

**Routine Definition**:
```json
{
  "name": "Commute Check",
  "actions": [
    {
      "type": "route",
      "description": "Get route and traffic information from Home to Work"
    }
  ]
}
```

**User**: "Commute check"

**Flow**:
1. Routine detector → Match "Commute Check" routine
2. Execute route action → Resolve locations → Call HERE API
3. Return traffic estimate

See [[Routines]] for more details.

---

## Error Handling

### Missing API Key

**Response**:
```json
{
  "text": "Routing service is not configured. Please add your HERE API key in Settings > Feature Providers.",
  "provider": "error",
  "model": null,
  "task_type": "routing",
  "fallback_reason": "missing_api_key"
}
```

### Missing Origin/Destination

**Response**:
```json
{
  "text": "I need both an origin and destination for routing. Try 'Get route from X to Y'",
  "provider": "routing",
  "model": null,
  "task_type": "routing",
  "fallback_reason": "missing_origin_destination"
}
```

### Geocoding Failure

**Response**:
```json
{
  "text": "I couldn't geocode the location 'InvalidCity123'. Please check the location name and try again.",
  "provider": "routing",
  "model": null,
  "task_type": "routing",
  "fallback_reason": "geocoding_failed"
}
```

### No Route Found

**Response**:
```json
{
  "text": "I couldn't find a route between those locations. Please verify the addresses.",
  "provider": "routing",
  "model": null,
  "task_type": "routing",
  "fallback_reason": "no_route_found"
}
```

### API Timeout

**Response**:
```json
{
  "text": "I encountered an error fetching the route: Request timed out",
  "provider": "error",
  "model": null,
  "task_type": "routing",
  "fallback_reason": "routing_error: Request timed out"
}
```

---

## Performance Monitoring

### Metrics Tracked

The router logs every HERE API call to `feature_provider_usage` table:

```python
_log_feature_provider_usage(
    memory=memory,
    user_id=user_id,
    provider_type="here",
    success=True,
    latency_ms=456,
    error_message=None
)
```

**Tracked Data**:
- ✅ Success/failure status
- ✅ Latency in milliseconds (includes geocoding + routing)
- ✅ Error messages (if failed)
- ✅ Timestamp of request
- ✅ User ID

**Analytics**:
- Calculate success rate: `(successful_calls / total_calls) × 100`
- Average latency: `mean(latency_ms)`
- Identify failing routes/geocoding issues

See [[Provider Health Monitoring]] for more details.

---

## Testing

### Test Coverage

**File**: `backend/tests/core/test_traffic_service.py`
**Coverage**: 100% of `TrafficService` class (357 lines)

**Test Cases**:
1. ✅ Service initialization
2. ✅ Traffic estimate with coordinates (no geocoding)
3. ✅ Traffic estimate with addresses (with geocoding)
4. ✅ Traffic estimate with departure time
5. ✅ Traffic estimate with transport mode (bicycle, pedestrian)
6. ✅ Geocoding success
7. ✅ Geocoding no results
8. ✅ Geocoding API error (401)
9. ✅ Geocoding timeout
10. ✅ Ensure coordinates validates format
11. ✅ Ensure coordinates with address (triggers geocoding)
12. ✅ Ensure coordinates geocoding fails
13. ✅ Routing API error (500)
14. ✅ Routing timeout
15. ✅ Invalid response (empty routes)
16. ✅ High traffic delay calculation

### Integration Tests

**File**: `backend/tests/core/routines/test_location_resolution.py`

**Test Cases**:
1. ✅ End-to-end routing flow with location resolution
2. ✅ City+postcode extraction keeps postcode
3. ✅ Routing pattern extracts "from X to Y"
4. ✅ Routing pattern extracts "to Y" only
5. ✅ Routing patterns don't match weather queries

**Running Tests**:
```bash
cd backend
pytest tests/core/test_traffic_service.py -v
pytest tests/core/routines/test_location_resolution.py::test_end_to_end_routing_location_resolution -v
```

---

## Known Issues

### User ID Inconsistency

⚠️ **CRITICAL**: Memory facts are stored under `user_id="local"` (string) but authenticated requests pass `user_id=1` (integer).

**Impact**: `memory.get_relevant_memories(1, "home location")` returns 0 items.

**Workaround**: Hardcode `memory_user_id = "local"` when querying memory facts.

**Code** (`core/router.py:1117-1131`):
```python
# Memory facts are stored under "local" user_id, not numeric user_id
memory_user_id = "local"

if origin_lower in ["home", "my home", "house", "my house"]:
    memories = memory.get_relevant_memories(memory_user_id, "home location", max_results=5)
    home_mem = next((m for m in memories if m.get('key') == 'Home Location'), None)
    if home_mem:
        origin = home_mem.get('value')
```

**Long-term Fix**: See `dev-docs/github-issue-user-id-consistency.md` for migration plan.

---

## API Reference

### HERE Routing API v8

**Endpoint**: `https://router.hereapi.com/v8/routes`

**Parameters**:
- `origin`: "lat,lon" (e.g., "53.4808,-2.2426")
- `destination`: "lat,lon"
- `transportMode`: "car", "truck", "pedestrian", "bicycle"
- `return`: "summary" (minimizes response size)
- `departureTime`: ISO 8601 format (e.g., "2024-01-15T08:00:00")
- `apikey`: HERE API key

**Response**:
```json
{
  "routes": [
    {
      "sections": [
        {
          "summary": {
            "length": 66234,
            "duration": 3540,
            "baseDuration": 3300
          }
        }
      ]
    }
  ]
}
```

### HERE Geocoding API

**Endpoint**: `https://geocode.search.hereapi.com/v1/geocode`

**Parameters**:
- `q`: Address string (e.g., "Salford M5 3LZ")
- `apikey`: HERE API key
- `limit`: Number of results (default: 1)

**Response**:
```json
{
  "items": [
    {
      "position": {
        "lat": 53.4808,
        "lng": -2.2426
      }
    }
  ]
}
```

**Rate Limits**:
- **Free tier**: 250,000 transactions/month
- **Paid tiers**: Custom limits

**Documentation**:
- Routing: https://developer.here.com/documentation/routing-api/8.16.0/dev_guide/index.html
- Geocoding: https://developer.here.com/documentation/geocoding-search-api/dev_guide/index.html

---

## Troubleshooting

### "Routing service is not configured"

**Cause**: No HERE API key in user preferences.

**Solution**:
1. Go to Settings → Feature Providers
2. Add HERE API key
3. Ensure API key has Routing API and Geocoding API enabled
4. Click Save

### "I couldn't geocode the location 'work'"

**Cause 1**: Work Location not in memory facts.

**Solution**:
1. Go to Settings → Memory Facts
2. Add `Work Location` with full address (e.g., "Soapworks, Salford M5 3LZ")
3. Try again

**Cause 2**: Address not recognized by HERE geocoding.

**Solution**: Try more specific address (include postcode, city, or country).

### "I couldn't find a route between those locations"

**Cause 1**: Geocoded locations are too far apart (different continents).

**Solution**: Verify locations are routable by car/transport mode.

**Cause 2**: Invalid coordinates or addresses.

**Solution**: Check addresses for typos or use coordinates directly.

### High latency (>1 second)

**Cause**: Geocoding adds latency (2 API calls for addresses, 1 for routing).

**Solution**:
- Use coordinates directly for faster routing
- Cache geocoded coordinates (future enhancement)
- Upgrade HERE API tier for better performance

### "Request timed out"

**Cause**: Network issues or slow HERE API response (timeout set to 5 seconds).

**Solution**:
1. Check internet connection
2. Try again (may be temporary)
3. Check HERE status: https://status.here.com/

---

## Future Enhancements

**Planned Features**:
1. **Multi-stop routing**: "Route from home to Tesco to work"
2. **Alternative routes**: "Show me 3 different routes"
3. **Public transport**: "Route to work by bus"
4. **ETA notifications**: "Alert me if traffic delay > 10 minutes"
5. **Avoid tolls/highways**: User preferences for route optimization
6. **Traffic alerts**: "Is there traffic on M62?"
7. **Cycling/walking**: Natural language support for "cycle to work"

**Technical Improvements**:
1. **Coordinate caching**: Cache geocoded addresses for 24 hours
2. **Async requests**: Non-blocking API calls
3. **Retry logic**: Automatic retries on transient failures
4. **Circuit breaker**: Prevent cascading failures
5. **Response compression**: Reduce bandwidth usage
6. **Detailed routes**: Return turn-by-turn navigation (not just summary)

---

## Comparison: HERE vs OpenWeather

| Feature                  | HERE Routing         | OpenWeather          |
|--------------------------|----------------------|----------------------|
| **Primary Use Case**     | Routes & Traffic     | Weather Information  |
| **Input Format**         | Addresses/Coordinates | City names only      |
| **Geocoding**            | ✅ Built-in           | ❌ Not supported     |
| **Handles Postcodes**    | ✅ Yes (recommended)  | ❌ No (must strip)   |
| **Traffic Data**         | ✅ Yes               | ❌ N/A               |
| **Future Prediction**    | ✅ Departure times   | ❌ Current only (free tier) |
| **Free Tier**            | 250k calls/month     | 1,000 calls/day      |
| **Timeout**              | 5 seconds            | 10 seconds           |
| **Typical Latency**      | 300-500ms            | 200-300ms            |

**Integration Synergy**: Both used together in "Good Morning" routine:
- OpenWeather → "It's 3°C in Salford"
- HERE Routing → "Your commute is 59 minutes with 4-minute delay"
- LLM Consolidator → "It's chilly at 3°C, so dress warmly. Your commute will take 59 minutes today."

---

## Related Documentation

- [[Routines]] - Using routing in multi-action workflows
- [[OpenWeather Integration]] - Weather integration
- [[Provider Health Monitoring]] - API performance tracking
- [[Memory System]] - How location facts are stored and retrieved
- [[Multi-Model Routing]] - How intents are classified and routed

---

**Last Updated**: January 2, 2026
