# Pagination

Handle paginated API responses efficiently with built-in pagination helpers.

## Table of Contents

- [Understanding Pagination](#understanding-pagination)
- [Paginated List Structure](#paginated-list-structure)
- [Pagination Helpers](#pagination-helpers)
- [Working Around the 10,000-Result Query Cap](#working-around-the-10000-result-query-cap)
- [Paginated Endpoints](#paginated-endpoints)
- [Advanced Patterns](#advanced-patterns)

---

## Understanding Pagination

Notion's API uses cursor-based pagination for list endpoints. Responses include:

- `results`: Array of items on the current page
- `next_cursor`: Cursor for the next page (null if no more results)
- `has_more`: Boolean indicating if more results exist

### Why Pagination?

Large datasets are split across multiple API requests to:

- Reduce response size
- Improve performance
- Comply with API rate limits

---

## Paginated List Structure

All list endpoints return a `PaginatedList<T>`:

```typescript
interface PaginatedList<T> {
  results: T[]; // Items on this page
  next_cursor: string | null; // Cursor for next page
  has_more: boolean; // Whether more results exist
}
```

### Manual Pagination Example

```typescript
// First request
const page1 = await notion.blocks.children.list('page-id', {
  page_size: 50,
});

console.log(`First page: ${page1.results.length} blocks`);
console.log(`Has more: ${page1.has_more}`);

// Next request (if has_more is true)
if (page1.has_more && page1.next_cursor) {
  const page2 = await notion.blocks.children.list('page-id', {
    start_cursor: page1.next_cursor,
    page_size: 50,
  });

  console.log(`Second page: ${page2.results.length} blocks`);
}
```

---

## Pagination Helpers

The SDK provides three helpers to automate pagination:

### 1. `paginate()` - Collect All Results

Automatically fetches all pages and returns a single array.

**When to use:** Small to medium datasets where you need all results at once.

```typescript
import { paginate } from '@visus-io/notion-sdk-ts';

// Get all blocks from a page
const allBlocks = await paginate((cursor) =>
  notion.blocks.children.list('page-id', {
    start_cursor: cursor,
    page_size: 100,
  }),
);

console.log(`Total blocks: ${allBlocks.length}`);

// Process all results
for (const block of allBlocks) {
  console.log(block.type);
}
```

**Examples:**

```typescript
// All pages from a database query
const pages = await paginate((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    page_size: 100,
    filter: filter.status('Status').equals('Active'),
  }),
);

// All comments on a page
const comments = await paginate((cursor) =>
  notion.comments.list('page-id', { start_cursor: cursor }),
);

// All users in workspace
const users = await paginate((cursor) => notion.users.list({ start_cursor: cursor }));

// All search results
const searchResults = await paginate((cursor) =>
  notion.search.query({
    query: 'project',
    filter: { property: 'object', value: 'page' },
    start_cursor: cursor,
  }),
);
```

### 2. `paginateIterator()` - Memory-Efficient Iteration

Process results one at a time without loading everything into memory.

**When to use:** Large datasets or when processing items individually.

```typescript
import { paginateIterator } from '@visus-io/notion-sdk-ts';

// Process blocks one at a time
for await (const block of paginateIterator((cursor) =>
  notion.blocks.children.list('page-id', { start_cursor: cursor }),
)) {
  console.log(block.type, block.id);

  if (block.isTextBlock()) {
    console.log(block.getPlainText());
  }
}
```

**Examples:**

```typescript
// Process database pages one at a time
for await (const page of paginateIterator((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    filter: filter.status('Status').equals('Active'),
  }),
)) {
  console.log(page.getTitle());
  // Process without loading all pages into memory
}

// Stream search results
for await (const result of paginateIterator((cursor) =>
  notion.search.query({ query: 'important', start_cursor: cursor }),
)) {
  console.log(result.url);
}
```

### 3. `paginateWithMetadata()` - Get Stats

Returns results along with pagination statistics.

**When to use:** When you need to track API usage or performance.

```typescript
import { paginateWithMetadata } from '@visus-io/notion-sdk-ts';

const { items, pageCount, totalCount } = await paginateWithMetadata((cursor) =>
  notion.blocks.children.list('page-id', { start_cursor: cursor }),
);

console.log(`Fetched ${totalCount} blocks across ${pageCount} API calls`);
console.log(`Average per page: ${totalCount / pageCount}`);
```

**Example with Query:**

```typescript
const { items, pageCount, totalCount } = await paginateWithMetadata((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    page_size: 50,
    filter: filter.status('Status').equals('Done'),
  }),
);

console.log(`Found ${totalCount} completed tasks`);
console.log(`API calls made: ${pageCount}`);
```

---

## Working Around the 10,000-Result Query Cap

Data source, view, and meeting-notes queries cap at **10,000 results**. When a query hits the cap, the response's `has_more` is still `false` — following `next_cursor`/`has_more` alone with `paginate()`/`paginateIterator()` will **silently truncate** the result set instead of erroring.

### Detecting the cap

The API signals the cap via a `request_status` field on the paginated response:

```typescript
interface RequestStatus {
  type: 'incomplete';
  incomplete_reason: 'query_result_limit_reached';
}
```

`dataSources.query()`, `views.queries.create()`/`.get()`, and `blocks.meetingNotes.query()` all surface this as `request_status` (or `requestStatus`, camelCased on the view/meeting-notes result types). Check it explicitly if you're rolling your own pagination loop against one of these endpoints — `has_more`/`next_cursor` won't tell you the cap was hit.

### `iterateAllDataSourceRows()` / `collectAllDataSourceRows()`

These helpers work around the cap for data source queries by chaining `created_time`-windowed queries: when a window is capped, a new query is started scoped to `created_time >= <last row's createdTime>`, de-duplicating by `id` across the window boundary.

**Requirements:**

- The underlying query **must** be sorted by `created_time` ascending.
- `T` must have `id: string` and `createdTime: Date` (true of every model returned by `dataSources.query()`).
- Throws if an entire window's rows were all already-seen duplicates — this means more rows share the exact same `created_time` than fit in a single window, so the `created_time >=` filter can't disambiguate further and no forward progress is possible.

```typescript
import { collectAllDataSourceRows, filter } from '@visus-io/notion-sdk-ts';

const baseFilter = filter.status('Status').equals('Active');

const rows = await collectAllDataSourceRows((cursor, createdTimeCursor) =>
  notion.dataSources.query(dataSourceId, {
    start_cursor: cursor,
    sorts: [{ timestamp: 'created_time', direction: 'ascending' }],
    filter: createdTimeCursor
      ? filter.and(baseFilter, filter.createdTime().onOrAfter(createdTimeCursor))
      : baseFilter,
  }),
);
```

`iterateAllDataSourceRows()` is the memory-efficient, `for await...of` counterpart — same windowing behavior, one row at a time:

```typescript
import { iterateAllDataSourceRows } from '@visus-io/notion-sdk-ts';

for await (const row of iterateAllDataSourceRows((cursor, createdTimeCursor) =>
  notion.dataSources.query(dataSourceId, {
    start_cursor: cursor,
    sorts: [{ timestamp: 'created_time', direction: 'ascending' }],
    filter: createdTimeCursor ? filter.createdTime().onOrAfter(createdTimeCursor) : undefined,
  }),
)) {
  console.log(row.id);
}
```

### Other endpoints subject to the same cap

[`views.queries.create()`](API-Reference#viewsqueries-sub-resource) and [`blocks.meetingNotes.query()`](API-Reference#blocksmeetingnotesqueryoptions) can hit the same 10,000-result cap. They don't have dedicated windowing helpers (view queries also expire ~15 minutes after creation, and meeting-notes queries only support `limit` up to 50 with no cursor at all) — check their `requestStatus` field and narrow the query (e.g. by date range) if you suspect truncation.

---

## Paginated Endpoints

These endpoints support pagination:

| Endpoint                 | Helper Usage                                                              |
| ------------------------ | ------------------------------------------------------------------------- |
| `blocks.children.list()` | `paginate((c) => notion.blocks.children.list('id', { start_cursor: c }))` |
| `comments.list()`        | `paginate((c) => notion.comments.list('id', { start_cursor: c }))`        |
| `databases.query()`      | `paginate((c) => notion.databases.query('id', { start_cursor: c }))`      |
| `dataSources.query()`    | `paginate((c) => notion.dataSources.query('id', { start_cursor: c }))`    |
| `search.query()`         | `paginate((c) => notion.search.query({ start_cursor: c }))`               |
| `users.list()`           | `paginate((c) => notion.users.list({ start_cursor: c }))`                 |

> **Note:** `dataSources.query()` (and `views.queries.create()`/`blocks.meetingNotes.query()`) cap at 10,000 results — `paginate()`/`paginateIterator()` alone will silently truncate past that cap. See [Working Around the 10,000-Result Query Cap](#working-around-the-10000-result-query-cap).

---

## Advanced Patterns

### Control Page Size

Adjust `page_size` (max 100) to balance API calls vs response size:

```typescript
// Fewer, larger requests
const blocks = await paginate((cursor) =>
  notion.blocks.children.list('page-id', {
    start_cursor: cursor,
    page_size: 100, // Maximum allowed
  }),
);

// More, smaller requests (useful for rate limit management)
const pages = await paginate((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    page_size: 10, // Smaller batches
  }),
);
```

### Manual Pagination with Full Control

For complete control over pagination flow:

```typescript
let cursor: string | null | undefined = undefined;
let allResults: Block[] = [];
let pageNum = 0;

do {
  const response = await notion.blocks.children.list('page-id', {
    start_cursor: cursor,
    page_size: 50,
  });

  pageNum++;
  console.log(`Page ${pageNum}: ${response.results.length} items`);

  allResults.push(...response.results);
  cursor = response.next_cursor;

  // Optional: Add delay between requests
  if (cursor) {
    await new Promise((resolve) => setTimeout(resolve, 100));
  }
} while (cursor);

console.log(`Total results: ${allResults.length}`);
```

### Pagination with Filters and Sorts

Combine pagination helpers with filters and sorts:

```typescript
import { filter, sort, paginate } from '@visus-io/notion-sdk-ts';

const highPriorityTasks = await paginate((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    page_size: 100,
    filter: filter.and(
      filter.select('Priority').equals('High'),
      filter.status('Status').doesNotEqual('Done'),
    ),
    sorts: [sort.property('Due Date').ascending(), sort.createdTime().descending()],
  }),
);

console.log(`Found ${highPriorityTasks.length} high-priority tasks`);
```

### Batch Processing with Pagination

Process results in batches while paginating:

```typescript
async function processPagesInBatches(databaseId: string, batchSize: number) {
  let batch: Page[] = [];

  for await (const page of paginateIterator((cursor) =>
    notion.databases.query(databaseId, { start_cursor: cursor }),
  )) {
    batch.push(page);

    if (batch.length >= batchSize) {
      await processBatch(batch);
      batch = [];
    }
  }

  // Process remaining items
  if (batch.length > 0) {
    await processBatch(batch);
  }
}

async function processBatch(pages: Page[]) {
  console.log(`Processing batch of ${pages.length} pages`);
  // Your batch processing logic
}

await processPagesInBatches('database-id', 25);
```

### Early Termination

Stop pagination when a condition is met:

```typescript
import { paginateIterator } from '@visus-io/notion-sdk-ts';

let found = false;

for await (const page of paginateIterator((cursor) =>
  notion.databases.query('database-id', { start_cursor: cursor }),
)) {
  if (page.getTitle() === 'Target Page') {
    console.log('Found target page:', page.id);
    found = true;
    break; // Stop pagination
  }
}

if (!found) {
  console.log('Target page not found');
}
```

### Pagination with Rate Limit Awareness

Add delays between pages to respect rate limits:

```typescript
async function paginateWithDelay<T>(
  fetcher: (cursor?: string) => Promise<PaginatedList<T>>,
  delayMs: number = 100,
): Promise<T[]> {
  const allResults: T[] = [];
  let cursor: string | null | undefined = undefined;

  do {
    const response = await fetcher(cursor);
    allResults.push(...response.results);
    cursor = response.next_cursor;

    if (cursor && delayMs > 0) {
      await new Promise((resolve) => setTimeout(resolve, delayMs));
    }
  } while (cursor);

  return allResults;
}

// Usage
const blocks = await paginateWithDelay(
  (cursor) => notion.blocks.children.list('page-id', { start_cursor: cursor }),
  200, // 200ms delay between pages
);
```

### Counting Without Fetching All Data

Get total count efficiently:

```typescript
async function countResults<T>(
  fetcher: (cursor?: string) => Promise<PaginatedList<T>>,
): Promise<number> {
  let count = 0;
  let cursor: string | null | undefined = undefined;

  do {
    const response = await fetcher(cursor);
    count += response.results.length;
    cursor = response.next_cursor;
  } while (cursor);

  return count;
}

// Usage
const taskCount = await countResults((cursor) =>
  notion.databases.query('database-id', {
    start_cursor: cursor,
    filter: filter.status('Status').equals('To Do'),
  }),
);

console.log(`${taskCount} tasks to do`);
```

---

## Performance Tips

1. **Use `page_size: 100`** for fewer API calls (default varies by endpoint)
2. **Use `paginateIterator()`** for large datasets to save memory
3. **Add delays** between requests if hitting rate limits
4. **Filter early** - apply filters in the query, not after fetching
5. **Stop early** - break out of iteration when you find what you need

---

## Related Pages

- **[API Reference](API-Reference)** - Details on paginated endpoints
- **[Common Use Cases](Common-Use-Cases)** - Pagination examples in practice
- **[Error Handling](Error-Handling)** - Handling pagination errors
- **[Configuration](Configuration)** - Rate limiting configuration

---

[← Back to Home](Home)
