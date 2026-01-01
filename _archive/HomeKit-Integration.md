# HomeKit Integration

THEO's HomeKit integration enables voice-triggered commands via Siri on HomePods, providing hands-free access to your personal AI assistant.

## Overview

The HomeKit integration exposes THEO as a HomeKit accessory, allowing you to invoke THEO through Siri on your HomePod using natural language commands like:

- *"Hey Siri, ask THEO what's the weather?"*
- *"Hey Siri, tell THEO to check my calendar"*
- *"Hey Siri, ask THEO to summarize my emails"*

### Key Features

- ✅ **Voice-first interaction**: Hands-free THEO access via Siri
- ✅ **Secure pairing**: Each user gets their own HomeKit pairing
- ✅ **Context retention**: Maintains conversation history across commands
- ✅ **Personal mode only**: Privacy-focused, personal data only
- ✅ **Rate limiting**: Protects against excessive usage (60 requests/hour)
- ✅ **Multi-user support**: Each pairing maps to a THEO user account

### Limitations

- **Command-based only**: No multi-turn conversations within single Siri interaction
- **Voice output only**: Cannot display visual content
- **Response length**: Limited to ~200 characters for optimal voice delivery
- **Personal mode**: Work mode is not accessible via HomeKit

## Architecture

### Components

```
┌─────────────┐
│   HomePod   │ "Hey Siri, ask THEO..."
└──────┬──────┘
       │ HomeKit Accessory Protocol (HAP)
       │ Port 51826
┌──────▼──────────────────────┐
│  HAP-python Server          │
│  (homekit/server.py)        │
└──────┬──────────────────────┘
       │
┌──────▼──────────────────────┐
│  THEO Accessory             │
│  Custom Text I/O            │
│  (homekit/accessory.py)     │
└──────┬──────────────────────┘
       │
┌──────▼──────────────────────┐
│  Message Adapter            │
│  Voice optimization         │
│  (homekit/message_adapter)  │
└──────┬──────────────────────┘
       │
┌──────▼──────────────────────┐
│  THEO Chat Pipeline         │
│  (existing infrastructure)  │
└─────────────────────────────┘
```

### Data Flow

1. **User speaks** to HomePod: *"Hey Siri, ask THEO what's on my calendar?"*
2. **Siri processes** wake word and routes to THEO HomeKit accessory
3. **HomeKit accessory** receives command via custom text input characteristic
4. **Security layer** validates command, checks rate limits, sanitizes input
5. **Message adapter** routes to THEO chat pipeline with voice-optimized system prompt
6. **THEO processes** command using LLM providers, memory, calendar integration
7. **Response summarizer** ensures response is concise for voice delivery
8. **HomeKit accessory** sends response via text output characteristic
9. **Siri speaks** response to user

## Installation

### 1. Install HAP-python

```bash
cd backend
pip install 'HAP-python[QRCode]>=5.0.0'
```

### 2. Database Migration

Run the HomeKit pairing table migration:

```bash
cd backend
python3 migrations/run_migrations.py
```

Or run the specific migration:

```bash
cd backend
python3 migrations/009_add_homekit_pairings.py
```

### 3. Configure (Optional)

HomeKit integration is always available. Optionally configure via environment variables:

```bash
# Auto-start HomeKit server on backend startup (optional, default: false)
export HOMEKIT_AUTOSTART=true

# Custom port (optional, default: 51826)
export HOMEKIT_PORT=51826

# Custom state file location (optional, default: data/homekit_state.json)
export HOMEKIT_STATE_FILE=data/homekit_state.json
```

Or in `.env` file:

```
HOMEKIT_AUTOSTART=true
HOMEKIT_PORT=51826
HOMEKIT_STATE_FILE=data/homekit_state.json
```

**Note:** If `HOMEKIT_AUTOSTART` is not set, you can start/stop the HomeKit server manually from the Settings → Integrations page.

### 4. Start THEO

```bash
cd backend
python app.py
```

Look for the pairing code in logs:

```
============================================================
THEO HomeKit Server Starting
============================================================
HomeKit Pairing Code: 123-45-678
Port: 51826
============================================================
```

### 5. Pair with Home App

1. Open **Home** app on iOS device
2. Tap **+** → **Add Accessory**
3. Choose **More options...**
4. Select **THEO** from the list
5. Enter pairing code from logs
6. Choose a room for THEO
7. Complete setup

### 6. Link Pairing to Account

After pairing, manage your HomeKit integration:

1. Open THEO web UI
2. Go to **Settings** → **Accounts** → **Integrations**
3. Scroll down to **HomeKit Integration** section
4. View your active pairings and server status
5. Create additional pairings or manage existing ones

## Usage

### Command Patterns

HomeKit commands use two Siri patterns:

- **Ask pattern**: *"Hey Siri, ask THEO {command}"*
- **Tell pattern**: *"Hey Siri, tell THEO {command}"*

### Example Commands

**General queries:**
```
"Hey Siri, ask THEO what's the weather today?"
"Hey Siri, ask THEO what time is it in Tokyo?"
"Hey Siri, tell THEO to tell me a joke"
```

**Calendar (requires M365):**
```
"Hey Siri, ask THEO what's on my calendar tomorrow?"
"Hey Siri, ask THEO when is my next meeting?"
"Hey Siri, tell THEO to add lunch at noon"
```

**Email (requires M365):**
```
"Hey Siri, ask THEO to check my recent emails"
"Hey Siri, ask THEO who sent me emails today?"
```

**Memory:**
```
"Hey Siri, tell THEO my favorite color is blue"
"Hey Siri, ask THEO what's my favorite color?"
```

**Context-aware:**
```
"Hey Siri, ask THEO what's the capital of France?"
(Wait 30 seconds)
"Hey Siri, ask THEO what's the population?"
→ THEO remembers you're asking about Paris
```

## Security

### Pairing Security

- **Unique pairing codes**: Each pairing gets a unique 8-digit code
- **User isolation**: Pairings are linked to specific THEO user accounts
- **Active/inactive states**: Pairings can be deactivated without deletion
- **Audit logging**: All pairing events are logged

### Rate Limiting

- **60 requests per hour** per pairing
- **Hourly reset**: Counter resets after 1 hour of inactivity
- **User-friendly errors**: Clear messages when limit exceeded
- **Manual reset**: Admins can reset via API if needed

### Command Validation

- **Length limits**: 1-256 characters (HomeKit Accessory Protocol limit)
- **Pattern detection**: Blocks XSS, JavaScript injection attempts
- **Sanitization**: Removes null bytes, excessive whitespace
- **Logging**: Suspicious patterns logged for review

### Network Security

- **Local network only**: HAP server binds to local network
- **Port restrictions**: Default port 51826 (configurable)
- **No public exposure**: Never expose HomeKit port to internet
- **Firewall recommended**: Restrict port 51826 to local subnet

## API Reference

### HomeKit Endpoints

#### Get Status

```http
GET /api/homekit/status
Authorization: Bearer {token}
```

**Response:**
```json
{
  "running": true,
  "port": 51826,
  "pincode": "123-45-678",
  "user_id": "1"
}
```

#### List Pairings

```http
GET /api/homekit/pairings
Authorization: Bearer {token}
```

**Response:**
```json
{
  "pairings": [
    {
      "pairing_id": "abc-123-def",
      "user_id": 1,
      "device_name": "HomePod Mini",
      "is_active": true,
      "last_used_at": "2025-12-31T10:00:00Z",
      "request_count": 15,
      "created_at": "2025-12-31T08:00:00Z"
    }
  ]
}
```

#### Create Pairing

```http
POST /api/homekit/pairings
Authorization: Bearer {token}
Content-Type: application/json

{
  "device_name": "HomePod Mini"
}
```

**Response:**
```json
{
  "pairing_id": "new-pairing-id",
  "pairing_code": "987-65-432",
  "user_id": 1,
  "device_name": "HomePod Mini",
  "is_active": true
}
```

#### Deactivate Pairing

```http
POST /api/homekit/pairings/{pairing_id}/deactivate
Authorization: Bearer {token}
```

**Response:**
```json
{
  "message": "Pairing deactivated"
}
```

#### Delete Pairing

```http
DELETE /api/homekit/pairings/{pairing_id}
Authorization: Bearer {token}
```

#### Reset Rate Limit

```http
POST /api/homekit/reset-rate-limit
Authorization: Bearer {token}
```

**Response:**
```json
{
  "message": "Rate limits reset",
  "pairings_updated": 2
}
```

## Troubleshooting

See the full [HomeKit Setup Guide](../docs/HOMEKIT_SETUP.md) for detailed troubleshooting steps.

### Common Issues

**THEO not appearing in Home app:**
- Verify `HOMEKIT_ENABLED=true`
- Check firewall allows port 51826
- Ensure same network
- Restart THEO backend

**"Unable to Add Accessory":**
- Verify pairing code is correct
- Delete `data/homekit_state.json` and restart
- Try pairing again

**"I can't reach THEO":**
- Check pairing is linked to user account
- Verify THEO backend is running
- Review error logs

**Rate limit errors:**
- Wait 1 hour for automatic reset
- Or manually reset via API

## Testing

### Hardware Testing

See [HomeKit Hardware Testing Guide](../docs/HOMEKIT_TESTING.md) for comprehensive testing procedures including:

- 10 test scenarios
- Performance benchmarks
- Multi-device testing (HomePod Mini, HomePod 2nd gen)
- Security validation

### Automated Tests

Run HomeKit unit and integration tests:

```bash
cd backend
pytest tests/homekit/
```

**Test coverage:**
- Accessory initialization and command handling
- Security validation and rate limiting
- Response summarization
- Message adapter integration
- End-to-end flow

## Performance

### Response Time Targets

| Command Type | Target | Maximum |
|-------------|--------|---------|
| Simple query | < 1s | 3s |
| Calendar lookup | < 2s | 5s |
| LLM response | < 3s | 10s |

### Optimization Tips

1. **Use specific questions** for faster responses
2. **Pre-configure providers** for optimal routing
3. **Monitor LLM API latency** as primary bottleneck
4. **Use faster models** (e.g., GPT-4o-mini) for voice

## Related Documentation

- [Voice Features](./Voice-Features.md) - TTS/STT capabilities
- [Architecture](./Architecture.md) - Overall system design
- [Security Best Practices](./Security-Best-Practices.md) - Security guidelines
- [Multi-Model Routing](./Multi-Model-Routing.md) - LLM provider routing
- [Memory System](./Memory-System.md) - Context and memory management

## Contributing

To contribute to HomeKit integration:

1. Review the [Contributing Guide](./Contributing.md)
2. Test with actual HomeKit hardware
3. Follow security best practices
4. Include automated tests
5. Update documentation

## Support

For issues or questions:

- 📖 [Setup Guide](../docs/HOMEKIT_SETUP.md)
- 🧪 [Testing Guide](../docs/HOMEKIT_TESTING.md)
- 🐛 [GitHub Issues](https://github.com/dannxevans/theo/issues)
- 📧 Contact: danny.evans@redwhitesky.uk

---

**Version:** 1.0.0
**Last Updated:** December 31, 2025
**Status:** ✅ Production Ready
