# WHOOP Integration

THEO integrates with WHOOP fitness trackers to provide health and recovery insights through natural language queries and proactive notifications.

## Overview

The WHOOP integration allows users to:
- Query sleep performance and efficiency
- Check recovery scores and HRV data
- Review workout strain and heart rate metrics
- Receive proactive notifications about stress levels

All responses are processed through a lightweight LLM for natural, conversational summaries while maintaining medical guardrails.

## Features

### Sleep Queries
Ask about your sleep quality and performance:
- "How did I sleep last night?"
- "How was my sleep?"
- "When did I wake up?"

**Response includes:**
- Sleep performance percentage
- Sleep efficiency percentage
- Time in bed (hours)
- Wake up time

### Recovery Queries
Check your body's recovery status:
- "How recovered am I?"
- "What's my HRV?"
- "Should I train today?"

**Response includes:**
- Recovery score (0-100%)
- HRV (Heart Rate Variability) in ms
- Resting heart rate (bpm)
- Blood oxygen (SpO2) percentage
- Skin temperature

### Workout Queries
Review your last workout performance:
- "How was my workout?"
- "What was my last activity?"
- "How hard did I train?"

**Response includes:**
- Sport/activity type
- Strain score
- Duration
- Average and max heart rate
- Calories burned (kilojoules)

## Proactive Notifications

### Stress/Recovery Notifications
THEO automatically monitors your recovery data and sends proactive notifications when:
- Recovery score indicates high stress levels (< 34%)
- Recovery is moderate (34-66%)
- You're well-recovered (≥ 67%)

Notifications include personalized, observational insights about your metrics without providing medical advice.

### Sleep Notifications
Receive automated summaries of your sleep performance after waking up, including performance scores, efficiency, and recovery data.

### Workout Notifications
Get notifications about completed workouts with strain, duration, and heart rate data.

## Setup

### 1. Configure WHOOP OAuth Credentials

WHOOP uses a per-user OAuth configuration stored in the database. Set up your WHOOP API credentials:

1. Go to [WHOOP Developer Portal](https://developer.whoop.com/)
2. Create a new OAuth application
3. Note your Client ID and Client Secret
4. Set redirect URI to: `https://your-domain.com/api/whoop/callback`

### 2. Connect WHOOP Account

1. Navigate to Settings > Personal Actions > WHOOP
2. Click "Connect WHOOP"
3. Authorize THEO to access your WHOOP data
4. Scopes requested:
   - `read:recovery` - Recovery scores, HRV, resting HR
   - `read:sleep` - Sleep performance and duration
   - `read:workout` - Workout strain and heart rate
   - `read:cycles` - Daily physiological cycles

### 3. Configure Notifications (Optional)

Enable proactive notifications in Settings > WHOOP:
- **Stress Notifications**: Get alerted when recovery indicates high stress
- **Sleep Notifications**: Receive sleep summaries after waking up
- **Workout Notifications**: Get workout summaries after activities

## Technical Architecture

### API Integration

WHOOP integration uses the WHOOP API v2:
```
Base URL: https://api.prod.whoop.com/developer/v2
```

**Endpoints used:**
- `GET /user/profile/basic` - User profile
- `GET /activity/sleep` - Sleep records
- `GET /recovery` - Recovery records with HRV
- `GET /activity/workout` - Workout records
- `GET /cycle` - Physiological cycles

### Token Management

- Access tokens are automatically refreshed when expired
- Tokens stored securely in encrypted database
- Refresh tokens used to maintain long-term access
- Invalid tokens trigger re-authentication prompts

### Data Processing Flow

1. **Query Detection**: User message analyzed for WHOOP-related keywords
2. **API Fetch**: Latest data retrieved from WHOOP API
3. **Data Extraction**: Metrics extracted with multiple fallback strategies
4. **LLM Processing**: Raw data processed through lightweight LLM (system intent)
5. **Response**: Natural language summary returned to user

### Duration Extraction

The integration uses robust fallback strategies for duration calculations:

1. Check `score.total_in_bed_time_milli` or `score.duration_milli`
2. Check top-level `total_in_bed_time_milli` or `duration_milli`
3. Calculate from `start` and `end` timestamps
4. Default to 0 if all methods fail

This ensures accurate duration reporting even when API response formats vary.

### LLM Processing

All WHOOP query responses are processed through the lightweight LLM:

**Prompt guidelines:**
- Convert technical data into conversational summaries
- Keep responses concise (2-3 sentences max)
- Use natural language, avoid bullet points
- Focus on what data means for the user's day
- Maintain medical guardrails (observational language only)
- Never give medical advice or diagnosis

**Fallback behavior:**
If LLM processing fails, raw formatted data is returned to ensure the user still receives their metrics.

## Routines Integration

WHOOP queries can be added to Routines for automated morning briefings or health checks.

### Available Routine Actions

1. **WHOOP Sleep** (`whoop_sleep`)
   - Description: "Check last night's sleep data"
   - Query: "How did I sleep last night?"

2. **WHOOP Recovery** (`whoop_recovery`)
   - Description: "Check recovery status"
   - Query: "How recovered am I?"

3. **WHOOP Workout** (`whoop_workout`)
   - Description: "Check last workout data"
   - Query: "How was my last workout?"

### Example Routine

**Morning Health Briefing:**
```json
{
  "name": "Morning Health Check",
  "triggers": ["good morning", "morning briefing"],
  "actions": [
    {
      "type": "whoop_recovery",
      "description": "Check recovery status"
    },
    {
      "type": "whoop_sleep",
      "description": "Check last night's sleep"
    },
    {
      "type": "calendar_read",
      "description": "Read today's calendar events",
      "params": {"timeframe": "today"}
    }
  ]
}
```

## Medical Guardrails

The WHOOP integration maintains strict medical guardrails:

### Observational Language Only
- ✅ "Your recovery score is 45%"
- ✅ "Your HRV is lower than yesterday"
- ❌ "You should rest today"
- ❌ "This means you're overtrained"

### No Medical Advice
- Does NOT diagnose conditions
- Does NOT recommend treatments
- Does NOT interpret symptoms
- Does NOT replace healthcare providers

### Privacy & Security
- All data transmission uses HTTPS
- Tokens stored with encryption
- No third-party data sharing
- User can revoke access anytime

## Troubleshooting

### "You haven't connected your WHOOP account yet"
**Solution**: Go to Settings > Personal Actions > WHOOP and connect your account.

### "I couldn't find any recent recovery/sleep/workout data"
**Possible causes:**
1. No recent WHOOP data in last 48 hours
2. WHOOP device not synced
3. Data not yet processed by WHOOP

**Solution**: Ensure your WHOOP device is synced and has recent data.

### "Sorry, I couldn't fetch your WHOOP data"
**Possible causes:**
1. Access token expired
2. WHOOP API unavailable
3. Invalid credentials

**Solution**: Try disconnecting and reconnecting your WHOOP account in Settings.

### Proactive Notifications Not Working
**Check:**
1. Notifications enabled in Settings > WHOOP
2. Valid WHOOP credentials
3. Recent WHOOP data available
4. Proactive notification service running

## API Reference

### Backend Handlers

**File**: `backend/core/actions/whoop_handlers.py`

```python
class WHOOPHandlers(BaseActionHandler):
    def handle_whoop(user_text, session_id, user_id, context) -> Dict
```

**Methods:**
- `_handle_sleep_query(client, user_id)` - Process sleep queries
- `_handle_recovery_query(client, user_id)` - Process recovery queries
- `_handle_workout_query(client, user_id)` - Process workout queries
- `_process_with_llm(raw_data, user_id)` - LLM processing for natural language
- `_get_sport_name(sport_id)` - Map sport IDs to names

### WHOOP Client

**File**: `backend/services/whoop_client.py`

```python
class WHOOPClient:
    def __init__(access_token: str)
    def get_user_profile() -> Dict
    def get_latest_sleep() -> Optional[Dict]
    def get_latest_recovery() -> Optional[Dict]
    def get_latest_workout() -> Optional[Dict]
```

**Client Factory:**
```python
class WHOOPClientFactory:
    def get_client(user_id: int) -> Optional[WHOOPClient]
```
Handles automatic token refresh.

### Proactive Services

**Files:**
- `backend/core/proactive/whoop_stress_service.py`
- `backend/core/proactive/whoop_sleep_service.py`
- `backend/core/proactive/whoop_workout_service.py`

Each service implements:
```python
def check_and_notify(user_id: int) -> bool
```

## Frontend Components

### Settings UI

**File**: `frontend/src/components/settings/WHOOPSettings.svelte`

Provides:
- OAuth connection flow
- Credential status display
- Notification toggles
- Account disconnect option

### Routines UI

**File**: `frontend/src/components/settings/RoutinesSettings.svelte`

WHOOP actions appear in the action type dropdown when creating/editing routines.

## Future Enhancements

Potential improvements for the WHOOP integration:

1. **Historical Data Queries**
   - "How did I sleep this week?"
   - "What's my average recovery this month?"
   - Trend analysis and comparisons

2. **Training Load Analysis**
   - Weekly strain summaries
   - Recovery-to-strain ratio tracking
   - Overtraining detection

3. **Goal Tracking**
   - Sleep goal monitoring
   - Recovery score targets
   - Workout frequency tracking

4. **Advanced Correlations**
   - Sleep quality vs recovery score
   - Workout timing vs sleep performance
   - Lifestyle factor impact analysis

5. **Personalized Insights**
   - Machine learning for individual patterns
   - Predictive recovery forecasting
   - Optimal training window suggestions

## Related Documentation

- [Proactive Notifications](Proactive-Notifications.md) - Automated notification system
- [Routines](Routines.md) - Automated workflow system
- [Action Providers](Action-Providers.md) - Action handler architecture
- [Lightweight LLM System Intent](Lightweight-LLM-System-Intent.md) - Response processing

## Support

For WHOOP integration issues:
1. Check WHOOP device is synced
2. Verify credentials in Settings
3. Review troubleshooting section
4. Check WHOOP API status: https://status.whoop.com/
5. Report issues: https://github.com/dannxevans/theo/issues
