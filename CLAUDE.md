# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

MCP Product Compare — a laptop comparison platform using the MCP Apps protocol. Users chat with an AI assistant (Groq LLM) that calls MCP tools to search products via Tavily, parse uploaded CSV/JSON files, compare specs/prices, and render results in a dual-pane UI (chat + dashboard).

## Commands

```bash
pnpm install                  # Install all deps
pnpm dev                      # Start both servers (MCP HTTP on :3001, Vite UI on :5173)
pnpm dev:server               # MCP HTTP server only
pnpm dev:ui                   # Vite dev server only
pnpm build                    # Build all packages
pnpm test                     # Run all tests (vitest)
pnpm test -- --watch          # Watch mode
pnpm test -- packages/services/src/file-parser.test.ts  # Single test file
pnpm lint                     # ESLint (--max-warnings 0)
pnpm lint -- --fix            # Auto-fix
pnpm typecheck                # tsc --noEmit across all packages
```

Build a single package: `pnpm build --filter @mcp-product-compare/mcp-server`

## Architecture

pnpm monorepo with 5 workspace packages under `packages/`. Strict layered dependencies — imports flow downward only:

```
packages/ui          → React 18 + Vite + Tailwind (Layer 6)
packages/mcp-server  → Express HTTP server + MCP stdio server (Layer 5)
packages/services    → Business logic: Groq chat, Tavily search, file parsing, comparison (Layer 4)
packages/config      → Env vars, constants, system prompt, model list (Layer 2)
packages/types       → Domain interfaces, enums, error classes (Layer 1)
```

**One-way rule**: a package may import from packages below it, never above. `services` must not import from `mcp-server` or `ui`. Full rules in `.claude/architecture.md`.

### Two Server Modes

The MCP server runs in two modes with different entry points:
- **HTTP mode** (`packages/mcp-server/src/http-server.ts`): Express server on port 3001 with REST endpoints (`POST /tools/:toolName`, `GET /products`, `GET /health`). Used by the React UI during development. Has an in-memory product store for uploaded data.
- **stdio mode** (`packages/mcp-server/src/server.ts`): Standard MCP server using `@modelcontextprotocol/sdk` + `StdioServerTransport`. Used by Claude Desktop. Each tool returns both JSON text and a `createUIResource` HTML blob for MCP Apps rendering.

### Data Flow

1. User types in chat or uploads CSV/JSON via the UI
2. `GroqChatService` sends message to Groq LLM with tool definitions
3. LLM returns tool calls → `ToolExecutor` dispatches to appropriate service
4. Results render in both chat (text) and dashboard (visual cards/charts via iframe HTML)

### Key Services

- `GroqChatService` (`packages/services/src/groq-chat.ts`) — Manages Groq API calls with tool definitions, message history (last 50), and error handling for rate limits/auth
- `ToolExecutor` (`packages/services/src/tool-executor.ts`) — Dispatches tool calls from LLM responses; runs independent calls (search, prices) in parallel, others sequentially; auto-accumulates laptops into comparison pool
- `TavilySearchService` (`packages/services/src/tavily-search.ts`) — Web search and price finding via Tavily API
- `ComparisonService` (`packages/services/src/comparison.ts`) — Side-by-side comparison with highlights and radar chart data

### UI Structure

React app using `AppContext` for global state (chat messages, dashboard items, comparison pool, model selection, pane ratio). Layout: `AppShell` with resizable split pane — `ChatPanel` (left) and `DashboardPane` (right). Dashboard renders tool results as view components (`SearchResultsView`, `PriceComparisonView`, `ComparisonDashboardView`, etc.).

### Workspace Package Names

All packages are scoped under `@mcp-product-compare/`:
- `@mcp-product-compare/types`
- `@mcp-product-compare/config`
- `@mcp-product-compare/services`
- `@mcp-product-compare/mcp-server`
- `@mcp-product-compare/ui`

## Environment Variables

Requires `.env` or `.env.local` in project root:
- `GROQ_API_KEY` (required) — Groq API key for LLM inference
- `TAVILY_API_KEY` (required) — Tavily API key for web search
- `GROQ_DEFAULT_MODEL` (optional) — defaults to `llama-3.3-70b-versatile`

The HTTP server loads from `.env.local` via dotenv relative to `packages/mcp-server/src/`.

## Testing

Vitest configured at root. Test files live alongside source: `packages/*/src/**/*.test.ts`. Coverage via v8, excludes `*.test.ts`, `*.d.ts`, and barrel `index.ts` files.

## Git Workflow

Branch naming: `<type>/<short-description>` (feat/, fix/, refactor/, test/, docs/)
Commits: conventional commits

## Forge Pipeline

This project was scaffolded with Claude Harness Forge. The build pipeline is: `/brd` -> `/architect` -> `/spec` -> `/design` -> `/build` -> autonomous loop. Status tracked in `claude-progress.txt`. Steering via `.claude/program.md`. Feature tracking in `features.json`.

## Known Constraints

- No persistence — session data is in-memory, lost on refresh
- Max 4 laptops per comparison
- Some Groq models don't support tool calling (model list in `packages/config/src/groq-models.ts`)
- Prices display in INR (hardcoded)
