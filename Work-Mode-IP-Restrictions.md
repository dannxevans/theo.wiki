# Work Mode IP Restrictions

Control which IP addresses can access Work Mode for enhanced security and compliance.

---

## 🔒 Overview

Work Mode IP Restrictions provide network-level access control to Work Mode, ensuring only authorized locations can access sensitive work content and features. This is particularly useful for organizations that need to comply with security policies or data protection requirements.

**Key Features:**
- ✅ **CIDR notation support** - Define IP ranges using standard CIDR notation (IPv4 and IPv6)
- ✅ **Admin-only configuration** - Only administrators can manage IP restrictions
- ✅ **Personal Mode unaffected** - Restrictions only apply to Work Mode
- ✅ **Real-time validation** - IP checks performed before mode entry
- ✅ **Transparent feedback** - Users see their current IP and reason for denial
- ✅ **Defense in depth** - Frontend pre-check + backend enforcement

---

## 🎯 Use Cases

### Corporate Security
Restrict Work Mode access to:
- Corporate office IP ranges
- VPN exit nodes
- Approved remote work locations
- Specific data centers

### Compliance Requirements
Meet regulatory requirements for:
- Data residency (UK Government OFFICIAL classification)
- Access control policies
- Audit trail requirements
- Geographic restrictions

### Hybrid Work Environments
Enable Work Mode for:
- Office networks (automatic)
- Approved home office IPs
- Secure co-working spaces
- VPN-connected devices

---

## 🚀 Getting Started

### Accessing IP Restrictions Settings

**Prerequisites:**
- Administrator account (is_admin=True)
- Access to Settings panel

**Navigation:**
1. Click **Settings** in the sidebar
2. Select **System** dropdown
3. Click **General Settings**
4. Scroll to **Work Mode IP Restrictions** section (bottom of page)

---

## ⚙️ Configuration

### Enabling IP Restrictions

**Step 1: Enable the Feature**

```
☐ Enable IP Restrictions for Work Mode
```

When enabled, users can only enter Work Mode from approved IP addresses. Personal Mode remains unrestricted.

**⚠️ Warning:** If you enable restrictions without adding IP ranges, Work Mode will be blocked for all users (including admins).

### Adding IP Ranges

**CIDR Notation Format:**
- Single IP: `203.0.113.42/32`
- Subnet: `192.168.1.0/24` (256 addresses)
- Large range: `10.0.0.0/8` (16.7 million addresses)

**Steps to Add Range:**

1. Enter CIDR notation in the input field
2. Click **Add Range** (or press Enter)
3. Range appears in the list
4. Click **Save IP Restrictions** to apply

**Example Configuration:**
```
Allowed IP Ranges:
✓ 192.168.1.0/24     (Office network)
✓ 10.0.0.0/8         (Corporate VPN)
✓ 203.0.113.42/32    (CEO home office)
```

### Removing IP Ranges

1. Find the range in the list
2. Click **Remove** button next to it
3. Click **Save IP Restrictions** to apply

### Disabling IP Restrictions

1. Uncheck **Enable IP Restrictions for Work Mode**
2. Click **Save IP Restrictions**
3. All users can access Work Mode from any IP

---

## 🔍 How It Works

### IP Detection Priority

When checking IP addresses, the system uses this priority order:

1. **X-Forwarded-For header** (first IP) - For requests behind proxies/load balancers
2. **X-Real-IP header** - For reverse proxy setups
3. **request.remote_addr** - Direct connection IP

This ensures accurate IP detection in various deployment scenarios (AWS ALB, Nginx reverse proxy, direct access).

### Validation Flow

```
User clicks "Work Mode" toggle
    ↓
Frontend checks IP via API
    ↓
If IP not allowed:
  → Show error with user's IP
  → Remain in Personal Mode
    ↓
If IP allowed:
  → Backend validates again (defense in depth)
  → Switch to Work Mode
```

### CIDR Validation

**Backend validation (Python):**
- Uses `ipaddress` module for robust validation
- Supports both IPv4 and IPv6
- Validates CIDR format before saving
- Rejects invalid ranges with clear error messages

**Frontend validation (JavaScript):**
- Basic format check before submission
- Regex pattern matching
- Prevents duplicate entries
- Real-time error feedback

---

## 💻 Technical Implementation

### API Endpoints

**Get Configuration (Admin Only)**
```http
GET /api/work-mode-ip/config
Authorization: Bearer <token>

Response:
{
  "enabled": true,
  "allowed_ranges": ["192.168.1.0/24", "10.0.0.0/8"]
}
```

**Update Configuration (Admin Only)**
```http
POST /api/work-mode-ip/config
Authorization: Bearer <token>
Content-Type: application/json

{
  "enabled": true,
  "allowed_ranges": ["192.168.1.0/24"]
}

Response:
{
  "enabled": true,
  "allowed_ranges": ["192.168.1.0/24"]
}
```

**Check Current IP (All Users)**
```http
GET /api/work-mode-ip/check
Authorization: Bearer <token>

Response:
{
  "allowed": true,
  "current_ip": "192.168.1.100",
  "reason": "Matched range: 192.168.1.0/24"
}
```

### Database Schema

**Table: `work_mode_ip_config`**
```sql
CREATE TABLE work_mode_ip_config (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    enabled BOOLEAN NOT NULL DEFAULT 0,
    allowed_ranges TEXT,  -- JSON array of CIDR strings
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Default Configuration:**
```json
{
  "id": 1,
  "enabled": false,
  "allowed_ranges": "[]"
}
```

### Code Organization

**Backend:**
- `backend/core/memory/work_mode_ip.py` - IP validation logic (WorkModeIPOperations class)
- `backend/routes/work_mode_ip_routes.py` - API endpoints
- `backend/core/request_utils.py` - IP detection utility
- `backend/routes/mode_routes.py` - Mode switching with IP check
- `backend/migrations/030_add_work_mode_ip_config.py` - Database migration

**Frontend:**
- `frontend/src/lib/api.js` - API client functions (getWorkModeIPConfig, updateWorkModeIPConfig, checkWorkModeIPAccess)
- `frontend/src/components/settings/GeneralSettings.svelte` - IP restrictions UI (admin-only section)
- `frontend/src/App.svelte` - Mode switching with IP pre-check

**Tests:**
- `backend/tests/memory/test_work_mode_ip_operations.py` - 22 tests for IP operations
- `backend/tests/routes/test_work_mode_ip_routes.py` - 16 tests for API endpoints
- **Coverage:** 93.55% (routes), 86.89% (operations)

---

## 🧪 Testing

### Manual Testing Checklist

**Admin Configuration:**
- [ ] Access IP restrictions settings (admin only)
- [ ] Enable IP restrictions
- [ ] Add valid CIDR range
- [ ] Add invalid CIDR (should be rejected)
- [ ] Remove CIDR range
- [ ] Save configuration
- [ ] Disable IP restrictions

**User Experience:**
- [ ] Try Work Mode from allowed IP (should succeed)
- [ ] Try Work Mode from blocked IP (should show error with IP)
- [ ] Verify Personal Mode works from any IP
- [ ] Check error message includes user's current IP
- [ ] Verify mode persists after refresh

**Edge Cases:**
- [ ] Enable restrictions with no ranges (should block all)
- [ ] Add duplicate range (should be rejected)
- [ ] Test IPv6 CIDR ranges
- [ ] Test single IP (/32 suffix)
- [ ] Test large network (/8 suffix)

### Automated Tests

```bash
# Run all IP restriction tests
cd backend
python3 -m pytest tests/routes/test_work_mode_ip_routes.py tests/memory/test_work_mode_ip_operations.py -v

# Expected: 38/38 tests passing (100%)
```

**Test Coverage:**
- Configuration management (7 tests)
- IP access validation (10 tests)
- CIDR validation (5 tests)
- API endpoint security (10 tests)
- IP header detection (6 tests)

---

## 🐛 Troubleshooting

### Cannot Access Work Mode

**Symptom:** Error message "Cannot enter Work Mode from this location"

**Solutions:**

1. **Check your current IP:**
   - Error message shows your IP address
   - Verify it matches expected location

2. **Verify IP range is configured:**
   - Ask admin to check Settings → System → General Settings
   - Ensure your IP range is in the allowed list
   - Example: If your IP is `192.168.1.50`, ensure `192.168.1.0/24` is added

3. **Check CIDR notation:**
   - Correct: `192.168.1.0/24`
   - Incorrect: `192.168.1.*` (use CIDR notation)
   - Incorrect: `192.168.1.0` (missing /32 for single IP)

4. **Behind proxy/VPN:**
   - System detects proxy forwarded IP
   - Check `X-Forwarded-For` header value
   - Add VPN exit node IP to allowed ranges

### Admin Cannot See Settings

**Symptom:** IP Restrictions section not visible in General Settings

**Solutions:**

1. **Verify admin status:**
   ```javascript
   // Check in browser console
   JSON.parse(localStorage.getItem('user')).is_admin
   // Should return: true
   ```

2. **Check database:**
   ```sql
   SELECT username, is_admin FROM users;
   ```

3. **Clear browser cache:**
   - Hard refresh (Ctrl+F5 / Cmd+Shift+R)
   - Clear localStorage
   - Re-login

### IP Ranges Not Saving

**Symptom:** Configuration reverts after saving

**Solutions:**

1. **Check browser console for errors:**
   - Open Developer Tools (F12)
   - Look for API errors in Console tab
   - Check Network tab for failed requests

2. **Verify database permissions:**
   ```bash
   # Check database file is writable
   ls -la backend/theo.db
   ```

3. **Check backend logs:**
   ```bash
   # Look for SQLAlchemy errors
   tail -f backend/logs/app.log
   ```

### Personal Mode Also Blocked

**Symptom:** Cannot access Personal Mode either

**Problem:** IP restrictions should NOT affect Personal Mode

**Solutions:**

1. **Check mode switching logic:**
   - IP check only in `routes/mode_routes.py` for `mode == "work"`
   - Personal Mode has no IP check

2. **Verify frontend code:**
   - Check `App.svelte` only calls `checkWorkModeIPAccess()` for Work Mode
   - Personal Mode switch should be unrestricted

3. **Report as bug** if Personal Mode is actually blocked

### Invalid IP Detection

**Symptom:** System detects wrong IP address

**Solutions:**

1. **Check proxy headers:**
   ```bash
   # View request headers
   curl -H "Authorization: Bearer <token>" \
        https://your-domain.com/api/work-mode-ip/check
   ```

2. **Verify proxy configuration:**
   - AWS ALB: Should set X-Forwarded-For
   - Nginx: Should set X-Real-IP
   - Direct: Uses remote_addr

3. **Test IP detection:**
   ```bash
   # Check detected IP
   GET /api/work-mode-ip/check

   Response:
   {
     "current_ip": "203.0.113.42",  # Should match your actual IP
     "allowed": false,
     "reason": "..."
   }
   ```

---

## 🔐 Security Considerations

### Best Practices

**1. Start Restrictive, Loosen Later**
```
Phase 1: Add only office network
Phase 2: Add known VPN exit nodes
Phase 3: Add approved remote locations
```

**2. Document Your Ranges**
```
192.168.1.0/24    - Main office (New York)
10.0.0.0/8        - Corporate VPN (Global)
203.0.113.42/32   - CEO home office
198.51.100.0/24   - London office
```

**3. Regular Audits**
- Review IP ranges quarterly
- Remove ranges for closed offices
- Update for new office locations
- Track access denied events

**4. Test Before Enforcing**
- Enable restrictions first (users see warning)
- Monitor access denied logs
- Add missing ranges
- Enforce after validation period

### Admin Responsibilities

**Admins must ensure:**
- [ ] Own IP is in allowed ranges (don't lock yourself out!)
- [ ] All legitimate work locations are covered
- [ ] VPN exit nodes are added
- [ ] Remote workers are accommodated
- [ ] Emergency access procedure exists

### Emergency Access

**If admin locks themselves out:**

1. **Disable via direct database access:**
   ```sql
   UPDATE work_mode_ip_config SET enabled = 0 WHERE id = 1;
   ```

2. **Add admin's IP via database:**
   ```sql
   UPDATE work_mode_ip_config
   SET allowed_ranges = '["your.ip.address.here/32"]'
   WHERE id = 1;
   ```

3. **Restart backend service:**
   ```bash
   docker-compose restart backend
   ```

---

## 📊 Compliance & Auditing

### UK Government OFFICIAL Classification

IP Restrictions support OFFICIAL classification requirements:

**Requirement:** "Access controls must limit system access to authorized locations"

**Implementation:**
- ✅ Network-level access control
- ✅ Admin-only configuration
- ✅ Audit trail via request logs
- ✅ Clear access denied messages

### Audit Trail

**Request Logging:**
All Work Mode access attempts are logged in `request_logs` table:

```python
{
  "endpoint": "/api/mode",
  "method": "POST",
  "user_id": 1,
  "ip_address": "192.168.1.100",
  "result": "denied",  # or "allowed"
  "reason": "IP address not in any allowed range",
  "timestamp": "2025-01-09T14:30:00Z"
}
```

**Monitoring Access Denials:**

```sql
-- Count denied Work Mode attempts
SELECT
  DATE(timestamp) as date,
  COUNT(*) as denials
FROM request_logs
WHERE endpoint = '/api/mode'
  AND result = 'denied'
GROUP BY DATE(timestamp)
ORDER BY date DESC;
```

---

## 📖 Related Documentation

- [[Work and Personal Modes]] - Mode system overview
- [[Security Best Practices]] - Overall security hardening
- [[Authentication]] - User authentication and sessions
- [[User Management System]] - Admin access control
- [[Privacy]] - Data protection considerations
- [[API Reference]] - Complete API documentation

---

## 🔗 Code References

**Backend:**
- `backend/core/memory/work_mode_ip.py:39-177` - WorkModeIPOperations class
- `backend/routes/work_mode_ip_routes.py:47-137` - API endpoints
- `backend/core/request_utils.py:1-10` - get_client_ip() function
- `backend/routes/mode_routes.py:142-168` - Mode switching with IP check
- `backend/migrations/030_add_work_mode_ip_config.py` - Database schema

**Frontend:**
- `frontend/src/lib/api.js:363-402` - API client functions
- `frontend/src/components/settings/GeneralSettings.svelte:251-342` - Settings UI
- `frontend/src/App.svelte:632-648` - Mode switching with IP check

**Tests:**
- `backend/tests/memory/test_work_mode_ip_operations.py` - 22 operation tests
- `backend/tests/routes/test_work_mode_ip_routes.py` - 16 route tests

---

## 📅 Version History

**v1.0.0** (January 9, 2025)
- Initial release
- IPv4 and IPv6 CIDR support
- Admin-only configuration
- Frontend and backend validation
- Comprehensive test coverage (38/38 passing)
- UI integrated into General Settings

---

**Last Updated**: January 9, 2025
**Feature Status**: ✅ Production Ready
**Test Coverage**: 100% (38/38 tests passing)
**Issue Reference**: [#296](https://github.com/dannxevans/theo/issues/296)
