# API Reference

Complete reference for all API endpoints organized by resource type.

## Table of Contents

- [Pages API](#pages-api)
- [Blocks API](#blocks-api)
- [Databases API](#databases-api)
- [Data Sources API](#data-sources-api)
- [Comments API](#comments-api)
- [Search API](#search-api)
- [Users API](#users-api)
- [File Uploads API](#file-uploads-api)
- [Async Tasks API](#async-tasks-api)
- [Custom Emojis API](#custom-emojis-api)
- [Views API](#views-api)

---

## Pages API

Interact with Notion pages.

### `pages.retrieve(id, options?)`

Retrieve a single page by ID.

**Parameters:**

- `id` (string): Page ID
- `options` (optional):
  - `filter_properties` (string[], max 100): Specific property IDs to retrieve

**Returns:** `Promise<Page>`

**Example:**

```typescript
const page = await notion.pages.retrieve('page-id');
console.log(page.getTitle());

// Retrieve specific properties only
const pageLimited = await notion.pages.retrieve('page-id', {
  filter_properties: ['title', 'status'],
});
```

### `pages.create(options)`

Create a new page.

**Parameters:**

- `parent` (required): Page or data source parent
- `properties` (required): Property values
- `icon` (optional): Page icon
- `cover` (optional): Page cover
- `children` (optional, max 100): Initial child blocks
- `template` (optional): Template ID
- `position` (optional): Position within parent

**Returns:** `Promise<Page>`

**Example:**

```typescript
import { parent, prop, icon, block } from '@visus-io/notion-sdk-ts';

// Create page in workspace
const page = await notion.pages.create({
  parent: parent.page('parent-page-id'),
  properties: {
    title: {
      title: [{ type: 'text', text: { content: 'New Page' } }],
    },
  },
  icon: icon.emoji('📄'),
  children: [block.heading1('Welcome'), block.paragraph('This is a new page.')],
});

// Create page in database
const database = await notion.databases.retrieve('database-id');
const dataSourceId = database.dataSources[0].id;

const dbPage = await notion.pages.create({
  parent: parent.dataSource(dataSourceId, database.id),
  properties: {
    Name: prop.title('Task'),
    Status: prop.status('To Do'),
  },
});
```

### `pages.update(id, options)`

Update page properties, icon, cover, or archive status.

**Parameters:**

- `id` (string): Page ID
- `options`:
  - `properties` (optional): Property values to update
  - `icon` (optional): New icon
  - `cover` (optional): New cover
  - `in_trash` (optional): Trash status
  - `locked` (optional): Lock status
  - `erase_content` (optional): Erase page content

**Returns:** `Promise<Page>`

**Example:**

```typescript
import { prop } from '@visus-io/notion-sdk-ts';

await notion.pages.update('page-id', {
  properties: {
    Status: prop.status('Done'),
    'Completed Date': prop.date(new Date().toISOString().split('T')[0]),
  },
});
```

### `pages.getMarkdown(pageId, options?)`

Retrieve a page's content as a markdown string.

**Parameters:**

- `pageId` (string): Page ID
- `options` (optional):
  - `include_transcript` (boolean): Include meeting-note transcript content in the output

**Returns:** `Promise<PageMarkdown>` — `{ object: 'page_markdown', id, markdown, truncated, unknown_block_ids }`

**Example:**

```typescript
const content = await notion.pages.getMarkdown('page-id');
console.log(content.markdown);
```

### `pages.updateMarkdown(pageId, options)`

Update a page's content as markdown. `options` is a discriminated union on `type`:

- `{ type: 'update_content', content_updates, allow_deleting_content?, allow_async? }` — find-and-replace edits. `content_updates` is an array of `{ old_str, new_str, replace_all_matches? }`.
- `{ type: 'replace_content', new_str, allow_deleting_content?, allow_async? }` — replace the entire page content.
- `{ type: 'insert_content', content, position?, after?, allow_async? }` — legacy.
- `{ type: 'replace_content_range', content, content_range, allow_deleting_content?, allow_async? }` — legacy.

When `allow_async: true` and the write is large, the API may return an `async_task` handle instead of completing synchronously — poll it with [`asyncTasks.poll()`](#async-tasks-api).

**Returns:** `Promise<MarkdownContentResponse>` — either a `PageMarkdown` or an `{ object: 'async_task', ... }` handle (discriminated on `object`)

**Example:**

```typescript
const result = await notion.pages.updateMarkdown('page-id', {
  type: 'update_content',
  content_updates: [{ old_str: 'Status: Draft', new_str: 'Status: Published' }],
  allow_async: true,
});

if (result.object === 'async_task') {
  const task = await notion.asyncTasks.poll(result.id);
  console.log(task.status);
} else {
  console.log(result.markdown);
}
```

### `pages.move(pageId, parent)`

Move a page to a new parent page or data source.

**Parameters:**

- `pageId` (string): Page ID
- `parent`: `{ type: 'page_id', page_id }` or `{ type: 'data_source_id', data_source_id }`

**Returns:** `Promise<Page>`

**Example:**

```typescript
await notion.pages.move('page-id', { type: 'page_id', page_id: 'new-parent-page-id' });
```

### `pages.trash(id)` / `pages.restore(id)`

Move a page to/from trash.

**Parameters:**

- `id` (string): Page ID

**Returns:** `Promise<Page>`

**Example:**

```typescript
await notion.pages.trash('page-id');
await notion.pages.restore('page-id');
```

### `pages.archive(id)`

> **Deprecated:** Use [`pages.trash(id)`](#pagestrashid--pagesrestoreid) instead. Kept as a thin wrapper around `trash()`.

---

## Blocks API

Interact with Notion blocks.

### `blocks.retrieve(id, options?)`

Retrieve a single block by ID.

**Parameters:**

- `id` (string): Block ID
- `options` (optional):
  - `filter_properties` (string[], max 100): Specific property IDs

**Returns:** `Promise<Block>`

**Example:**

```typescript
const block = await notion.blocks.retrieve('block-id');
console.log(block.type);

if (block.isTextBlock()) {
  console.log(block.getPlainText());
}
```

### `blocks.update(id, options)`

Update block content.

**Parameters:**

- `id` (string): Block ID
- `options`: Block-type-specific content

**Returns:** `Promise<Block>`

**Example:**

```typescript
// Update paragraph
await notion.blocks.update('block-id', {
  paragraph: {
    rich_text: [{ type: 'text', text: { content: 'Updated text' } }],
  },
});

// Update to-do checked status
await notion.blocks.update('block-id', {
  to_do: {
    rich_text: [{ type: 'text', text: { content: 'Task' } }],
    checked: true,
  },
});
```

### `blocks.delete(id)`

Delete (archive) a block.

**Parameters:**

- `id` (string): Block ID

**Returns:** `Promise<Block>`

**Example:**

```typescript
await notion.blocks.delete('block-id');
```

### `blocks.children.list(id, params?)`

List child blocks (paginated).

**Parameters:**

- `id` (string): Parent block or page ID
- `params` (optional):
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page

**Returns:** `Promise<PaginatedList<Block>>`

**Example:**

```typescript
import { paginate } from '@visus-io/notion-sdk-ts';

// Get first page
const response = await notion.blocks.children.list('page-id');
console.log(response.results.length);

// Get all blocks
const allBlocks = await paginate((cursor) =>
  notion.blocks.children.list('page-id', { start_cursor: cursor }),
);
```

### `blocks.children.append(id, options)`

Append child blocks to a block or page.

**Parameters:**

- `id` (string): Parent block or page ID
- `options`:
  - `children` (required, max 100): Array of blocks
  - `position` (optional): Where to insert — `{ type: 'after_block', after_block: { id: '...' } }`, `{ type: 'start' }`, or `{ type: 'end' }` (default when omitted)

**Returns:** `Promise<PaginatedList<Block>>`

**Example:**

```typescript
import { block } from '@visus-io/notion-sdk-ts';

await notion.blocks.children.append('page-id', {
  children: [
    block.heading2('New Section'),
    block.paragraph('Content goes here'),
    block.bulletedListItem('Item 1'),
    block.bulletedListItem('Item 2'),
  ],
});

// Insert after a specific block
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('Inserted text')],
  position: { type: 'after_block', after_block: { id: 'existing-block-id' } },
});

// Insert at the start
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('Prepended text')],
  position: { type: 'start' },
});
```

### `blocks.meetingNotes.query(options?)`

Query meeting-notes blocks across the workspace. No cursor-based pagination — only `limit` (1-50, default 50) and `hasMore`. Subject to the same [10,000-result cap](Pagination#working-around-the-10000-result-query-cap) as data source queries; check `requestStatus` on the result.

**Parameters:**

- `options` (optional):
  - `filter` (object): `{ operator: 'and' | 'or', filters: { property, filter }[] }` — `property` is one of `'title' | 'attendees' | 'created_time' | 'created_by' | 'last_edited_time' | 'last_edited_by'`
  - `sort` (array, max 100): `{ property, direction }[]`
  - `limit` (number, 1-50): Maximum results to return

**Returns:** `Promise<MeetingNotesQueryResult>` — `{ results: Block[], hasMore, requestStatus? }`

**Example:**

```typescript
const meetingNotes = await notion.blocks.meetingNotes.query({
  filter: {
    operator: 'and',
    filters: [{ property: 'created_time', filter: { on_or_after: '2026-01-01' } }],
  },
  limit: 20,
});
```

---

## Databases API

Interact with Notion databases.

### `databases.retrieve(id, options?)`

Retrieve a database by ID.

**Parameters:**

- `id` (string): Database ID
- `options` (optional):
  - `filter_properties` (string[], max 100): Specific property IDs

**Returns:** `Promise<Database>`

**Example:**

```typescript
const db = await notion.databases.retrieve('database-id');
console.log(db.getTitle());
console.log(db.dataSources[0].id);
```

### `databases.query(id, options?)`

Query database pages with filters and sorts.

**Parameters:**

- `id` (string): Database ID
- `options` (optional):
  - `filter` (object): Filter condition
  - `sorts` (array): Sort parameters
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page
  - `filter_properties` (string[], max 100): Property IDs to retrieve

**Returns:** `Promise<PaginatedList<Page>>`

**Example:**

```typescript
import { filter, sort } from '@visus-io/notion-sdk-ts';

const results = await notion.databases.query('database-id', {
  filter: filter.and(
    filter.status('Status').equals('In Progress'),
    filter.select('Priority').equals('High'),
  ),
  sorts: [sort.property('Due Date').ascending(), sort.createdTime().descending()],
  page_size: 50,
});

for (const page of results.results) {
  console.log(page.getTitle());
}
```

### `databases.create(options)`

Create a new database.

**Parameters:**

- `parent` (required): Page or workspace parent
- `title` (optional): Database title
- `description` (optional): Database description
- `initial_data_source` (required): Initial data source with properties
- `icon` (optional): Database icon
- `cover` (optional): Database cover
- `is_inline` (optional): Inline vs full-page database

**Returns:** `Promise<Database>`

**Example:**

```typescript
const db = await notion.databases.create({
  parent: { page_id: 'parent-page-id' },
  title: [{ type: 'text', text: { content: 'Tasks' } }],
  initial_data_source: {
    properties: {
      Name: { title: {} },
      Status: {
        status: {
          options: [
            { name: 'To Do', color: 'red' },
            { name: 'In Progress', color: 'yellow' },
            { name: 'Done', color: 'green' },
          ],
        },
      },
      Priority: {
        select: {
          options: [
            { name: 'High', color: 'red' },
            { name: 'Medium', color: 'yellow' },
            { name: 'Low', color: 'gray' },
          ],
        },
      },
      'Due Date': { date: {} },
    },
  },
});
```

### `databases.update(id, options)`

Update database title, description, icon, or cover.

**Parameters:**

- `id` (string): Database ID
- `options`:
  - `title` (optional): New title
  - `description` (optional): New description
  - `icon` (optional): New icon
  - `cover` (optional): New cover
  - `is_inline` (optional): Change inline status
  - `is_locked` (optional): Lock or unlock the database from editing
  - `parent` (optional): Move database

**Returns:** `Promise<Database>`

**Example:**

```typescript
import { icon, cover } from '@visus-io/notion-sdk-ts';

await notion.databases.update('database-id', {
  title: [{ type: 'text', text: { content: 'Updated Database' } }],
  icon: icon.emoji('📊'),
  cover: cover.external('https://example.com/cover.jpg'),
});
```

**Note:** To update database properties, use the [Data Sources API](#data-sources-api).

### `databases.trash(id)` / `databases.restore(id)`

Move a database to/from trash.

**Returns:** `Promise<Database>`

**Example:**

```typescript
await notion.databases.trash('database-id');
await notion.databases.restore('database-id');
```

### `databases.archive(id)`

> **Deprecated:** Use [`databases.trash(id)`](#databasestrashid--databasesrestoreid) instead. Kept as a thin wrapper around `trash()`.

---

## Data Sources API

Interact with database data sources.

### `dataSources.retrieve(id, options?)`

Retrieve a data source by ID.

**Parameters:**

- `id` (string): Data source ID
- `options` (optional):
  - `filter_properties` (string[], max 100): Specific property IDs

**Returns:** `Promise<DataSource>`

**Example:**

```typescript
const dataSource = await notion.dataSources.retrieve('data-source-id');
console.log(dataSource.name);
console.log(dataSource.getPropertyNames());
```

### `dataSources.query(id, options?)`

Query a data source with filters and sorts.

**Parameters:**

- `id` (string): Data source ID
- `options` (optional):
  - `result_type` ('page' | 'data_source'): Type of results to return
  - `filter` (object): Filter condition
  - `sorts` (array): Sort parameters
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page
  - `filter_properties` (string[], max 100): Specific property IDs to retrieve
  - `is_archived` (boolean): Return only archived pages (`true`) or only non-archived pages (`false`, default)
  - `in_trash` (boolean): **Deprecated.** Use `is_archived` instead. Kept as an alias forwarded into `is_archived`; if both are provided, `is_archived` takes precedence

**Returns:** `Promise<PaginatedList<Page | DataSource>>`

**Example:**

```typescript
const results = await notion.dataSources.query('data-source-id', {
  result_type: 'page',
  filter: filter.status('Status').equals('Active'),
  is_archived: false,
});
```

### `dataSources.create(options)`

Create a new data source under a database.

**Parameters:**

- `database_id` (required): Parent database ID
- `name` (required): Data source name
- `description` (optional): Description
- `properties` (required): Property configurations

**Returns:** `Promise<DataSource>`

**Example:**

```typescript
await notion.dataSources.create({
  database_id: 'database-id',
  name: 'Additional Data Source',
  properties: {
    Name: { title: {} },
    Notes: { rich_text: {} },
  },
});
```

### `dataSources.update(id, options)`

Update data source properties.

**Parameters:**

- `id` (string): Data source ID
- `options`:
  - `name` (optional): New name
  - `description` (optional): New description
  - `properties` (optional): Property updates

**Returns:** `Promise<DataSource>`

**Example:**

```typescript
// Add or update properties
await notion.dataSources.update('data-source-id', {
  properties: {
    'New Field': { number: {} },
    'Updated Field': {
      select: {
        options: [/* ... */],
      },
    },
  },
});
```

### `dataSources.listTemplates(dataSourceId, options?)`

List the templates available for a data source.

**Parameters:**

- `dataSourceId` (string): Data source ID
- `options` (optional):
  - `name` (string): Filter templates by name (case-insensitive substring match)
  - pagination parameters (`start_cursor`, `page_size`)

**Returns:** `Promise<DataSourceTemplateList>` — `{ templates: {id, name, is_default}[], has_more, next_cursor }`

**Example:**

```typescript
const templates = await notion.dataSources.listTemplates('data-source-id', { name: 'Bug' });
```

### `dataSources.trash(id)` / `dataSources.untrash(id)`

Move a data source to/from trash.

**Example:**

```typescript
await notion.dataSources.trash('data-source-id');
await notion.dataSources.untrash('data-source-id');
```

### `dataSources.archive(id)` / `dataSources.restore(id)`

> **Deprecated:** Use [`dataSources.trash(id)` / `dataSources.untrash(id)`](#datasourcestrashid--datasourcesuntrashid) instead. Kept as thin wrappers.

---

## Comments API

Interact with Notion comments.

### `comments.list(parentId, params?)`

List comments on a page or block (paginated).

**Parameters:**

- `parentId` (string): Page or block ID
- `params` (optional):
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page

**Returns:** `Promise<PaginatedList<Comment>>`

**Example:**

```typescript
import { paginate } from '@visus-io/notion-sdk-ts';

const comments = await notion.comments.list('page-id');
console.log(`${comments.results.length} comments`);

// Get all comments
const allComments = await paginate((cursor) =>
  notion.comments.list('page-id', { start_cursor: cursor }),
);
```

### `comments.create(options)`

Create a new comment. Exactly one of `rich_text`/`markdown` must be provided.

**Parameters:**

- `parent` (optional): Page or block parent — `{ page_id }` or `{ block_id }`
- `rich_text` (optional, max 100 items): Comment text as a rich text array. Exactly one of `rich_text`/`markdown` required
- `markdown` (optional): Comment text as a markdown string (inline formatting only). Exactly one of `rich_text`/`markdown` required
- `discussion_id` (optional): Reply to existing discussion
- `attachments` (optional, max 3): File attachments — `{ file_upload_id, type: 'file_upload' }[]`
- `display_name` (optional): Custom display name — `{ type: 'integration' }`, `{ type: 'user' }`, or `{ type: 'custom', custom: { name } }`

**Returns:** `Promise<Comment>`

**Example:**

```typescript
import { parent, richText } from '@visus-io/notion-sdk-ts';

// Create comment on page
await notion.comments.create({
  parent: parent.page('page-id'),
  rich_text: richText('Looks good!').build(),
});

// Create comment from a markdown string
await notion.comments.create({
  parent: parent.page('page-id'),
  markdown: 'Looks **good**!',
});

// Reply to discussion
const existing = await notion.comments.list('page-id');
const discussionId = existing.results[0].discussionId;

await notion.comments.create({
  discussion_id: discussionId,
  rich_text: richText('I agree!').build(),
});

// Comment with custom name
await notion.comments.create({
  parent: parent.page('page-id'),
  rich_text: richText('Build complete ✓').build(),
  display_name: { type: 'custom', custom: { name: 'CI Bot' } },
});
```

### `comments.update(commentId, options)`

Update an existing comment's content. Exactly one of `rich_text`/`markdown` must be provided.

**Parameters:**

- `commentId` (string): Comment ID
- `options`:
  - `rich_text` (optional, max 100 items): New comment text as a rich text array
  - `markdown` (optional): New comment text as a markdown string

**Returns:** `Promise<Comment>`

**Example:**

```typescript
await notion.comments.update('comment-id', { markdown: 'Updated comment text' });
```

### `comments.delete(commentId)`

Delete a comment. A connection can only delete comments it created.

**Parameters:**

- `commentId` (string): Comment ID

**Returns:** `Promise<Comment>`

**Example:**

```typescript
await notion.comments.delete('comment-id');
```

---

## Search API

Search across the workspace.

### `search.query(options?)`

Search for pages and data sources. As of API version 2025-09-03, search returns `data_source` objects instead of `database` objects.

**Parameters:**

- `options` (optional):
  - `query` (string): Search text
  - `filter` (object): Either `{ property: 'object', value: 'page' | 'data_source', in_trash? }` to filter by object type, or a standalone `{ in_trash: boolean }` to list only trashed content
  - `sort` (object): Sort by `'last_edited_time'` (ascending or descending)
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page

**Returns:** `Promise<PaginatedList<Page | DataSource>>`

**Example:**

```typescript
// Search for pages
const pageResults = await notion.search.query({
  query: 'project planning',
  filter: { property: 'object', value: 'page' },
});

// Search for data sources
const dsResults = await notion.search.query({
  filter: { property: 'object', value: 'data_source' },
  sort: { direction: 'descending', timestamp: 'last_edited_time' },
});

// List only trashed content
const trashedResults = await notion.search.query({
  filter: { in_trash: true },
});

// Search everything
const allResults = await notion.search.query({
  query: 'important',
});
```

---

## Users API

Interact with workspace users.

### `users.list(params?)`

List all users in the workspace (paginated).

**Parameters:**

- `params` (optional):
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page

**Returns:** `Promise<PaginatedList<User>>`

**Example:**

```typescript
import { paginate } from '@visus-io/notion-sdk-ts';

const users = await notion.users.list();
for (const user of users.results) {
  console.log(`${user.name} (${user.type})`);
}

// Get all users
const allUsers = await paginate((cursor) => notion.users.list({ start_cursor: cursor }));
```

### `users.retrieve(id)`

Retrieve a user by ID.

**Parameters:**

- `id` (string): User ID

**Returns:** `Promise<User>`

**Example:**

```typescript
const user = await notion.users.retrieve('user-id');
console.log(user.name);

if (user.isPerson()) {
  console.log(user.getEmail());
}
```

### `users.me()`

Get the bot user for the current integration token.

**Returns:** `Promise<User>`

**Example:**

```typescript
const bot = await notion.users.me();
console.log(`Bot: ${bot.name}`);
```

---

## File Uploads API

Upload and manage files.

### `fileUploads.uploadFile(filename, data, contentType)`

Upload a file in one call (handles initiate + upload + complete).

**Parameters:**

- `filename` (string): File name
- `data` (Buffer | ArrayBuffer | Blob): File data
- `contentType` (string): MIME type

**Returns:** `Promise<FileUpload>`

**Example:**

```typescript
import { readFileSync } from 'fs';

const upload = await notion.fileUploads.uploadFile(
  'document.pdf',
  readFileSync('./document.pdf'),
  'application/pdf',
);

console.log(`Upload status: ${upload.status}`);
console.log(`File ID: ${upload.id}`);
```

### `fileUploads.initiate(options)`

Step 1: Initiate a file upload.

**Parameters:**

- `name` (required): File name
- `content_type` (required): MIME type

**Returns:** `Promise<FileUpload>`

### `fileUploads.upload(url, data, contentType)`

Step 2: Upload file data to the provided URL.

**Parameters:**

- `url` (string): Upload URL from initiate response
- `data` (Buffer | ArrayBuffer | Blob): File data
- `contentType` (string): MIME type

**Returns:** `Promise<void>`

### `fileUploads.complete(url)`

Step 3: Mark upload as complete.

**Parameters:**

- `url` (string): Complete URL from initiate response

**Returns:** `Promise<FileUpload>`

### Multi-step Upload Example

```typescript
import { readFileSync } from 'fs';

// Step 1: Initiate
const init = await notion.fileUploads.initiate({
  name: 'document.pdf',
  content_type: 'application/pdf',
});

// Step 2: Upload data
const fileData = readFileSync('./document.pdf');
await notion.fileUploads.upload(init.uploadUrl, fileData, 'application/pdf');

// Step 3: Complete
const completed = await notion.fileUploads.complete(init.completeUrl);
console.log(`Status: ${completed.status}`);
```

### `fileUploads.retrieve(id)`

Check upload status.

**Parameters:**

- `id` (string): Upload ID

**Returns:** `Promise<FileUpload>`

**Example:**

```typescript
const status = await notion.fileUploads.retrieve('upload-id');

if (status.isUploaded()) {
  console.log('File ready to use!');
} else if (status.isFailed()) {
  console.error('Upload failed');
}
```

---

## Async Tasks API

Poll the status of long-running Notion operations (e.g. an async markdown write).

### `asyncTasks.retrieve(taskId)`

Retrieve the current status of an async task.

**Parameters:**

- `taskId` (string): Task ID

**Returns:** `Promise<AsyncTask>`

**Example:**

```typescript
const task = await notion.asyncTasks.retrieve('task-id');
console.log(task.status);
```

### `asyncTasks.poll(taskId, options?)`

Poll an async task until it reaches a terminal status (`succeeded` or `failed`), sleeping between polls for at least the `poll_after_seconds` value returned in the task body.

**Parameters:**

- `taskId` (string): Task ID
- `options` (optional):
  - `timeoutMs` (number, default 300000 / 5 minutes): Maximum time to wait

**Returns:** `Promise<AsyncTask>`

**Throws:** `NotionRequestTimeoutError` if the task doesn't reach a terminal status within `timeoutMs`

**Example:**

```typescript
const task = await notion.asyncTasks.poll('task-id', { timeoutMs: 60_000 });

if (task.isSucceeded()) {
  console.log(task.result);
} else if (task.isFailed()) {
  console.error(task.error);
}
```

---

## Custom Emojis API

List custom emojis available in the workspace.

### `customEmojis.list(options?)`

List the custom emojis available in the workspace (paginated).

**Parameters:**

- `options` (optional):
  - `name` (string): Filter by exact name match
  - pagination parameters (`start_cursor`, `page_size`)

**Returns:** `Promise<PaginatedList<CustomEmoji>>`

**Example:**

```typescript
import { paginate } from '@visus-io/notion-sdk-ts';

const emojis = await notion.customEmojis.list({ name: 'party-parrot' });

// Get all custom emojis
const allEmojis = await paginate((cursor) => notion.customEmojis.list({ start_cursor: cursor }));
```

Reference a custom emoji as an icon with the [`icon.customEmoji(id)`](Helpers#icon-helpers) helper.

---

## Views API

Manage how a database/data source's rows are displayed (table, board, calendar, etc.). Requires API version `2025-09-03` or later.

### `views.list(options)`

List the views for a database or data source. Exactly one of `database_id`/`data_source_id` must be provided.

**Parameters:**

- `options`:
  - `database_id` (optional): List views for this database
  - `data_source_id` (optional): List views for this data source
  - pagination parameters (`start_cursor`, `page_size`)

**Returns:** `Promise<PaginatedList<View>>`

**Throws:** `NotionValidationError` if neither or both of `database_id`/`data_source_id` are provided

**Example:**

```typescript
const views = await notion.views.list({ data_source_id: 'data-source-id' });
```

### `views.retrieve(viewId)`

Retrieve a view by ID.

**Returns:** `Promise<View>`

### `views.create(options)`

Create a new view. Exactly one of `database_id`/`view_id`/`create_database` must be provided to select the parent context.

**Parameters:**

- `options`:
  - `data_source_id` (required): The data source the view displays
  - `name` (required): View name
  - `type` (required): View layout — `'table' | 'board' | 'list' | 'calendar' | 'timeline' | 'gallery' | 'form' | 'chart' | 'map' | 'dashboard'`
  - `database_id` (optional): Attach the view to this existing database
  - `view_id` (optional): Clone the configuration of this existing view
  - `create_database` (optional, `true`): Create a new database to hold the view
  - `filter` / `sorts` / `quick_filters` / `configuration` / `position` (optional)

**Returns:** `Promise<View>`

**Throws:** `NotionValidationError` if not exactly one of `database_id`/`view_id`/`create_database` is provided

**Example:**

```typescript
const view = await notion.views.create({
  data_source_id: 'data-source-id',
  database_id: 'database-id',
  name: 'By Priority',
  type: 'board',
  sorts: [{ property: 'Priority', direction: 'descending' }],
});
```

### `views.update(viewId, options)`

Update a view's name, filter, sorts, quick filters, or configuration. Passing `null` for `filter`/`sorts`/`quick_filters` clears the existing value.

**Returns:** `Promise<View>`

### `views.delete(viewId)`

Delete a view.

**Returns:** `Promise<ViewDeleteResult>` — Notion's delete-view response only includes `object`/`id`/`parent`/`type`, so this returns that partial shape rather than a full `View` model.

### `views.queries` (sub-resource)

Query a view's rows. Non-standard pagination shape: results include a `totalCount` and `expiresAt`, and expire roughly **15 minutes** after creation — after which `queries.get()` can no longer retrieve them.

- `views.queries.create(viewId, options?)` — create a new query. `options`: `{ filter?, sorts?, ...pagination }`. Returns `Promise<ViewQueryResult>`.
- `views.queries.get(viewId, queryId)` — retrieve the results of a previously created query. Returns `Promise<ViewQueryResult>`.
- `views.queries.delete(viewId, queryId)` — delete a view query. Returns `Promise<void>`.

`ViewQueryResult`: `{ id, viewId, expiresAt: Date, totalCount, results: Page[], nextCursor, hasMore, requestStatus? }`. Like `blocks.meetingNotes.query`, view queries can hit the [10,000-result cap](Pagination#working-around-the-10000-result-query-cap) — check `requestStatus`.

**Example:**

```typescript
const query = await notion.views.queries.create('view-id', {
  filter: { property: 'Status', status: { equals: 'Done' } },
});

console.log(`${query.totalCount} matching rows`);

for (const page of query.results) {
  console.log(page.getTitle());
}

await notion.views.queries.delete('view-id', query.id);
```

---

## Related Pages

- **[Getting Started](Getting-Started)** - Quick start guide
- **[Common Use Cases](Common-Use-Cases)** - Practical examples
- **[Helpers](Helpers)** - Helper functions for building requests
- **[Models](Models)** - Understanding response models
- **[Pagination](Pagination)** - Handling paginated responses
- **[Error Handling](Error-Handling)** - Handling API errors

---

[← Back to Home](Home)
