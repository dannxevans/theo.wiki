# Web Fetch Integration

> **Fetch and process web content with built-in security controls and intelligent caching**

## 📖 Overview

The Web Fetch integration enables THEO to fetch, extract, and summarize content from web pages. This feature includes comprehensive security controls to prevent SSRF attacks, intelligent caching to reduce redundant requests, and LLM-powered content summarization for natural responses.

**Added in**: January 2026 (PR #362 / commit b3fb9b6)

---

## ✨ Features

### Core Capabilities
- **HTTPS-Only Fetching**: Only HTTPS URLs are supported for security
- **Content Extraction**: Intelligent HTML parsing with noise removal (scripts, navigation, ads)
- **Multi-URL Support**: Fetch and process multiple URLs in a single request
- **Smart Caching**: 1-hour TTL cache per user to reduce redundant fetches
- **Rate Limiting**: 50 requests per hour per user to prevent abuse
- **LLM Summarization**: Automatic content summarization using system intent

### Security Controls
- **Private IP Blocking**: Prevents SSRF attacks by blocking:
  - `10.0.0.0/8` (Private networks)
  - `172.16.0.0/12` (Private networks)
  - `192.168.0.0/16` (Private networks)
  - `127.0.0.0/8` (Loopback)
  - `169.254.0.0/16` (Link-local & Cloud metadata)
  - `localhost` and `0.0.0.0` (Blocked domains)
- **Content Size Limits**: Maximum 5MB per page to prevent memory exhaustion
- **Request Timeouts**: 10-second timeout to prevent hanging requests
- **SSL Verification**: All requests verify SSL certificates

### Performance Features
- **Per-User Caching**: Cache entries are isolated by user for privacy
- **Automatic Cleanup**: Script to remove expired cache entries
- **Database Indexing**: Optimized queries with url_hash, user_id, and expires_at indexes
- **Usage Logging**: All requests logged to `feature_provider_usage_logs` for analytics

---

## 🚀 Quick Start

### Basic Usage

Simply paste a URL in your message to THEO:

```
https://example.com/article
```

Or ask THEO to fetch a specific page:

```
Can you fetch https://example.com/article and summarize it?
```

### Multiple URLs

You can fetch multiple URLs at once:

```
Compare these two articles:
https://example.com/article1
https://example.com/article2
```

---

## 🔧 Configuration

### No User Configuration Required

The Web Fetch feature works out of the box with no API keys or configuration. It's automatically enabled for all users.

### System Configuration

Administrators can configure these settings in `backend/core/web_fetch_service.py`:

```python
# Security Configuration
REQUEST_TIMEOUT = 10  # seconds
MAX_CONTENT_SIZE = 5 * 1024 * 1024  # 5MB
USER_AGENT = 'THEO-Assistant/1.0 (Web Fetch; +https://prod.duckyfuzz.uk)'
CACHE_TTL_SECONDS = 3600  # 1 hour
RATE_LIMIT_WINDOW_HOURS = 1
RATE_LIMIT_MAX_REQUESTS = 50
```

---

## 📐 Architecture

### Intent Classification

The `web_fetch` intent is triggered when:
1. A URL pattern is detected in the message (`https?://...`)
2. Fetch-related keywords are present: "fetch", "get", "read", "retrieve", "load", "open", "show me", "summarize", etc.

Confidence scoring:
- **0.95**: URL + explicit keyword (e.g., "fetch https://...")
- **0.80**: URL present without keyword (assumed intent)

### Request Flow

```
User Message with URL
    ↓
Intent Classifier detects "web_fetch"
    ↓
Router → WebFetchService
    ↓
Rate Limit Check (50/hour)
    ↓
URL Validation (HTTPS, not private IP)
    ↓
Cache Check (by url_hash + user_id)
    ↓
├─ Cache Hit → Return cached content
└─ Cache Miss → Fetch from web
       ↓
   HTTP Request (10s timeout, 5MB limit)
       ↓
   HTML Content Extraction
       ↓
   Store in Cache (1 hour TTL)
       ↓
   Format for LLM
       ↓
   System LLM Summarization
       ↓
   Return to User
```

### Database Schema

**Table: `web_fetch_cache`**

Created in migration `032_add_web_fetch_cache.py`:

```sql
CREATE TABLE web_fetch_cache (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    url TEXT NOT NULL,
    url_hash TEXT NOT NULL,
    title TEXT,
    content TEXT NOT NULL,
    metadata TEXT,  -- JSON: {word_count, content_length}
    fetched_at DATETIME NOT NULL,
    expires_at DATETIME NOT NULL,
    content_hash TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Indexes for performance
CREATE INDEX idx_web_fetch_cache_user_id ON web_fetch_cache(user_id);
CREATE INDEX idx_web_fetch_cache_url_hash ON web_fetch_cache(url_hash);
CREATE INDEX idx_web_fetch_cache_expires_at ON web_fetch_cache(expires_at);
```

---

## 🔍 Content Extraction

### HTML Processing

The service uses BeautifulSoup (lxml parser) to extract clean, readable content:

#### Removed Elements
- **Scripts & Styles**: `<script>`, `<style>`, `<link>`, `<meta>`
- **Embedded Content**: `<iframe>`, `<object>`, `<embed>`
- **Navigation**: `<nav>`, `<header>`, `<footer>`, `<aside>`
- **Ad Classes**: Elements with class names containing: "ad", "advertisement", "sponsored", "promo", "social-share", "comments"

#### Extracted Content
1. **Title**: From `<title>` tag or fallback to `<h1>`
2. **Description**: From `<meta name="description">`
3. **Main Content**: Prioritizes:
   - `<article>` tags
   - `<main>` tags
   - `[role="main"]` attributes
   - `.content`, `.post`, `.entry` classes
   - Fallback to `<body>`

#### Metadata
- **Word Count**: Total words in extracted content
- **Content Length**: Character count after cleaning

### Response Format

Single URL:
```
Title: Example Article
Description: This is an example article
Source: https://example.com/article
Word Count: 150

Content:
[Cleaned and extracted text content]
```

Multiple URLs:
```
Fetched 2 URL(s):

============================================================
URL 1: https://example.com
============================================================
Title: Example Article
Source: https://example.com
Word Count: 150

Content:
[Content here]

============================================================
URL 2: https://test.com
============================================================
Title: Test Article
Source: https://test.com
Word Count: 200

Content:
[Content here]
[Cached content]
```

---

## ⚙️ Advanced Features

### Caching Strategy

**Cache Key**: SHA-256 hash of URL
**Isolation**: Per-user caching for privacy
**TTL**: 1 hour from fetch time
**Invalidation**: Automatic expiration based on `expires_at`

#### Cache Cleanup Script

Run periodically via cron to remove expired entries:

```bash
python3 backend/scripts/cleanup_web_cache.py
python3 backend/scripts/cleanup_web_cache.py /path/to/theo.db  # Custom DB path
```

**Recommended Schedule**: Daily at 2 AM

```cron
0 2 * * * /usr/bin/python3 /path/to/backend/scripts/cleanup_web_cache.py
```

### Rate Limiting

- **Window**: 1 hour rolling window
- **Limit**: 50 requests per user
- **Tracking**: Uses `feature_provider_usage_logs` table with `provider_type='web_fetch'`
- **Error Message**: "Rate limit exceeded: 50 requests per 1 hour(s)"

#### Bypass Rate Limit (Admin Only)

To increase the limit, modify `backend/core/web_fetch_service.py`:

```python
RATE_LIMIT_MAX_REQUESTS = 100  # Increase to 100
```

### LLM Summarization

All web content is processed through the system LLM for conversational responses:

**System Prompt**:
```
You are a helpful assistant that summarizes web content.
Your job is to present fetched web information in a clear, useful way.

Guidelines:
- Be concise and informative
- Answer the user's question directly using the web content
- Cite specific information from the page when relevant
- If the page doesn't contain the answer, say so clearly
- Keep your response focused on what the user asked for
```

**Intent**: Uses "system" intent for lightweight summarization (typically OpenAI GPT-4o-mini or similar)

---

## 🔒 Security Considerations

### SSRF Attack Prevention

The service implements multiple layers of protection against Server-Side Request Forgery:

1. **Protocol Restriction**: Only HTTPS URLs accepted
2. **Domain Resolution**: Resolves domain to IP before request
3. **IP Range Blocking**: Blocks all private IP ranges
4. **Metadata Service Protection**: Blocks `169.254.169.254` (AWS/GCP metadata)
5. **Localhost Protection**: Blocks `localhost` and `0.0.0.0`

### Example Blocked Requests

```python
# ❌ HTTP not allowed
http://example.com
# Error: "Only HTTPS URLs are supported for security reasons."

# ❌ Private network
https://internal.local (resolves to 192.168.1.1)
# Error: "Access to private network addresses is not allowed."

# ❌ Cloud metadata
https://metadata.local (resolves to 169.254.169.254)
# Error: "Access to private network addresses is not allowed."

# ❌ Localhost
https://localhost/admin
# Error: "Access to localhost is not allowed."
```

### Content Size Protection

```python
# Response header check
if content_length > MAX_CONTENT_SIZE:
    raise ValueError("Content too large")

# Streaming download with size check
for chunk in response.iter_content(chunk_size=8192):
    total_size += len(chunk)
    if total_size > MAX_CONTENT_SIZE:
        raise ValueError("Content exceeds size limit")
```

---

## 📊 Usage Analytics

### Logged Metrics

All web fetch requests are logged to `feature_provider_usage_logs`:

```python
{
    "user_id": 1,
    "provider_type": "web_fetch",
    "success": True,
    "latency_ms": 1250,
    "error_message": None,
    "created_at": "2026-01-10T12:00:00Z"
}
```

### Performance Monitoring

View web fetch performance in the Debug Console:
- Success rate
- Average latency
- Cache hit ratio
- Rate limit violations

---

## 🧪 Testing

The Web Fetch service includes comprehensive test coverage (490 lines):

**Test File**: `backend/tests/core/test_web_fetch_service.py`

### Test Categories

1. **URL Validation** (8 tests)
   - HTTPS requirement
   - Private IP blocking (10.x, 192.168.x, 127.x, 169.254.x)
   - Localhost blocking
   - Invalid URL format

2. **Content Fetching** (4 tests)
   - Successful fetch
   - Timeout handling
   - Network error handling
   - Content size limit enforcement

3. **Caching** (2 tests)
   - Cache hit scenario
   - Cache miss scenario

4. **Rate Limiting** (4 tests)
   - Under limit (10/50 requests)
   - At limit (49/50 requests)
   - Over limit (50/50 requests)
   - Rate limit blocks fetch

5. **Content Extraction** (4 tests)
   - Title extraction from `<title>` tag
   - Title fallback to `<h1>`
   - Script tag removal
   - Navigation removal
   - Word count calculation

6. **Multi-URL Fetch** (2 tests)
   - Multiple successful fetches
   - Partial failure handling

7. **Formatting** (2 tests)
   - Single URL response format
   - Multi-URL response format

8. **Utility Functions** (2 tests)
   - URL hash consistency
   - URL hash uniqueness

### Running Tests

```bash
# Run all web fetch tests
pytest backend/tests/core/test_web_fetch_service.py -v

# Run specific test class
pytest backend/tests/core/test_web_fetch_service.py::TestURLValidation -v

# Run with coverage
pytest backend/tests/core/test_web_fetch_service.py --cov=backend/core/web_fetch_service
```

**Current Status**: All 28 tests passing ✅

---

## 🐛 Troubleshooting

### Common Issues

#### "Only HTTPS URLs are supported"

**Cause**: Trying to fetch HTTP URL
**Solution**: Use HTTPS version of URL
```bash
# ❌ Bad
http://example.com

# ✅ Good
https://example.com
```

#### "Access to private network addresses is not allowed"

**Cause**: URL resolves to private IP range
**Solution**: This is intentional security protection. Only public URLs can be fetched.

#### "Rate limit exceeded: 50 requests per 1 hour(s)"

**Cause**: User has made 50+ requests in the past hour
**Solution**: Wait for rate limit window to expire, or contact admin to increase limit

#### "Request timed out"

**Cause**: Website took > 10 seconds to respond
**Solution**: The website may be slow or down. Try again later.

#### "Content too large: X bytes (max 5242880)"

**Cause**: Page content exceeds 5MB limit
**Solution**: This is intentional protection. Content is too large to process safely.

### Debug Mode

Enable debug logging to see detailed fetch information:

```python
import logging
logging.getLogger('core.web_fetch_service').setLevel(logging.DEBUG)
```

Logs will show:
- URL validation results
- Cache hit/miss
- HTTP request details
- Content extraction stats
- Error traces

---

## 📈 Performance Characteristics

### Typical Response Times

- **Cache Hit**: ~10-50ms (database lookup only)
- **Cache Miss**: 500-3000ms (depends on target website)
  - DNS resolution: 10-100ms
  - HTTP request: 200-2000ms
  - Content extraction: 50-500ms
  - LLM summarization: 200-1000ms

### Resource Usage

- **Memory**: ~10-20MB per request (during HTML parsing)
- **Database**: ~1-5KB per cached entry (compressed text)
- **Network**: Up to 5MB download per uncached URL

### Optimization Tips

1. **Use Cache**: Same URL within 1 hour returns instantly from cache
2. **Batch Requests**: Fetch multiple URLs in one message (processed in parallel)
3. **Clean URLs**: Avoid URLs with session parameters that prevent cache hits

---

## 🔄 Migration Guide

### Database Migration

The web fetch feature requires migration `032_add_web_fetch_cache.py`.

**Run Migration**:
```bash
python3 backend/migrations/032_add_web_fetch_cache.py
python3 backend/migrations/032_add_web_fetch_cache.py /path/to/theo.db  # Custom path
```

**Verify Migration**:
```sql
-- Check table exists
SELECT name FROM sqlite_master WHERE type='table' AND name='web_fetch_cache';

-- Check indexes
SELECT name FROM sqlite_master WHERE type='index' AND name LIKE 'idx_web_fetch_cache%';
```

Expected output:
```
web_fetch_cache
idx_web_fetch_cache_user_id
idx_web_fetch_cache_url_hash
idx_web_fetch_cache_expires_at
```

### Dependencies

Added in `backend/requirements.txt`:
```
beautifulsoup4==4.12.3
lxml==5.1.0
```

**Install**:
```bash
pip install -r backend/requirements.txt
```

---

## 🚀 Future Enhancements

### Planned Features
- **PDF Support**: Extract text from PDF files
- **Image Analysis**: Vision model integration for image content
- **Structured Data**: Extract tables, lists, and metadata
- **Custom Cache TTL**: Per-user configurable cache duration
- **Whitelist Mode**: Admin-configured allowed domains
- **Archive Support**: Save fetched content permanently

### Under Consideration
- **JavaScript Rendering**: Use headless browser for dynamic content
- **Pagination Detection**: Automatic multi-page article fetching
- **RSS Feed Support**: Subscribe to feed updates
- **Translation**: Automatic translation of non-English content

---

## 📚 Related Documentation

- [[Multi-Model Routing]] - How web_fetch intent is routed to system LLM
- [[Lightweight LLM System Intent]] - Understanding system intent for summarization
- [[API Reference]] - Web fetch API endpoints (if exposed)
- [[Testing Guide]] - Writing tests for web fetch features
- [[Security Best Practices]] - Additional security hardening

---

## 📝 Example Queries

### Simple Fetch
```
User: https://example.com/article
THEO: [Fetches, extracts, and summarizes the article]
```

### Explicit Request
```
User: Can you read this article and tell me the main points?
      https://example.com/article
THEO: The article discusses three main points:
      1. [Key point from article]
      2. [Key point from article]
      3. [Key point from article]
```

### Comparison
```
User: Compare these two approaches:
      https://site1.com/method-a
      https://site2.com/method-b
THEO: [Fetches both, summarizes, and provides comparison]
```

### Research
```
User: What does this research say about AI safety?
      https://research.example.com/ai-safety-paper
THEO: [Extracts and summarizes key findings from paper]
```

---

## 🤝 Contributing

### Adding New Features

When extending web fetch capabilities:

1. **Update `WebFetchService`** in `backend/core/web_fetch_service.py`
2. **Add Tests** in `backend/tests/core/test_web_fetch_service.py`
3. **Update Intent Classifier** in `backend/core/intent_classifier.py` if needed
4. **Update Router** in `backend/core/router.py` for new routing logic
5. **Update This Documentation** with new features

### Code Style

Follow existing patterns:
- Security checks BEFORE fetching
- Caching AFTER validation
- LLM summarization for user-facing responses
- Comprehensive error handling
- Detailed logging

---

**Last Updated**: January 10, 2026
**Feature Version**: 1.0
**Status**: Production Ready ✅
