# CLAUDE.md - AI Assistant Development Guide

**Project:** YNAB API Client/Wrapper
**Last Updated:** 2025-11-17
**Target Audience:** AI Assistants (Claude, ChatGPT, etc.)

---

## 📚 Table of Contents

1. [Project Overview](#project-overview)
2. [Current State](#current-state)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Git Workflow](#git-workflow)
8. [Documentation Standards](#documentation-standards)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Common Tasks](#common-tasks)
11. [Troubleshooting](#troubleshooting)

---

## 📋 Project Overview

### Purpose
This repository aims to provide a robust, type-safe TypeScript/JavaScript library for interacting with the YNAB (You Need A Budget) API.

### Goals
- Provide a complete wrapper for all YNAB API endpoints
- Offer excellent TypeScript support with full type definitions
- Handle authentication (Personal Access Token & OAuth 2.0)
- Implement proper error handling and rate limiting
- Maintain comprehensive test coverage (>80%)
- Provide clear documentation and examples

### Target Users
- Node.js developers building YNAB integrations
- TypeScript projects requiring type-safe YNAB API access
- JavaScript applications needing YNAB data

---

## 🚧 Current State

**Status:** Initial/Bootstrapping Phase

### What Exists
- Git repository initialized
- Basic README.md (title only)
- UPDATES.md (comprehensive status report)
- CLAUDE.md (this document)

### What Doesn't Exist Yet
- No package.json or dependencies
- No source code
- No tests
- No configuration files
- No .gitignore

**Action Required:** Project needs initial setup before development can begin. See [What to Do Next](#what-to-do-next).

---

## 📁 Codebase Structure

### Current Structure
```
ynab-api/
├── .git/
├── README.md
├── UPDATES.md
└── CLAUDE.md
```

### Planned/Target Structure

When fully implemented, the codebase should follow this structure:

```
ynab-api/
├── .github/
│   └── workflows/
│       ├── ci.yml              # Continuous integration
│       └── release.yml         # Automated releases
├── src/
│   ├── index.ts                # Main entry point & exports
│   ├── client.ts               # Core YNABClient class
│   ├── config.ts               # Configuration management
│   ├── auth/
│   │   ├── index.ts
│   │   ├── personal-token.ts   # Personal Access Token auth
│   │   └── oauth.ts            # OAuth 2.0 flow
│   ├── endpoints/
│   │   ├── index.ts
│   │   ├── accounts.ts         # /budgets/{id}/accounts
│   │   ├── budgets.ts          # /budgets
│   │   ├── categories.ts       # /budgets/{id}/categories
│   │   ├── months.ts           # /budgets/{id}/months
│   │   ├── payees.ts           # /budgets/{id}/payees
│   │   ├── transactions.ts     # /budgets/{id}/transactions
│   │   └── user.ts             # /user
│   ├── types/
│   │   ├── index.ts
│   │   ├── api-response.ts     # Standard API response types
│   │   ├── account.ts
│   │   ├── budget.ts
│   │   ├── category.ts
│   │   ├── payee.ts
│   │   ├── transaction.ts
│   │   └── user.ts
│   ├── utils/
│   │   ├── http-client.ts      # Axios/fetch wrapper
│   │   ├── rate-limiter.ts     # Rate limiting logic
│   │   ├── error-handler.ts    # Custom error classes
│   │   └── validators.ts       # Input validation
│   └── constants.ts            # API URLs, endpoints, etc.
├── tests/
│   ├── unit/
│   │   ├── client.test.ts
│   │   ├── auth/
│   │   ├── endpoints/
│   │   └── utils/
│   ├── integration/
│   │   └── api.test.ts
│   └── fixtures/
│       └── mock-responses.ts   # Mock API responses
├── examples/
│   ├── basic-usage.ts
│   ├── oauth-flow.ts
│   └── transactions.ts
├── docs/
│   ├── api/                    # Generated API documentation
│   └── guides/
│       ├── getting-started.md
│       ├── authentication.md
│       └── advanced-usage.md
├── .editorconfig
├── .eslintrc.js
├── .gitignore
├── .prettierrc
├── jest.config.js
├── package.json
├── tsconfig.json
├── tsconfig.build.json
├── LICENSE
├── README.md
├── UPDATES.md
├── CLAUDE.md
└── CHANGELOG.md
```

### Directory Purpose Guide

| Directory/File | Purpose | AI Assistant Notes |
|----------------|---------|-------------------|
| `src/` | All source code | Primary development location |
| `src/client.ts` | Main API client class | Core class users instantiate |
| `src/endpoints/` | API endpoint wrappers | One file per resource type |
| `src/types/` | TypeScript type definitions | Match YNAB API schemas exactly |
| `src/utils/` | Helper functions | Shared utilities, keep DRY |
| `tests/unit/` | Unit tests | Mirror src/ structure |
| `tests/integration/` | Integration tests | Test actual API calls (with mocks) |
| `examples/` | Usage examples | Keep simple and practical |
| `docs/` | Documentation | User-facing guides |

---

## 🔄 Development Workflows

### Initial Setup Workflow

**Status:** This workflow needs to be executed first!

```bash
# 1. Initialize project
npm init -y

# 2. Install core dependencies
npm install axios dotenv

# 3. Install development dependencies
npm install -D typescript @types/node
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier eslint-plugin-prettier
npm install -D jest @types/jest ts-jest
npm install -D husky lint-staged

# 4. Create configuration files
# (See Configuration Files section below)

# 5. Initialize git hooks
npx husky init
```

### Standard Development Workflow

Once setup is complete, follow this workflow:

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Write Tests First** (TDD approach)
   - Create test file in `tests/unit/` or `tests/integration/`
   - Write failing tests that define expected behavior
   - Run tests: `npm test`

3. **Implement Code**
   - Write minimal code to make tests pass
   - Follow coding conventions (see below)
   - Keep functions small and focused

4. **Run Quality Checks**
   ```bash
   npm run lint          # Check for linting errors
   npm run format        # Format code with Prettier
   npm run type-check    # TypeScript compilation check
   npm test              # Run all tests
   npm run test:coverage # Check coverage
   ```

5. **Commit Changes**
   - Use conventional commits format
   - Pre-commit hooks will run automatically
   ```bash
   git add .
   git commit -m "feat: add transaction endpoint wrapper"
   ```

6. **Push and Create PR**
   ```bash
   git push -u origin feature/your-feature-name
   # Create PR via GitHub UI or gh cli
   ```

### Release Workflow

When ready to release:

1. Update CHANGELOG.md
2. Bump version in package.json (semantic versioning)
3. Create git tag: `git tag v1.0.0`
4. Push tag: `git push --tags`
5. CI/CD will handle npm publish

---

## 📝 Coding Conventions

### TypeScript Guidelines

#### General Principles
- **Type Safety First**: Avoid `any`, prefer explicit types
- **Strict Mode**: Use strict TypeScript compiler options
- **Export Types**: Always export types that users might need
- **Interface Over Type**: Prefer `interface` for object shapes unless you need union/intersection types

#### Naming Conventions

```typescript
// Classes: PascalCase
class YNABClient {}

// Interfaces/Types: PascalCase with descriptive names
interface Transaction {}
type ApiResponse<T> = { data: T }

// Functions/Variables: camelCase
function fetchBudgets() {}
const apiBaseUrl = "https://api.ynab.com/v1"

// Constants: SCREAMING_SNAKE_CASE
const MAX_RETRIES = 3
const API_BASE_URL = "https://api.ynab.com/v1"

// Private class members: prefix with underscore (optional but recommended)
class Client {
  private _apiKey: string
}

// File names: kebab-case
// account.ts, http-client.ts, error-handler.ts
```

#### Code Organization

```typescript
// File structure (consistent order):
// 1. Imports (external, then internal)
import axios from 'axios'
import { Transaction } from './types/transaction'

// 2. Type definitions
interface ClientOptions {
  apiKey: string
  baseUrl?: string
}

// 3. Constants
const DEFAULT_BASE_URL = 'https://api.ynab.com/v1'

// 4. Main implementation
export class YNABClient {
  // ...
}

// 5. Helper functions (if any)
function formatDate(date: Date): string {
  // ...
}
```

#### Comments and Documentation

```typescript
/**
 * Main client for interacting with the YNAB API.
 *
 * @example
 * ```typescript
 * const client = new YNABClient({ apiKey: 'your-token' })
 * const budgets = await client.budgets.list()
 * ```
 */
export class YNABClient {
  /**
   * Creates a new YNAB API client.
   *
   * @param options - Configuration options
   * @throws {Error} If apiKey is not provided
   */
  constructor(options: ClientOptions) {
    // Implementation
  }
}
```

#### Error Handling

```typescript
// Create custom error classes
export class YNABApiError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public errorId?: string
  ) {
    super(message)
    this.name = 'YNABApiError'
  }
}

// Use try-catch for async operations
async function fetchData(): Promise<Data> {
  try {
    const response = await axios.get('/endpoint')
    return response.data
  } catch (error) {
    if (axios.isAxiosError(error)) {
      throw new YNABApiError(
        error.message,
        error.response?.status || 500
      )
    }
    throw error
  }
}

// Validate inputs early
function validateApiKey(apiKey: string): void {
  if (!apiKey || apiKey.trim() === '') {
    throw new Error('API key is required')
  }
}
```

### Code Style

#### Formatting Rules
- **Indentation**: 2 spaces (no tabs)
- **Line Length**: 100 characters max (configurable)
- **Quotes**: Single quotes for strings
- **Semicolons**: Always use semicolons
- **Trailing Commas**: Yes (for better diffs)

#### Prettier Configuration
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "arrowParens": "always"
}
```

#### ESLint Key Rules
- No unused variables
- No console.log (use proper logging)
- Prefer const over let
- No var declarations
- Explicit return types for public functions

---

## 🧪 Testing Strategy

### Testing Philosophy
- **Test-Driven Development (TDD)**: Write tests before implementation
- **Coverage Goal**: Minimum 80% code coverage
- **Test Pyramid**: Many unit tests, fewer integration tests, minimal E2E

### Unit Tests

```typescript
// tests/unit/client.test.ts
import { YNABClient } from '../../src/client'

describe('YNABClient', () => {
  describe('constructor', () => {
    it('should create client with valid API key', () => {
      const client = new YNABClient({ apiKey: 'test-key' })
      expect(client).toBeInstanceOf(YNABClient)
    })

    it('should throw error without API key', () => {
      expect(() => new YNABClient({ apiKey: '' }))
        .toThrow('API key is required')
    })
  })

  describe('budgets', () => {
    it('should fetch all budgets', async () => {
      // Mock HTTP request
      const mockResponse = { data: { budgets: [] } }
      jest.spyOn(axios, 'get').mockResolvedValue(mockResponse)

      const client = new YNABClient({ apiKey: 'test' })
      const budgets = await client.budgets.list()

      expect(budgets).toEqual([])
      expect(axios.get).toHaveBeenCalledWith(
        'https://api.ynab.com/v1/budgets',
        expect.any(Object)
      )
    })
  })
})
```

### Integration Tests

```typescript
// tests/integration/api.test.ts
import { YNABClient } from '../../src'

describe('YNAB API Integration', () => {
  let client: YNABClient

  beforeAll(() => {
    // Use test API key from environment
    client = new YNABClient({
      apiKey: process.env.YNAB_TEST_API_KEY || 'mock-key'
    })
  })

  it('should fetch user information', async () => {
    const user = await client.user.get()
    expect(user).toHaveProperty('id')
  })
})
```

### Test Organization
- One test file per source file
- Mirror source directory structure in tests/
- Use `describe` blocks for logical grouping
- Use descriptive test names: "should [expected behavior] when [condition]"

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test -- client.test.ts

# Run tests matching pattern
npm test -- --testNamePattern="budgets"
```

---

## 🔀 Git Workflow

### Branch Naming Convention

```
feature/short-description    # New features
fix/issue-description        # Bug fixes
docs/what-changed           # Documentation only
refactor/what-changed       # Code refactoring
test/what-added             # Adding tests
chore/what-changed          # Maintenance tasks
```

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add OAuth 2.0 support

Implement OAuth 2.0 authentication flow with PKCE for
enhanced security. Includes token refresh logic.

Closes #123

---

fix(transactions): handle null payee_id correctly

Previously crashed when payee_id was null. Now handles
gracefully and returns undefined.

---

docs: update README with authentication examples

---

chore(deps): update axios to v1.6.0
```

### Git Workflow for Claude/AI Assistants

When working on this repository:

1. **Always work on feature branches** starting with `claude/`
   - Example: `claude/implement-budgets-endpoint-{sessionId}`

2. **Commit frequently** with descriptive messages
   - Make atomic commits (one logical change per commit)

3. **Before pushing, ensure:**
   - All tests pass: `npm test`
   - No linting errors: `npm run lint`
   - Code is formatted: `npm run format`

4. **Push to branch:**
   ```bash
   git push -u origin claude/your-branch-name
   ```

5. **Handle push failures:**
   - If push fails with 403: Verify branch name starts with `claude/` and ends with session ID
   - Retry with exponential backoff (2s, 4s, 8s, 16s) for network errors

---

## 📖 Documentation Standards

### README.md Structure

The README should include:
1. Project title and description
2. Key features
3. Installation instructions
4. Quick start example
5. API documentation (or link to it)
6. Configuration options
7. Examples
8. Contributing guidelines
9. License
10. Links to additional documentation

### Inline Documentation

- Use JSDoc/TSDoc for all public APIs
- Include `@param`, `@returns`, `@throws`, `@example` tags
- Explain "why" not "what" in comments
- Keep comments up-to-date with code changes

### API Documentation

Generate API docs automatically:
```bash
npm run docs # Uses TypeDoc or similar
```

### Changelog Maintenance

Keep CHANGELOG.md updated with:
- Version number and date
- Added features
- Changed behavior
- Deprecated features
- Removed features
- Fixed bugs
- Security fixes

Format:
```markdown
## [1.0.0] - 2025-11-17

### Added
- Initial implementation of YNAB API client
- Support for Personal Access Token authentication
- Budget, Account, and Transaction endpoints

### Changed
- N/A (initial release)

### Fixed
- N/A (initial release)
```

---

## 🤖 AI Assistant Guidelines

### How to Approach This Codebase

#### Understanding Context
1. **Always read UPDATES.md first** to understand current project state
2. **Check this CLAUDE.md** for conventions and workflows
3. **Review recent commits** to understand what's been done recently
4. **Read test files** to understand expected behavior

#### Making Changes
1. **Start with tests** (TDD approach)
2. **Follow existing patterns** in the codebase
3. **Keep changes focused** (single responsibility)
4. **Maintain type safety** (no `any` types unless absolutely necessary)
5. **Update documentation** alongside code changes

#### Code Generation Best Practices

**DO:**
- ✅ Generate complete, working code
- ✅ Include proper error handling
- ✅ Add comprehensive tests
- ✅ Write clear documentation
- ✅ Follow TypeScript best practices
- ✅ Use async/await over promises chains
- ✅ Validate inputs
- ✅ Handle edge cases
- ✅ Keep functions small and focused
- ✅ Use meaningful variable names

**DON'T:**
- ❌ Use `any` type without good reason
- ❌ Ignore errors or use empty catch blocks
- ❌ Write code without tests
- ❌ Skip input validation
- ❌ Create God objects or massive functions
- ❌ Hard-code values that should be configurable
- ❌ Expose sensitive data (API keys, tokens)
- ❌ Break existing APIs without good reason

#### When Adding New Features

1. **Check if it fits the project scope**
   - Is this relevant to YNAB API integration?
   - Does it add value for users?

2. **Design before implementing**
   - What's the API surface?
   - How will users interact with it?
   - What types are needed?

3. **Implement incrementally**
   - Start with core functionality
   - Add edge case handling
   - Optimize if needed

4. **Document thoroughly**
   - Update README if public API changes
   - Add JSDoc comments
   - Include usage examples

#### When Fixing Bugs

1. **Reproduce the bug** with a test
2. **Fix the bug** and verify test passes
3. **Check for similar bugs** elsewhere
4. **Update documentation** if behavior changes

#### When Refactoring

1. **Ensure tests exist** before refactoring
2. **Keep tests passing** throughout refactoring
3. **Make small, incremental changes**
4. **Commit frequently** so changes can be reverted if needed

### Communication Guidelines

When responding to user requests:

1. **Be explicit about what you're doing**
   - "I'm implementing the budgets endpoint wrapper"
   - "Let me add tests for the auth module"

2. **Explain your decisions**
   - "I'm using axios because it has better error handling"
   - "I'm adding a retry mechanism for rate limiting"

3. **Acknowledge limitations**
   - "I can't test against the real API without credentials"
   - "This needs manual testing with actual YNAB data"

4. **Suggest next steps**
   - "Next, we should implement the transactions endpoint"
   - "Consider adding rate limiting before production use"

### Common Pitfalls to Avoid

1. **Don't assume setup is complete** - Check for package.json, tsconfig.json, etc.
2. **Don't skip error handling** - YNAB API can return various errors
3. **Don't forget rate limiting** - YNAB API has rate limits
4. **Don't expose API keys** - Use environment variables
5. **Don't break semantic versioning** - Major version for breaking changes
6. **Don't skip tests** - They're critical for reliability

---

## 🔧 Common Tasks

### Adding a New Endpoint

```typescript
// 1. Define types (src/types/resource-name.ts)
export interface ResourceName {
  id: string
  name: string
  // ... other fields
}

// 2. Create endpoint wrapper (src/endpoints/resource-name.ts)
import { YNABClient } from '../client'
import { ResourceName } from '../types/resource-name'

export class ResourceNameEndpoint {
  constructor(private client: YNABClient) {}

  async list(budgetId: string): Promise<ResourceName[]> {
    const response = await this.client.get(
      `/budgets/${budgetId}/resource-names`
    )
    return response.data.resource_names
  }

  async get(budgetId: string, id: string): Promise<ResourceName> {
    const response = await this.client.get(
      `/budgets/${budgetId}/resource-names/${id}`
    )
    return response.data.resource_name
  }
}

// 3. Add to main client (src/client.ts)
export class YNABClient {
  public readonly resourceNames: ResourceNameEndpoint

  constructor(options: ClientOptions) {
    // ...
    this.resourceNames = new ResourceNameEndpoint(this)
  }
}

// 4. Write tests (tests/unit/endpoints/resource-name.test.ts)
describe('ResourceNameEndpoint', () => {
  // ... tests
})

// 5. Add example (examples/resource-names.ts)
// ... usage example

// 6. Update README with new endpoint documentation
```

### Adding Environment Variables

```typescript
// 1. Add to .env.example
YNAB_API_KEY=your_api_key_here
YNAB_BASE_URL=https://api.ynab.com/v1

// 2. Load in code
import dotenv from 'dotenv'
dotenv.config()

const apiKey = process.env.YNAB_API_KEY
if (!apiKey) {
  throw new Error('YNAB_API_KEY environment variable is required')
}

// 3. Document in README
```

### Running the Project

```bash
# Development mode (with auto-reload)
npm run dev

# Build for production
npm run build

# Run built code
npm start

# Type checking
npm run type-check

# Linting
npm run lint
npm run lint:fix

# Formatting
npm run format
npm run format:check

# Testing
npm test
npm run test:watch
npm run test:coverage

# Clean build artifacts
npm run clean
```

---

## 🐛 Troubleshooting

### Common Issues

#### "Cannot find module" errors
- Run `npm install` to ensure dependencies are installed
- Check that file paths are correct
- Verify TypeScript compilation: `npm run build`

#### Type errors
- Ensure TypeScript is configured correctly
- Check tsconfig.json settings
- Run `npm run type-check` for detailed errors

#### Test failures
- Ensure mocks are set up correctly
- Check that async operations are properly awaited
- Verify test data matches expected format

#### API errors
- Verify API key is valid
- Check YNAB API status: https://status.youneedabudget.com/
- Review YNAB API documentation for changes
- Check rate limiting (200 requests per hour)

#### Git push failures (403 error)
- Verify branch name starts with `claude/` and ends with session ID
- Check remote origin is configured correctly
- Retry with exponential backoff for network issues

### Debugging Tips

1. **Enable verbose logging**
   ```typescript
   const client = new YNABClient({
     apiKey: 'xxx',
     debug: true // Log all requests/responses
   })
   ```

2. **Use TypeScript strict mode** to catch errors early

3. **Run tests in debug mode**
   ```bash
   node --inspect-brk node_modules/.bin/jest --runInBand
   ```

4. **Check YNAB API directly** using curl:
   ```bash
   curl -H "Authorization: Bearer YOUR_TOKEN" \
     https://api.ynab.com/v1/budgets
   ```

---

## 📚 Reference Links

### YNAB API Documentation
- **API Reference**: https://api.ynab.com/v1
- **Authentication Guide**: https://api.ynab.com/#authentication
- **Rate Limiting**: https://api.ynab.com/#rate-limiting
- **OAuth Flow**: https://api.ynab.com/#outh-applications

### TypeScript Resources
- **TypeScript Handbook**: https://www.typescriptlang.org/docs/
- **TypeScript Deep Dive**: https://basarat.gitbook.io/typescript/

### Testing Resources
- **Jest Documentation**: https://jestjs.io/docs/getting-started
- **Testing Library**: https://testing-library.com/

### Node.js Best Practices
- **Node.js Best Practices**: https://github.com/goldbergyoni/nodebestpractices

---

## 🔄 What to Do Next

Since the project is in its initial phase, here's the recommended order of operations:

### Phase 1: Project Setup (Do This First!)
1. ✅ Read UPDATES.md and CLAUDE.md (completed)
2. ⬜ Initialize npm project: `npm init -y`
3. ⬜ Install dependencies (see Development Workflows section)
4. ⬜ Create configuration files:
   - .gitignore
   - tsconfig.json
   - .eslintrc.js
   - .prettierrc
   - jest.config.js
5. ⬜ Update package.json with scripts
6. ⬜ Create basic directory structure

### Phase 2: Core Implementation
1. ⬜ Implement base HTTP client
2. ⬜ Add authentication support
3. ⬜ Create first endpoint wrapper (budgets)
4. ⬜ Add comprehensive error handling

### Phase 3: Testing & Documentation
1. ⬜ Write unit tests for core client
2. ⬜ Add integration tests
3. ⬜ Expand README with examples
4. ⬜ Generate API documentation

### Phase 4: Additional Features
1. ⬜ Implement remaining endpoints
2. ⬜ Add rate limiting
3. ⬜ Add caching (optional)
4. ⬜ Create CLI tool (optional)

---

**Remember:** This is a TypeScript project targeting Node.js. Always prioritize type safety, test coverage, and clear documentation. When in doubt, follow the patterns established in the codebase or refer to this guide.

**Last Updated:** 2025-11-17
**Maintained By:** NomadicMars / Claude AI Assistant

For questions or clarifications, refer to UPDATES.md for project status or consult the YNAB API documentation for API-specific questions.
