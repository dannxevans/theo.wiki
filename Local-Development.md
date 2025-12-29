# Local Development

Complete guide to running THEO locally for development.

---

## 🚀 Quick Start

### Prerequisites

- **Python** 3.9+
- **Node.js** 16+
- **Git**
- **(Optional)** SQLite CLI

### Installation

**1. Clone Repository:**

```bash
git clone https://github.com/dannxevans/theo.git
cd theo
```

**2. Setup Backend:**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Backend runs at `http://localhost:1066`

**3. Setup Frontend:**

```bash
cd ../frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5174`

**4. Login:**

- Navigate to `http://localhost:5174`
- **Username**: `admin`
- **Password**: `admin`
- ⚠️ Change password immediately: Settings → Account

---

## 📁 Project Structure

```
theo/
├── backend/                    # Python Flask backend
│   ├── app.py                  # Main application
│   ├── requirements.txt        # Python dependencies
│   ├── config.py               # Configuration
│   ├── routes/                 # 15 route blueprints
│   ├── core/                   # Business logic
│   ├── providers/              # AI providers
│   ├── voice/                  # TTS/STT providers
│   ├── actions/                # External integrations
│   ├── tests/                  # 391 backend tests
│   └── theo.db                 # SQLite database
│
└── frontend/                   # Svelte frontend
    ├── package.json            # Node dependencies
    ├── vite.config.js          # Vite configuration
    ├── src/
    │   ├── App.svelte          # Main app component
    │   ├── components/         # UI components
    │   ├── lib/                # Utilities and API client
    │   └── styles/             # CSS stylesheets
    └── tests/                  # 264 frontend tests
```

---

## 🔧 Backend Development

### Running Backend

**Development mode:**
```bash
cd backend
source venv/bin/activate
python app.py
```

**With auto-reload:**
```bash
FLASK_DEBUG=1 python app.py
```

**Custom port:**
```bash
PORT=8080 python app.py
```

### Configuration

**Environment Variables:**

```bash
# Create .env file in backend/
ENV=dev                         # dev | prod
DATABASE_URL=sqlite:///theo.db  # Database path
DEBUG=True                       # Enable debug mode
```

**config.py:**

```python
class Config:
    DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///theo.db')
    DEBUG = os.getenv('DEBUG', 'False') == 'True'
    PORT = int(os.getenv('PORT', 1066))
```

### Database Management

**Reset database:**
```bash
rm theo.db
python app.py  # Recreates schema
```

**Inspect database:**
```bash
sqlite3 theo.db
.tables
SELECT * FROM users;
.exit
```

**Run migrations** (future):
```bash
flask db upgrade
```

### Testing

**Run all tests:**
```bash
pytest
```

**Run specific test:**
```bash
pytest tests/test_router.py -v
```

**With coverage:**
```bash
pytest --cov=. --cov-report=html
open htmlcov/index.html
```

### Adding Dependencies

```bash
pip install package-name
pip freeze > requirements.txt
```

---

## 🎨 Frontend Development

### Running Frontend

**Development mode:**
```bash
cd frontend
npm run dev
```

**Custom port:**
```bash
npm run dev -- --port 3000
```

**Network accessible:**
```bash
npm run dev -- --host
```

### Building

**Production build:**
```bash
npm run build
```

**Preview production build:**
```bash
npm run preview
```

**Output:**
- Built files in `dist/`
- Optimized and minified
- Ready for deployment

### Testing

**Run all tests:**
```bash
npm test
```

**Watch mode:**
```bash
npm run test:watch
```

**With coverage:**
```bash
npm run test:coverage
```

### Adding Dependencies

```bash
npm install package-name
npm install --save-dev package-name  # Dev dependency
```

---

## 🔌 API Configuration

### Adding AI Providers

**Via UI:**

1. Navigate to **Settings → AI Providers**
2. Click **"Add Provider"**
3. Configure:
   - Provider ID: `openai-gpt4`
   - Type: `openai`
   - Model: `gpt-4`
   - API Key: `sk-...`

**Via SQLite:**

```sql
INSERT INTO providers (
    provider_id,
    type,
    model,
    api_key,
    is_enabled
) VALUES (
    'openai-gpt4',
    'openai',
    'gpt-4',
    'sk-...',
    1
);
```

### Configuring M365

See [[Microsoft 365 Integration]] for full setup.

**Quick setup:**

1. Create Azure AD app
2. Note Client ID, Secret, Tenant ID
3. Add to Settings → Service Providers
4. Authorize via OAuth flow

---

## 🐛 Debugging

### Backend Debugging

**Enable debug mode:**

```python
# app.py
if __name__ == '__main__':
    app.run(debug=True, port=1066)
```

**Use breakpoints:**

```python
import pdb; pdb.set_trace()
```

**View logs:**

```bash
tail -f app.log
```

### Frontend Debugging

**Browser DevTools:**

- Chrome: `Cmd+Opt+J` / `Ctrl+Shift+J`
- Firefox: `Cmd+Opt+K` / `Ctrl+Shift+K`

**Svelte DevTools:**

Install [Svelte Devtools](https://chrome.google.com/webstore/detail/svelte-devtools) browser extension

**Console logging:**

```javascript
console.log('Debug:', variable);
console.table(arrayOfObjects);
```

---

## 🔄 Development Workflow

### Making Changes

**1. Create feature branch:**

```bash
git checkout -b feature/my-feature
```

**2. Make changes** and test locally

**3. Run tests:**

```bash
# Backend
cd backend && pytest

# Frontend
cd frontend && npm test
```

**4. Commit changes:**

```bash
git add .
git commit -m "feat: add my feature"
```

**5. Push and create PR:**

```bash
git push origin feature/my-feature
```

### Code Quality

**Backend linting:**

```bash
flake8 .
black .  # Auto-format
```

**Frontend linting:**

```bash
npm run lint
npm run format  # Auto-format with Prettier
```

---

## 🌐 Browser Testing

### Recommended Browsers

- **Chrome** 80+ (primary development)
- **Firefox** 75+
- **Safari** 14+
- **Edge** 80+

### Cross-Browser Testing

Test critical flows in multiple browsers:

1. Login/logout
2. Create session
3. Send messages
4. Voice features (if enabled)
5. Settings changes

---

## 📝 Development Tips

### Hot Reload

**Backend:**
- Set `debug=True` in `app.run()`
- Flask auto-reloads on file changes

**Frontend:**
- Vite hot-reloads automatically
- State preserved where possible

### Database Helpers

**Quick user lookup:**
```bash
sqlite3 theo.db "SELECT * FROM users WHERE username='admin';"
```

**Clear sessions:**
```bash
sqlite3 theo.db "DELETE FROM sessions WHERE user_id=1;"
```

**View provider config:**
```bash
sqlite3 theo.db "SELECT provider_id, model, is_enabled FROM providers;"
```

### API Testing

**Test with curl:**

```bash
# Get token
TOKEN=$(curl -s -X POST http://localhost:1066/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' \
  | jq -r '.token')

# Test endpoint
curl -X GET http://localhost:1066/api/sessions \
  -H "Authorization: Bearer $TOKEN" \
  | jq
```

---

## 🔒 Security Notes

### Development Only

These defaults are **NOT** secure for production:

- Default admin password: `admin`
- Debug mode enabled
- No HTTPS
- No rate limiting
- SQLite database
- No CORS restrictions

See [[Security Best Practices]] before deploying to production.

---

## 📖 Related Documentation

- [[Contributing]] - Contribution guidelines
- [[Testing Guide]] - Testing infrastructure
- [[Architecture]] - System architecture
- [[Docker Deployment]] - Container deployment

---

**Last Updated**: December 29, 2025
