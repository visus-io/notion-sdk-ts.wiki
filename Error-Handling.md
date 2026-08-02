# Error Handling

The SDK provides four error classes to handle all failure modes gracefully.

## Table of Contents

- [Error Types](#error-types)
- [NotionValidationError](#notionvalidationerror)
- [NotionAPIError](#notionapierror)
- [NotionNetworkError](#notionnetworkerror)
- [NotionRequestTimeoutError](#notionrequesttimeouterror)
- [Error Handling Patterns](#error-handling-patterns)
- [Error Codes Reference](#error-codes-reference)

---

## Error Types

All SDK errors extend from base error classes:

```typescript
import {
  NotionValidationError, // Client-side validation failures
  NotionAPIError, // API responses with error status
  NotionNetworkError, // Network/connection failures
  NotionRequestTimeoutError, // Request timeout
} from '@visus-io/notion-sdk-ts';
```

---

## NotionValidationError

Thrown when client-side validation fails **before** sending a request to the API.

### When It's Thrown

- Rich text content exceeds 2,000 characters
- URLs exceed 2,000 characters
- Arrays exceed 100 elements
- Invalid input data

### Properties

```typescript
error.message; // Description of validation failure
```

### Example

```typescript
import { NotionValidationError, richText } from '@visus-io/notion-sdk-ts';

try {
  // Text exceeds 2,000 character limit
  const text = 'a'.repeat(3000);
  richText(text).build();
} catch (error) {
  if (error instanceof NotionValidationError) {
    console.error('Validation error:', error.message);
    // "Rich text content exceeds maximum length of 2000 characters"
  }
}
```

### Handling Validation Errors

```typescript
try {
  await notion.blocks.children.append('page-id', {
    children: Array(150).fill(block.paragraph('Too many blocks')),
  });
} catch (error) {
  if (error instanceof NotionValidationError) {
    console.error('Request validation failed:');
    console.error(error.message);
    // Split into smaller batches
  }
}
```

See [Request Size Limits](Request-Size-Limits) for all enforced limits.

---

## NotionAPIError

Thrown when the Notion API returns an error response (4xx or 5xx status codes).

### Properties

```typescript
error.status; // HTTP status code (e.g., 404, 401, 429)
error.code; // Notion error code (e.g., 'object_not_found')
error.message; // Error message from API
```

### Type Guards

```typescript
error.isNotFound(); // 404 - Resource not found
error.isUnauthorized(); // 401 - Invalid token or missing permissions
error.isValidationError(); // 400 - Invalid request data
error.isRateLimited(); // 429 - Rate limit exceeded
error.isServiceOverloaded(); // 529 - Notion is overloaded
error.isServerError(); // 5xx - Notion server error (includes 529)
error.isRetryable(); // Rate limited OR server error
```

**Retry behavior:** Rate-limited (429) responses are retried only when `retryOnRateLimit` is enabled (see [Configuration](Configuration)). Service-overload (529) responses are **always** retried, regardless of `retryOnRateLimit` — the API recommends always retrying them.

### Example

```typescript
import { NotionAPIError } from '@visus-io/notion-sdk-ts';

try {
  await notion.pages.retrieve('invalid-page-id');
} catch (error) {
  if (error instanceof NotionAPIError) {
    console.error(`API Error ${error.status}:`, error.message);
    console.error('Error code:', error.code);

    if (error.isNotFound()) {
      console.error('Page does not exist or bot lacks access');
    } else if (error.isUnauthorized()) {
      console.error('Invalid token or missing permissions');
    } else if (error.isRateLimited()) {
      console.error('Rate limited - retry after delay');
    }
  }
}
```

### Handling Specific Error Codes

```typescript
try {
  await notion.databases.query('database-id');
} catch (error) {
  if (error instanceof NotionAPIError) {
    switch (error.code) {
      case 'object_not_found':
        console.error('Database not found');
        break;
      case 'unauthorized':
        console.error('Token invalid or database not shared');
        break;
      case 'rate_limited':
        console.error('Rate limited, wait before retrying');
        break;
      case 'validation_error':
        console.error('Invalid filter or sort parameters');
        break;
      default:
        console.error('API error:', error.message);
    }
  }
}
```

---

## NotionNetworkError

Thrown when a network-level error occurs (DNS failure, connection refused, etc.).

### Properties

```typescript
error.message; // Error description
error.cause; // Underlying error object
```

### When It's Thrown

- DNS lookup fails
- Connection refused
- Network timeout
- TLS/SSL errors

### Example

```typescript
import { NotionNetworkError } from '@visus-io/notion-sdk-ts';

try {
  await notion.pages.retrieve('page-id');
} catch (error) {
  if (error instanceof NotionNetworkError) {
    console.error('Network error:', error.message);
    console.error('Cause:', error.cause);
    // Retry with exponential backoff or alert monitoring
  }
}
```

---

## NotionRequestTimeoutError

Thrown when a request exceeds the configured timeout.

### Properties

```typescript
error.message; // Timeout description
```

### Example

```typescript
import { NotionRequestTimeoutError } from '@visus-io/notion-sdk-ts';

const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  timeoutMs: 5_000, // 5 second timeout
});

try {
  await notion.databases.query('large-database-id');
} catch (error) {
  if (error instanceof NotionRequestTimeoutError) {
    console.error('Request timed out:', error.message);
    // Increase timeout or optimize query
  }
}
```

---

## Error Handling Patterns

### Comprehensive Error Handler

```typescript
import {
  NotionAPIError,
  NotionNetworkError,
  NotionRequestTimeoutError,
  NotionValidationError,
} from '@visus-io/notion-sdk-ts';

async function safeRetrievePage(pageId: string) {
  try {
    return await notion.pages.retrieve(pageId);
  } catch (error) {
    if (error instanceof NotionValidationError) {
      console.error('Validation failed:', error.message);
      throw new Error('Invalid input data');
    } else if (error instanceof NotionAPIError) {
      console.error(`API Error ${error.status}:`, error.message);

      if (error.isNotFound()) {
        return null; // Page doesn't exist
      } else if (error.isUnauthorized()) {
        throw new Error('Authentication failed');
      } else if (error.isRateLimited()) {
        // Wait and retry
        await new Promise((resolve) => setTimeout(resolve, 5000));
        return safeRetrievePage(pageId); // Retry once
      } else if (error.isServerError()) {
        throw new Error('Notion server error, try again later');
      }

      throw error;
    } else if (error instanceof NotionNetworkError) {
      console.error('Network error:', error.message);
      throw new Error('Network connection failed');
    } else if (error instanceof NotionRequestTimeoutError) {
      console.error('Request timed out:', error.message);
      throw new Error('Request took too long');
    }

    throw error; // Unknown error
  }
}
```

### Retry Pattern

```typescript
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelay = 1000,
): Promise<T> {
  let lastError: Error | undefined;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;

      // Only retry on retryable errors
      if (error instanceof NotionAPIError && (error.isRateLimited() || error.isServerError())) {
        if (attempt < maxRetries) {
          const delay = baseDelay * Math.pow(2, attempt);
          console.log(`Retry attempt ${attempt + 1} after ${delay}ms`);
          await new Promise((resolve) => setTimeout(resolve, delay));
          continue;
        }
      }

      throw error; // Don't retry other errors
    }
  }

  throw lastError;
}

// Usage
const page = await retryWithBackoff(() => notion.pages.retrieve('page-id'));
```

### Graceful Degradation

```typescript
async function getPageTitle(pageId: string): Promise<string> {
  try {
    const page = await notion.pages.retrieve(pageId);
    return page.getTitle();
  } catch (error) {
    if (error instanceof NotionAPIError && error.isNotFound()) {
      return 'Untitled'; // Default value
    }
    throw error; // Re-throw other errors
  }
}
```

### Bulk Operation Error Handling

```typescript
async function bulkUpdatePages(pageIds: string[]) {
  const results = {
    success: [] as string[],
    failed: [] as { id: string; error: string }[],
  };

  for (const pageId of pageIds) {
    try {
      await notion.pages.update(pageId, {
        properties: { Status: { status: { name: 'Done' } } },
      });
      results.success.push(pageId);
    } catch (error) {
      let errorMessage = 'Unknown error';

      if (error instanceof NotionAPIError) {
        errorMessage = `${error.code}: ${error.message}`;
      } else if (error instanceof NotionNetworkError) {
        errorMessage = 'Network error';
      }

      results.failed.push({ id: pageId, error: errorMessage });
    }
  }

  console.log(`Success: ${results.success.length}, Failed: ${results.failed.length}`);
  return results;
}
```

---

## Error Codes Reference

Complete list of Notion API error codes:

| Code                              | Status | Description                                                  |
| --------------------------------- | ------ | ------------------------------------------------------------ |
| `invalid_json`                    | 400    | Request body is not valid JSON                               |
| `invalid_request_url`             | 400    | Invalid request URL                                          |
| `invalid_request`                 | 400    | Request is invalid                                           |
| `validation_error`                | 400    | Validation failed on request parameters                      |
| `missing_version`                 | 400    | Notion-Version header missing                                |
| `unauthorized`                    | 401    | Invalid token or insufficient permissions                    |
| `restricted_resource`             | 403    | Forbidden access to resource                                 |
| `object_not_found`                | 404    | Resource not found                                           |
| `conflict_error`                  | 409    | Conflict with existing resource state                        |
| `rate_limited`                    | 429    | Too many requests (retried if `retryOnRateLimit` is enabled) |
| `internal_server_error`           | 500    | Notion internal error                                        |
| `service_unavailable`             | 503    | Service temporarily unavailable                              |
| `database_connection_unavailable` | 503    | Database connection error                                    |
| `gateway_timeout`                 | 504    | Gateway timeout                                              |
| `service_overload`                | 529    | Notion is overloaded (always auto-retried)                   |

### Common Error Scenarios

**404 Not Found (`object_not_found`):**

- Page/database doesn't exist
- Bot doesn't have access to resource
- Resource was deleted

**401 Unauthorized (`unauthorized`):**

- Invalid integration token
- Token expired
- Missing connection to page/database

**400 Validation Error (`validation_error`):**

- Invalid property type
- Invalid filter syntax
- Missing required fields

**429 Rate Limited (`rate_limited`):**

- Too many requests in short time
- Automatically retried by SDK (configurable)

**500/503 Server Errors:**

- Temporary Notion service issues
- Automatically retried for retryable operations

---

## Related Pages

- **[Configuration](Configuration)** - Configure retries and timeouts
- **[Request Size Limits](Request-Size-Limits)** - Client-side validation limits
- **[Common Use Cases](Common-Use-Cases)** - Error handling in practice
- **[API Reference](API-Reference)** - API method documentation

---

[← Back to Home](Home)
