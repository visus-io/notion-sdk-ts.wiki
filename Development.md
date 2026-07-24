# Development & Contributing

Information for developers who want to contribute to or understand the SDK's architecture.

## Table of Contents

- [Development Commands](#development-commands)
- [Project Structure](#project-structure)
- [Architecture Overview](#architecture-overview)
- [Testing](#testing)
- [Linting & Formatting](#linting--formatting)
- [Contributing](#contributing)

---

## Development Commands

```bash
# Install dependencies
npm install

# Build the project
npm run build            # Compile TypeScript to dist/

# Testing
npm test                 # Run tests (Vitest)
npm run test:watch       # Watch mode
npm run test:coverage    # Coverage report (v8)

# Code quality
npm run lint             # ESLint
npm run lint:fix         # Auto-fix lint issues
npm run format           # Prettier
npm run format:check     # Check formatting
```

---

## Project Structure

```
src/
├── index.ts                     # Entry point — re-exports everything
├── notion.ts                    # Notion class (main SDK entry)
├── client.ts                    # HTTP client with retry logic
├── errors.ts                    # NotionAPIError, NotionNetworkError, NotionRequestTimeoutError
├── validation.ts                # NotionValidationError, LIMITS, size-limit validators
├── api/
│   ├── blocks.api.ts            # Blocks API
│   ├── comments.api.ts          # Comments API
│   ├── databases.api.ts         # Databases API
│   ├── dataSources.api.ts       # Data Sources API
│   ├── fileUploads.api.ts       # File Uploads API
│   ├── pages.api.ts             # Pages API
│   ├── search.api.ts            # Search API
│   └── users.api.ts             # Users API
├── helpers/
│   ├── block.helpers.ts         # block.paragraph(), block.heading1(), etc.
│   ├── richText.helpers.ts      # richText(), RichTextBuilder
│   ├── filter.helpers.ts        # filter.status(), filter.and(), etc.
│   ├── sort.helpers.ts          # sort.property(), sort.createdTime()
│   ├── property.helpers.ts      # prop.title(), prop.select(), etc.
│   ├── parent.helpers.ts        # parent.dataSource(), parent.page(), parent.workspace()
│   └── file.helpers.ts          # icon, cover, notionFile
├── models/
│   ├── base.model.ts            # Abstract BaseModel<T> with Zod validation
│   ├── page.model.ts            # Page
│   ├── block.model.ts           # Block
│   ├── database.model.ts        # Database
│   ├── dataSource.model.ts      # DataSource
│   ├── comment.model.ts         # Comment
│   ├── user.model.ts            # User
│   ├── fileUpload.model.ts      # FileUpload
│   └── richText.model.ts        # RichText (toPlainText/toMarkdown/toHTML)
└── schemas/
    ├── page.schema.ts           # pageSchema + NotionPage
    ├── block.schema.ts          # blockSchema + NotionBlock (31 types)
    ├── database.schema.ts       # databaseSchema + NotionDatabase
    ├── dataSource.schema.ts     # dataSourceSchema + NotionDataSource
    ├── comment.schema.ts        # commentSchema + NotionComment
    ├── user.schema.ts           # userSchema + NotionUser
    ├── fileUpload.schema.ts     # fileUploadSchema + NotionFileUpload
    ├── pageProperties.schema.ts # 21 page property value types
    ├── propertyObjects.schema.ts# 21 database property config types
    ├── richText.schema.ts       # richTextSchema + 3 types + 6 mention types
    ├── pagination.schema.ts     # PaginatedList<T>, PaginationParameters
    ├── parent.schema.ts         # 5 parent types
    ├── file.schema.ts           # 3 file variants
    ├── emoji.schema.ts          # NotionEmoji
    ├── colors.ts                # NOTION_COLORS (19 colors)
    └── codeLanguages.ts         # CODE_BLOCK_LANGUAGES (75 languages)
```

### Key Files

- **`src/index.ts`** - Main entry point that re-exports all public APIs
- **`src/notion.ts`** - Main `Notion` class that provides the top-level API
- **`src/client.ts`** - HTTP client with retry logic, rate limiting, and error handling
- **`src/errors.ts`** - Custom error classes
- **`src/validation.ts`** - Client-side validation and size limit enforcement

---

## Architecture Overview

The SDK follows a layered architecture:

```
┌─────────────────────────────────────────┐
│  User Code (Application)                │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│  Notion Class (Facade)                  │
│  - notion.pages.*                       │
│  - notion.blocks.*                      │
│  - notion.databases.*                   │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│  API Classes                            │
│  - PagesAPI, BlocksAPI, etc.            │
│  - Endpoint logic                       │
│  - Zod parsing                          │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│  NotionClient (HTTP Transport)          │
│  - fetch wrapper                        │
│  - Retry logic                          │
│  - Rate limiting                        │
│  - Error handling                       │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│  Notion API (External)                  │
└─────────────────────────────────────────┘
```

### Data Flow

1. **Request**: User calls `notion.pages.retrieve('page-id')`
2. **Validation**: Client-side validation (size limits, etc.)
3. **HTTP**: `NotionClient` makes HTTP request with retry logic
4. **Response**: Raw JSON response from Notion API
5. **Parsing**: Zod schema validates and parses response
6. **Model**: Data wrapped in `Page` model with helper methods
7. **Return**: Type-safe `Page` object returned to user

### Key Design Patterns

- **Facade Pattern**: `Notion` class provides simple interface to complex API subsystems
- **Builder Pattern**: `richText()`, `block.*()`, and `filter.*()` use fluent builders
- **Model Pattern**: All responses wrapped in model classes with helper methods
- **Validation Pattern**: Zod schemas for runtime validation, TypeScript for compile-time types

---

## Testing

The SDK uses **Vitest** for testing.

### Test Structure

Tests are colocated with source files using `.test.ts` suffix:

```
src/
├── models/
│   ├── page.model.ts
│   └── page.model.test.ts       # Tests for Page model
├── helpers/
│   ├── richText.helpers.ts
│   └── richText.helpers.test.ts # Tests for richText helper
├── api/
│   ├── pages.api.ts
│   ├── pages.api.test.ts             # Unit tests (mocked fetch)
│   └── pages.api.integration.test.ts # Integration tests (MSW-mocked HTTP)
└── testUtils/
    ├── fixtures.ts       # Builders for realistic Notion API response shapes
    ├── mswServer.ts       # Shared MSW server instance + fixed test base URLs/token
    └── mswLifecycle.ts    # `useMswServer()` wires MSW into a test file's lifecycle hooks
```

API modules that hit the network also have an `*.api.integration.test.ts` file alongside the
regular `*.api.test.ts` unit tests. Integration tests use [MSW](https://mswjs.io/) to intercept
requests at the network level (via `useMswServer()`), exercising `NotionClient` end-to-end
(headers, retries, query/body construction) instead of mocking `fetch` directly.

### Running Tests

```bash
# Run all tests
npm test

# Watch mode (re-run on changes)
npm run test:watch

# Coverage report
npm run test:coverage
```

### Test Configuration

- **Runner:** Vitest
- **Environment:** Node
- **Coverage:** v8 provider
- **Global APIs:** `describe`, `it`, `expect` available without imports

### Writing Tests

```typescript
// src/helpers/example.test.ts
import { describe, it, expect } from 'vitest';
import { richText } from './richText.helpers';

describe('richText', () => {
  it('should create plain text', () => {
    const result = richText('Hello').build();
    expect(result).toHaveLength(1);
    expect(result[0].plain_text).toBe('Hello');
  });

  it('should apply bold formatting', () => {
    const result = richText('Bold').bold().build();
    expect(result[0].annotations.bold).toBe(true);
  });
});
```

---

## Linting & Formatting

### ESLint

Configuration in `.eslintrc.json`:

- **Parser:** `@typescript-eslint/parser`
- **Plugins:** `@typescript-eslint`
- **Rules:**
  - `consistent-type-imports`
  - `no-floating-promises`
  - `prefer-const`
  - `eqeqeq` (strict equality)
  - No `.js` extensions in imports/exports

```bash
# Run ESLint
npm run lint

# Auto-fix issues
npm run lint:fix
```

### Prettier

Configuration in `.prettierrc`:

- Single quotes
- Semicolons required
- Trailing commas (all)
- 100 char print width
- 2-space indentation

```bash
# Format all files
npm run format

# Check formatting
npm run format:check
```

---

## Contributing

We welcome contributions! Here's how to get started:

### 1. Fork and Clone

```bash
git clone https://github.com/visus-io/notion-sdk-ts.git
cd notion-sdk-ts
npm install
```

### 2. Create a Branch

```bash
git checkout -b feature/my-new-feature
```

### 3. Make Changes

- Write code following existing patterns
- Add tests for new features
- Update documentation as needed
- Run linting and tests

```bash
npm run lint
npm test
npm run format
```

### 4. Commit Changes

```bash
git add .
git commit -m "Add feature: description of changes"
```

### 5. Push and Create PR

```bash
git push origin feature/my-new-feature
```

Then create a Pull Request on GitHub.

### Contribution Guidelines

- **Code Style**: Follow existing patterns and use TypeScript
- **Tests**: Add tests for new features and bug fixes
- **Documentation**: Update docs for API changes
- **Commit Messages**: Use clear, descriptive commit messages
- **Breaking Changes**: Clearly document breaking changes

### Areas for Contribution

- Bug fixes
- New helper functions
- Additional examples in documentation
- Performance improvements
- Test coverage improvements

---

## TypeScript Configuration

**Target:** ES2017  
**Module:** CommonJS  
**Strict Mode:** Enabled  
**Output:** `dist/` directory  
**Source Maps:** Enabled  
**Declarations:** Generated (`.d.ts` files)

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "module": "commonjs",
    "lib": ["ES2017"],
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

---

## Dependencies

### Runtime

- **zod** (v4) - Runtime validation and type inference

### Development

- **TypeScript** - Type system
- **Vitest** - Testing framework
- **ESLint** - Linting
- **Prettier** - Code formatting
- **@typescript-eslint** - TypeScript-specific ESLint rules

---

## Resources

- **GitHub Repository**: [https://github.com/visus-io/notion-sdk-ts](https://github.com/visus-io/notion-sdk-ts)
- **npm Package**: [https://www.npmjs.com/package/@visus-io/notion-sdk-ts](https://www.npmjs.com/package/@visus-io/notion-sdk-ts)
- **Notion API Docs**: [https://developers.notion.com/reference/intro](https://developers.notion.com/reference/intro)
- **Zod Documentation**: [https://zod.dev](https://zod.dev)

---

[← Back to Home](Home)
