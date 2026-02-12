# Migration Guide: API Version 2025-09-03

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

If you need to stay on the old API version temporarily:

```typescript
const notion = new Notion({
  auth: process.env.NOTION_TOKEN,
  notionVersion: '2022-06-28', // Use old version
});
```

**Warning:** The old version may not work correctly with databases that have multiple data sources. We strongly recommend migrating to `2025-09-03` as soon as possible.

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

- [Official Notion API Upgrade Guide](https://developers.notion.com/guides/get-started/upgrade-guide-2025-09-03)
- [Notion API Changelog](https://developers.notion.com/page/changelog)

## Need Help?

- Check [Common Use Cases](Common-Use-Cases) for updated examples
- Review the [API Reference](API-Reference) for detailed endpoint documentation
- See [Error Handling](Error-Handling) for troubleshooting tips

---

[← Back to Home](Home)
