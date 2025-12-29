# Troubleshooting

Common issues and solutions for THEO.

---

## 🚨 Common Issues

### Backend Won't Start

**Symptom**: `python app.py` fails

**Solutions:**

1. **Check Python version:**
```bash
python3 --version  # Should be 3.9+
```

2. **Verify dependencies:**
```bash
pip install -r requirements.txt
```

3. **Check port 1066:**
```bash
lsof -i :1066  # Kill process if occupied
```

4. **Check database:**
```bash
ls backend/theo.db  # Should exist
```

5. **Review logs:**
```bash
python app.py  # Look for error messages
```

---

### Frontend Won't Start

**Symptom**: `npm run dev` fails

**Solutions:**

1. **Check Node version:**
```bash
node --version  # Should be 16+
```

2. **Clear and reinstall:**
```bash
rm -rf node_modules package-lock.json
npm install
```

3. **Check port 5174:**
```bash
lsof -i :5174  # Kill process if occupied
```

4. **Try clean build:**
```bash
npm run build
npm run preview
```

---

### Can't Login

**Symptom**: Login fails with correct credentials

**Solutions:**

1. **Reset password:**
```bash
cd backend
python reset_password.py
```

2. **Check database:**
```bash
sqlite3 theo.db "SELECT * FROM users;"
```

3. **Verify session table:**
```bash
sqlite3 theo.db "SELECT * FROM auth_sessions;"
```

4. **Check logs** for authentication errors

5. **Clear browser** cookies and localStorage

---

### Messages Not Sending

**Symptom**: Send button doesn't work

**Solutions:**

1. **Check API key** configured in Settings → AI Providers
2. **Verify provider** is enabled
3. **Check network** connection
4. **Review browser console** for errors
5. **Check backend logs** for API errors

---

### Provider Always Fails

**Symptom**: Circuit breaker constantly OPEN

**Solutions:**

1. **Test API key:**
   - OpenAI: https://platform.openai.com/playground
   - Anthropic: https://console.anthropic.com/

2. **Check API status:**
   - OpenAI: https://status.openai.com/
   - Anthropic: Check console

3. **Verify model name** is correct

4. **Check rate limits** on provider dashboard

5. **Review error logs** for specific errors

---

### Voice Features Not Working

**Symptom**: TTS or STT fails

**TTS Issues:**

1. **Check OpenAI** API key configured
2. **Verify browser** audio not muted
3. **Test API** with curl:
```bash
curl -X POST http://localhost:1066/api/voice/tts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"test","voice":"alloy"}' \
  --output test.mp3
```

4. **Check browser console** for errors

**STT Issues:**

1. **Grant microphone permissions** in browser
2. **Check microphone** is working (test in other apps)
3. **Verify OpenAI** API key
4. **Try different browser** (Chrome recommended)

---

### M365 Integration Fails

**Symptom**: OAuth or calendar/email actions fail

**OAuth Connection:**

1. **Verify Azure app** credentials correct
2. **Check redirect URI** exactly matches:
```
http://localhost:1066/api/m365/auth/callback
```

3. **Ensure required scopes** configured:
   - Calendars.ReadWrite
   - Mail.ReadWrite
   - User.Read

4. **Check app** not disabled in Azure

**Calendar/Email Actions:**

1. **Verify connection** status in Settings
2. **Check token** not expired (auto-refresh should work)
3. **Test in M365** web interface
4. **Review action logs** for error details

---

### Database Issues

**Symptom**: Data not saving or loading

**Solutions:**

1. **Check database file** exists and has write permissions:
```bash
ls -l backend/theo.db
chmod 644 backend/theo.db  # If needed
```

2. **Test database** connection:
```bash
sqlite3 backend/theo.db ".tables"
```

3. **Check for corruption:**
```bash
sqlite3 backend/theo.db "PRAGMA integrity_check;"
```

4. **Restore from backup** if S3 configured:
```bash
python restore_db.py
```

5. **Reset database** (WARNING: loses all data):
```bash
rm backend/theo.db
python app.py  # Recreates database
```

---

### Memory Management

**Symptom**: High memory usage or slowness

**Solutions:**

1. **Check conversation length:**
   - Long sessions consume more memory
   - Start new session periodically

2. **Clear old sessions:**
   - Delete unused sessions in sidebar

3. **Limit memories:**
   - Keep under 100 memories per user
   - Delete unused context memories

4. **Monitor browser memory:**
   - Close other tabs
   - Refresh page periodically

5. **Check backend process:**
```bash
ps aux | grep python  # Check memory usage
```

---

### Streaming Issues

**Symptom**: Responses don't stream or stop mid-stream

**Solutions:**

1. **Check browser** supports SSE (all modern browsers do)

2. **Verify network** stability

3. **Check provider** health (may be timing out)

4. **Review backend logs** for timeout errors

5. **Test with smaller** queries first

6. **Try different provider** to isolate issue

---

### Performance Issues

**Slow Responses:**

1. **Check provider** latency in Health Monitor
2. **Use faster model** (Haiku vs. Sonnet)
3. **Reduce system prompt** length
4. **Limit conversation history**
5. **Check network** latency

**Slow UI:**

1. **Check browser** performance tab
2. **Clear browser cache**
3. **Disable browser extensions**
4. **Try different browser**
5. **Limit open sessions**

---

## 🔍 Debugging Tools

### Backend Logs

**Enable debug mode:**

```python
# backend/config.py
DEBUG = True
```

**View logs:**
```bash
tail -f backend/app.log
```

### Frontend Console

**Open browser DevTools:**
- Chrome: `Cmd+Opt+J` (Mac) / `Ctrl+Shift+J` (Windows)
- Firefox: `Cmd+Opt+K` (Mac) / `Ctrl+Shift+K` (Windows)

**Check for:**
- JavaScript errors (red)
- Network failures (Network tab)
- Console warnings (yellow)

### Database Inspection

**SQLite CLI:**
```bash
sqlite3 backend/theo.db

# Useful queries:
.tables                          # List tables
SELECT * FROM users;             # View users
SELECT * FROM sessions LIMIT 10; # View sessions
SELECT * FROM providers;         # View providers
.exit
```

### API Testing

**Test endpoints with curl:**

```bash
# Login
curl -X POST http://localhost:1066/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'

# Get sessions
curl -X GET http://localhost:1066/api/sessions \
  -H "Authorization: Bearer YOUR_TOKEN"

# Test TTS
curl -X POST http://localhost:1066/api/voice/tts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"test"}' \
  --output test.mp3
```

---

## 🆘 Getting Help

### Self-Help

1. **Check this guide** first
2. **Review relevant** wiki pages
3. **Search existing** GitHub issues
4. **Enable debug mode** and review logs

### Reporting Issues

If problem persists:

1. **Gather information:**
   - THEO version
   - Operating system
   - Browser (if frontend issue)
   - Error messages from logs
   - Steps to reproduce

2. **Create GitHub issue:**
   - https://github.com/dannxevans/theo/issues
   - Include all gathered information
   - Add screenshots if helpful

3. **Provide context:**
   - What were you trying to do?
   - What did you expect?
   - What actually happened?

---

## 📖 Related Documentation

- [[Local Development]] - Development setup
- [[Docker Deployment]] - Container deployment
- [[Architecture]] - System architecture
- [[API Reference]] - API documentation

---

**Last Updated**: December 29, 2025
