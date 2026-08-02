# Configuration & Features

Configure the Notion client with various options to customize behavior.

## Table of Contents

- [Basic Configuration](#basic-configuration)
- [Authentication](#authentication)
- [API Version](#api-version)
- [Request Timeouts](#request-timeouts)
- [Rate Limiting & Retries](#rate-limiting--retries)
- [Custom Fetch Implementation](#custom-fetch-implementation)
- [Base URL Configuration](#base-url-configuration)

---

## Basic Configuration

Initialize the Notion client with configuration options:

```typescript
import { Notion } from '@visus-io/notion-sdk-ts';

const notion = new Notion({
  auth: process.env.NOTION_TOKEN, // Required
  // All other options are optional
});
```

## Authentication

The `auth` parameter is required and should contain your Notion integration token.

### Getting an Integration Token

1. Go to [https://www.notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Click "New integration"
3. Give it a name and select capabilities
4. Copy the "Internal Integration Token"

### Using the Token

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
});
```

**Security Best Practice:** Always use environment variables for tokens, never hardcode them.

```bash
# .env file
NOTION_TOKEN=secret_your_token_here
```

```typescript
// Load from .env
import { config } from 'dotenv';
config();

const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
});
```

---

## API Version

The SDK targets Notion API version `2026-03-11`. This is a hardcoded constant — the version cannot be overridden via client options. All schemas, request bodies, and helpers are tightly coupled to this version.

### Inspecting the Target Version

The target version is exported as a read-only constant:

```typescript
import { NOTION_VERSION } from '@visus-io/notion-sdk-ts';

console.log(NOTION_VERSION); // '2026-03-11'

// Useful for logging or conditional logic
console.log(`Using Notion API version: ${NOTION_VERSION}`);
```

Every outgoing HTTP request automatically carries `Notion-Version: 2026-03-11` in its headers — no configuration needed.

See the [Migration Guide](Migration-Guide) for upgrading from previous SDK versions.

---

## Request Timeouts

Configure how long to wait for API responses before timing out.

### Default Timeout

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  // Default: 60,000ms (60 seconds)
});
```

### Custom Timeout

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  timeoutMs: 30_000, // 30 seconds
});
```

### Very Short Timeout

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  timeoutMs: 5_000, // 5 seconds (for fast-fail scenarios)
});
```

### Handling Timeout Errors

```typescript
import { NotionRequestTimeoutError } from '@visus-io/notion-sdk-ts';

try {
  await notion.pages.retrieve('page-id');
} catch (error) {
  if (error instanceof NotionRequestTimeoutError) {
    console.error('Request timed out after', error.message);
  }
}
```

---

## Rate Limiting & Retries

The SDK automatically handles rate limiting with intelligent retry logic.

### Default Behavior

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  retryOnRateLimit: true, // Default: automatically retry 429 responses
  maxRetries: 3, // Default: retry up to 3 times
});
```

**How it works:**

1. When a `429 Too Many Requests` response is received
2. The SDK checks the `Retry-After` header from Notion's API
3. Waits for the specified duration
4. Falls back to exponential backoff if no header: 1s, 2s, 4s, 8s... (capped at 60s)
5. Retries the request automatically

### Disable Automatic Retries

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  retryOnRateLimit: false, // Don't retry on 429
});
```

> **Note:** `retryOnRateLimit` only gates 429 retries. `529 Service Overload` responses are **always** retried (up to `maxRetries`), regardless of `retryOnRateLimit` — see [`isServiceOverloaded()`](Error-Handling#notionapierror).

### Custom Max Retries

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  maxRetries: 5, // Retry up to 5 times
});
```

### No Retries

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  maxRetries: 0, // Never retry
});
```

### Rate Limit Error Handling

Even with retries enabled, you might hit rate limits:

```typescript
import { NotionAPIError } from '@visus-io/notion-sdk-ts';

try {
  await notion.pages.retrieve('page-id');
} catch (error) {
  if (error instanceof NotionAPIError && error.isRateLimited()) {
    console.error('Rate limited after retries');
    console.error('Retry after:', error.message);
  }
}
```

---

## Custom Fetch Implementation

The SDK uses the native `fetch` API (Node 18+), but you can provide your own implementation.

### Default Behavior

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  // Uses native fetch by default
});
```

### Custom Fetch

Useful for:

- Adding custom logging/telemetry
- Using a different HTTP client
- Adding proxy support
- Testing with mocks

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  fetch: async (url, init) => {
    console.log(`Fetching: ${url}`);
    const response = await fetch(url, init);
    console.log(`Status: ${response.status}`);
    return response;
  },
});
```

### Proxy Support Example

```typescript
import { HttpsProxyAgent } from 'https-proxy-agent';

const proxyAgent = new HttpsProxyAgent('http://proxy.example.com:8080');

const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  fetch: (url, init) => fetch(url, { ...init, agent: proxyAgent }),
});
```

### Mock Fetch for Testing

```typescript
const mockFetch = async (url: string, init?: RequestInit) => {
  return new Response(JSON.stringify({ id: 'test-id' }), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
};

const notion = new Notion({
  auth: 'test-token',
  fetch: mockFetch,
});
```

---

## Base URL Configuration

Change the API base URL (rarely needed).

### Default

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  baseUrl: 'https://api.notion.com', // Default
});
```

### Custom Base URL

Useful for:

- Testing against a mock server
- Using a proxy
- Development/staging environments

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  baseUrl: 'http://localhost:3000', // Local mock server
});
```

---

## Complete Configuration Example

Here's a fully-configured client with all options:

```typescript
import { Notion } from '@visus-io/notion-sdk-ts';
import { config } from 'dotenv';

config(); // Load .env

const notion = new Notion({
  // Required
  auth: process.env.NOTION_TOKEN!,

  // API Configuration
  baseUrl: 'https://api.notion.com', // Default

  // Timeout Configuration
  timeoutMs: 60_000, // 60 seconds (default)

  // Rate Limiting & Retries
  retryOnRateLimit: true, // Default
  maxRetries: 3, // Default

  // Custom Fetch (optional)
  fetch: async (url, init) => {
    // Add custom logging, proxy, etc.
    console.log(`API Call: ${url}`);
    return fetch(url, init);
  },
});
```

---

## Environment-Specific Configuration

Configure the client differently based on environment:

```typescript
const isProduction = process.env.NODE_ENV === 'production';

const notion = new Notion({
  auth: process.env.NOTION_TOKEN!,
  timeoutMs: isProduction ? 60_000 : 10_000, // Shorter timeout in dev
  maxRetries: isProduction ? 3 : 0, // No retries in dev for faster feedback
  fetch: isProduction
    ? undefined // Use default fetch
    : async (url, init) => {
        // Add debug logging in development
        console.log(`[DEV] ${init?.method || 'GET'} ${url}`);
        return fetch(url, init);
      },
});
```

---

## Related Pages

- **[Getting Started](Getting-Started)** - Basic setup and initialization
- **[Error Handling](Error-Handling)** - Handling API errors and timeouts
- **[Common Use Cases](Common-Use-Cases)** - Practical configuration examples

---

[← Back to Home](Home)
