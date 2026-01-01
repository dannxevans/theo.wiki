# Context-Aware Planning

> **Feature Status**: ✅ Production Ready (January 2026)
> **Issue**: [#160](https://github.com/dannxevans/theo/issues/160)

Context-Aware Planning enriches calendar events with real-time weather and traffic data, then uses AI to provide natural language summaries with practical advice.

---

## 🎯 Overview

When you ask THEO about your calendar, it doesn't just list your events—it provides context-aware insights by:

1. **Fetching calendar events** from Microsoft 365
2. **Enriching with weather data** for event locations and times
3. **Calculating traffic estimates** from your home/work to event locations
4. **Generating AI summaries** with practical recommendations
5. **Displaying with proper attribution** showing which AI model was used

---

## ✨ Features

### Weather Enrichment
- Real-time weather forecasts via OpenWeather API
- Temperature and conditions for event time
- City parsing from full addresses (e.g., "Colgate Ln, Salford, England, M5 3LZ, GB" → "Salford, GB")
- Displayed with weather emoji (☁️ 6.56°C)

### Traffic Estimation
- Real-time traffic data via HERE Routing API
- Calculates duration from home or work location to event location
- Shows total duration and traffic delays
- Displayed with car emoji (🚗 56 mins)

### AI Summarization
- Uses your configured System LLM provider (respects Routing preferences)
- Generates conversational summaries with practical advice
- Mentions weather, traffic, and timing considerations
- Attribution shows which AI model generated the summary

---

## 🚀 Usage

### Basic Calendar Query

```
User: "What's on my calendar tomorrow?"

THEO: You've got Work at 9:00 AM on Colgate Ln in Salford, then Gym at 6:00 PM.
It'll be chilly (~6.6°C) with scattered clouds this morning, so dress warm,
and your drive is about 56 minutes with ~5 minutes of traffic delay—leave
a little extra time to be safe.

via Grok-4 · xAI · Summarise calendar
```

### Without Enrichment

If events don't have locations, or if API keys aren't configured, THEO falls back to simple event lists:

```
User: "What's on my calendar tomorrow?"

THEO: Here are your upcoming events tomorrow:

• Team Meeting at 9:00 AM
• Lunch at 12:00 PM
• Client Call at 2:00 PM

via Action Router · Read calendar
```

---

## ⚙️ Configuration

### Required Setup

1. **Microsoft 365 Integration**
   - Connect your M365 account in Settings → Service Providers
   - Grant calendar permissions

2. **OpenWeather API Key**
   - Sign up at [OpenWeather](https://openweathermap.org/api)
   - Add API key in Settings → Feature Providers → OpenWeather

3. **HERE API Key**
   - Sign up at [HERE Developer](https://developer.here.com/)
   - Add API key in Settings → Feature Providers → HERE

4. **Home/Work Locations** (Optional but recommended)
   - Add location facts via Settings → Memory
   - Key: "Home Location", Value: "123 Main St, City, PostCode"
   - Key: "Work Location", Value: "456 Office Rd, City, PostCode"

5. **System LLM Provider**
   - Configure in Settings → Routing → System
   - Primary: Your preferred lightweight model (e.g., Grok-4, Gemini Flash)
   - Fallback: Alternative model if primary is unavailable

### Location Facts

The system retrieves your home and work locations from the **memories** table with `type='fact'`:

```
Key: "Home Location"
Value: "8 Harefields Way, Wirral, CH494SB"

Key: "Work Location"
Value: "Soapworks, Colgate Ln, Salford M5 3LZ"
```

**Note**: Facts are stored with `user_id='local'` in the database.

---

## 🔧 Technical Details

### Architecture Flow

```
User Query
    ↓
Intent Classification → "read_calendar"
    ↓
CalendarHandlers.handle_read_calendar()
    ↓
PlanningService.enrich_calendar_view()
    ├→ WeatherService.get_weather() → OpenWeather API
    └→ TrafficService.get_traffic_estimate() → HERE API
    ↓
CalendarHandlers._generate_enriched_summary()
    ↓
ProviderRegistry.get_system_provider() → Routing Preferences
    ↓
SystemLLM.chat() → Grok-4 / Gemini / etc.
    ↓
Response with attribution metadata
```

### Key Components

**Backend:**
- `backend/core/planning_service.py` - Orchestrates enrichment
- `backend/core/weather_service.py` - OpenWeather integration
- `backend/core/traffic_service.py` - HERE routing integration
- `backend/core/actions/calendar_handlers.py` - Calendar handling + LLM summarization
- `backend/core/provider_registry.py` - System provider selection

**Frontend:**
- `frontend/src/components/Chat.svelte` - Display formatting with metadata

### Database Tables

**memories** - Location facts
```sql
user_id: 'local' (string, not integer)
type: 'fact'
key: 'Home Location' | 'Work Location'
value: Full address string
```

**routing_preferences** - System LLM routing
```sql
user_id: 1
task_category: 'system'
provider_id: 'grok-4' (or your preferred provider)
fallback_provider_id: 'gemini-flash'
```

**service_providers** - M365 integration
```sql
user_id: 1
provider_type: 'm365'
credentials: {access_token, refresh_token, ...}
```

---

## 🎨 Display Format

### With LLM Enrichment
When events have weather/traffic data and LLM generates a summary:

**Attribution:** `via {Provider Name} · {Company} · Summarise calendar`
- Example: "via Grok-4 · xAI · Summarise calendar"

### Without Enrichment
When events lack location or APIs aren't configured:

**Attribution:** `via Action Router · Read calendar`

---

## 🐛 Troubleshooting

### No Weather Data

**Symptom:** Events show without weather icons

**Causes:**
1. OpenWeather API key not configured
2. Event location can't be parsed to a city
3. Event is too far in the future (>7 days for free tier)

**Solutions:**
- Check Settings → Feature Providers → OpenWeather
- Ensure events have structured addresses
- Upgrade to paid OpenWeather plan for extended forecasts

### No Traffic Data

**Symptom:** Events show without traffic estimates

**Causes:**
1. HERE API key not configured
2. No home/work location set in memory
3. Event location can't be geocoded

**Solutions:**
- Check Settings → Feature Providers → HERE
- Add "Home Location" and "Work Location" facts
- Use full addresses in calendar events

### Wrong LLM Provider Used

**Symptom:** Attribution shows unexpected provider

**Causes:**
1. System routing preference not set
2. Primary provider is disabled
3. Primary provider has failed health checks

**Solutions:**
- Check Settings → Routing → System
- Verify provider is enabled in AI Providers
- Check provider health status (circuit breaker)

### No LLM Summary

**Symptom:** Events list shown without conversational summary

**Causes:**
1. Events have no weather/traffic data (no enrichment = no LLM)
2. System provider not configured
3. LLM provider API error

**Solutions:**
- Ensure API keys are configured (see above)
- Configure System provider in Routing settings
- Check provider health and API quotas

---

## 📊 Cost Estimation

### API Usage

**OpenWeather** (Free Tier):
- 1,000 calls/day free
- ~1 call per calendar event with location
- Typical usage: <100 calls/day

**HERE** (Free Tier):
- 250,000 transactions/month free
- ~1-2 calls per calendar event (geocoding + routing)
- Typical usage: <200 calls/day

**LLM Provider** (varies by provider):
- ~100-300 tokens per summary
- Cost: $0.001 - $0.01 per calendar query (depending on model)
- Typical usage: 5-20 queries/day

**Monthly Estimate:**
- OpenWeather: Free
- HERE: Free
- LLM: $0.15 - $6.00/month (depending on model and usage)

---

## 🔐 Privacy & Security

### Data Processing
- Weather/traffic data is fetched in real-time (not stored)
- Event data is temporarily passed to LLM for summarization
- Calendar event cache is local to your instance

### External API Calls
1. **Microsoft 365**: Event details sent to Microsoft Graph API
2. **OpenWeather**: Location and timestamp sent for weather forecast
3. **HERE**: Origin/destination coordinates sent for routing
4. **LLM Provider**: Enriched event data sent for summarization

### Data Retention
- Calendar events cached locally for 5 minutes
- Weather/traffic data not persisted
- LLM summaries not stored (generated on-demand)

---

## 🚧 Future Enhancements

Potential improvements under consideration:

- [ ] Public transport options (trains, buses)
- [ ] Meeting conflict detection with recommendations
- [ ] Calendar blocking suggestions based on travel time
- [ ] Weather alerts (severe weather warnings)
- [ ] Alternative route suggestions
- [ ] Multi-destination trip optimization
- [ ] Calendar vs. actual location tracking

---

## 📝 Related Documentation

- [[Microsoft 365 Integration]] - M365 setup and OAuth
- [[Multi-Model Routing]] - System provider configuration
- [[Memory System]] - Location facts storage
- [[API Reference]] - Calendar API endpoints

---

**Last Updated**: January 1, 2026
**Feature Version**: 1.0
**GitHub Issue**: [#160](https://github.com/dannxevans/theo/issues/160)
