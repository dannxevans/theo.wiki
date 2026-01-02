# Debug Console

The Debug Console provides real-time application logging and debugging capabilities for THEO administrators. It captures logs from both backend and frontend sources, offering powerful filtering, search, and export functionality.

## Overview

The Debug Console is a terminal-style interface that streams application logs in real-time via Server-Sent Events (SSE). It's designed for:

- **Development and debugging**: Monitor application behavior in real-time
- **Production troubleshooting**: Investigate issues without SSH access
- **Performance monitoring**: Track log patterns and application health
- **Security auditing**: Review authentication and authorization events

## Key Features

### Real-Time Log Streaming
- Live log updates via Server-Sent Events (SSE)
- Automatic scrolling when at bottom
- Smart scroll behavior (stops scrolling when reviewing history)
- Visual connection status indicator (● Live, ○ Connecting, ✕ Error)

### Powerful Filtering
- **Log Levels**: DEBUG, INFO, WARNING, ERROR
- **Source**: Backend or Frontend
- **Component**: Filter by application component (AUTH, ROUTER, etc.)
- **Search**: Full-text search across log messages

### Log Management
- **Export**: Download logs as plain text file
- **Clear**: Remove all logs from database
- **Pause/Resume**: Control log streaming
- **Pagination**: Navigate through historical logs

### Security
- **Admin-only access**: All debug endpoints require admin authentication
- **Disabled by default**: Must be explicitly enabled
- **Production safe**: No CloudWatch clutter when disabled
- **Session tracking**: Logs include user and session IDs

## Architecture

### Backend Components

#### DatabaseLogHandler (`core/logging_handler.py`)
Custom Python logging handler that captures logs to SQLite:

```python
class DatabaseLogHandler(logging.Handler):
    """
    Logging handler that captures logs to database when debug is enabled.

    Features:
    - Batch processing (10 logs or 5 seconds)
    - Preference caching (30 second TTL)
    - Thread-safe queue
    - Only captures when debug_enabled=true
    """
```

**Key Behaviors**:
- Checks `debug_enabled` preference before capturing
- Batches writes for performance (configurable batch size)
- Runs background flush thread with time-based trigger
- Extracts component from logger name
- Works with both Flask dev server and Gunicorn

#### Debug Routes (`routes/debug_routes.py`)
Flask blueprint providing REST API endpoints:

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/debug/status` | GET | None | Get debug status and log count |
| `/api/debug/toggle` | POST | Admin | Enable/disable debug logging |
| `/api/debug/logs` | GET | Admin | Retrieve logs with filtering |
| `/api/debug/logs` | DELETE | Admin | Clear logs |
| `/api/debug/logs/stream` | GET | Admin | SSE stream of real-time logs |
| `/api/debug/log` | POST | Admin | Frontend log ingestion |

#### Database Schema

```sql
CREATE TABLE debug_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    level VARCHAR(10) NOT NULL,          -- DEBUG, INFO, WARNING, ERROR
    source VARCHAR(20) NOT NULL,         -- backend, frontend
    component VARCHAR(50),                -- Module/component name
    message TEXT NOT NULL,
    raw_data TEXT,                        -- Additional context (JSON)
    user_id INTEGER,
    session_id TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Indexes for efficient querying
CREATE INDEX idx_debug_logs_timestamp ON debug_logs(timestamp);
CREATE INDEX idx_debug_logs_level ON debug_logs(level);
CREATE INDEX idx_debug_logs_source ON debug_logs(source);
CREATE INDEX idx_debug_logs_component ON debug_logs(component);
```

### Frontend Components

#### DebugConsole.svelte
Main UI component located in `frontend/src/components/settings/DebugConsole.svelte`:

**State Management**:
- `debugEnabled`: Current debug mode status
- `logs`: Array of log entries
- `eventSource`: SSE connection instance
- `isPaused`: Manual pause state
- `isUserScrolling`: Auto-detected scroll position
- `filters`: Level, source, component, search filters

**Key Functions**:
```javascript
// Check if user is at bottom (within 50px threshold)
function isScrolledToBottom()

// Handle scroll events to detect user position
function handleScroll()

// Smart scroll - only scrolls if at bottom
function scrollToBottom()

// Toggle pause and reset scroll state
function togglePause()

// Enable/disable debug logging
async function handleToggleDebug()
```

#### API Integration (`lib/api.js`)
```javascript
// Fetch historical logs with filters
export async function fetchDebugLogs(filters = {})

// Stream real-time logs via SSE
export function streamDebugLogs(onMessage, filters = {})

// Toggle debug mode
export async function toggleDebugMode(enabled)

// Clear logs from database
export async function clearDebugLogs(filters = {})

// Send frontend log to backend
export async function logToBackend(level, message, component, sessionId)
```

## Usage

### Accessing the Debug Console

1. Navigate to **Settings** → **Health** → **Debug Console**
2. Click the blue **"Enable Debug Logging"** button
3. Logs will begin streaming in real-time

### Filtering Logs

**By Level**:
- Check/uncheck: DEBUG, INFO, WARNING, ERROR
- Multiple levels can be selected simultaneously

**By Source**:
- All: Show both backend and frontend logs
- Backend: Python/Flask application logs
- Frontend: Svelte component logs

**By Component**:
- Dropdown shows all unique components found in logs
- Examples: AUTH, ROUTER, MEMORY, CONTEXT

**By Search Term**:
- Full-text search across log messages
- Case-insensitive
- Updates results in real-time

### Controlling Log Display

**Auto-Scroll Behavior**:
- When scrolled to bottom (within 50px): Auto-scrolls new logs
- When scrolled up: Stops auto-scrolling (allows history review)
- Scroll back to bottom: Resumes auto-scrolling

**Pause Button**:
- Explicitly pause/resume log streaming
- Shows "● PAUSED" indicator when paused
- Clicking Resume resets scroll state

**Export Logs**:
```
2026-01-02 21:45:32 INFO     [AUTH] User logged in successfully
2026-01-02 21:45:33 DEBUG    [ROUTER] Routing request to anthropic
2026-01-02 21:45:34 WARNING  [MEMORY] Cache miss for session abc123
2026-01-02 21:45:35 ERROR    [M365] Token refresh failed
```

### Clearing Logs

1. Click the red **"Clear"** button
2. Confirm the action
3. All logs are deleted from the database
4. Counter resets to 0

### Disabling Debug Mode

1. Click the red **"Disable Debug Logging"** button
2. Log streaming stops
3. DatabaseLogHandler stops capturing new logs
4. Existing logs remain in database

## Configuration

### Backend Settings

**Preference Key**: `debug_enabled` (stored in `preferences` table)

```python
# Enable debug mode
memory.remember("local", "debug_enabled", "true")

# Disable debug mode
memory.remember("local", "debug_enabled", "false")

# Check status
prefs = memory.get_all("local")
enabled = str(prefs.get("debug_enabled", "false")).lower() == "true"
```

**Handler Configuration** (`app.py`):
```python
from core.logging_handler import DatabaseLogHandler

# Initialize handler (outside if __name__ block for Gunicorn)
db_handler = DatabaseLogHandler(
    memory,
    batch_size=10,      # Flush after 10 logs
    flush_interval=5.0  # Or after 5 seconds
)
db_handler.setLevel(logging.DEBUG)

# Add to app logger
app.logger.addHandler(db_handler)

# Add to root logger (captures all modules)
logging.getLogger().addHandler(db_handler)
```

### Frontend Settings

**Environment Variables**:
```bash
# API base URL (defaults to http://localhost:1066)
VITE_API_BASE=http://localhost:1066
```

**Component Configuration**:
- Console height: 600px (fixed)
- Auto-scroll threshold: 50px from bottom
- Default pagination: 100 logs per request
- SSE reconnection: Automatic via EventSource

## Development

### Adding Custom Logs

**Backend (Python)**:
```python
import logging

logger = logging.getLogger("my_module")

logger.debug("Detailed debugging information")
logger.info("General information message")
logger.warning("Warning about potential issue")
logger.error("Error occurred", exc_info=True)
```

**Frontend (JavaScript)**:
```javascript
import { logToBackend } from '../../lib/api.js';

// Log from frontend component
await logToBackend(
    "ERROR",                    // level
    "API call failed",          // message
    "UserComponent",            // component
    sessionId                   // session ID
);
```

### Testing

The Debug Console includes comprehensive test coverage:

**Route Tests** (`tests/routes/test_debug_routes.py`):
- 15 tests covering all API endpoints
- Authentication and authorization
- Filtering and pagination
- Frontend log ingestion

**Handler Tests** (`tests/core/test_logging_handler.py`):
- 11 tests covering DatabaseLogHandler
- Batch processing and time-based flushing
- Preference caching
- Log level handling

**Run Tests**:
```bash
# Run all debug console tests
pytest tests/routes/test_debug_routes.py tests/core/test_logging_handler.py -v

# Run with coverage
pytest tests/routes/test_debug_routes.py tests/core/test_logging_handler.py --cov=routes.debug_routes --cov=core.logging_handler
```

## Performance Considerations

### Batch Processing
- Logs are batched (10 logs or 5 seconds) before database write
- Reduces I/O operations and improves performance
- Background thread handles flushing

### Preference Caching
- `debug_enabled` preference cached for 30 seconds
- Reduces database queries on every log call
- Cache automatically expires and refreshes

### Database Indexes
- Indexes on `timestamp`, `level`, `source`, `component`
- Enables fast filtering and searching
- Optimized for time-range queries

### SSE Streaming
- Efficient one-way communication (server → client)
- Lower overhead than WebSockets
- Built-in reconnection handling

## Security

### Admin-Only Access
All debug endpoints (except `/status`) require:
1. Valid authentication token
2. Admin user privileges (`is_admin=true`)

Non-admin users receive `403 Forbidden`:
```json
{
  "error": "Forbidden - admin access required"
}
```

### Disabled by Default
- Debug logging is **OFF** by default in production
- Must be explicitly enabled via UI or API
- No logs captured when disabled (zero overhead)

### PII Considerations
- Logs may contain sensitive information
- Admin-only access provides security layer
- Consider log retention policies
- Review logs before sharing/exporting

### Production Deployment
- CloudWatch logs remain clean when debug mode is disabled
- Enable debug mode only when needed
- Clear logs after troubleshooting
- Monitor database size growth

## Troubleshooting

### Logs Not Appearing

**Check debug mode is enabled**:
```bash
curl http://localhost:1066/api/debug/status
# Should return: {"enabled": true, "log_count": ...}
```

**Verify handler is registered** (`app.py`):
```python
# Handler must be initialized OUTSIDE if __name__ == "__main__"
# This ensures it works with Gunicorn workers
```

**Check database table exists**:
```sql
SELECT name FROM sqlite_master WHERE type='table' AND name='debug_logs';
```

### SSE Connection Fails

**Check authentication**:
- Token must be valid and not expired
- User must have `is_admin=true`

**Network issues**:
- Ensure SSE endpoint is accessible: `/api/debug/logs/stream`
- Check firewall rules allow long-lived connections
- Verify CORS settings if frontend on different domain

### High Memory Usage

**Reduce batch size**:
```python
db_handler = DatabaseLogHandler(memory, batch_size=5)
```

**Increase flush interval**:
```python
db_handler = DatabaseLogHandler(memory, flush_interval=10.0)
```

**Clear old logs regularly**:
```bash
# Via API
curl -X DELETE http://localhost:1066/api/debug/logs \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Slow Performance

**Add indexes** (already included in migration 019):
```sql
CREATE INDEX IF NOT EXISTS idx_debug_logs_timestamp ON debug_logs(timestamp);
```

**Limit query scope**:
- Use date range filters
- Filter by specific log levels
- Increase pagination limit

**Database maintenance**:
```sql
-- Vacuum database to reclaim space
VACUUM;

-- Analyze tables for query optimization
ANALYZE debug_logs;
```

## Migration

The Debug Console feature was added in **Migration 019**.

**Migration File**: `backend/migrations/019_create_debug_logs.py`

To run the migration:
```bash
cd backend
python migrations/run_migrations.py
```

Verification:
```sql
-- Check table exists
SELECT sql FROM sqlite_master WHERE name='debug_logs';

-- Check indexes
SELECT name FROM sqlite_master WHERE type='index' AND tbl_name='debug_logs';
```

## Related Documentation

- [Testing Guide](Testing-Guide.md) - Full testing documentation
- [Architecture](Architecture.md) - System architecture overview
- [API Reference](API-Reference.md) - Complete API documentation
- [Authentication](Authentication.md) - Auth system details
- [Database Backups](Database-Backups.md) - Database management

## Implementation Details

**Issue**: #214 - Debug Console for Real-Time and Historical Logs

**Pull Request**: Features full stack implementation with:
- Backend logging handler and API routes
- Frontend Svelte component with SSE
- Database migration and schema
- Comprehensive test suite
- Documentation

**Commits**:
1. Add Debug Console feature for real-time log viewing
2. Fix database path extraction from SQLAlchemy engine URL
3. Fix @require_auth decorator to handle callable memory parameter
4. Improve Debug Console auto-scroll behavior
5. Update Debug Console toggle button colors
6. Fix all CSS variable names in Debug Console
7. Add comprehensive tests for Debug Console feature
