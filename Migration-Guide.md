# Migration Guide

---

## Migration Guide: API Version 2026-03-11

**The SDK now targets Notion API version `2026-03-11`** (previously `2025-09-03`). This version introduces breaking changes to the trash/archive semantics, block children append API, and a block type rename. The ability to override the API version has also been removed.

Reference: [Notion Upgrade Guide — 2026-03-11](https://developers.notion.com/guides/get-started/upgrade-guide-2026-03-11)

### What Changed

#### 1. `archived` → `in_trash`

The `archived` field is renamed to `in_trash` across all API response payloads and request bodies for pages, blocks, databases, and data sources. The model getter is renamed accordingly (`archived` → `inTrash`).

```typescript
// OLD (2025-09-03)
const page = await notion.pages.retrieve('page-id');
console.log(page.archived); // boolean

await notion.pages.update('page-id', { archived: true });

// NEW (2026-03-11)
const page = await notion.pages.retrieve('page-id');
console.log(page.inTrash); // boolean

await notion.pages.update('page-id', { in_trash: true });
```

The convenience methods `archive()` and `restore()` still work and their signatures have not changed:

```typescript
await notion.pages.archive('page-id');   // sets in_trash: true
await notion.pages.restore('page-id');   // sets in_trash: false
```

The same applies to `blocks`, `databases`, and `dataSources`.

#### 2. `after` → `position` object (Append Block Children)

The flat `after` string parameter on `blocks.children.append()` is replaced by a structured `position` union:

| Old | New |
|-----|-----|
| `after: 'block-id'` | `position: { type: 'after_block', after_block: { id: 'block-id' } }` |
| _(omitted — appends to end)_ | `position: { type: 'end' }` or omit `position` |
| _(not available)_ | `position: { type: 'start' }` |

```typescript
// OLD (2025-09-03)
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('New content')],
  after: 'existing-block-id',
});

// NEW (2026-03-11)
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('New content')],
  position: { type: 'after_block', after_block: { id: 'existing-block-id' } },
});

// Insert at the start
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('Prepended content')],
  position: { type: 'start' },
});

// Insert at the end (default — omitting position still works)
await notion.blocks.children.append('page-id', {
  children: [block.paragraph('Appended content')],
});
```

The `BlockPosition` type is exported from the package:

```typescript
import type { BlockPosition } from '@visus-io/notion-sdk-ts';
```

#### 3. `transcription` → `meeting_notes` block type

The `transcription` block type is renamed to `meeting_notes`.

```typescript
// OLD (2025-09-03)
import { block } from '@visus-io/notion-sdk-ts';
block.transcription({ /* ... */ });
// → { type: 'transcription', transcription: { ... } }

// NEW (2026-03-11)
block.meetingNotes({ /* ... */ });
// → { type: 'meeting_notes', meeting_notes: { ... } }
```

If you are reading block objects from the API and branching on `block.type`, update the string literal:

```typescript
// OLD
if (block.type === 'transcription') { ... }

// NEW
if (block.type === 'meeting_notes') { ... }
```

#### 4. `notionVersion` option removed; `NOTION_VERSION` constant added

The `notionVersion` option on `NotionClientOptions` has been removed. Passing it is now a compile-time error.

Instead, the target API version is exported as a read-only constant:

```typescript
// OLD (2025-09-03) — no longer valid
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  notionVersion: '2022-06-28', // ← compile error in 3.x
});

// NEW (2026-03-11)
import { NOTION_VERSION } from '@visus-io/notion-sdk-ts';
console.log(NOTION_VERSION); // '2026-03-11'

const notion = new Notion({ auth: process.env.NOTION_TOKEN }); // version is fixed
```

### Migration Checklist (2025-09-03 → 2026-03-11)

- [ ] Replace `page.archived` / `block.archived` / `db.archived` / `ds.archived` getter reads with `.inTrash`
- [ ] Replace `{ archived: true/false }` in `update()` option objects with `{ in_trash: true/false }`
- [ ] Replace `after: 'id'` in `blocks.children.append()` with `position: { type: 'after_block', after_block: { id: 'id' } }`
- [ ] Replace `block.transcription(...)` helper calls with `block.meetingNotes(...)`
- [ ] Replace `if (block.type === 'transcription')` checks with `'meeting_notes'`
- [ ] Remove `notionVersion` from `NotionClientOptions` if present — replace with the `NOTION_VERSION` constant if you need to inspect the version

---

## Migration Guide: API Version 2025-09-03

**This SDK now defaults to Notion API version `2025-09-03`** (previously `2022-06-28`). This version introduces breaking changes to support multi-source databases.

## Overview

The 2025-09-03 API version restructures how databases work to support multiple data sources. The main changes affect:

- **Database creation** - Properties moved to `initial_data_source`
- **Database updates** - Use Data Sources API instead
- **Page creation** - Requires both data source ID and database ID
- **Search API** - Returns `DataSource` objects instead of `Database` objects

## What Changed

### 1. Database Creation

Properties are now specified under `initial_data_source.properties` instead of top-level `properties`.

#### Old (2022-06-28)

```typescript
await notion.databases.create({
  parent: { page_id: 'page-id' },
  properties: {
    Name: { title: {} },
    Status: {
      select: {
        options: [
          { name: 'To Do', color: 'red' },
          { name: 'In Progress', color: 'yellow' },
          { name: 'Done', color: 'green' },
        ],
      },
    },
  },
});
```

#### New (2025-09-03)

```typescript
await notion.databases.create({
  parent: { page_id: 'page-id' },
  initial_data_source: {
    properties: {
      Name: { title: {} },
      Status: {
        select: {
          options: [
            { name: 'To Do', color: 'red' },
            { name: 'In Progress', color: 'yellow' },
            { name: 'Done', color: 'green' },
          ],
        },
      },
    },
  },
});
```

**Key change:** Wrap properties in `initial_data_source` object.

### 2. Database Updates

The `properties` field has been removed from database update options. Use the Data Sources API instead.

#### Old (2022-06-28)

```typescript
// Update properties directly on database
await notion.databases.update('db-id', {
  properties: { NewField: { number: {} } },
});
```

#### New (2025-09-03)

```typescript
// Step 1: Get the data source ID
const db = await notion.databases.retrieve('db-id');
const dataSourceId = db.dataSources[0].id;

// Step 2: Update properties on the data source
await notion.dataSources.update(dataSourceId, {
  properties: { NewField: { number: {} } },
});
```

**Key change:** Properties are now managed through the Data Sources API, not the Databases API.

### 3. Search API

Search now returns `DataSource` objects instead of `Database` objects when filtering for databases.

#### Old (2022-06-28)

```typescript
const results = await notion.search.query({
  filter: { property: 'object', value: 'database' },
});

// Results contain Database objects
for (const db of results.results) {
  console.log(db.title);
}
```

#### New (2025-09-03)

```typescript
const results = await notion.search.query({
  filter: { property: 'object', value: 'data_source' },
});

// Results contain DataSource objects
for (const ds of results.results) {
  console.log(ds.name);
}
```

**Key changes:**

- Filter value changed from `'database'` to `'data_source'`
- Results are `DataSource` objects, not `Database` objects

### 4. Page Creation with Database Parent

Use `parent.dataSource(dataSourceId, databaseId)` instead of `parent.database(id)`.

#### Old (2022-06-28)

```typescript
import { parent, prop } from '@visus-io/notion-sdk-ts';

await notion.pages.create({
  parent: parent.database('database-id'),
  properties: {
    Name: prop.title('Task'),
    Status: prop.status('To Do'),
  },
});
```

#### New (2025-09-03)

```typescript
import { parent, prop } from '@visus-io/notion-sdk-ts';

// Step 1: Get the data source ID
const db = await notion.databases.retrieve('database-id');
const dataSourceId = db.dataSources[0].id;

// Step 2: Create page with both IDs
await notion.pages.create({
  parent: parent.dataSource(dataSourceId, db.id),
  properties: {
    Name: prop.title('Task'),
    Status: prop.status('To Do'),
  },
});
```

**Key change:** Both data source ID and database ID are now required.

## How to Get Data Source IDs

Every database has one or more data sources. In most cases, you'll use the first (and only) data source.

```typescript
// Retrieve a database
const database = await notion.databases.retrieve('database-id');

// Get the first data source
const dataSourceId = database.dataSources[0].id;

// Or iterate through all data sources
database.dataSources.forEach((ds) => {
  console.log(`Data Source: ${ds.name} (${ds.id})`);
});
```

## Migration Checklist

Use this checklist to migrate your code:

- [ ] **Database Creation**
  - [ ] Wrap `properties` in `initial_data_source` object
  - [ ] Update parent to use `{ page_id }` or `{ workspace: true }`

- [ ] **Database Updates**
  - [ ] Replace `databases.update()` with `dataSources.update()` for property changes
  - [ ] Get data source ID before updating properties

- [ ] **Page Creation**
  - [ ] Get data source ID from database
  - [ ] Use `parent.dataSource(dataSourceId, databaseId)` instead of `parent.database(id)`

- [ ] **Search API**
  - [ ] Change filter value from `'database'` to `'data_source'`
  - [ ] Update result handling for `DataSource` objects

- [ ] **Database Queries**
  - [ ] No changes needed - `databases.query()` still works the same way

## Reverting to Old Version

Version overrides are no longer supported as of SDK v3.x. The SDK is tightly coupled to a single Notion API version — see [the 2026-03-11 migration section](#migration-guide-api-version-2026-03-11) for details. If you need the old API v2022-06-28 behaviour you must pin your package to `@visus-io/notion-sdk-ts@1.x`.

## Common Migration Patterns

### Pattern 1: Database Setup Function

#### Old

```typescript
async function createProjectDatabase(pageId: string) {
  return await notion.databases.create({
    parent: { page_id: pageId },
    title: [{ type: 'text', text: { content: 'Projects' } }],
    properties: {
      Name: { title: {} },
      Status: { status: {} },
      Priority: {
        select: {
          options: [
            /* ... */
          ],
        },
      },
    },
  });
}
```

#### New

```typescript
async function createProjectDatabase(pageId: string) {
  return await notion.databases.create({
    parent: { page_id: pageId },
    title: [{ type: 'text', text: { content: 'Projects' } }],
    initial_data_source: {
      properties: {
        Name: { title: {} },
        Status: { status: {} },
        Priority: {
          select: {
            options: [
              /* ... */
            ],
          },
        },
      },
    },
  });
}
```

### Pattern 2: Add Database Column Function

#### Old

```typescript
async function addColumn(databaseId: string, name: string, type: any) {
  return await notion.databases.update(databaseId, {
    properties: { [name]: type },
  });
}
```

#### New

```typescript
async function addColumn(databaseId: string, name: string, type: any) {
  // Get data source first
  const db = await notion.databases.retrieve(databaseId);
  const dataSourceId = db.dataSources[0].id;

  // Update data source
  return await notion.dataSources.update(dataSourceId, {
    properties: { [name]: type },
  });
}
```

### Pattern 3: Create Database Page Function

#### Old

```typescript
async function createTask(databaseId: string, title: string) {
  return await notion.pages.create({
    parent: parent.database(databaseId),
    properties: {
      Name: prop.title(title),
    },
  });
}
```

#### New

```typescript
async function createTask(databaseId: string, title: string) {
  // Get data source first
  const db = await notion.databases.retrieve(databaseId);
  const dataSourceId = db.dataSources[0].id;

  return await notion.pages.create({
    parent: parent.dataSource(dataSourceId, databaseId),
    properties: {
      Name: prop.title(title),
    },
  });
}
```

## More Information

For complete details about the API changes, see:

- [Official Notion API Upgrade Guide (2026-03-11)](https://developers.notion.com/guides/get-started/upgrade-guide-2026-03-11)
- [Official Notion API Upgrade Guide (2025-09-03)](https://developers.notion.com/guides/get-started/upgrade-guide-2025-09-03)
- [Notion API Changelog](https://developers.notion.com/page/changelog)

## Need Help?

- Check [Common Use Cases](Common-Use-Cases) for updated examples
- Review the [API Reference](API-Reference) for detailed endpoint documentation
- See [Error Handling](Error-Handling) for troubleshooting tips

---

[← Back to Home](Home)
