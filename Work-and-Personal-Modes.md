# Work and Personal Modes

THEO supports dual-mode operation, allowing you to maintain separate contexts, configurations, and conversations for work and personal use.

---

## 🎭 Overview

Modes provide complete separation between work and personal contexts:

- **Separate conversations** - Work and personal chat history kept apart
- **Different system prompts** - Professional vs. casual tone
- **Mode-specific providers** - Use different AI models per mode
- **Work subtabs** - Specialized interfaces for coding, emails, etc.

---

## 🔄 Switching Modes

### Via UI

Click the **mode toggle** in the sidebar:

```
Personal Mode ⟷ Work Mode
```

Current mode is highlighted and remembered across sessions.

### Via API

```bash
POST /api/mode
{
  "mode": "work"  # or "personal"
}
```

---

## 💼 Work Mode

Designed for professional tasks and productivity.

### IP-Based Access Control

Work Mode supports network-level access restrictions to ensure only authorized locations can access work content:

- **Admin-controlled IP allowlisting** - Configure which IP ranges can access Work Mode
- **CIDR notation support** - Define IP ranges using industry-standard notation (IPv4 & IPv6)
- **Personal Mode unaffected** - Restrictions only apply to Work Mode
- **Transparent feedback** - Users see their current IP and reason for denial

**Configuration:** Settings → System → General Settings → Work Mode IP Restrictions

See [[Work Mode IP Restrictions]] for complete documentation.

### UK Government OFFICIAL Classification Support

Work Mode is designed to support UK Government OFFICIAL classification requirements:

**Implemented Features:**
- ✅ **Work/Personal Separation** - Complete context isolation between modes
- ✅ **PII Redaction** - Automatic redaction of personal identifiable information
- ✅ **Audit Trail** - Comprehensive logging of all AI provider interactions
- ✅ **Action Confirmation** - Two-step approval for external actions (calendar, email)
- ✅ **Provider Health Monitoring** - Circuit breaker pattern for reliability
- ✅ **Data Encryption** - OAuth tokens and API keys encrypted at rest
- ✅ **Classification Marking** - Work mode sessions automatically marked as 'OFFICIAL'
- ✅ **Provider Risk Assessment** - Data location and suitability warnings for each AI provider
- ✅ **Classification Audit Logging** - Full accountability trail for compliance
- ✅ **IP-Based Access Control** - Network-level access restrictions for Work Mode

**Compliance Status:** THEO is **100% compliant** with UK Government OFFICIAL classification requirements.

**Key Features:**
- Work mode sessions are automatically classified as OFFICIAL
- Classification audit logs track all session creation and access
- Provider risk assessments visible in Settings → AI Providers
- Data location transparency (US vs UK hosting)
- Recommendations for UK-hosted alternatives (Azure OpenAI UK regions)

See [[Privacy]] and [[Security Best Practices]] for more details.

### Work Subtabs

Work mode includes three specialized interfaces:

**1. Conversation** (General work chat)
- Professional tone
- Task-oriented responses
- Work-specific context

**2. Code Development**
- Technical language
- Code examples prioritized
- Development tools integration

**3. Email Rewrites**
- Formal communication style
- Email drafting assistance
- Professional language polishing

### Configuring Work Mode

Navigate to **Settings → Work Mode**:

**System Prompt Override:**
```
You are a professional assistant helping with work tasks.
Be concise, accurate, and businesslike. Prioritize actionable
advice and practical solutions.
```

**Preferred Provider:**
- Select AI provider for work tasks
- Can be different from personal mode
- Example: Claude for coding, GPT for emails

**Subtab Configurations:**

Each subtab can have custom settings:

```
Code Development:
- Language: Python
- Framework: Flask
- Additional Context: "Using SQLAlchemy ORM"

Email Rewrites:
- Tone: Formal
- Length: Concise
- Style: Professional
```

---

## 🏠 Personal Mode

Designed for casual conversations and personal assistance.

### Configuring Personal Mode

Navigate to **Settings → Personal Mode**:

**System Prompt Override:**
```
You are a helpful, friendly assistant. Be conversational
and personable. Provide thorough explanations and
consider the human element in your responses.
```

**Preferred Provider:**
- Select AI provider for personal use
- Example: GPT for creative writing, Claude for analysis

---

## 🎯 Mode-Specific Features

### Separate Session History

```
Work Mode Sessions:
- "Q4 Planning Discussion"
- "Code Review for PR #123"
- "Email Draft: Client Proposal"

Personal Mode Sessions:
- "Weekend Project Ideas"
- "Recipe Suggestions"
- "Book Recommendations"
```

Sessions never mix between modes.

### Independent Memories

Memories can be mode-specific (future):

```
Work Memories:
- fact: company = TechCorp Inc.
- context: current_sprint = Authentication refactor
- preference: meeting_style = Agenda-driven

Personal Memories:
- fact: hobbies = Photography, hiking
- preference: cooking_style = Mediterranean
- goal: learn_guitar = Practice 30 min daily
```

### Different System Prompts

**Work prompt example:**
```
You are THEO, a professional AI assistant for work tasks.

Guidelines:
- Be concise and action-oriented
- Prioritize efficiency and clarity
- Use professional language
- Focus on deliverables and outcomes
- Avoid casual expressions

When helping with:
- Code: Provide production-ready, well-documented solutions
- Emails: Use formal, professional tone
- Planning: Focus on measurable objectives
```

**Personal prompt example:**
```
You are THEO, a friendly AI assistant for personal conversations.

Guidelines:
- Be warm and conversational
- Provide thorough explanations
- Consider emotional context
- Use natural, casual language
- Encourage exploration and creativity

When helping with:
- Learning: Use analogies and examples
- Projects: Suggest creative approaches
- Decisions: Consider personal values and preferences
```

---

## 🔧 Configuration

### Setting Mode Preferences

**1. System Prompt:**

Navigate to **Settings → [Mode] Mode → System Prompt Override**:

- Leave blank to use global system prompt
- Provide custom prompt for mode-specific behavior
- Supports markdown formatting
- Maximum 2000 characters

**2. Provider Preference:**

Navigate to **Settings → [Mode] Mode → Preferred Provider**:

- Select from configured AI providers
- Overrides intent-based routing
- Falls back to routing rules if unhealthy

**3. Work Subtab Config:**

Navigate to **Settings → Work Mode → Subtab Configuration**:

Select subtab (Conversation/Code/Email):

```
Code Development:
- Programming Language: [dropdown]
- Framework: [text input]
- Additional Context: [textarea]

Email Rewrites:
- Default Tone: Formal | Casual | Neutral
- Default Length: Brief | Standard | Detailed
- Signature: [text input]
```

---

## 💡 Use Cases

### Scenario 1: Freelance Developer

**Work Mode:**
- Code development for clients
- Professional email communication
- Project planning and estimates
- Client meeting prep

**Personal Mode:**
- Learning new technologies
- Side project development
- Technical article writing
- Community engagement

### Scenario 2: Product Manager

**Work Mode:**
- Sprint planning conversations
- Stakeholder communication
- Product roadmap development
- Team coordination

**Personal Mode:**
- Career development
- Book summaries
- Personal finance planning
- Creative writing

### Scenario 3: Student

**Work Mode:**
- Coursework assistance
- Research paper writing
- Study planning
- Assignment help

**Personal Mode:**
- Personal projects
- Hobby exploration
- Social event planning
- Entertainment recommendations

---

## 🎓 Best Practices

### Mode Selection

**Use Work Mode for:**
- Professional email drafting
- Code development for work/clients
- Work-related planning
- Team collaboration tasks
- Client-facing content

**Use Personal Mode for:**
- Learning and exploration
- Personal projects
- Creative endeavors
- Casual conversation
- Entertainment and hobbies

### System Prompt Tips

**Do:**
- Define clear tone and style
- Specify domain expertise
- Set response format expectations
- Include mode-specific guidelines

**Don't:**
- Make prompts too restrictive
- Copy the same prompt for both modes
- Include sensitive information
- Make prompts overly long (>500 words)

### Provider Selection

**Consider:**
- **Cost**: Cheaper models for casual use
- **Capability**: Best models for critical work
- **Speed**: Faster models for quick questions
- **Specialty**: Match provider strengths to use case

**Example Strategy:**
```
Work Mode:
- Coding: Claude Sonnet 4.5 (best at code)
- Emails: GPT-4 (better at formal writing)
- General: Claude Haiku (fast and cheap)

Personal Mode:
- Everything: GPT-4 (good general purpose)
```

---

## 🔄 Migration Between Modes

### Moving a Session (Manual)

1. Export session from Settings → Sessions
2. Switch to target mode
3. Create new session
4. Copy conversation manually

### Copying Configuration

1. View source mode settings
2. Note system prompt and preferences
3. Switch to target mode
4. Apply similar configuration

---

## 🐛 Troubleshooting

### Wrong Mode Active

**Symptom**: Conversation uses wrong tone or context

**Solutions:**
1. Check mode indicator in sidebar
2. Click mode toggle to switch
3. Verify mode persists after refresh
4. Clear browser cache if mode doesn't save

### System Prompt Not Applied

**Symptom**: Responses don't match configured prompt

**Solutions:**
1. Verify system prompt is saved
2. Start new session (prompts apply per-session)
3. Check for global prompt override
4. Ensure prompt is under character limit

### Subtab Config Ignored

**Symptom**: Code/email subtab doesn't use custom config

**Solutions:**
1. Verify in correct work subtab
2. Check config is saved
3. Start new session
4. Confirm active mode is "work"

### Sessions Mixed

**Symptom**: See personal sessions in work mode

**Solutions:**
1. Check database for session mode field
2. Verify UI filters by mode
3. Report bug if persistent
4. Use session export/import to clean up

---

## 📖 Related Documentation

- [[Configuration]] - Global and mode-specific settings
- [[Multi-Model Routing]] - Provider selection
- [[Architecture]] - Mode implementation details
- [[API Reference]] - Mode endpoints

---

## 🔗 Code References

**Backend:**
- `backend/core/memory/modes.py` - Mode configuration storage
- `backend/routes/mode_routes.py` - Mode API endpoints
- `backend/core/context.py` - Mode-aware context building

**Frontend:**
- `frontend/src/components/settings/WorkModeSettings.svelte`
- `frontend/src/components/settings/PersonalModeSettings.svelte`
- `frontend/src/components/Chat.svelte` - Mode-aware chat interface

**Database:**
- `sessions.mode` - Session mode field
- `mode_settings` - Mode configurations
- `work_mode_subtab_config` - Subtab settings

---

**Last Updated**: December 29, 2025
