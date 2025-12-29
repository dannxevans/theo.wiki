# Testing Guide

Comprehensive guide to THEO's testing infrastructure, running tests, and writing new tests.

---

## 📊 Test Overview

**Current Status:**
- **Total Tests**: 655 (391 backend + 264 frontend)
- **Backend Coverage**: 43.2%
- **Passing**: 356 tests (207 backend + 149 frontend)

---

## 🧪 Backend Tests

### Running Tests

**All tests:**
```bash
cd backend
pytest
```

**Specific test file:**
```bash
pytest tests/test_router.py
```

**Specific test:**
```bash
pytest tests/test_router.py::TestRouter::test_classify_intent
```

**With coverage:**
```bash
pytest --cov=. --cov-report=html
open htmlcov/index.html
```

**Verbose output:**
```bash
pytest -v
```

**Stop on first failure:**
```bash
pytest -x
```

### Test Structure

```
backend/tests/
├── test_router.py              # Intent classification
├── test_context.py             # Context building
├── test_confirmation.py        # Action confirmations
├── test_memory_*.py            # Memory operations (12 files)
├── test_voice_*.py             # Voice features (3 files)
├── test_auth.py                # Authentication
└── conftest.py                 # Shared fixtures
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

class TestMyFeature:
    """Test suite for MyFeature."""

    def test_basic_functionality(self, my_feature):
        """Test basic feature operation."""
        result = my_feature.do_something()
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
    return MemoryStore(":memory:")

@pytest.fixture
def mock_provider():
    """Mock AI provider for testing."""
    return MockProvider()

@pytest.fixture
def test_user():
    """Test user account."""
    return create_test_user()
```

---

## 🎨 Frontend Tests

### Running Tests

**All tests:**
```bash
cd frontend
npm test
```

**With coverage:**
```bash
npm run test:coverage
```

**Watch mode:**
```bash
npm run test:watch
```

**Specific test file:**
```bash
npm test -- Chat.test.js
```

### Test Structure

```
frontend/tests/
├── components/
│   ├── Chat.test.js
│   ├── Login.test.js
│   ├── MessageList.test.js
│   └── settings/
│       ├── IntentsSettings.test.js
│       ├── RoutingSettings.test.js
│       └── ...
├── lib/
│   └── api.test.js
└── setup.js                    # Test configuration
```

### Writing Frontend Tests

**Example test:**

```javascript
// tests/components/MyComponent.test.js
import { render, fireEvent } from '@testing-library/svelte';
import MyComponent from '../src/components/MyComponent.svelte';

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

  it('updates state', async () => {
    const { component } = render(MyComponent);

    component.$set({ value: 'new value' });

    expect(component.value).toBe('new value');
  });
});
```

---

## 🎯 Test Categories

### Unit Tests

Test individual functions and classes:

```python
def test_classify_intent():
    """Test intent classification logic."""
    intents = [Intent("coding", ["code", "debug"])]
    result = classify_intent("how to debug code", intents)
    assert result.name == "coding"
```

### Integration Tests

Test component interactions:

```python
def test_routing_with_health():
    """Test routing considers provider health."""
    router = Router(memory, registry)
    provider = router.select_provider(
        intent="coding",
        user_id=1
    )
    assert provider.is_healthy()
```

### API Tests

Test HTTP endpoints:

```python
def test_create_memory_endpoint(client):
    """Test POST /api/memories."""
    response = client.post('/api/memories', json={
        'type': 'fact',
        'key': 'name',
        'value': 'Alice'
    })
    assert response.status_code == 201
    assert response.json['key'] == 'name'
```

### Component Tests

Test Svelte components:

```javascript
it('displays messages correctly', () => {
  const messages = [
    { role: 'user', content: 'Hello' },
    { role: 'assistant', content: 'Hi there!' }
  ];

  const { getAllByRole } = render(MessageList, {
    props: { messages }
  });

  const items = getAllByRole('listitem');
  expect(items).toHaveLength(2);
});
```

---

## 📝 Writing Good Tests

### Best Practices

**DO:**
- ✅ Test one thing per test
- ✅ Use descriptive test names
- ✅ Arrange-Act-Assert pattern
- ✅ Test edge cases and errors
- ✅ Use fixtures for setup
- ✅ Mock external dependencies

**DON'T:**
- ❌ Test implementation details
- ❌ Make tests depend on each other
- ❌ Use hardcoded values
- ❌ Ignore test failures
- ❌ Skip teardown/cleanup

### Arrange-Act-Assert

```python
def test_memory_creation():
    # Arrange
    store = MemoryStore(":memory:")
    user_id = 1

    # Act
    memory_id = store.create_memory(
        user_id=user_id,
        type="fact",
        key="name",
        value="Alice"
    )

    # Assert
    memory = store.get_memory(memory_id)
    assert memory.key == "name"
    assert memory.value == "Alice"
```

### Mocking

**Mock external APIs:**

```python
from unittest.mock import Mock, patch

@patch('providers.openai.OpenAI')
def test_provider_call(mock_openai):
    # Setup mock
    mock_client = Mock()
    mock_client.chat.completions.create.return_value = {
        'choices': [{'message': {'content': 'response'}}]
    }
    mock_openai.return_value = mock_client

    # Test
    provider = OpenAIProvider(api_key="test")
    result = provider.chat([{"role": "user", "content": "hi"}])

    assert result == "response"
```

---

## 🚀 Continuous Integration

### GitHub Actions (Future)

```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run pytest
        run: |
          cd backend
          pip install -r requirements.txt
          pytest --cov

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run npm tests
        run: |
          cd frontend
          npm install
          npm test
```

---

## 📊 Coverage Goals

### Current Coverage

```
Backend: 43.2%
- High coverage: Memory, routing, providers
- Low coverage: M365 integration, actions
- Zero coverage: Some utility modules

Frontend: Expanding
- Component tests being added
- Focus on critical user paths
```

### Coverage Targets

**Target**: 70% overall coverage

**Priority areas:**
1. Core routing logic → 80%+
2. Memory operations → 80%+
3. Provider integrations → 60%+
4. API endpoints → 70%+
5. Critical UI components → 60%+

### Viewing Coverage

**Backend:**
```bash
pytest --cov=. --cov-report=html
open htmlcov/index.html
```

**Frontend:**
```bash
npm run test:coverage
open coverage/index.html
```

---

## 🐛 Debugging Tests

### Pytest Debugging

**Print output:**
```bash
pytest -s  # Show print statements
```

**Drop into debugger:**
```python
import pdb; pdb.set_trace()
```

**Run specific test:**
```bash
pytest tests/test_file.py::TestClass::test_method -v
```

### Jest Debugging

**Debug mode:**
```bash
node --inspect-brk node_modules/.bin/jest --runInBand
```

**Console logging:**
```javascript
it('debugs test', () => {
  console.log('Debug info:', variable);
  expect(variable).toBe(expected);
});
```

---

## 📖 Related Documentation

- [[Contributing]] - Contributing guidelines
- [[Architecture]] - System architecture
- [[Local Development]] - Development setup

---

## 🔗 Test Documentation

**Pytest:**
- [Pytest Documentation](https://docs.pytest.org/)
- [pytest-cov](https://pytest-cov.readthedocs.io/)

**Jest:**
- [Jest Documentation](https://jestjs.io/)
- [Testing Library](https://testing-library.com/docs/svelte-testing-library/intro/)

---

**Last Updated**: December 29, 2025
