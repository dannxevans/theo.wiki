# Security Best Practices

Production security hardening guide for THEO.

---

## ⚠️ Production Checklist

Before deploying to production:

- [ ] Change default admin password
- [ ] Upgrade password hashing (bcrypt/argon2)
- [ ] Enable HTTPS/TLS
- [ ] Configure CORS properly
- [ ] Implement rate limiting
- [ ] Set up firewall rules
- [ ] Enable security headers
- [ ] Configure secrets management
- [ ] Set up monitoring/alerts
- [ ] Regular security updates
- [ ] Backup strategy in place
- [ ] Incident response plan

---

## 🔐 Authentication

### Password Security

**Current (Development):**
- SHA-256 hashing
- Default password: `admin`
- No complexity requirements

**Recommended (Production):**

```python
# Install bcrypt
pip install bcrypt

# Update backend/core/auth.py
import bcrypt

def hash_password(password):
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(password.encode(), salt)

def verify_password(password, hashed):
    return bcrypt.checkpw(password.encode(), hashed)
```

**Password requirements:**
- Minimum 12 characters
- Mix of uppercase, lowercase, numbers, symbols
- Not in common password list
- Different from username
- Expires after 90 days

### Session Management

**Current:**
- 7-day expiration
- Token in localStorage

**Recommended:**

```python
# Shorter sessions
SESSION_LIFETIME = timedelta(hours=24)

# Secure cookie flags
app.config.update(
    SESSION_COOKIE_SECURE=True,      # HTTPS only
    SESSION_COOKIE_HTTPONLY=True,    # No JavaScript access
    SESSION_COOKIE_SAMESITE='Lax',   # CSRF protection
)

# Session rotation
def rotate_session_token(user_id):
    # Invalidate old token
    # Generate new token
    # Update database
    pass
```

### Two-Factor Authentication (Future)

**TOTP (Recommended):**
```python
pip install pyotp

# Generate secret
import pyotp
secret = pyotp.random_base32()

# Verify OTP
totp = pyotp.TOTP(secret)
totp.verify(user_code)
```

---

## 🔒 API Security

### Rate Limiting

**Install:**
```bash
pip install flask-limiter
```

**Configure:**
```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app=app,
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"]
)

# Per-endpoint limits
@app.route('/api/auth/login', methods=['POST'])
@limiter.limit("5 per minute")
def login():
    pass
```

### CORS

**Production CORS:**

```python
from flask_cors import CORS

CORS(app, resources={
    r"/api/*": {
        "origins": ["https://yourdomain.com"],
        "methods": ["GET", "POST", "PUT", "DELETE"],
        "allow_headers": ["Content-Type", "Authorization"],
        "max_age": 3600
    }
})
```

### Security Headers

**Add headers:**

```python
@app.after_request
def add_security_headers(response):
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['X-XSS-Protection'] = '1; mode=block'
    response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
    response.headers['Content-Security-Policy'] = "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
    return response
```

---

## 🛡️ Input Validation

### Sanitization

**Never trust user input:**

```python
import bleach

def sanitize_html(text):
    allowed_tags = ['p', 'br', 'strong', 'em', 'code', 'pre']
    return bleach.clean(text, tags=allowed_tags, strip=True)

def sanitize_filename(filename):
    # Remove path traversal
    filename = os.path.basename(filename)
    # Remove special characters
    filename = re.sub(r'[^a-zA-Z0-9._-]', '', filename)
    return filename
```

### SQL Injection Prevention

**Always use parameterized queries:**

```python
# Good - SQLAlchemy automatically parameterizes
User.query.filter_by(username=username).first()

# Bad - Never do this
query = f"SELECT * FROM users WHERE username='{username}'"
```

### XSS Prevention

**Frontend sanitization:**

```javascript
// Use textContent, not innerHTML
element.textContent = userInput;

// If HTML needed, sanitize first
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

---

## 🔑 Secrets Management

### Environment Variables

**Never commit secrets:**

```bash
# .env (add to .gitignore)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
DATABASE_PASSWORD=...
```

### AWS Secrets Manager

**Store secrets:**

```bash
aws secretsmanager create-secret \
  --name theo/production \
  --secret-string '{"openai_key":"sk-...","db_pass":"..."}'
```

**Retrieve in code:**

```python
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

secrets = get_secret('theo/production')
api_key = secrets['openai_key']
```

---

## 🌐 HTTPS/TLS

### Let's Encrypt (Free)

**Using Certbot:**

```bash
# Install certbot
sudo apt-get install certbot

# Generate certificate
sudo certbot certonly --standalone -d yourdomain.com

# Auto-renewal
sudo crontab -e
0 0 * * * certbot renew --quiet
```

**Nginx config:**

```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Your app configuration
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$server_name$request_uri;
}
```

---

## 🔥 Firewall

### UFW (Ubuntu)

```bash
# Enable firewall
sudo ufw enable

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Deny direct backend access
sudo ufw deny 1066/tcp

# Check status
sudo ufw status
```

### Security Groups (AWS)

**Backend security group:**
- Inbound: Port 1066 from frontend SG only
- Outbound: All (for API calls)

**Frontend security group:**
- Inbound: Port 80/443 from ALB only
- Outbound: To backend SG

**ALB security group:**
- Inbound: Port 80/443 from 0.0.0.0/0
- Outbound: To frontend SG

---

## 📊 Monitoring & Auditing

### Logging

**Audit logs:**

```python
import logging

audit_logger = logging.getLogger('audit')
audit_logger.setLevel(logging.INFO)

handler = logging.FileHandler('audit.log')
audit_logger.addHandler(handler)

# Log security events
audit_logger.info(f"Login attempt: {username} from {ip}")
audit_logger.warning(f"Failed login: {username}")
audit_logger.error(f"Suspicious activity: {details}")
```

### Alerts

**CloudWatch alarms:**
- Failed login attempts > 10/minute
- Database errors
- High memory/CPU usage
- Backup failures

**Email notifications:**
```python
import boto3

sns = boto3.client('sns')
sns.publish(
    TopicArn='arn:aws:sns:region:account:security-alerts',
    Subject='Security Alert',
    Message='Multiple failed login attempts detected'
)
```

---

## 🐛 Vulnerability Management

### Regular Updates

**Monthly:**
- Update Python packages
- Update Node.js packages
- Update system packages
- Review security advisories

```bash
# Backend
pip list --outdated
pip install --upgrade package-name

# Frontend
npm outdated
npm update

# System
sudo apt update && sudo apt upgrade
```

### Security Scanning

**Dependency scanning:**

```bash
# Python
pip install safety
safety check

# Node.js
npm audit
npm audit fix
```

**Container scanning:**

```bash
docker scan theo-backend
docker scan theo-frontend
```

---

## 📜 Compliance

### GDPR Considerations

If serving EU users:

1. **Data minimization** - Only collect necessary data
2. **Right to access** - Users can export their data
3. **Right to deletion** - Users can delete their account
4. **Data portability** - Export in standard format
5. **Privacy policy** - Clear data usage disclosure

### Data Retention

**Implement data lifecycle:**

```python
# Delete old sessions
from datetime import datetime, timedelta

def cleanup_old_sessions():
    cutoff = datetime.utcnow() - timedelta(days=90)
    Session.query.filter(Session.created_at < cutoff).delete()
    db.session.commit()
```

---

## 🚨 Incident Response

### Preparation

1. **Document procedures**
2. **Assign responsibilities**
3. **Set up communication channels**
4. **Backup recent data**
5. **Have rollback plan**

### Response Steps

1. **Detect** - Monitor alerts
2. **Contain** - Isolate affected systems
3. **Investigate** - Review logs, identify root cause
4. **Eradicate** - Remove threat
5. **Recover** - Restore from backups
6. **Learn** - Post-mortem analysis

### Emergency Contacts

Maintain list of:
- Security team
- AWS support
- Service providers
- Legal counsel (if needed)

---

## 📖 Related Documentation

- [[Authentication]] - Auth system details
- [[Privacy]] - Privacy considerations
- [[AWS ECS Deployment]] - Cloud deployment
- [[Database Backups]] - Backup strategies

---

**Last Updated**: December 29, 2025
