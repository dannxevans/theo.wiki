# AI Providers

Configure and manage AI providers (OpenAI, Anthropic, etc.) that power THEO's conversational capabilities.

---

## 🤖 Overview

THEO supports multiple AI providers:

- **OpenAI** - GPT-4, GPT-3.5, etc.
- **Anthropic** - Claude Sonnet, Opus, Haiku
- **Mock** - Testing provider (no API calls)

---

## ➕ Adding a Provider

### Via UI

Navigate to **Settings → AI Providers**:

1. Click **"Add Provider"**
2. Fill in details:
   - **Provider ID**: Unique identifier (e.g., `openai-gpt4`)
   - **Type**: `openai`, `anthropic`, or `mock`
   - **Model**: Model name (e.g., `gpt-4`, `claude-sonnet-4.5`)
   - **API Key**: Your API key
   - **Base URL**: API endpoint (optional, uses default)
3. Click **"Save"**

### Example Configurations

**OpenAI GPT-4:**
```
Provider ID: openai-gpt4
Type: openai
Model: gpt-4
API Key: sk-...
Base URL: https://api.openai.com/v1
```

**Anthropic Claude Sonnet:**
```
Provider ID: anthropic-sonnet
Type: anthropic
Model: claude-sonnet-4.5
API Key: sk-ant-...
Base URL: (leave blank for default)
```

**Mock Provider (Testing):**
```
Provider ID: mock-test
Type: mock
Model: mock-model
API Key: (not required)
```

---

## ⚙️ Provider Configuration

### Required Fields

- **Provider ID**: Unique name for this provider instance
- **Type**: Provider implementation (`openai`, `anthropic`, `mock`)
- **Model**: Specific model to use

### Optional Fields

- **API Key**: Authentication credentials (required for real providers)
- **Base URL**: Custom API endpoint (for proxies or compatible APIs)
- **Enabled**: Toggle provider on/off without deleting

---

## 🔑 API Keys

### Getting API Keys

**OpenAI:**
1. Visit https://platform.openai.com/api-keys
2. Create new API key
3. Copy and store securely
4. Add to THEO provider configuration

**Anthropic:**
1. Visit https://console.anthropic.com/
2. Navigate to API Keys
3. Create new key
4. Copy and add to THEO

### Security Best Practices

- **Never commit** API keys to version control
- **Rotate keys** regularly
- **Use environment variables** for production deployments
- **Monitor usage** to detect unauthorized access
- **Set spending limits** on provider dashboards

---

## 📊 Provider Health Monitoring

### Health Metrics

View provider health at **Settings → Health Monitor**:

```
Provider: anthropic-sonnet
Status: Healthy ✓
Success Rate: 98.5%
Avg Latency: 1.2s
Total Requests: 324
Circuit State: CLOSED
Last Request: 2 minutes ago
```

### Circuit Breaker

**States:**

- **CLOSED**: Provider is healthy, all requests allowed
- **OPEN**: Too many failures, provider bypassed
- **HALF_OPEN**: Testing if provider recovered

**Thresholds:**

- Opens after: 5 consecutive failures
- Half-open after: 60 seconds
- Closes after: 3 successful requests

### Automatic Fallback

When a provider fails:

1. Circuit breaker opens
2. Router selects next available provider
3. Failed provider periodically tested
4. Auto-recovery when healthy again

---

## 🎯 Provider Selection

Providers are selected based on:

### 1. Forced Provider

User manually selects provider in UI:

```
[Provider Dropdown: anthropic-sonnet] ▼
```

Overrides all routing rules for that message.

### 2. Routing Rules

Intent-based routing (Settings → Routing):

```
coding → anthropic-sonnet
research → openai-gpt4
general → anthropic-haiku
```

### 3. Mode Preference

Mode-specific providers (Settings → Work/Personal Mode):

```
Work Mode → anthropic-sonnet
Personal Mode → openai-gpt4
```

### 4. Health-Based Fallback

If primary provider unhealthy:

```
Primary: anthropic-sonnet (OPEN)
↓ fallback
Secondary: openai-gpt4 (CLOSED) ✓
```

---

## 💰 Cost Management

### Estimating Costs

**OpenAI GPT-4:**
- Input: ~$0.03 per 1K tokens
- Output: ~$0.06 per 1K tokens
- Typical conversation: $0.01 - $0.05

**Anthropic Claude Sonnet:**
- Input: ~$0.003 per 1K tokens
- Output: ~$0.015 per 1K tokens
- Typical conversation: $0.001 - $0.01

### Cost Optimization

**Strategies:**

1. **Use cheaper models** for simple tasks:
   - GPT-3.5 instead of GPT-4
   - Claude Haiku instead of Sonnet

2. **Route intelligently**:
   - Expensive models for coding
   - Cheap models for general chat

3. **Monitor usage**:
   - Check Settings → Health Monitor
   - Review provider dashboards
   - Set spending alerts

4. **Optimize prompts**:
   - Shorter system prompts
   - Limit conversation history
   - Remove unnecessary context

---

## 🔧 Advanced Configuration

### Custom Base URLs

Use alternative endpoints or proxies:

```
Base URL: https://my-proxy.com/v1
```

Useful for:
- OpenAI-compatible APIs
- Corporate proxies
- Rate-limiting layers
- Cost tracking services

### Multiple Provider Instances

Add multiple instances of same provider type:

```
Provider 1: openai-gpt4-primary
Provider 2: openai-gpt4-backup
Provider 3: openai-gpt35-cheap
```

Benefits:
- Redundancy (backup keys)
- Cost tiers (cheap vs. premium)
- Rate limit distribution

### Provider Weights (Future)

Configure probability distribution:

```
anthropic-sonnet: 70%
openai-gpt4: 20%
anthropic-haiku: 10%
```

---

## 🐛 Troubleshooting

### API Key Invalid

**Symptom**: "Unauthorized" or "Invalid API key" errors

**Solutions:**
1. Verify API key copied correctly
2. Check key is active on provider dashboard
3. Ensure no extra spaces in key
4. Regenerate key if compromised
5. Check API key hasn't expired

### Provider Always Fails

**Symptom**: Circuit breaker constantly OPEN

**Solutions:**
1. Test API key with provider's playground
2. Check network connectivity
3. Verify model name is correct
4. Review provider API status page
5. Check rate limits not exceeded

### Slow Response Times

**Symptom**: High average latency

**Solutions:**
1. Check provider status page
2. Use faster model (Haiku vs. Sonnet)
3. Reduce conversation history
4. Optimize system prompt length
5. Check network latency

### Provider Not Selectable

**Symptom**: Provider doesn't appear in dropdowns

**Solutions:**
1. Verify provider is enabled
2. Check provider saved successfully
3. Refresh browser
4. Check no JavaScript errors in console

---

## 📖 Related Documentation

- [[Multi-Model Routing]] - How providers are selected
- [[Configuration]] - Global configuration settings
- [[Architecture]] - Provider architecture
- [[API Reference]] - Provider API endpoints

---

## 🔗 Code References

**Backend:**
- `backend/providers/base.py` - Abstract provider interface
- `backend/providers/openai.py` - OpenAI implementation
- `backend/providers/anthropic.py` - Anthropic implementation
- `backend/core/provider_registry.py` - Provider management
- `backend/routes/provider_routes.py` - Provider API

**Frontend:**
- `frontend/src/components/settings/AIProvidersSettings.svelte`

---

## 🌐 Provider Resources

**OpenAI:**
- [API Documentation](https://platform.openai.com/docs)
- [Pricing](https://openai.com/pricing)
- [Status Page](https://status.openai.com/)

**Anthropic:**
- [API Documentation](https://docs.anthropic.com/)
- [Pricing](https://www.anthropic.com/pricing)
- [Console](https://console.anthropic.com/)

---

**Last Updated**: December 29, 2025
