# Proactive Notifications

THEO's proactive notification system monitors your calendar and email in the background, surfacing important information without requiring explicit requests.

## Overview

The proactive notification system runs scheduled background jobs that:
- **Calendar Awareness**: Monitors upcoming calendar events and sends timely reminders
- **Email Awareness**: Scans incoming emails and notifies you of important messages
- **Email Digests**: Batches non-urgent emails into periodic summaries
- **Rate Limiting**: Prevents notification overload with configurable limits
- **Quiet Hours**: Respects do-not-disturb periods

## Features

### Calendar Notifications

THEO monitors your Microsoft 365 calendar and proactively notifies you about upcoming events.

**Key Features**:
- Configurable lead time (default: 15 minutes before events)
- Deduplication to prevent repeated notifications for the same event
- Skips all-day events and already-started events
- High priority - bypasses rate limits to ensure important reminders get through

**How It Works**:
1. Background job checks calendar every 15 minutes (configurable)
2. Finds events starting within the lead time window
3. Checks deduplication table to avoid repeat notifications
4. Sends notification via proactive messages endpoint
5. Records notification in tracking table

**Example Notification**:
```
📅 Upcoming Event: Team Standup
Starts in 15 minutes (10:00 AM)
Location: Conference Room A
```

### Email Notifications

THEO monitors your Microsoft 365 inbox for important emails and notifies you immediately.

**Classification Logic**:
- **Important**: Emails from people you frequently communicate with, emails marked as important by sender, emails with urgent keywords
- **Digest-worthy**: Regular emails that aren't time-sensitive

**Key Features**:
- Immediate notifications for important emails
- Batched digests for routine emails (default: hourly)
- Deduplication to avoid processing the same email twice
- Medium priority - respects rate limits but takes precedence over digests

**Example Important Email Notification**:
```
📧 Important Email from Sarah Johnson
Subject: Q4 Budget Approval Needed
Received: 2 minutes ago

Sarah has sent an email requiring your attention...
```

**Example Email Digest**:
```
📬 Email Digest (Last Hour)
You received 5 new emails:

1. Newsletter: Tech Weekly Update
2. John Smith: Project status update
3. Marketing Team: Campaign results
4. ...
```

### Rate Limiting

Prevents notification overload while ensuring critical messages get through.

**Priority Levels**:
1. **Calendar Messages (Priority 3)**: Always allowed, bypass rate limits
2. **Important Emails (Priority 2)**: Respect some limits but prioritized
3. **Email Digests (Priority 1)**: Fully respect rate limits

**Configuration**:
- `max_messages_per_hour`: Maximum notifications per hour (default: 10)
- Rate limits reset every hour
- Per-user tracking

**Example Behavior**:
- If you've received 10 digest messages in an hour, digests will be suppressed
- Calendar reminders will still come through (high priority bypass)
- Important emails may still get through depending on settings

### Quiet Hours

Configure do-not-disturb periods when notifications are suppressed.

**Features**:
- Enable/disable quiet hours
- Set start and end times (e.g., 22:00 - 07:00)
- Supports cross-midnight periods
- UTC-based timing
- All notifications suppressed during quiet hours (including high-priority)

**Configuration Example**:
```sql
UPDATE proactive_settings
SET quiet_hours_enabled = 1,
    quiet_hours_start = '22:00:00',
    quiet_hours_end = '07:00:00'
WHERE user_id = 1;
```

## Configuration

All proactive notification settings are stored in the `proactive_settings` table:

### Settings Reference

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `calendar_enabled` | Boolean | 1 | Enable/disable calendar notifications |
| `email_enabled` | Boolean | 1 | Enable/disable email notifications |
| `calendar_lead_time_minutes` | Integer | 15 | Minutes before event to send reminder |
| `calendar_check_frequency_minutes` | Integer | 15 | How often to check calendar |
| `email_check_frequency_minutes` | Integer | 15 | How often to check email |
| `email_digest_frequency_minutes` | Integer | 60 | How often to send email digests |
| `max_messages_per_hour` | Integer | 10 | Rate limit for notifications |
| `quiet_hours_enabled` | Boolean | 0 | Enable/disable quiet hours |
| `quiet_hours_start` | Time | NULL | Quiet hours start time (UTC) |
| `quiet_hours_end` | Time | NULL | Quiet hours end time (UTC) |
| `frontend_poll_interval_minutes` | Integer | 5 | How often frontend checks for new messages |

### Example: Disable Calendar Notifications

```sql
UPDATE proactive_settings
SET calendar_enabled = 0
WHERE user_id = 1;
```

### Example: Increase Rate Limit

```sql
UPDATE proactive_settings
SET max_messages_per_hour = 20
WHERE user_id = 1;
```

### Example: Enable Quiet Hours (10 PM - 7 AM)

```sql
UPDATE proactive_settings
SET quiet_hours_enabled = 1,
    quiet_hours_start = '22:00:00',
    quiet_hours_end = '07:00:00'
WHERE user_id = 1;
```

## Architecture

### User ID Migration

As of Migration 018, all `user_id` fields in proactive notification tables have been migrated from `TEXT` to `INTEGER` type. The default user ID is now `1` (representing the local user) instead of the string `'local'`. All database queries and code examples in this documentation reflect this change. If you have custom scripts or tools accessing these tables directly, update any string comparisons (`user_id = 'local'`) to integer comparisons (`user_id = 1`).

### Background Jobs

The proactive notification system uses APScheduler to run background jobs:

**Scheduler Configuration** (`backend/core/proactive/scheduler.py`):
- `check_calendar_events`: Runs every 15 minutes (configurable per user)
- `check_important_emails`: Runs every 15 minutes (configurable per user)
- `send_email_digests`: Runs every 60 minutes (configurable per user)

**Job Flow**:
1. Scheduler triggers job at configured interval
2. Job queries `proactive_settings` to get enabled users
3. For each enabled user:
   - Fetch data from M365 API
   - Apply business logic (classification, filtering, etc.)
   - Check rate limits and quiet hours
   - Send notification if allowed
   - Record in tracking tables

### Database Schema

**proactive_settings** - User configuration
```sql
CREATE TABLE proactive_settings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL UNIQUE DEFAULT 1,
    calendar_enabled BOOLEAN DEFAULT 1,
    email_enabled BOOLEAN DEFAULT 1,
    calendar_lead_time_minutes INTEGER DEFAULT 15,
    calendar_check_frequency_minutes INTEGER DEFAULT 15,
    email_check_frequency_minutes INTEGER DEFAULT 15,
    email_digest_frequency_minutes INTEGER DEFAULT 60,
    max_messages_per_hour INTEGER DEFAULT 10,
    quiet_hours_enabled BOOLEAN DEFAULT 0,
    quiet_hours_start TIME,
    quiet_hours_end TIME,
    frontend_poll_interval_minutes INTEGER DEFAULT 5,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

**proactive_calendar_notifications** - Calendar event deduplication
```sql
CREATE TABLE proactive_calendar_notifications (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL DEFAULT 1,
    event_id TEXT NOT NULL,
    event_start TIMESTAMP NOT NULL,
    event_title TEXT,
    notified_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notification_content TEXT,
    UNIQUE(user_id, event_id, event_start)
)
```

**proactive_email_tracking** - Email processing tracking
```sql
CREATE TABLE proactive_email_tracking (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL DEFAULT 1,
    email_id TEXT NOT NULL,
    received_at TIMESTAMP NOT NULL,
    is_important BOOLEAN DEFAULT 0,
    notified_at TIMESTAMP,
    digest_included_at TIMESTAMP,
    classification_method TEXT,
    UNIQUE(user_id, email_id)
)
```

**proactive_email_digests** - Digest batch tracking
```sql
CREATE TABLE proactive_email_digests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL DEFAULT 1,
    digest_sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    email_count INTEGER,
    summary_content TEXT
)
```

**proactive_rate_limit_tracking** - Rate limit enforcement
```sql
CREATE TABLE proactive_rate_limit_tracking (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL DEFAULT 1,
    hour_window TIMESTAMP NOT NULL,
    message_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, hour_window)
)
```

**proactive_errors** - Error logging
```sql
CREATE TABLE proactive_errors (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL DEFAULT 1,
    error_type TEXT NOT NULL,
    error_message TEXT,
    error_details TEXT,
    occurred_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resolved BOOLEAN DEFAULT 0
)
```

### API Endpoints

**GET /api/proactive/messages** - Fetch pending proactive messages
```python
Response:
{
    "messages": [
        {
            "id": 123,
            "type": "calendar",  # or "email_important", "email_digest"
            "priority": 3,        # 3=calendar, 2=important, 1=digest
            "content": "📅 Upcoming Event: Team Standup...",
            "created_at": "2026-01-02T09:45:00Z",
            "read": false
        }
    ]
}
```

**POST /api/proactive/messages/:id/mark-read** - Mark message as read
```python
Request: {} (empty body)
Response: {"success": true}
```

### Service Modules

**calendar_service.py** - Calendar monitoring logic
- `check_calendar_events()`: Main job function
- `_get_users_for_calendar_check()`: Query enabled users
- `_get_upcoming_events()`: Fetch M365 calendar events
- `_should_notify()`: Check if event qualifies for notification
- `_send_calendar_notification()`: Create and send notification

**email_service.py** - Email monitoring logic
- `check_important_emails()`: Scan for important emails
- `send_email_digests()`: Batch non-urgent emails
- `_classify_email()`: Determine if email is important
- `_get_users_for_email_check()`: Query enabled users

**notification_limiter.py** - Rate limiting logic
- `can_send_notification()`: Check if notification is allowed
- `record_notification_sent()`: Track sent notifications
- Priority-based bypass for calendar messages

**quiet_hours.py** - Quiet hours logic
- `is_quiet_hours_active()`: Check if current time is in quiet period
- Supports cross-midnight periods (e.g., 22:00-07:00)

## Setup Requirements

### Prerequisites

1. **Microsoft 365 Integration**: Proactive notifications require M365 calendar and email access
   - See [[Microsoft 365 Integration]] for setup instructions
   - Required scopes: `Calendars.Read`, `Mail.Read`

2. **APScheduler**: Background job scheduler (included in dependencies)
   ```bash
   pip install apscheduler
   ```

3. **Database Migrations**: Run migrations 014 and 015
   ```bash
   python3 backend/migrations/run_migrations.py
   ```

### Initial Configuration

1. **Configure Settings** (optional - defaults work well):
   ```sql
   UPDATE proactive_settings
   SET calendar_lead_time_minutes = 30,  -- Notify 30 min before
       max_messages_per_hour = 15        -- Allow 15 messages/hour
   WHERE user_id = 1;
   ```

2. **Enable Quiet Hours** (optional):
   ```sql
   UPDATE proactive_settings
   SET quiet_hours_enabled = 1,
       quiet_hours_start = '22:00:00',
       quiet_hours_end = '07:00:00'
   WHERE user_id = 1;
   ```

3. **Start Background Scheduler**: The scheduler starts automatically when the Flask app starts
   - Verify in logs: `[PROACTIVE] APScheduler started`

### Verification

1. **Check Scheduler Status**:
   ```bash
   # Look for scheduler logs
   grep "PROACTIVE" backend.log
   ```

2. **Test Calendar Notification**:
   - Create a calendar event 20 minutes from now
   - Wait for next check cycle (up to 15 minutes)
   - Check proactive messages endpoint: `GET /api/proactive/messages`

3. **Test Email Notification**:
   - Send yourself an important email
   - Wait for next check cycle (up to 15 minutes)
   - Check proactive messages endpoint

## Testing

### Integration Tests

The proactive notification system has comprehensive integration tests:

```bash
# Run all proactive notification tests
python3 -m pytest backend/tests/integration/test_proactive_*.py -v

# Run specific test files
python3 -m pytest backend/tests/integration/test_proactive_calendar_flow.py -v
python3 -m pytest backend/tests/integration/test_proactive_email_flow.py -v
python3 -m pytest backend/tests/integration/test_proactive_rate_limiting.py -v
```

**Test Coverage**:
- ✅ Calendar configuration (enable/disable)
- ✅ Email configuration (enable/disable)
- ✅ Rate limiting (priority-based enforcement)
- ✅ Quiet hours (cross-midnight support)
- ✅ Settings changes (immediate effect)
- ✅ Per-user isolation

**Test Results**: 15/15 passing (100%)

## Troubleshooting

### No Notifications Appearing

1. **Check if feature is enabled**:
   ```sql
   SELECT * FROM proactive_settings WHERE user_id = 1;
   ```
   - Verify `calendar_enabled = 1` and/or `email_enabled = 1`

2. **Check scheduler is running**:
   ```bash
   grep "APScheduler" backend.log
   ```
   - Should see: `[PROACTIVE] APScheduler started`

3. **Check for errors**:
   ```sql
   SELECT * FROM proactive_errors ORDER BY occurred_at DESC LIMIT 10;
   ```

4. **Check rate limits**:
   ```sql
   SELECT * FROM proactive_rate_limit_tracking
   WHERE user_id = 1
   ORDER BY hour_window DESC
   LIMIT 5;
   ```
   - If `message_count >= max_messages_per_hour`, you're being rate limited

5. **Check quiet hours**:
   ```sql
   SELECT quiet_hours_enabled, quiet_hours_start, quiet_hours_end
   FROM proactive_settings
   WHERE user_id = 1;
   ```
   - Verify current time (UTC) is not in quiet hours period

### Calendar Notifications Not Working

1. **Verify M365 calendar access**:
   ```bash
   # Test calendar API directly
   curl -H "Authorization: Bearer <token>" \
     "https://graph.microsoft.com/v1.0/me/calendar/events"
   ```

2. **Check event timing**:
   - Events must be within lead time window (default: 15 minutes)
   - Events must not have already started
   - All-day events are skipped

3. **Check deduplication table**:
   ```sql
   SELECT * FROM proactive_calendar_notifications
   WHERE user_id = 1
   ORDER BY notified_at DESC
   LIMIT 10;
   ```
   - If event already notified, it won't notify again

### Email Notifications Not Working

1. **Verify M365 email access**:
   ```bash
   # Test mail API directly
   curl -H "Authorization: Bearer <token>" \
     "https://graph.microsoft.com/v1.0/me/messages"
   ```

2. **Check email classification**:
   - Only "important" emails trigger immediate notifications
   - Other emails batched into digests
   - Check `proactive_email_tracking` table for classification results

3. **Check tracking table**:
   ```sql
   SELECT * FROM proactive_email_tracking
   WHERE user_id = 1
   ORDER BY received_at DESC
   LIMIT 10;
   ```

### Rate Limit Debugging

**View current hour's message count**:
```sql
SELECT
    hour_window,
    message_count,
    (SELECT max_messages_per_hour FROM proactive_settings WHERE user_id = 1) as limit
FROM proactive_rate_limit_tracking
WHERE user_id = 1
  AND hour_window = datetime('now', 'start of hour')
LIMIT 1;
```

**Reset rate limits** (use cautiously):
```sql
DELETE FROM proactive_rate_limit_tracking WHERE user_id = 1;
```

## Best Practices

### Recommended Settings

**For Light Usage** (few meetings, low email volume):
```sql
UPDATE proactive_settings SET
    calendar_lead_time_minutes = 15,
    max_messages_per_hour = 5,
    email_digest_frequency_minutes = 120  -- Every 2 hours
WHERE user_id = 1;
```

**For Heavy Usage** (many meetings, high email volume):
```sql
UPDATE proactive_settings SET
    calendar_lead_time_minutes = 30,
    max_messages_per_hour = 20,
    email_digest_frequency_minutes = 60   -- Every hour
WHERE user_id = 1;
```

**For Focus Mode** (minimize interruptions):
```sql
UPDATE proactive_settings SET
    max_messages_per_hour = 3,
    email_digest_frequency_minutes = 240,  -- Every 4 hours
    quiet_hours_enabled = 1,
    quiet_hours_start = '18:00:00',        -- Extended quiet hours
    quiet_hours_end = '09:00:00'
WHERE user_id = 1;
```

### Performance Considerations

1. **Check Frequency**: Don't set check intervals below 5 minutes to avoid M365 API rate limits
2. **Lead Time**: Longer lead times (30+ minutes) reduce duplicate notifications for recurring events
3. **Digest Frequency**: Hourly digests balance timeliness with notification overload

### Privacy & Security

- All notifications stored in local database only
- No third-party services involved
- M365 tokens stored securely (see [[Microsoft 365 Integration]])
- Notifications respect M365 permissions (only see what you have access to)
- Rate limiting prevents accidental notification storms

## Future Enhancements

Planned features for future releases:

- [ ] Frontend settings UI for proactive notifications
- [ ] Custom notification templates
- [ ] Smart scheduling (learn optimal notification times)
- [ ] Notification grouping (batch related events)
- [ ] Mobile push notification support
- [ ] Slack/Teams integration for notifications
- [ ] Advanced email classification (ML-based importance scoring)
- [ ] Calendar event context enrichment (weather, traffic, preparation time)

## Related Documentation

- [[Microsoft 365 Integration]] - M365 setup and OAuth configuration
- [[Context Aware Planning]] - Calendar event enrichment with weather/traffic
- [[API Reference]] - Complete API documentation including proactive endpoints
- [[Architecture]] - Overall system architecture
- [[Database Backups]] - Backing up proactive notification data

---

**Last Updated**: January 2, 2026
