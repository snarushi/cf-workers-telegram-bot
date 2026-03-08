# CLAUDE.md

## Project Overview

Serverless Telegram bot library running on Cloudflare Workers. Published as `@codebam/cf-workers-telegram-bot` on NPM. Supports AI integrations (Llama, DeepSeek Coder, Flux, Stable Diffusion), D1 database persistence, and R2 file storage.

## Repository Structure

Monorepo with two workspaces:

```
packages/
  main/     # Core library (published to NPM as @codebam/cf-workers-telegram-bot)
  worker/   # Example worker implementation with 3 bot instances
```

- `packages/main/src/` — Library source: `TelegramBot`, `TelegramExecutionContext`, `TelegramApi`, `Webhook`, and type definitions
- `packages/worker/src/index.ts` — Worker entry point with tuxrobot, duckduckbot, translatepartybot
- `schema.sql` — D1 database schema (Messages table)
- `wrangler.toml` — Cloudflare Workers config (AI, D1, R2 bindings)

## Build & Development Commands

```bash
# Install dependencies
npm install

# Build all packages
npm run build              # or: make build

# Build worker only
npm run build:worker       # or: make build:worker

# Run all tests
npm run test

# Run tests for specific package
npm run test --workspace=packages/main
npm run test --workspace=packages/worker

# Lint all packages
npm run lint

# Update dependencies
npm run ncu

# Clean build artifacts
make clean
```

**Build details:**
- `packages/main` builds with `tsc` (TypeScript compiler)
- `packages/worker` builds with `esbuild` (bundled to `dist/index.js`)

## Testing

- **Framework:** Vitest
- **Main package tests:** `packages/main/test/telegram_bot.spec.ts` — uses standard Vitest
- **Worker tests:** `packages/worker/test/worker.spec.ts` — uses `@cloudflare/vitest-pool-workers`
- Config files: `vitest.toml` (root), `packages/*/vitest.config.js` (per-package)

## Code Style & Conventions

### Formatting (Prettier)
- **Print width:** 140
- **Tabs:** Yes (not spaces)
- **Quotes:** Single quotes
- **Semicolons:** Yes

### Linting (ESLint)
- ESLint 9 flat config (`eslint.config.mjs`)
- TypeScript recommended rules + Prettier integration
- `curly: "error"` — always use braces for control flow

### TypeScript
- Strict mode enabled
- ESNext target, ES module format
- All types in `packages/main/src/types/` directory
- `@ts-expect-error` used for Cloudflare AI binding type mismatches (known issue)

## Architecture & Key Patterns

### Bot Command Handlers

Register handlers with `.on(event, callback)` and chain with `.handle(request)`:

```typescript
const bot = new TelegramBot(token);
bot
  .on('start', async (ctx) => { /* /start command */ })
  .on('code', async (ctx) => { /* /code command */ })
  .on(':message', async (ctx) => { /* default/fallback handler */ })
  .on(':document', async (ctx) => { /* document uploads */ })
  .on(':photo', async (ctx) => { /* photo handler (special type) */ })
  .handle(request);
```

**Naming conventions:**
- `/command` handlers: registered without the slash (e.g., `'start'` for `/start`)
- Special type handlers: prefixed with `:` (`:message`, `:document`, `:photo`, `:callback`, `:inline`)
- `:message` is the default fallback handler — it receives all update types (message, photo, inline, business_message) via `ctx.update_type`

### Update Types

`ctx.update_type` can be: `message`, `photo`, `document`, `inline`, `callback`, `business_message`

### Worker Environment Bindings

```typescript
interface Environment {
  SECRET_TELEGRAM_API_TOKEN: string;  // Bot tokens
  AI: Ai;                             // Cloudflare AI
  DB: D1Database;                     // D1 SQLite
  R2: R2Bucket;                       // R2 Object Storage
}
```

### TelegramExecutionContext Methods

- `reply(text, parseMode?)` — Send text reply
- `replyPhoto(url)` — Send photo reply
- `replyVideo(url)` — Send video reply
- `replyInline(title, description, parseMode?)` — Reply to inline query
- `sendTyping()` — Send typing action
- `getFile(fileId)` — Download file from Telegram

## CI/CD

- **build_pr.yml** — PR checks: install, lint, test, build (auto-merges dependabot PRs)
- **npm-publish.yml** — Publishes `packages/main` to NPM on release creation
- **eslint.yml** — Lint checks
- **codeql.yml** — Security analysis

## Deployment

Deployed to Cloudflare Workers via `wrangler`. The worker entry point is `packages/worker/src/index.ts`. Set webhook via GET request with `?command=set` parameter.
