# Testing Guide

Comprehensive guide to THEO's testing infrastructure, running tests, and writing new tests.

> **📊 For current test results and failure analysis, see [Test Results](Test-Results.md)**

---

## 📊 Test Overview

**Current Status (as of December 30, 2025):**
- **Total Tests**: 488 (224 backend + 264 frontend)
- **Passing**: 311 tests (159 backend + 152 frontend)
- **Success Rate**: 64%
- **Backend Coverage**: 43.2%

> **Note:** Additional ~100+ route tests exist but cannot run due to import errors. See [Test Results](Test-Results.md#import-errors-3-test-files-unknown-test-count) for details.

---

## 🧪 Backend Tests

### Quick Start

```bash
cd backend

# Run all tests (excluding those with import errors)
python3 -m pytest -v \
  --ignore=tests/test_action_router.py \
  --ignore=tests/test_confirmation_manager.py \
  --ignore=tests/routes

# Run with coverage
python3 -m pytest --cov=. --cov-report=html

# View coverage report
open htmlcov/index.html
```

### Running Tests

**All tests:**
```bash
cd backend
python3 -m pytest
```

**Specific test file:**
```bash
python3 -m pytest tests/memory/test_providers.py
```

**Specific test:**
```bash
python3 -m pytest tests/memory/test_providers.py::test_upsert_provider_create -v
```

**With coverage:**
```bash
python3 -m pytest --cov=. --cov-report=html
open htmlcov/index.html
```

**Verbose output:**
```bash
python3 -m pytest -v
```

**Stop on first failure:**
```bash
python3 -m pytest -x
```

**Show print statements:**
```bash
python3 -m pytest -s
```

### Test Structure

```
backend/tests/
├── core/
│   └── actions/
│       ├── test_base_handler.py       # Action handler base class
│       ├── test_calendar_handlers.py  # Calendar operations
│       └── test_helpers.py            # Date parsing, utilities
├── memory/
│   ├── test_actions.py                # Action persistence
│   ├── test_intents.py                # Intent management
│   ├── test_m365.py                   # M365 credentials
│   ├── test_memories.py               # Structured memory
│   ├── test_modes.py                  # Work/Personal modes
│   ├── test_providers.py              # AI provider management
│   ├── test_service_providers.py      # Service provider registry
│   ├── test_sessions.py               # Session & conversation
│   ├── test_store.py                  # Memory store initialization
│   └── test_users.py                  # User authentication
├── routes/                            # ⚠️ Cannot import (pytest issue)
│   ├── test_auth_routes.py
│   ├── test_calendar_routes.py
│   ├── test_confirmation_routes.py
│   ├── test_health_routes.py
│   ├── test_intent_routes.py
│   ├── test_m365_routes.py
│   ├── test_memory_routes.py
│   ├── test_message_routes.py
│   ├── test_mode_routes.py
│   ├── test_provider_routes.py
│   ├── test_routing_routes.py
│   ├── test_service_provider_routes.py
│   ├── test_session_routes.py
│   └── test_settings_routes.py
├── test_action_router.py              # ⚠️ Cannot import
├── test_confirmation_manager.py       # ⚠️ Cannot import
├── test_voice_routes.py               # Voice TTS/STT
└── conftest.py                        # Shared fixtures
```

### Writing Backend Tests

**Example test:**

```python
# tests/test_my_feature.py
import pytest
from core.my_feature import MyFeature

@pytest.fixture
def my_feature():
    """Create feature instance for testing."""
    return MyFeature(config={...})

@pytest.fixture
def test_user(memory_store):
    """Create test user (required for user-scoped operations)."""
    user_id = memory_store.create_user(
        username="testuser",
        password_hash="hash123",
        is_admin=False
    )
    return user_id

class TestMyFeature:
    """Test suite for MyFeature."""

    def test_basic_functionality(self, my_feature, test_user):
        """Test basic feature operation."""
        # IMPORTANT: Pass user_id for user-scoped operations
        result = my_feature.do_something(user_id=test_user)
        assert result == expected_value

    def test_error_handling(self, my_feature):
        """Test error cases."""
        with pytest.raises(ValueError):
            my_feature.invalid_operation()

    def test_edge_cases(self, my_feature):
        """Test edge cases."""
        assert my_feature.handle_empty([]) == []
```

### Common Fixtures

```python
# conftest.py provides:

@pytest.fixture
def memory_store():
    """In-memory database for testing."""
    return MemoryStore("sqlite:///:memory:")

@pytest.fixture
def mock_provider():
    """Mock AI provider for testing."""
    return MockProvider()

@pytest.fixture
def test_user(memory_store):
    """Test user account with ID."""
    user_id = memory_store.create_user(
        username="testuser",
        password_hash="testhash",
        is_admin=False
    )
    return user_id
```

### Important Testing Considerations

**User ID Requirements:**
Many operations now require `user_id` parameter due to multi-user support:

```python
# ❌ Old way (will fail)
memory_store.create_memory(type="fact", key="name", value="Alice")

# ✅ New way (with user_id)
memory_store.create_memory(
    user_id=test_user,
    type="fact",
    key="name",
    value="Alice"
)
```

**Affected operations:**
- User authentication & sessions
- Mode configuration (work/personal)
- Service providers
- M365 credentials
- Actions & confirmations
- Debug settings

---

## 🎨 Frontend Tests

### Quick Start

```bash
cd frontend

# Run all tests
npm test

# Run in watch mode
npm run test:watch

# Run with coverage
npm run test:coverage
```

### Running Tests

**All tests:**
```bash
cd frontend
npm test
```

**With coverage:**
```bash
npm run test:coverage
open coverage/index.html
```

**Watch mode:**
```bash
npm run test:watch
```

**UI mode (interactive):**
```bash
npm run test:ui
```

**Specific test file:**
```bash
npm test -- tests/unit/api.test.js
```

### Test Structure

```
frontend/tests/
├── unit/
│   ├── api.test.js                    # API client functions
│   └── components/
│       ├── Chat.test.js               # Chat component
│       ├── Login.test.js              # Login component
│       └── settings/
│           ├── AIProvidersSettings.test.js
│           ├── GeneralSettings.test.js
│           ├── HealthMonitorSettings.test.js
│           ├── IntentsSettings.test.js
│           └── MemorySettings.test.js
└── integration/
    ├── chat-flow.test.js              # E2E chat workflow
    ├── login-flow.test.js             # E2E login workflow
    └── settings-flow.test.js          # E2E settings workflow
```

### Writing Frontend Tests

**Example test:**

```javascript
// tests/components/MyComponent.test.js
import { render, fireEvent, cleanup } from '@testing-library/svelte';
import { afterEach, describe, it, expect } from 'vitest';
import MyComponent from '../../src/components/MyComponent.svelte';

// IMPORTANT: Always cleanup after each test
afterEach(() => {
  cleanup();
});

describe('MyComponent', () => {
  it('renders correctly', () => {
    const { getByText } = render(MyComponent, {
      props: { title: 'Test' }
    });

    expect(getByText('Test')).toBeInTheDocument();
  });

  it('handles click events', async () => {
    const { getByRole } = render(MyComponent);
    const button = getByRole('button');

    await fireEvent.click(button);

    expect(button).toHaveClass('active');
  });

  it('updates state', () => {
    const { component } = render(MyComponent);

    component.$set({ value: 'new value' });

    expect(component.value).toBe('new value');
  });
});
```

### Important Testing Considerations

**Always cleanup between tests:**

```javascript
import { cleanup } from '@testing-library/svelte';
import { afterEach } from 'vitest';

// CRITICAL: Prevents "Expected container to be an Element" errors
afterEach(() => {
  cleanup();
  document.body.innerHTML = '';  // Extra cleanup for stubborn cases
});
```

**Mock API calls:**

```javascript
import { vi } from 'vitest';
import * as api from '../../src/lib/api.js';

// Mock API module
vi.mock('../../src/lib/api.js', () => ({
  getProviders: vi.fn(() => Promise.resolve([
    { id: 'openai', name: 'OpenAI', enabled: true }
  ])),
  createProvider: vi.fn(() => Promise.resolve({ success: true }))
}));
```

---

## 🎯 Test Categories

### Unit Tests

Test individual functions and classes in isolation:

```python
def test_classify_intent():
    """Test intent classification logic."""
    intents = [Intent("coding", ["code", "debug"], priority=90)]
    result = classify_intent("how to debug code", intents)
    assert result.name == "coding"
    assert result.confidence >= 0.8
```

### Integration Tests

Test component interactions and workflows:

```python
def test_routing_with_health(memory_store, provider_registry):
    """Test routing considers provider health."""
    # Create unhealthy provider
    provider_registry.update_health("openai", status="unhealthy")

    # Router should select alternative
    router = Router(memory_store, provider_registry)
    provider = router.select_provider(intent="coding", user_id=1)

    assert provider.id != "openai"
    assert provider.health_status == "healthy"
```

### API Tests

Test HTTP endpoints:

```python
def test_create_memory_endpoint(client, test_user):
    """Test POST /api/memories."""
    response = client.post('/api/memories',
        json={
            'type': 'fact',
            'key': 'name',
            'value': 'Alice'
        },
        headers={'Authorization': f'Bearer {get_token(test_user)}'}
    )
    assert response.status_code == 201
    assert response.json['key'] == 'name'
```

### Component Tests

Test Svelte components:

```javascript
it('displays messages correctly', () => {
  const messages = [
    { role: 'user', text: 'Hello', task_type: 'general' },
    { role: 'assistant', text: 'Hi there!', task_type: 'general' }
  ];

  const { getAllByRole } = render(MessageList, {
    props: { messages }
  });

  const items = getAllByRole('listitem');
  expect(items).toHaveLength(2);
});
```

### End-to-End Tests

Test complete user workflows:

```javascript
it('completes login flow', async () => {
  const { getByLabelText, getByRole } = render(App);

  // Enter credentials
  await fireEvent.input(getByLabelText('Username'), {
    target: { value: 'admin' }
  });
  await fireEvent.input(getByLabelText('Password'), {
    target: { value: 'admin' }
  });

  // Submit
  await fireEvent.click(getByRole('button', { name: /login/i }));

  // Verify redirect to chat
  expect(window.location.hash).toBe('#/chat');
});
```

---

## 📝 Writing Good Tests

### Best Practices

**DO:**
- ✅ Test one thing per test
- ✅ Use descriptive test names (`test_user_authentication_flow` not `test_1`)
- ✅ Follow Arrange-Act-Assert pattern
- ✅ Test edge cases and error conditions
- ✅ Use fixtures for setup and teardown
- ✅ Mock external dependencies (APIs, databases)
- ✅ Clean up after tests (especially DOM in frontend)
- ✅ Include user_id in all user-scoped operations
- ✅ Test the contract, not the implementation

**DON'T:**
- ❌ Test implementation details (internal variables, private methods)
- ❌ Make tests depend on each other (test order shouldn't matter)
- ❌ Use hardcoded values (use constants or fixtures)
- ❌ Ignore test failures ("it works on my machine")
- ❌ Skip teardown/cleanup (causes cascading failures)
- ❌ Test external services directly (mock them)
- ❌ Write tests after bugs appear (write them first - TDD)

### Arrange-Act-Assert Pattern

```python
def test_memory_creation(memory_store, test_user):
    # Arrange - Set up test data
    memory_type = "fact"
    key = "favorite_color"
    value = "blue"

    # Act - Perform the action
    memory_id = memory_store.create_memory(
        user_id=test_user,
        type=memory_type,
        key=key,
        value=value
    )

    # Assert - Verify the result
    memory = memory_store.get_memory(memory_id)
    assert memory.key == key
    assert memory.value == value
    assert memory.type == memory_type
```

### Mocking External APIs

**Backend mocking:**

```python
from unittest.mock import Mock, patch

@patch('providers.openai.OpenAI')
def test_provider_call(mock_openai):
    # Setup mock
    mock_client = Mock()
    mock_client.chat.completions.create.return_value = Mock(
        choices=[Mock(message=Mock(content='mocked response'))]
    )
    mock_openai.return_value = mock_client

    # Test
    provider = OpenAIProvider(api_key="test_key")
    result = provider.chat([{"role": "user", "content": "hi"}])

    assert result == "mocked response"
```

**Frontend mocking:**

```javascript
import { vi } from 'vitest';

// Mock fetch globally
global.fetch = vi.fn(() =>
  Promise.resolve({
    ok: true,
    json: () => Promise.resolve({ success: true })
  })
);

// Or mock specific module
vi.mock('../api.js', () => ({
  sendMessage: vi.fn(() => Promise.resolve({ text: 'response' }))
}));
```

---

## 🚀 Continuous Integration

### GitHub Actions (Planned)

```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: |
          cd backend
          pip install -r requirements.txt

      - name: Run pytest
        run: |
          cd backend
          pytest -v --cov --ignore=tests/routes

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: |
          cd frontend
          npm ci

      - name: Run tests
        run: |
          cd frontend
          npm test
```

---

## 📊 Coverage Goals

### Current Coverage

**Backend: 43.2%**
- ✅ High coverage: Intents, memories, providers
- ⚠️ Medium coverage: Sessions, calendar handlers
- ❌ Low coverage: M365 integration, service providers, routes

**Frontend: Growing**
- ✅ High coverage: API client, core components
- ❌ Low coverage: Settings components, integration flows

### Coverage Targets

**Target**: 80% overall coverage

**Priority areas:**
1. **Core routing logic** → 90%+ (critical path)
2. **Memory operations** → 85%+ (data integrity)
3. **Authentication** → 90%+ (security critical)
4. **Provider integrations** → 70%+ (external dependencies)
5. **API endpoints** → 80%+ (user-facing)
6. **Critical UI components** → 70%+ (Chat, Login, Settings)

### Viewing Coverage

**Backend:**
```bash
cd backend
python3 -m pytest --cov=. --cov-report=html
open htmlcov/index.html
```

**Frontend:**
```bash
cd frontend
npm run test:coverage
open coverage/index.html
```

---

## 🐛 Debugging Tests

### Pytest Debugging

**Show print statements:**
```bash
pytest -s tests/test_file.py
```

**Drop into debugger on failure:**
```bash
pytest --pdb
```

**Drop into debugger immediately:**
```python
import pdb; pdb.set_trace()
```

**Run specific test with full traceback:**
```bash
pytest tests/test_file.py::TestClass::test_method -vv
```

**Show local variables on failure:**
```bash
pytest -l
```

### Vitest Debugging

**Show console logs:**
```bash
npm test -- --reporter=verbose
```

**Debug in VS Code:**

Add to `.vscode/launch.json`:
```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Tests",
  "program": "${workspaceFolder}/frontend/node_modules/vitest/vitest.mjs",
  "args": ["run"],
  "console": "integratedTerminal"
}
```

**Browser debugging:**
```bash
npm run test:ui
```

---

## 🔧 Known Issues & Solutions

### Backend Import Errors

**Problem:** Route tests fail with `ModuleNotFoundError: No module named 'actions.action_registry'`

**Temporary Workaround:**
```bash
pytest --ignore=tests/routes --ignore=tests/test_action_router.py
```

**Permanent Solution (TODO):**
1. Create `setup.py` or `pyproject.toml`
2. Install package in editable mode: `pip install -e .`

### Frontend DOM Cleanup Errors

**Problem:** `Expected container to be an Element, a Document or a DocumentFragment but got undefined`

**Solution:** Always add cleanup:
```javascript
import { cleanup } from '@testing-library/svelte';
import { afterEach } from 'vitest';

afterEach(() => {
  cleanup();
});
```

### User ID NULL Constraint Failures

**Problem:** `NOT NULL constraint failed: [table].user_id`

**Solution:** Create and use test user fixture:
```python
@pytest.fixture
def test_user(memory_store):
    return memory_store.create_user(
        username="testuser",
        password_hash="hash",
        is_admin=False
    )
```

---

## 📖 Related Documentation

- **[Test Results](Test-Results.md)** - Current test status and failures
- **[Contributing](Contributing.md)** - Development workflow
- **[Architecture](Architecture.md)** - System design
- **[API Reference](API-Reference.md)** - Endpoint documentation
- **[Local Development](Local-Development.md)** - Setup guide

---

## 🔗 External Resources

**Python Testing:**
- [Pytest Documentation](https://docs.pytest.org/)
- [pytest-cov Coverage](https://pytest-cov.readthedocs.io/)
- [pytest-mock](https://pytest-mock.readthedocs.io/)
- [unittest.mock](https://docs.python.org/3/library/unittest.mock.html)

**JavaScript Testing:**
- [Vitest Documentation](https://vitest.dev/)
- [Testing Library (Svelte)](https://testing-library.com/docs/svelte-testing-library/intro/)
- [Testing Library Queries](https://testing-library.com/docs/queries/about)
- [Svelte Testing Recipes](https://svelte.dev/docs/testing)

---

**Last Updated**: December 30, 2025
