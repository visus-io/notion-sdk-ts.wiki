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

### `pages.archive(id)`

Archive a page.

**Parameters:**

- `id` (string): Page ID

**Returns:** `Promise<Page>`

**Example:**

```typescript
await notion.pages.archive('page-id');
```

### `pages.restore(id)`

Restore an archived page.

**Parameters:**

- `id` (string): Page ID

**Returns:** `Promise<Page>`

**Example:**

```typescript
await notion.pages.restore('page-id');
```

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

### `databases.archive(id)` / `databases.restore(id)`

Archive or restore a database.

**Returns:** `Promise<Database>`

**Example:**

```typescript
await notion.databases.archive('database-id');
await notion.databases.restore('database-id');
```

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
  - `in_trash` (boolean, deprecated): Alias for `is_archived`; use `is_archived` instead. If both are set, `is_archived` wins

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
        options: [
          /* ... */
        ],
      },
    },
  },
});
```

### `dataSources.archive(id)` / `dataSources.restore(id)`

Archive or restore a data source.

### `dataSources.trash(id)` / `dataSources.untrash(id)`

Move data source to/from trash.

**Example:**

```typescript
await notion.dataSources.trash('data-source-id');
await notion.dataSources.untrash('data-source-id');
```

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

Create a new comment.

**Parameters:**

- `parent` (required): Page or block parent
- `rich_text` (required): Comment text
- `discussion_id` (optional): Reply to existing discussion
- `attachments` (optional, max 3): File attachments
- `display_name` (optional): Custom display name

**Returns:** `Promise<Comment>`

**Example:**

```typescript
import { parent, richText } from '@visus-io/notion-sdk-ts';

// Create comment on page
await notion.comments.create({
  parent: parent.page('page-id'),
  rich_text: richText('Looks good!').build(),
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
  display_name: 'CI Bot',
});
```

---

## Search API

Search across the workspace.

### `search.query(options?)`

Search for pages and databases/data sources.

**Parameters:**

- `options` (optional):
  - `query` (string): Search text
  - `filter` (object): Filter by object type (`'page'`, `'database'`, `'data_source'`)
  - `sort` (object): Sort by `'last_edited_time'` (ascending or descending)
  - `start_cursor` (string): Pagination cursor
  - `page_size` (number, max 100): Results per page

**Returns:** `Promise<PaginatedList<Page | Database | DataSource>>`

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

## Related Pages

- **[Getting Started](Getting-Started)** - Quick start guide
- **[Common Use Cases](Common-Use-Cases)** - Practical examples
- **[Helpers](Helpers)** - Helper functions for building requests
- **[Models](Models)** - Understanding response models
- **[Pagination](Pagination)** - Handling paginated responses
- **[Error Handling](Error-Handling)** - Handling API errors

---

[← Back to Home](Home)
