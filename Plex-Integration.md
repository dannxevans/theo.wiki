# Plex Integration

THEO integrates with Plex Media Server to provide natural language queries about your media library, viewing history, and currently playing content.

## Overview

The Plex integration allows users to:
- Query recently watched movies and TV shows
- Get recommendations from "On Deck" (continue watching)
- Check currently playing sessions
- Add Plex queries to automated routines

All responses are processed through a lightweight LLM for natural, conversational summaries.

## Features

### Recently Watched Queries
Ask about your viewing history:
- "What was I watching?"
- "What did I watch last night?"
- "What have I been watching?"
- "Last watched"

**Response includes:**
- Recently watched movies and TV shows (last 5 items)
- Show titles with season/episode information
- Movie titles with year
- Natural language summary of your viewing activity

### On Deck Queries
Get recommendations for what to watch next:
- "What should I watch next?"
- "What should I watch?"
- "What's on deck?"
- "Continue watching"

**Response includes:**
- Items queued for continued viewing
- Next episodes in series you're watching
- Partially watched movies
- Personalized recommendations from your library

### Currently Playing Queries
Check what's actively playing on your Plex server:
- "What am I watching now?"
- "What's currently playing?"
- "What am I watching?"

**Response includes:**
- Active playback sessions
- Show/movie information
- Player device
- Playback state (playing/paused)
- User (for multi-user servers)

## Setup

### 1. Configure Plex Media Server

Ensure your Plex Media Server is accessible:

1. Plex Media Server must be running and accessible
2. Note your server URL (e.g., `http://192.168.1.100:32400`)
3. Ensure Plex is configured for remote access (if needed)

### 2. Connect Plex Account

1. Navigate to Settings > Personal Actions > Plex
2. Click "Connect Plex"
3. Authorize THEO to access your Plex server via Plex.tv
4. Select your primary Plex Media Server
5. Scopes requested:
   - Server access for library queries
   - Viewing history
   - Current playback sessions

### 3. Configure Notifications (Optional)

Enable proactive notifications in Settings > Plex:
- **New Episode Notifications**: Get alerted when new episodes are added
- **New Season Notifications**: Notified when new seasons are available
- **New Movie Notifications**: Get alerts for new movies in your library
- **Quiet Hours**: Set time windows to suppress notifications

**Note**: Notifications are disabled by default per user preference.

## Technical Architecture

### API Integration

Plex integration uses the Plex Media Server API and Plex.tv OAuth:

```
Plex.tv API: https://plex.tv/api/v2
Server API: http://your-server:32400
```

**Endpoints used:**
- `POST /pins` - OAuth PIN request
- `GET /pins/{id}` - OAuth PIN status check
- `GET /api/v2/user` - User information
- `GET /api/v2/resources` - Server discovery
- `GET /library/recentlyAdded` - Recently added content
- `GET /library/onDeck` - Continue watching queue
- `GET /status/sessions` - Active playback sessions
- `GET /library/sections/{id}/all?sort=lastViewedAt` - Recently watched

### OAuth Flow

1. **PIN Request**: Generate 4-character PIN code
2. **User Authorization**: User visits Plex.tv to authorize
3. **Token Exchange**: Exchange PIN for access token
4. **Server Selection**: Retrieve user's Plex servers
5. **Credential Storage**: Store encrypted tokens and server info

### Token Management

- Access tokens stored securely in encrypted database
- Tokens validated before each API call
- Invalid tokens trigger re-authentication prompts
- Server connectivity checked before queries

### Data Processing Flow

1. **Query Detection**: User message analyzed for Plex-related keywords
2. **Credential Check**: Verify Plex account is connected and valid
3. **API Fetch**: Retrieve data from Plex Media Server
4. **Data Formatting**: Extract and format media information
5. **LLM Processing**: Raw data processed through lightweight LLM (system intent)
6. **Response**: Natural language summary returned to user

### LLM Processing

All Plex query responses are processed through the lightweight LLM:

**Prompt guidelines:**
- Convert media data into conversational summaries
- Keep responses concise (2-3 sentences max)
- Use natural language, avoid bullet points
- Be conversational and enthusiastic about their viewing habits
- Include show names naturally
- Mention relevant details (years for movies, seasons for shows)

**Fallback behavior:**
If LLM processing fails, raw formatted data is returned to ensure the user still receives their media information.

## Routines Integration

Plex queries can be added to Routines for automated briefings or entertainment recommendations.

### Available Routine Actions

1. **Plex Recently Watched** (`plex_recently_watched`)
   - Description: "Check what you've been watching"
   - Query: "What was I watching?"

2. **Plex On Deck** (`plex_on_deck`)
   - Description: "Get recommendations for what to watch next"
   - Query: "What should I watch next?"

### Example Routine

**Evening Entertainment Briefing:**
```json
{
  "name": "Evening Wind Down",
  "triggers": ["good evening", "evening brief"],
  "actions": [
    {
      "type": "plex_recently_watched",
      "description": "Show what I've been watching"
    },
    {
      "type": "plex_on_deck",
      "description": "Suggest what to watch next"
    }
  ]
}
```

## Message Footer Attribution

All Plex query responses include proper attribution in the message footer:

**Format**: `via {AI Provider} · Plex · {Action}`

**Examples:**
- `via Haiku-4.5 · Plex · Recently watched`
- `via Sonnet-4.5 · Plex · On deck`
- `via GPT-4o · Plex · Currently playing`

The footer shows:
1. **AI Provider**: The lightweight LLM that processed the response
2. **Service**: "Plex" indicating the data source
3. **Action**: The specific Plex action performed

This follows the Action Router Footer Pattern for consistent attribution across all action integrations.

## Intent Classification

The Plex integration uses keyword-based intent classification with high confidence (0.90):

**Plex Keywords:**
- plex, media server
- what was i watching, what am i watching, what should i watch
- recently watched, on deck, currently playing
- continue watching, what to watch next
- last watched, my plex, plex library, plex content

When any of these keywords are detected in a user message, it's routed to the Plex handler with high confidence.

## Privacy & Security

- All data transmission uses HTTPS
- Access tokens stored with encryption
- No third-party data sharing
- User can disconnect Plex anytime
- Only accesses data user explicitly authorizes
- Server credentials never exposed in responses

## Troubleshooting

### "Your Plex account isn't connected"
**Solution**: Go to Settings > Personal Actions > Plex and connect your account.

### "I couldn't fetch your Plex data"
**Possible causes:**
1. Plex Media Server offline or unreachable
2. Access token expired or invalid
3. Network connectivity issues
4. Server URL changed

**Solution**:
1. Verify Plex Media Server is running
2. Check server is accessible from THEO
3. Try disconnecting and reconnecting in Settings
4. Verify server URL is correct

### "No recently watched items found"
**Possible causes:**
1. No recent viewing history
2. Library not configured for "Recently Watched" tracking
3. Server hasn't synced viewing data

**Solution**: Watch some content on Plex and try again.

### Empty On Deck Results
**Possible causes:**
1. No partially watched content
2. All series/movies completed
3. On Deck feature disabled on server

**Solution**: Start watching a TV series or movie to populate On Deck.

## API Reference

### Backend Handlers

**File**: `backend/core/actions/plex_handlers.py`

```python
class PlexHandlers(BaseActionHandler):
    def handle_plex(user_text, session_id, user_id, context) -> Dict
    def handle_get_recently_watched(user_text, session_id, user_id, context) -> Dict
    def handle_get_on_deck(user_text, session_id, user_id, context) -> Dict
    def handle_get_currently_playing(user_text, session_id, user_id, context) -> Dict
```

**Methods:**
- `handle_plex()` - Routes to appropriate handler based on query
- `handle_get_recently_watched()` - Retrieves recently watched content
- `handle_get_on_deck()` - Gets continue watching queue
- `handle_get_currently_playing()` - Fetches active playback sessions
- `_process_with_llm(raw_data, user_id)` - LLM processing for natural language

### Plex Client

**File**: `backend/services/plex_client.py`

```python
class PlexClient:
    def __init__(access_token: str, server_url: str)
    def test_connection() -> bool
    def get_recently_watched(limit: int = 5) -> List[Dict]
    def get_on_deck(limit: int = 5) -> List[Dict]
    def get_currently_playing() -> List[Dict]
```

**Response Format:**
Each method returns a list of dictionaries with standardized media information:
- `type`: "movie" or "episode"
- `title`: Content title
- `show_title`: Show name (for episodes)
- `season`, `episode`: Episode numbers (for episodes)
- `year`: Release year (for movies)
- Additional metadata as available

### OAuth Integration

**File**: `backend/auth/plex_oauth.py`

```python
class PlexOAuth:
    def request_pin() -> Dict
    def check_pin_status(pin_id: int) -> Dict
    def get_user_info(access_token: str) -> Dict
    def get_primary_server(access_token: str) -> Optional[Dict]
    def validate_token(access_token: str) -> bool
```

### Memory Operations

**File**: `backend/core/memory/plex.py`

```python
def store_plex_credentials(user_id, access_token, plex_user_id, plex_username,
                           server_url, server_name, server_version) -> None
def get_plex_credentials(user_id) -> Optional[Dict]
def invalidate_plex_credentials(user_id) -> None
def delete_plex_credentials(user_id) -> None
def get_plex_settings(user_id) -> Dict
def update_plex_settings(user_id, settings: Dict) -> None
```

## Frontend Components

### Settings UI

**File**: `frontend/src/components/settings/PlexSettings.svelte`

Provides:
- OAuth connection flow with 4-digit PIN
- Server selection interface
- Credential status display
- Notification toggles
- Account disconnect option
- Connection testing

### Routines UI

**File**: `frontend/src/components/settings/RoutinesSettings.svelte`

Plex actions appear in the action type dropdown when creating/editing routines:
- "Plex Recently Watched"
- "Plex On Deck"

### Message Footer

**File**: `frontend/src/components/Chat.svelte`

Special footer formatting for Plex responses:
```javascript
if (taskType === "plex") {
  const processingModel = metadata?.llm_provider_name || "Sonnet-4.5";
  const service = metadata?.service || "Plex";
  const subTask = metadata?.sub_task || "Media";
  return `${processingModel} · ${service} · ${subTask}`;
}
```

## Testing

### Test Coverage

**Plex Handler Tests**: `backend/tests/core/actions/test_plex_handlers.py`
- 14 comprehensive tests covering all functionality
- 86.99% code coverage for `plex_handlers.py`
- Tests routing, error handling, LLM processing, and edge cases

**Plex Memory Tests**: `backend/tests/core/memory/test_plex_memory.py`
- 14 tests for database operations
- 98.39% code coverage for `plex.py`
- Tests credentials, settings, and tracking operations

**Plex Route Tests**: `backend/tests/routes/test_plex_routes.py`
- 18 tests for API endpoints
- Tests OAuth flow, status checks, and library queries

**Routine Tests**: `backend/tests/core/routines/test_executor.py`
- Tests Plex integration with routines system
- Verifies action routing and execution

### Running Tests

```bash
# Run all Plex tests
cd backend
python3 -m pytest tests/core/actions/test_plex_handlers.py -v
python3 -m pytest tests/core/memory/test_plex_memory.py -v
python3 -m pytest tests/routes/test_plex_routes.py -v

# Run specific test
python3 -m pytest tests/core/actions/test_plex_handlers.py::TestPlexHandlers::test_handle_get_recently_watched_success -v
```

## Database Schema

### plex_credentials
```sql
CREATE TABLE plex_credentials (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL UNIQUE,
    access_token TEXT NOT NULL,
    plex_user_id TEXT NOT NULL,
    plex_username TEXT,
    server_url TEXT NOT NULL,
    server_name TEXT,
    server_version TEXT,
    is_valid BOOLEAN DEFAULT 1,
    last_error TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### plex_settings
```sql
CREATE TABLE plex_settings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL UNIQUE,
    new_episode_notifications_enabled BOOLEAN DEFAULT 0,
    new_season_notifications_enabled BOOLEAN DEFAULT 0,
    new_movie_notifications_enabled BOOLEAN DEFAULT 0,
    check_frequency_minutes INTEGER DEFAULT 15,
    quiet_hours_start TEXT,
    quiet_hours_end TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### plex_notification_tracking
```sql
CREATE TABLE plex_notification_tracking (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    plex_item_key TEXT NOT NULL,
    plex_item_type TEXT NOT NULL,
    notified_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE (user_id, plex_item_key)
);
```

## Future Enhancements

Potential improvements for the Plex integration:

1. **Library Search**
   - "Find movies with Tom Hanks"
   - "Search for Breaking Bad"
   - Advanced filtering and search queries

2. **Playback Control**
   - "Play The Office season 2"
   - "Resume watching Inception"
   - Remote control capabilities

3. **Watch Statistics**
   - "What's my most watched show?"
   - "How many movies have I watched this month?"
   - Viewing analytics and trends

4. **Recommendations**
   - "Recommend something similar to The Matrix"
   - "What should I watch based on my history?"
   - AI-powered content discovery

5. **Collection Management**
   - "Add to watchlist"
   - "Mark as watched"
   - Personal collection organization

6. **Multi-Server Support**
   - Connect multiple Plex servers
   - Query across all servers
   - Server-specific commands

## Related Documentation

- [Routines](Routines.md) - Automated workflow system
- [Action Providers](Action-Providers.md) - Action handler architecture
- [Lightweight LLM System Intent](Lightweight-LLM-System-Intent.md) - Response processing
- [Message Footer Attribution](Message-Footer-Attribution.md) - Footer formatting patterns
- [Testing Guide](Testing-Guide.md) - Testing practices and guidelines

## Support

For Plex integration issues:
1. Verify Plex Media Server is running and accessible
2. Check credentials in Settings > Personal Actions > Plex
3. Review troubleshooting section above
4. Test connection in Plex settings
5. Check Plex server status
6. Report issues: https://github.com/dannxevans/theo/issues
