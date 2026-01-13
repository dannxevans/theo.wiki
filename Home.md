# Welcome to the THEO Wiki

THEO is a self-hosted AI assistant that intelligently routes requests to the most appropriate AI model based on intent, while maintaining conversation continuity and context across models.

## 📖 Quick Navigation

### Getting Started
- [[Quick Start Guide]] - Install and run THEO in 5 minutes
- [[Configuration]] - Configure providers, intents, and routing
- [[First Steps]] - Your first conversation with THEO

### Core Features
- [[Architecture]] - System design and components
- [[Multi-Model Routing]] - How THEO routes requests
- [[AI-Powered Intent Reasoning Layer]] - LLM-powered intent classification with conversation context (NEW - January 2026)
- [[Intelligent Multi-Service Orchestration]] - Coordinate multiple services for complex queries (NEW - January 2026, Phases 1-4 Complete) ⭐
- [[Lightweight LLM System Intent]] - Understanding the "system" intent for internal tasks
- [[Memory System]] - Structured memory and context management
- [[Work and Personal Modes]] - Dual-mode configuration
- [[Session Folders and Archiving]] - Organize sessions with custom folders and drag-and-drop (NEW)
- [[Routines]] - Multi-action workflows with intelligent consolidation (NEW)
- [[Chat Controls]] - Regenerate, edit, copy, and rate AI responses (NEW)

### Integrations
- [[Microsoft 365 Integration]] - Calendar and email management
- [[WHOOP Integration]] - Fitness tracker for sleep, recovery, and workout insights (NEW)
- [[Web Fetch Integration]] - Secure web content fetching with intelligent caching (NEW - January 2026)
- [[Proactive Notifications]] - Calendar and email awareness with background monitoring
- [[Voice Features]] - Text-to-Speech and Speech-to-Text
- [[OpenWeather Integration]] - Real-time weather data with location resolution (NEW)
- [[HERE Routing Integration]] - Traffic estimates, route planning, and geocoding (NEW)
- [[AI Providers]] - Adding and configuring AI providers
- [[Action Providers]] - External service integrations

### Development
- [[API Reference]] - Complete REST API documentation
- [[Message Footer Attribution]] - How provider/model footers are constructed and displayed
- [[Debug Console]] - Real-time and historical log viewer for debugging (NEW)
- [[Testing Guide]] - Running and writing tests
- [[Test Results]] - Current test status and failure analysis
- [[Contributing]] - How to contribute to THEO
- [[Troubleshooting]] - Common issues and solutions

### Deployment
- [[Local Development]] - Running THEO locally
- [[Docker Deployment]] - Containerized deployment
- [[AWS Infrastructure]] - Complete AWS deployment guide
- [[CloudFormation Template]] - Production-ready template
- [[Architecture Diagram]] - Detailed infrastructure diagram
- [[Database Backups]] - S3 backup and restore

### Security & Compliance
- [[User Management System]] - Multi-user support with role-based access control (NEW)
- [[Work Mode IP Restrictions]] - Network-level access control for Work Mode (NEW)
- [[Authentication]] - Login, sessions, and password management
- [[Security Best Practices]] - Hardening THEO for production
- [[Privacy]] - Data storage and privacy considerations
- [[OFFICIAL Compliance Statement]] - UK Government OFFICIAL classification certification

---

## 🚀 What is THEO?

THEO (The Helper Engine Orchestrator) is designed around the philosophy that no single AI model excels at everything. Instead, THEO allows you to:

1. **Define Intents** - Categorize different types of requests (coding, research, general chat, etc.)
2. **Route Intelligently** - Automatically send requests to the best model for each intent
3. **Maintain Context** - Preserve conversation history and user context across model switches
4. **Execute Actions** - Integrate with external services like Microsoft 365, Google Workspace, etc.
5. **Monitor Health** - Track provider performance and automatically fallback when issues occur

---

## ✨ Key Features

### Intelligent Multi-Service Orchestration (NEW - January 2026) ⭐
- **Phase 1-4 Complete**: Production-ready LLM-first orchestration system
- **Complex Query Handling**: Coordinate calendar, weather, traffic, and other services automatically
- **Smart Context Building**: LLM plans service queries → executes in parallel → synthesizes natural response
- **Action Proposals**: Suggest calendar events, tasks based on orchestrated data
- **Two-Step Confirmation**: User approval required with interactive UI cards (5-minute expiry)
- **Multi-Turn Clarification**: Request missing info (e.g., person addresses) → resume orchestration
- **Smart Location Inference**: Routes from work during work hours based on calendar context
- **Example**: "Buy groceries at Asda tomorrow" → checks availability → calculates route → proposes event → user approves → event created
- See [[Intelligent Multi-Service Orchestration]] for complete documentation

### Multi-Model Routing
- Intelligent routing based on user-defined intents
- Automatic fallback when providers fail
- Circuit breaker pattern for provider health
- Seamless model switching mid-conversation

### Voice Features
- **Text-to-Speech**: 6 premium OpenAI voices with speed control
- **Speech-to-Text**: OpenAI Whisper for accurate transcription
- **Auto-Read Mode**: Automatically read assistant responses aloud
- **Voice Controls**: Intuitive UI for recording and playback

### Microsoft 365 Integration
- **Calendar**: Read, create, update, delete events with context-aware enrichment
- **Context-Aware Planning**: Real-time weather and traffic data for calendar events
- **Email**: Read, compose, reply, send with LLM assistance
- **Tasks (To Do)**: Read, create, complete tasks with LLM summarization (NEW - January 2026)
- **Proactive Notifications**: Background monitoring for calendar reminders and important emails
- **OAuth 2.0**: Secure authentication with automatic token refresh
- **Routine Integration**: Tasks available in automated workflows alongside calendar and email

### Memory & Context
- Structured memory (facts, preferences, goals, context)
- Relevance scoring with time-based decay
- Pinned memories always included in prompts
- Session summaries for long conversations

### Work/Personal Modes
- Dual-mode system with separate configurations
- Work subtabs: Conversation, Code Development, Email Rewrites
- Mode-specific system prompts and provider preferences
- **IP-based access control** for Work Mode (admin-configurable)
- **100% UK Government OFFICIAL classification compliant**

### Session Folders and Archiving (NEW - v1.1)
- **Custom Folders**: Organize sessions by project, topic, or client
- **Archive System**: Built-in Archive folder for old conversations
- **Drag-and-Drop**: Move sessions between folders with intuitive drag-and-drop
- **Collapsible Folders**: Expand/collapse folders to manage screen space
- **State Persistence**: Folder collapsed states saved per user
- **One-Click Archive**: Archive button on every chat item
- **Time Groupings**: TODAY, YESTERDAY, EARLIER labels within folders

### Routines (NEW - v1.0)
- **Multi-Action Workflows**: Bundle 3-5 actions into single trigger phrase
- **Location Resolution**: Automatically resolves "home" and "work" from memory
- **Intelligent Consolidation**: LLM formats results into cohesive response
- **17+ Action Types**: Weather, routing, calendar, email, tasks, WHOOP, custom LLM prompts
- **Real-time Execution**: Streams results via SSE
- **Example**: "Good Morning" → Calendar + Weather + Email + Tasks summary in one response

### Chat Controls (NEW - v1.0)
- **Regenerate**: Re-run query for fresh AI response
- **Edit Message**: Modify user message and get new response
- **Copy to Clipboard**: One-click copy of AI responses
- **Feedback**: Rate responses with 👍/👎 for analytics
- **Accessibility**: Full keyboard navigation and screen reader support

### OpenWeather Integration (NEW - v1.0)
- **Current Weather**: Real-time weather data for any location worldwide
- **Location Aliases**: Automatically resolves "home" and "work" from memory facts
- **Address Parsing**: Extracts city names from full UK addresses with postcodes
- **LLM Formatting**: Conversational weather responses ("It's 3°C in Salford, dress warmly!")
- **Routine Integration**: Weather actions in multi-step workflows
- **Performance Tracking**: Success rates and latency metrics

### HERE Routing Integration (NEW - v1.0)
- **Traffic Estimates**: Real-time traffic data with delay calculations
- **Route Planning**: Distance and duration between any two locations
- **Automatic Geocoding**: Converts addresses to coordinates seamlessly
- **Location Aliases**: Resolves "home to work" queries from memory facts
- **Traffic Prediction**: Future departure times for traffic forecasting (planned)
- **Multiple Modes**: Car (default), truck, pedestrian, bicycle support
- **LLM Formatting**: Conversational routing responses with helpful suggestions
- **Routine Integration**: Routing actions in "Commute Check" and "Good Morning" workflows

### WHOOP Integration (NEW - January 2026)
- **Sleep Queries**: Performance percentage, efficiency, time in bed, wake time
- **Recovery Queries**: Recovery score (0-100%), HRV, resting heart rate, SpO2, skin temperature
- **Workout Queries**: Sport type, strain score, duration, heart rate, calories burned
- **Proactive Notifications**: Automated stress/recovery alerts, sleep summaries, workout summaries
- **Medical Guardrails**: Observational language only, no medical advice or diagnosis
- **LLM Processing**: All responses processed through lightweight LLM for natural summaries
- **Routine Integration**: 3 WHOOP actions (sleep, recovery, workout) for automated workflows
- **OAuth 2.0**: Per-user credentials with automatic token refresh
- **Duration Fallbacks**: Multi-level extraction strategy for robust data handling

### Web Fetch Integration (NEW - January 2026)
- **HTTPS-Only Fetching**: Secure web content retrieval with SSL verification
- **Content Extraction**: Intelligent HTML parsing removes scripts, navigation, and ads
- **Multi-URL Support**: Fetch and process multiple URLs in a single request
- **Smart Caching**: 1-hour TTL cache per user reduces redundant requests
- **Rate Limiting**: 50 requests per hour per user prevents abuse
- **SSRF Protection**: Blocks private IP ranges (10.x, 192.168.x, 127.x, 169.254.x, localhost)
- **Content Size Limits**: Maximum 5MB per page prevents memory exhaustion
- **LLM Summarization**: Automatic content summarization using system intent
- **Usage Logging**: All requests tracked for analytics and monitoring

### Action Confirmations
- Two-step approval workflow for external actions
- UI approval widgets for calendar and email operations
- Approval expiration and rejection handling

### Provider Health Monitoring
- Real-time success rate tracking
- Average latency measurements
- Cost estimation (token usage)
- Circuit breaker for automatic fallback

---

## 📊 Project Status

- **Version**: Beta (Active Development)
- **Backend**: Python 3.9+ / Flask / SQLAlchemy
- **Frontend**: Svelte / Vite
- **Database**: SQLite with S3 backup support
- **Tests**: 812 backend tests passing (1 skipped) - 99.88% success rate
- **Coverage**: 50.27% backend coverage
- **Frontend Tests**: Removed (were causing more issues than value)
- See [[Test Results]] for detailed test status

---

## 🗂️ Documentation Structure

This wiki is organized into the following sections:

### For Users
- Setup and configuration guides
- Feature documentation
- Integration tutorials
- Troubleshooting

### For Developers
- Architecture documentation
- API reference
- Testing guides
- Contributing guidelines

### For Operators
- Deployment guides
- Security hardening
- Backup and restore
- Monitoring and maintenance

---

## 🤝 Community

- **Issues**: [GitHub Issues](https://github.com/dannxevans/theo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/dannxevans/theo/discussions)
- **Author**: Danny Black

---

## 📜 License

This project is currently private/experimental. No license has been applied yet.

---

**Last Updated**: January 13, 2026

Navigate using the sidebar or search for specific topics using the search bar above.