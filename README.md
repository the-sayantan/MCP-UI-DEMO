# MCP Product Compare

Visual, interactive laptop comparison platform built on the MCP Apps protocol. Search across shopping sites, upload product files, compare specs/prices/ratings — all through a dual-pane interface with AI chat (Groq) and a live dashboard.

## Stack

| Component | Technology |
|-----------|-----------|
| Backend | Node.js + TypeScript |
| Frontend | React 18 + Vite + Tailwind CSS |
| MCP SDKs | `@mcp-ui/server` + `@mcp-ui/client` + `@modelcontextprotocol/ext-apps` |
| App LLM | Groq API (Llama 3.3, Mixtral, Gemma) |
| Web Search | Tavily API |
| Package Manager | pnpm |
| Database | None (session-scoped in-memory) |

## Quick Start

### Prerequisites

- Node.js 22+
- pnpm 9+
- Groq API key ([console.groq.com](https://console.groq.com))
- Tavily API key ([tavily.com](https://tavily.com))

### Setup

```bash
# Clone and install
pnpm install

# Configure API keys
cp .env.example .env
# Edit .env with your GROQ_API_KEY and TAVILY_API_KEY

# Start development
pnpm dev
# → Frontend: http://localhost:5173
# → MCP Server: stdio transport
```

### Claude Desktop Setup

Build the MCP server and add it to Claude Desktop:

```bash
pnpm build --filter @mcp-product-compare/mcp-server
```

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "mcp-product-compare": {
      "command": "node",
      "args": ["/path/to/packages/mcp-server/dist/index.js"],
      "env": {
        "GROQ_API_KEY": "your-key",
        "TAVILY_API_KEY": "your-key"
      }
    }
  }
}
```

## Commands

```bash
pnpm install          # Install all dependencies
pnpm dev              # Start dev servers
pnpm build            # Build all packages
pnpm test             # Run all tests
pnpm lint             # Lint check
pnpm typecheck        # TypeScript type check
pnpm clean            # Remove build artifacts
```

## Architecture

```
User ─→ Chat Panel (Groq LLM) ─→ MCP Tool Calls ─→ MCP Server
                                                        │
                                    ┌───────────────────┤
                                    ▼                   ▼
                              Tavily API          File Parser
                                    │                   │
                                    ▼                   ▼
                              createUIResource (rawHtml)
                                    │
                                    ▼
                          AppRenderer (Dashboard Panel)
                                    │
                                    ▼
                          Interactive iframe Views
```

### MCP Tools

| Tool | Description |
|------|-------------|
| `search_laptops` | Search for laptops via Tavily |
| `find_prices` | Compare prices across shopping sites |
| `upload_file` | Parse CSV/JSON laptop data |
| `compare_laptops` | Side-by-side comparison with charts |
| `get_specifications` | Detailed spec lookup |

## Project Structure

```
packages/
├── types/          # Shared TypeScript interfaces
├── config/         # Environment, constants, prompts
├── services/       # Business logic (Groq, Tavily, parsing, comparison)
├── mcp-server/     # MCP server + tool registration
└── ui/             # React frontend (host + views)
```

## Known Limitations

- Session data lost on browser refresh (no persistence)
- Some Groq models don't support tool calling
- Tavily spec extraction is best-effort for unstructured data
- Maximum 4 laptops per comparison
- v1 supports laptops only

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GROQ_API_KEY` | Yes | Groq API key for LLM inference |
| `TAVILY_API_KEY` | Yes | Tavily API key for web search |
| `GROQ_DEFAULT_MODEL` | No | Default model (default: `llama-3.3-70b-versatile`) |

## License

Private — not licensed for redistribution.
