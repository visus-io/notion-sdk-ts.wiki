# @visus-io/notion-sdk-ts Wiki

Welcome to the comprehensive documentation for `@visus-io/notion-sdk-ts` - a type-safe TypeScript SDK for the Notion API with Zod validation, OOP models, and ergonomic helpers.

## Quick Links

- [GitHub Repository](https://github.com/visus-io/notion-sdk-ts)
- [npm Package](https://www.npmjs.com/package/@visus-io/notion-sdk-ts)
- [Official Notion API Documentation](https://developers.notion.com/reference/intro)
- [Notion API Changelog](https://developers.notion.com/page/changelog)

## Key Features

- **Type-safe** Zod v4 runtime validation on every API response; full TypeScript declarations
- **Complete API coverage** Pages, Blocks, Databases, Data Sources, Comments, Search, Users, File Uploads
- **Ergonomic helpers** `block`, `richText`, `filter`, `sort`, `prop`, `parent`, `icon`, `cover`, `paginate` factories eliminate verbose JSON
- **OOP models** `Page`, `Block`, `Database`, `User`, `Comment`, `DataSource`, `FileUpload`, `RichText` with convenience methods
- **Automatic pagination** `paginate()` and `paginateIterator()` helpers automatically fetch all pages
- **Automatic rate limiting** Respects `Retry-After` header with exponential backoff fallback (configurable)
- **Client-side size validation** Enforces Notion API size limits before sending requests
- **Zero bloat** Single runtime dependency (`zod`); uses built-in `fetch` (Node 18+)

## Installation

```bash
npm install @visus-io/notion-sdk-ts
```

**Requirements:** Node.js 18+ (uses native `fetch`)

## Documentation

### Getting Started

- **[Getting Started](Getting-Started)** - Installation, quick start examples, and basic configuration
- **[Migration Guide](Migration-Guide)** - Migrating to API version 2025-09-03
- **[Common Use Cases](Common-Use-Cases)** - Practical examples and workflows

### Core Concepts

- **[Helpers](Helpers)** - Rich Text, Block Builder, Page Properties, Filters, Sorting, Parent/Icon/Cover/File
- **[Models](Models)** - Page, Block, Database, DataSource, User, Comment, FileUpload, RichText
- **[API Reference](API-Reference)** - Complete API endpoint documentation

### Configuration & Advanced Topics

- **[Configuration & Features](Configuration)** - Client options, rate limiting, retries, timeouts
- **[Error Handling](Error-Handling)** - Error types, codes, and handling patterns
- **[Pagination](Pagination)** - Automatic pagination helpers and patterns
- **[Request Size Limits](Request-Size-Limits)** - Notion API size limits and enforcement

### Development

- **[TypeScript Support](TypeScript-Support)** - Types, schemas, and type safety
- **[Development & Contributing](Development)** - Project structure, commands, and architecture

## Quick Example

```typescript
import { Notion, block, richText, filter, sort, prop, parent } from '@visus-io/notion-sdk-ts';

const notion = new Notion({ auth: process.env.NOTION_TOKEN });

// Retrieve a page
const page = await notion.pages.retrieve('page-id');
console.log(page.getTitle());

// Create a page in a database
const database = await notion.databases.retrieve('database-id');
const dataSourceId = database.dataSources[0].id;

await notion.pages.create({
  parent: parent.dataSource(dataSourceId, database.id),
  properties: {
    Name: prop.title('New Task'),
    Status: prop.status('In Progress'),
    Priority: prop.select('High'),
  },
});

// Query a database with filters
const results = await notion.databases.query('database-id', {
  filter: filter.and(
    filter.status('Status').equals('In Progress'),
    filter.select('Priority').equals('High'),
  ),
  sorts: [sort.property('Due Date').ascending()],
});
```

## Need Help?

- Check the [Common Use Cases](Common-Use-Cases) page for practical examples
- Review the [API Reference](API-Reference) for detailed endpoint documentation
- See the [Error Handling](Error-Handling) page for troubleshooting tips
- Consult the [Migration Guide](Migration-Guide) if upgrading from an older version

## Contributing

We welcome contributions! See the [Development & Contributing](Development) page for information about:

- Project structure and architecture
- Development commands
- How to contribute

---

**License:** [View on GitHub](https://github.com/visus-io/notion-sdk-ts/blob/main/LICENSE)
