# Memory System

THEO's structured memory system stores and retrieves contextual information about users, providing personalized and context-aware responses.

---

## 🧠 Overview

The memory system allows THEO to remember:

- **Facts**: Objective information about you
- **Preferences**: Your likes, dislikes, and choices
- **Goals**: Your objectives and aspirations
- **Context**: Current projects and situations

---

## 📊 Memory Types

### Facts

Objective, verifiable information:

```
Type: fact
Key: name
Value: John Doe

Type: fact
Key: location
Value: San Francisco, CA

Type: fact
Key: occupation
Value: Software Engineer at TechCorp
```

### Preferences

Your likes, dislikes, and choices:

```
Type: preference
Key: programming_language
Value: Python

Type: preference
Key: communication_style
Value: Direct and concise

Type: preference
Key: timezone
Value: America/Los_Angeles
```

### Goals

Current objectives and aspirations:

```
Type: goal
Key: learn_rust
Value: Master Rust programming by Q2 2026

Type: goal
Key: launch_product
Value: Ship MVP by March 2026
```

### Context

Temporary situational information:

```
Type: context
Key: current_project
Value: Building AI assistant integration

Type: context
Key: debugging_issue
Value: Authentication timeout on production
```

---

## ⚙️ Managing Memories

### Viewing Memories

Navigate to **Settings → Memory**:

- View all memories by type
- Filter by pinned/unpinned
- Sort by relevance score
- Search by keyword

### Creating Memories

**Manual Creation:**

1. Go to **Settings → Memory**
2. Click **"Add Memory"**
3. Fill in:
   - **Type**: fact, preference, goal, or context
   - **Key**: Short identifier
   - **Value**: The information to remember
   - **Pinned**: Always include in context
4. Click **"Save"**

**Automatic Creation:**

THEO can learn from conversations (upcoming feature):
- "Remember that I prefer TypeScript"
- "My name is Alice"
- "I'm working on a mobile app"

### Updating Memories

1. Navigate to **Settings → Memory**
2. Find the memory to update
3. Click **"Edit"**
4. Modify key or value
5. Click **"Save"**

### Deleting Memories

1. Navigate to **Settings → Memory**
2. Find the memory to delete
3. Click **"Delete"**
4. Confirm deletion

---

## 📌 Pinned Memories

Pinned memories are **always included** in conversation context, regardless of relevance.

### When to Pin

Pin memories that are:

- **Always relevant** (name, role, preferences)
- **Critical context** (current project, key goals)
- **Frequently referenced** (team members, tech stack)

### Managing Pins

**To Pin:**
1. Find memory in Settings → Memory
2. Toggle **"Pinned"** to ON
3. Memory automatically saves

**To Unpin:**
1. Find pinned memory
2. Toggle **"Pinned"** to OFF
3. Memory becomes relevance-scored

**Best Practice:** Keep pinned memories under 10-15 items to avoid context bloat.

---

## 🎯 Relevance Scoring

Non-pinned memories are scored for relevance to each query:

### Scoring Algorithm

```python
def calculate_relevance(memory, query):
    score = 0

    # Keyword matching
    if memory.key in query.lower():
        score += 0.5

    if memory.value.lower() in query.lower():
        score += 0.3

    # Recency (time-based decay)
    days_old = (now - memory.created_at).days
    recency_factor = 1.0 / (1 + days_old * 0.1)
    score *= recency_factor

    return score
```

### Top-K Selection

For each query, THEO:

1. Scores all non-pinned memories
2. Selects top 10 most relevant
3. Combines with pinned memories
4. Includes in conversation context

**Example:**

```
Query: "How should I structure my Python project?"

Relevant memories selected:
1. preference: programming_language = Python (score: 0.8)
2. fact: occupation = Software Engineer (score: 0.3)
3. context: current_project = API refactoring (score: 0.5)
```

---

## 🔄 Memory Lifecycle

### Creation

Memories are created when:

1. User manually adds via Settings
2. THEO infers from conversation (future)
3. External integrations provide data (future)

### Storage

```
Database: SQLite (theo.db)
Table: memories
Fields:
  - id (primary key)
  - user_id (foreign key)
  - type (fact|preference|goal|context)
  - key (string)
  - value (text)
  - score (float, default: 1.0)
  - is_pinned (boolean)
  - created_at (timestamp)
  - updated_at (timestamp)
```

### Retrieval

Memories are retrieved:

- **Per query** - Relevant memories for context
- **On demand** - Settings → Memory view
- **Bulk operations** - Export/import (future)

### Deletion

Memories can be:

- **Soft deleted** - Marked inactive (future)
- **Hard deleted** - Permanently removed (current)
- **Auto-expired** - Context memories after N days (future)

---

## 💡 Use Cases

### Personal Assistant

```
Memories:
- fact: name = Alice Chen
- fact: role = Product Manager
- preference: communication_style = Detailed with examples
- goal: improve_team_productivity = Reduce meeting overhead

THEO uses these to:
- Address you by name
- Provide PM-relevant insights
- Give detailed explanations
- Suggest productivity improvements
```

### Development Work

```
Memories:
- preference: language = Rust
- context: current_project = Building CLI tool
- context: tech_stack = Rust, Tokio, Clap
- goal: ship_v1 = Release by end of month

THEO uses these to:
- Provide Rust-specific code examples
- Reference your CLI tool project
- Suggest relevant libraries (Tokio, Clap)
- Keep timeline in mind
```

### Learning

```
Memories:
- goal: learn_machine_learning = Master ML fundamentals
- context: current_course = Andrew Ng's ML course
- preference: learning_style = Hands-on with projects

THEO uses these to:
- Tailor explanations to your course
- Suggest practical projects
- Align responses with course content
```

---

## 🎓 Best Practices

### Memory Organization

**Good:**
```
Type: preference
Key: editor
Value: VS Code with Vim keybindings

Type: context
Key: current_bug
Value: Race condition in worker pool causing deadlocks
```

**Bad:**
```
Type: fact
Key: stuff
Value: I like coding and also my editor is vscode

Type: preference
Key: misc
Value: various things about my workflow
```

### Key Naming

- **Be specific**: `programming_language` not `lang`
- **Use underscores**: `team_size` not `teamSize`
- **Consistent case**: Always lowercase
- **Descriptive**: `communication_style` not `style`

### Value Content

- **Be concise**: Short, focused values
- **Avoid redundancy**: Don't repeat the key
- **Use context types**: For temporary info
- **Update regularly**: Keep current

### Pinning Strategy

**Pin these:**
- Your name and role
- Primary programming language
- Key preferences (communication style)
- Critical ongoing context

**Don't pin:**
- Temporary debugging context
- One-off preferences
- Historical information
- Rarely-used facts

---

## 🔧 Advanced Features

### Memory Search

Search memories by keyword:

1. Go to **Settings → Memory**
2. Use search box at top
3. Matches against key and value
4. Results filter in real-time

### Bulk Operations

**Export memories** (future):
```bash
GET /api/memories/export
```

**Import memories** (future):
```bash
POST /api/memories/import
Body: { "memories": [...] }
```

### Memory Analytics

View memory usage:

- Total memories by type
- Pinned vs. unpinned ratio
- Most frequently retrieved
- Last accessed timestamps

---

## 🐛 Troubleshooting

### THEO Doesn't Remember

**Symptom**: Information not recalled in conversation

**Solutions:**
1. Check memory exists in Settings → Memory
2. Verify memory is pinned (if should always be included)
3. Try exact keyword from memory in query
4. Check memory score (should be > 0)
5. Verify memory user_id matches current user

### Too Much Context

**Symptom**: Responses reference irrelevant information

**Solutions:**
1. Unpin rarely-used memories
2. Delete outdated context memories
3. Use more specific keys
4. Reduce total memory count (keep under 50)

### Relevance Score Too Low

**Symptom**: Important memory never retrieved

**Solutions:**
1. Pin the memory for critical context
2. Use keywords from memory in queries
3. Update memory value to match query terms
4. Increase memory score manually (future)

---

## 📖 Related Documentation

- [[Configuration]] - Memory settings
- [[Architecture]] - Memory store implementation
- [[API Reference]] - Memory endpoints
- [[Privacy]] - Data storage and retention

---

## 🔗 Code References

**Backend:**
- `backend/core/memory/store.py` - Main MemoryStore class
- `backend/core/memory/memories.py` - Memory CRUD operations
- `backend/core/context.py` - Context building with memories
- `backend/routes/memory_routes.py` - Memory API endpoints

**Database:**
- `backend/core/memory/schema.py` - Memory table schema

**Frontend:**
- `frontend/src/components/settings/MemorySettings.svelte` - Memory management UI

---

**Last Updated**: December 29, 2025
