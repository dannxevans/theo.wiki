# Contributing

Guidelines for contributing to THEO. This is currently a personal project, but contributions, suggestions, and bug reports are welcome.

---

## 🤝 How to Contribute

### Reporting Issues

Found a bug? Have a suggestion?

1. Check [existing issues](https://github.com/dannxevans/theo/issues)
2. Create new issue with:
   - Clear title
   - Detailed description
   - Steps to reproduce (for bugs)
   - Expected vs. actual behavior
   - Screenshots if applicable

### Suggesting Features

1. Open issue with `[Feature Request]` prefix
2. Describe the feature and use case
3. Explain why it's valuable
4. Consider implementation complexity

### Code Contributions

**Process:**

1. **Fork** the repository
2. **Create branch** from `main`
3. **Make changes** following code style
4. **Add tests** for new functionality
5. **Update docs** if needed
6. **Submit PR** with clear description

---

## 🏗️ Development Setup

See [[Local Development]] for complete setup instructions.

**Quick start:**

```bash
# Backend
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py

# Frontend
cd frontend
npm install
npm run dev
```

---

## 📝 Code Style

### Python (Backend)

**Style Guide**: PEP 8

**Key conventions:**

```python
# Use type hints
def classify_intent(
    text: str,
    intents: List[Intent]
) -> Optional[Intent]:
    """Classify user intent from text."""
    pass

# Descriptive variable names
user_message = "Hello"  # Good
msg = "Hello"           # Bad

# Clear function names
def get_relevant_memories(query):  # Good
def fetch(q):                      # Bad
```

**Imports:**

```python
# Standard library
import os
import sys

# Third-party
from flask import Flask
import anthropic

# Local
from core.router import Router
from core.memory import MemoryStore
```

### JavaScript (Frontend)

**Style Guide**: Prettier + ESLint

**Key conventions:**

```javascript
// Use const/let, never var
const apiUrl = "http://localhost:1066";
let currentSession = null;

// Descriptive names
function loadConversationHistory() { }  // Good
function load() { }                     // Bad

// Arrow functions for callbacks
messages.map(msg => msg.content);

// Async/await over promises
async function fetchMessages() {
  const response = await api.getMessages(sessionId);
  return response.messages;
}
```

### Svelte Components

```svelte
<script>
  // Props first
  export let sessionId;
  export let messages = [];

  // State
  let loading = false;
  let error = null;

  // Reactive declarations
  $: messageCount = messages.length;

  // Functions
  async function loadMessages() {
    loading = true;
    try {
      messages = await api.getMessages(sessionId);
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }
</script>

<style>
  /* Component-specific styles */
  .container {
    padding: 1rem;
  }
</style>
```

---

## 🧪 Testing Requirements

### For All PRs

- **All tests must pass**
- **No decrease in coverage** (ideally increase)
- **Add tests for new features**
- **Update tests for bug fixes**

### Running Tests

```bash
# Backend
cd backend
pytest

# Frontend
cd frontend
npm test
```

See [[Testing Guide]] for details.

---

## 📚 Documentation

### When to Update Docs

**Required:**
- New features
- API changes
- Configuration changes
- Breaking changes

**Encouraged:**
- Bug fixes affecting usage
- Performance improvements
- Architecture changes

### Documentation Locations

```
# User-facing docs
README.md               # Overview, quick start
docs/*.md               # Feature guides
Wiki                    # Comprehensive guides

# Developer docs
Architecture.md         # System design
API-Reference.md        # API documentation
CONTRIBUTING.md         # This file
```

### Writing Good Docs

**DO:**
- ✅ Use clear, simple language
- ✅ Include code examples
- ✅ Explain "why" not just "how"
- ✅ Add screenshots for UI features
- ✅ Keep docs up to date

**DON'T:**
- ❌ Assume knowledge
- ❌ Use jargon without explanation
- ❌ Write walls of text
- ❌ Skip edge cases
- ❌ Leave broken links

---

## 🔀 Git Workflow

### Branch Naming

```
feature/add-voice-controls
bugfix/session-timeout
docs/update-testing-guide
refactor/memory-module
```

### Commit Messages

**Format:**

```
<type>: <short description>

<optional longer description>

<optional footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting (no code change)
- `refactor`: Code restructure
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**

```
feat: add voice text-to-speech support

Implemented TTS using OpenAI API with 6 voices.
Includes auto-read mode and speed control.

Closes #42
```

```
fix: resolve session timeout bug

Sessions were expiring incorrectly due to timezone
handling. Now using UTC consistently.

Fixes #38
```

### Pull Requests

**Title**: Clear, descriptive

**Description should include:**
- What changed
- Why it changed
- How to test
- Screenshots (if UI change)
- Breaking changes (if any)
- Related issues

**Example:**

```markdown
## What Changed
Added voice text-to-speech feature with OpenAI integration.

## Why
Users requested ability to listen to responses (#42).

## How to Test
1. Configure OpenAI API key
2. Navigate to Settings → Voice
3. Select a voice and test
4. Enable auto-read in chat
5. Send message and hear response

## Screenshots
[Screenshot of voice settings panel]

## Breaking Changes
None

## Related Issues
Closes #42
```

---

## 🎯 Contribution Areas

### High Priority

**Backend:**
- Increase test coverage (target: 70%)
- Add Google Workspace integration
- Implement memory auto-learning
- Add conversation summarization

**Frontend:**
- Complete component test suite
- Add keyboard shortcuts
- Improve mobile responsiveness
- Add dark mode

**Documentation:**
- Add video tutorials
- Create getting-started guide
- Document deployment patterns
- Add troubleshooting FAQs

### Good First Issues

Look for issues labeled `good-first-issue`:

- Documentation improvements
- Test coverage additions
- UI polish and bug fixes
- Error message improvements

---

## 📋 Code Review Process

### What We Look For

**Functionality:**
- ✅ Code works as expected
- ✅ Edge cases handled
- ✅ No regressions

**Code Quality:**
- ✅ Follows style guide
- ✅ Clear, readable code
- ✅ No code duplication
- ✅ Good naming

**Testing:**
- ✅ Tests included
- ✅ Tests pass
- ✅ Coverage maintained

**Documentation:**
- ✅ Docs updated if needed
- ✅ Comments for complex logic
- ✅ README updated if needed

### Review Timeline

- First review: Within 3-5 days
- Follow-up: Within 2-3 days
- Merge: After approval + passing CI

---

## ❓ Questions?

- **Issues**: [GitHub Issues](https://github.com/dannxevans/theo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/dannxevans/theo/discussions)
- **Email**: See README for contact

---

## 📜 License

This project is currently private/experimental. No license has been applied yet.

---

**Last Updated**: December 29, 2025

Thank you for contributing to THEO! 🎉
