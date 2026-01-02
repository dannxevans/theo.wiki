# Chat Controls

**Status**: ✅ Production Ready
**Version**: 1.0
**Last Updated**: January 2, 2026

## Overview

Chat Controls provide users with intuitive UI controls to interact with AI agent messages directly in the chat interface. Instead of typing commands, users can click buttons to perform actions like regenerating responses, editing messages, or providing feedback.

### Key Features

- 🔄 **Regenerate Response**: Re-run the same query with fresh LLM call
- ✏️ **Edit Message**: Modify user message and regenerate response
- 📋 **Copy to Clipboard**: Copy AI response text
- 👍/👎 **Feedback**: Rate responses (stores in database for future analysis)
- 🎯 **Context-Aware**: Only shown on AI messages, not user messages

---

## User Interface

### Control Bar

Located at the bottom of each AI message:

```
┌─────────────────────────────────────────────────┐
│  AI Response Text Here                          │
│                                                  │
│  [Regenerate] [Edit] [Copy] [👍] [👎]           │
└─────────────────────────────────────────────────┘
```

### Button States

**Regenerate**:
- Icon: 🔄 (refresh/rotate)
- Hover: "Regenerate response"
- Action: Re-runs query with same prompt
- Loading: Shows spinner during regeneration

**Edit**:
- Icon: ✏️ (pencil/edit)
- Hover: "Edit message"
- Action: Opens edit modal/inline edit
- State: Disabled during message generation

**Copy**:
- Icon: 📋 (clipboard)
- Hover: "Copy to clipboard"
- Action: Copies response text
- Feedback: Tooltip shows "Copied!" for 2 seconds

**Thumbs Up**:
- Icon: 👍
- Hover: "Good response"
- Action: Records positive feedback
- State: Highlighted if already rated positive

**Thumbs Down**:
- Icon: 👎
- Hover: "Poor response"
- Action: Records negative feedback
- State: Highlighted if already rated negative

---

## Implementation

### Frontend Component

**File**: `frontend/src/components/chat/ChatMessage.svelte`

```svelte
{#if message.sender === 'theo'}
  <div class="message-controls">
    <button
      class="control-btn"
      on:click={() => regenerateMessage(message.id)}
      disabled={isRegenerating}
    >
      {#if isRegenerating}
        <span class="spinner"></span>
      {:else}
        🔄
      {/if}
      Regenerate
    </button>

    <button
      class="control-btn"
      on:click={() => editMessage(message.id)}
    >
      ✏️ Edit
    </button>

    <button
      class="control-btn"
      on:click={() => copyToClipboard(message.text)}
    >
      📋 Copy
    </button>

    <button
      class="control-btn feedback-btn"
      class:active={message.feedback === 'positive'}
      on:click={() => provideFeedback(message.id, 'positive')}
    >
      👍
    </button>

    <button
      class="control-btn feedback-btn"
      class:active={message.feedback === 'negative'}
      on:click={() => provideFeedback(message.id, 'negative')}
    >
      👎
    </button>
  </div>
{/if}
```

### CSS Styling

```css
.message-controls {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--border-primary);
}

.control-btn {
  padding: 0.375rem 0.75rem;
  font-size: 0.875rem;
  background: var(--bg-secondary);
  border: 1px solid var(--border-primary);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: all 0.2s;
}

.control-btn:hover {
  background: var(--bg-tertiary);
  border-color: var(--theo-blue);
}

.control-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.feedback-btn.active {
  background: var(--theo-blue);
  color: white;
  border-color: var(--theo-blue);
}

.spinner {
  display: inline-block;
  width: 12px;
  height: 12px;
  border: 2px solid var(--text-tertiary);
  border-top-color: var(--theo-blue);
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

---

## Backend API

### Regenerate Message

**Endpoint**: `POST /api/message/{message_id}/regenerate`

**Request**:
```json
{
  "session_id": "abc123"
}
```

**Response**:
```json
{
  "message_id": 456,
  "text": "Regenerated response text...",
  "provider": "anthropic",
  "model": "claude-sonnet-4.5",
  "timestamp": "2026-01-02T12:00:00Z"
}
```

**Process**:
1. Fetch original user message from database
2. Re-run through routing system with same context
3. Generate new AI response
4. Store new message in database
5. Stream response via SSE to frontend
6. Return new message ID

### Edit Message

**Endpoint**: `PUT /api/message/{message_id}/edit`

**Request**:
```json
{
  "new_text": "Updated user message text",
  "session_id": "abc123"
}
```

**Response**:
```json
{
  "user_message_id": 123,
  "ai_message_id": 456,
  "updated_text": "Updated user message text",
  "ai_response": "AI response to updated message..."
}
```

**Process**:
1. Update user message text in database
2. Re-run through routing system with updated text
3. Generate new AI response
4. Store both updated messages
5. Return new message IDs

### Provide Feedback

**Endpoint**: `POST /api/message/{message_id}/feedback`

**Request**:
```json
{
  "feedback_type": "positive",  // or "negative"
  "session_id": "abc123",
  "comment": "Very helpful response"  // optional
}
```

**Response**:
```json
{
  "success": true,
  "message_id": 456,
  "feedback_type": "positive",
  "timestamp": "2026-01-02T12:00:00Z"
}
```

**Database Storage**:
```sql
CREATE TABLE message_feedback (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    message_id INTEGER NOT NULL,
    session_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    feedback_type TEXT CHECK(feedback_type IN ('positive', 'negative')),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (message_id) REFERENCES turns(id)
);
```

---

## Features Detail

### 1. Regenerate Response

**Purpose**: Get a fresh AI response for the same query.

**Use Cases**:
- Response was cut off or incomplete
- Want a different perspective or format
- Response had factual errors
- Testing consistency across models

**Behavior**:
- Uses same prompt/context as original message
- May use different model if routing logic changed
- Preserves conversation history
- Original response remains in database (for comparison)

**Example**:
```
User: "Summarize my emails"
AI: "You have 3 unread emails..."

[User clicks Regenerate]

AI: "Here's a summary of your 3 unread emails:
     1. Project update from...
     2. Meeting invitation...
     3. Expense report reminder..."
```

### 2. Edit Message

**Purpose**: Modify user message and get new response.

**Use Cases**:
- Typo in original message
- Want to refine query
- Add more context or constraints
- Change action parameters

**Behavior**:
- Opens inline text editor
- Shows original message text
- Saves on Enter or Save button
- Discards original AI response
- Generates new response

**Example**:
```
User: "What's the weather?"

[User clicks Edit, changes to:]

User: "What's the weather at work?"
AI: "Weather in Salford: 3°C, clear sky..."
```

### 3. Copy to Clipboard

**Purpose**: Copy AI response text for use elsewhere.

**Use Cases**:
- Share response with colleague (email, Slack)
- Paste into document/notes
- Save for future reference
- Extract code snippets

**Behavior**:
- Copies plain text (removes formatting)
- Shows "Copied!" tooltip for 2 seconds
- Preserves line breaks and structure
- Strips emoji/icons if configured

**Example**:
```
AI: "Here's a Python function for..."

[User clicks Copy]

Clipboard: "Here's a Python function for...
def my_function():
    ..."
```

### 4. Feedback (Thumbs Up/Down)

**Purpose**: Rate response quality for analytics and improvement.

**Use Cases**:
- Indicate helpful vs unhelpful responses
- Track model/provider performance
- Identify areas for improvement
- Train future models (RLHF)

**Behavior**:
- Toggle state (click again to remove rating)
- Only one rating per message (positive OR negative)
- Stores in database immediately
- Optional comment field (future enhancement)

**Analytics Potential**:
- Response quality by provider
- Response quality by intent type
- User satisfaction trends over time
- A/B testing different models

---

## State Management

### Message State

```typescript
interface Message {
  id: number;
  session_id: string;
  sender: 'user' | 'theo';
  text: string;
  timestamp: string;
  provider?: string;
  model?: string;
  feedback?: 'positive' | 'negative' | null;
  metadata?: {
    regenerated_from?: number;  // Original message ID
    edited_from?: string;       // Original text
  };
}
```

### Control State

```typescript
interface ControlState {
  isRegenerating: boolean;
  isEditing: boolean;
  copyStatus: 'idle' | 'copying' | 'copied';
  feedbackSubmitting: boolean;
}
```

---

## User Experience

### Regeneration Flow

1. User clicks "Regenerate" button
2. Button shows spinner, disabled
3. Frontend sends POST to `/api/message/{id}/regenerate`
4. Backend re-runs query through routing system
5. Response streams via SSE
6. New message appended to chat
7. Button returns to normal state

**Expected Time**: 1-3 seconds

### Edit Flow

1. User clicks "Edit" button
2. Message text becomes editable input
3. User modifies text
4. User clicks "Save" or presses Enter
5. Frontend sends PUT to `/api/message/{id}/edit`
6. Backend updates message and generates new response
7. Response streams via SSE
8. Updated message + new response replace original
9. Editor closes

**Expected Time**: 2-4 seconds (after user finishes editing)

### Copy Flow

1. User clicks "Copy" button
2. `navigator.clipboard.writeText()` called
3. Button text changes to "Copied!" with checkmark
4. After 2 seconds, button returns to "Copy"

**Expected Time**: <100ms

### Feedback Flow

1. User clicks thumbs up or down
2. Button highlights immediately (optimistic UI)
3. Frontend sends POST to `/api/message/{id}/feedback`
4. On success, state persists
5. On failure, reverts and shows error toast

**Expected Time**: <500ms

---

## Accessibility

### Keyboard Navigation

All controls are keyboard accessible:
- `Tab`: Navigate between controls
- `Enter`/`Space`: Activate button
- `Esc`: Close edit mode

### Screen Reader Support

```html
<button
  aria-label="Regenerate response"
  title="Re-run this query to get a fresh response"
>
  🔄 Regenerate
</button>

<button
  aria-label="Edit message"
  title="Modify your message and get a new response"
>
  ✏️ Edit
</button>

<button
  aria-label="Copy response to clipboard"
  title="Copy this response text"
>
  📋 Copy
</button>

<button
  aria-label="Rate response as helpful"
  aria-pressed={message.feedback === 'positive'}
>
  👍
</button>
```

### Focus Management

- Controls receive focus after message loads
- Edit mode auto-focuses text input
- After edit, focus returns to control bar
- Regenerate maintains focus on button

---

## Performance Considerations

### Regeneration

**Optimizations**:
- Reuse cached context where possible
- Parallel API calls for independent actions
- Stream response for progressive rendering

**Limits**:
- Max 5 regenerations per message (prevent abuse)
- Rate limit: 1 regeneration per 5 seconds

### Database Impact

**Per Message**:
- 1 INSERT for new AI message
- 1 UPDATE if user message edited
- 1 INSERT for feedback (if provided)

**Indexes Required**:
```sql
CREATE INDEX idx_turns_session_timestamp ON turns(session_id, created_at);
CREATE INDEX idx_feedback_message ON message_feedback(message_id);
```

---

## Analytics & Reporting

### Feedback Metrics

**Dashboard Queries**:

```sql
-- Overall satisfaction rate
SELECT
  feedback_type,
  COUNT(*) as count,
  COUNT(*) * 100.0 / SUM(COUNT(*)) OVER() as percentage
FROM message_feedback
GROUP BY feedback_type;

-- Satisfaction by provider
SELECT
  t.provider,
  mf.feedback_type,
  COUNT(*) as count
FROM message_feedback mf
JOIN turns t ON mf.message_id = t.id
GROUP BY t.provider, mf.feedback_type;

-- Satisfaction by intent
SELECT
  t.intent,
  mf.feedback_type,
  COUNT(*) as count
FROM message_feedback mf
JOIN turns t ON mf.message_id = t.id
WHERE t.intent IS NOT NULL
GROUP BY t.intent, mf.feedback_type;
```

### Regeneration Metrics

```sql
-- Messages with multiple regenerations
SELECT
  session_id,
  COUNT(*) as regeneration_count
FROM turns
WHERE metadata LIKE '%regenerated_from%'
GROUP BY session_id
HAVING regeneration_count > 2;

-- Most regenerated queries
SELECT
  original.text as original_query,
  COUNT(regen.id) as regeneration_count
FROM turns original
JOIN turns regen ON regen.metadata LIKE '%"regenerated_from":' || original.id || '%'
GROUP BY original.id
ORDER BY regeneration_count DESC
LIMIT 10;
```

---

## Error Handling

### Regeneration Errors

**Scenario**: LLM API fails during regeneration

**Handling**:
```javascript
try {
  const response = await fetch(`/api/message/${id}/regenerate`);
  if (!response.ok) throw new Error('Regeneration failed');
  // Handle success
} catch (error) {
  showToast('Failed to regenerate response. Please try again.', 'error');
  // Revert button state
}
```

**User Experience**:
- Error toast appears
- Button returns to normal state
- Original message remains unchanged

### Edit Errors

**Scenario**: Empty message after edit

**Handling**:
```javascript
if (!newText.trim()) {
  showToast('Message cannot be empty', 'warning');
  return;
}
```

**Scenario**: Network error during save

**Handling**:
- Show error toast
- Keep edit mode open
- Allow user to retry or cancel

### Copy Errors

**Scenario**: Clipboard API not available (older browsers)

**Handling**:
```javascript
if (!navigator.clipboard) {
  // Fallback to execCommand
  const textarea = document.createElement('textarea');
  textarea.value = text;
  document.body.appendChild(textarea);
  textarea.select();
  document.execCommand('copy');
  document.body.removeChild(textarea);
}
```

### Feedback Errors

**Scenario**: Feedback submission fails

**Handling**:
- Show error toast
- Revert button state (remove highlight)
- Allow retry

---

## Testing

### Unit Tests

```javascript
describe('ChatControls', () => {
  it('regenerates message on button click', async () => {
    const { getByRole } = render(ChatMessage, { message });
    const button = getByRole('button', { name: /regenerate/i });

    await fireEvent.click(button);

    expect(regenerateMessage).toHaveBeenCalledWith(message.id);
  });

  it('copies message text to clipboard', async () => {
    const { getByRole } = render(ChatMessage, { message });
    const button = getByRole('button', { name: /copy/i });

    await fireEvent.click(button);

    expect(navigator.clipboard.writeText).toHaveBeenCalledWith(message.text);
  });

  it('submits positive feedback', async () => {
    const { getByRole } = render(ChatMessage, { message });
    const button = getByRole('button', { name: /helpful/i });

    await fireEvent.click(button);

    expect(fetch).toHaveBeenCalledWith(
      `/api/message/${message.id}/feedback`,
      expect.objectContaining({
        method: 'POST',
        body: JSON.stringify({ feedback_type: 'positive' })
      })
    );
  });
});
```

### Integration Tests

```python
def test_regenerate_message_endpoint():
    """Test message regeneration API endpoint."""
    # Create original message
    message_id = create_test_message(session_id, "What's the weather?")

    # Regenerate
    response = client.post(
        f'/api/message/{message_id}/regenerate',
        json={'session_id': session_id},
        headers={'Authorization': f'Bearer {token}'}
    )

    assert response.status_code == 200
    data = response.json()
    assert data['message_id'] != message_id  # New message created
    assert 'text' in data
    assert data['provider'] in ['openai', 'anthropic']
```

---

## Future Enhancements

### Planned Features

- 📝 **Edit with Suggestions**: AI suggests improvements to user query
- 🎨 **Custom Controls**: Users configure which controls to show
- 📊 **Response Comparison**: Side-by-side comparison of regenerated responses
- 🔖 **Bookmark Messages**: Save important responses for later
- 🔗 **Share Message**: Generate shareable link to message
- 📧 **Email Response**: Send AI response via email
- 🌐 **Translate Response**: Translate to different language
- 🎯 **Continue Thread**: Generate follow-up questions

### Technical Improvements

- Batch feedback API (submit multiple at once)
- Offline support for copy/feedback
- Undo regeneration
- Response versioning (track all regenerations)
- Export conversation with controls metadata

---

## Related Documentation

- [Architecture](Architecture.md) - System design
- [API Reference](API-Reference.md) - Complete API docs
- [Frontend Guide](Frontend-Guide.md) - Svelte components
- [Message Footer Attribution](Message-Footer-Attribution.md) - Provider display

---

## Changelog

### v1.0 (January 2, 2026)
- ✅ Initial release
- ✅ Regenerate, Edit, Copy, Feedback controls
- ✅ Database schema for feedback storage
- ✅ Keyboard and screen reader accessibility
- ✅ Error handling and loading states

### Known Limitations
- No support for batch operations
- Regeneration limited to last message in chain
- Feedback cannot be modified after submission
- No analytics dashboard (queries only)

---

## Support

For issues or questions:
1. Check [Error Handling](#error-handling) section
2. Review browser console for errors
3. Check backend logs: `tail -f backend.log | grep "message"`
4. Verify API endpoints are accessible
5. Open GitHub issue with reproduction steps
