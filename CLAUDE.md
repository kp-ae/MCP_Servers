# CLAUDE.md — MCP Reference Servers

## Overview

This is the official Model Context Protocol (MCP) reference implementation repository maintained by Anthropic. It contains reference servers demonstrating MCP protocol features and best practices. The repository is a monorepo managed with npm workspaces.

- **License:** MIT
- **Registry:** Community servers are published to the [MCP Server Registry](https://registry.modelcontextprotocol.io/)
- **SDK:** `@modelcontextprotocol/sdk` (TypeScript), `mcp` (Python)

## Repository Structure

```
MCP_Servers/
├── src/                         # All MCP server implementations
│   ├── everything/              # Reference server demonstrating ALL MCP features (TypeScript)
│   ├── filesystem/              # Secure file system operations (TypeScript)
│   ├── memory/                  # Knowledge graph persistent memory (TypeScript)
│   ├── sequentialthinking/      # Sequential problem-solving (TypeScript)
│   ├── fetch/                   # Web content fetching & conversion (Python)
│   ├── git/                     # Git repository operations (Python)
│   └── time/                    # Timezone queries & conversion (Python)
├── scripts/                     # Build/release automation
│   └── release.py               # Multi-language version management
├── .github/workflows/           # CI/CD (typescript.yml, python.yml, release.yml)
├── package.json                 # Root monorepo config (npm workspaces)
└── tsconfig.json                # Root TypeScript config
```

## Build & Test Commands

### Root (all TypeScript servers)

```sh
npm ci                  # Install all dependencies
npm run build           # Build all TypeScript workspaces
npm run watch           # Watch mode for all workspaces
```

### Individual TypeScript Server (e.g., `src/filesystem/`)

```sh
npm run build           # tsc && chmod +x dist/*.js
npm run watch           # tsc --watch
npm test                # vitest run --coverage
```

### Python Servers (e.g., `src/fetch/`, `src/git/`, `src/time/`)

```sh
uv sync --frozen        # Install dependencies with uv
pytest                  # Run tests (if tests/ directory exists)
pyright                 # Type checking (strict mode)
```

### Running Servers

```sh
# TypeScript — stdio transport (default)
node dist/index.js

# Everything server has additional transports
npm run start           # stdio
npm run start:sse       # Server-Sent Events
npm run start:streamableHttp  # HTTP streaming

# Python — stdio transport
uv run mcp-server-fetch
uv run mcp-server-git
uv run mcp-server-time
```

## Testing

- **TypeScript:** Vitest with v8 coverage. Tests live in `__tests__/` directories with `.test.ts` extension. Config in `vitest.config.ts` per server.
- **Python:** pytest. Tests live in `tests/` or `test/` directories. Config in `pyproject.toml` under `[tool.pytest.ini_options]`.
- **CI runs both** automatically per-package via GitHub Actions matrix builds.

## Code Style & Conventions

### TypeScript

- **Target:** ES2022, **Module:** Node16 ESM
- **Strict mode** enabled — all functions and variables must be typed
- Use `.js` extension in import paths (ESM requirement)
- **Zod** for runtime schema validation of tool inputs
- `async/await` over callbacks and Promise chains
- `camelCase` for variables/functions, `PascalCase` for types/classes, `UPPER_CASE` for constants
- 2-space indentation, trailing commas in multi-line objects
- Imports grouped: external packages first, then internal modules
- Error handling via try/catch with clear error messages
- Shebang `#!/usr/bin/env node` on entry point files

### Python

- **Python 3.10+** required (version pinned in `.python-version` per server)
- **pyright** strict mode for type checking
- **ruff** for linting
- **pydantic** for data validation
- **hatchling** as build backend
- **uv** as package manager (lock files committed)

### General

- Each server is a self-contained package with its own config, tests, and README
- Servers expose tools via the MCP SDK's `McpServer` class
- TypeScript servers compile to `dist/` (gitignored)
- Python servers use `src/mcp_server_<name>/` package layout

## Server Reference

| Server | Language | Package Name | Purpose |
|---|---|---|---|
| everything | TypeScript | `@modelcontextprotocol/server-everything` | Demonstrates all MCP features (tools, resources, prompts, roots, progress, logging, subscriptions) |
| filesystem | TypeScript | `@modelcontextprotocol/server-filesystem` | File read/write/search with directory access control |
| memory | TypeScript | `@modelcontextprotocol/server-memory` | Knowledge graph with entities, relations, observations (JSONL storage) |
| sequentialthinking | TypeScript | `@modelcontextprotocol/server-sequential-thinking` | Dynamic thought sequences with branching and revision |
| fetch | Python | `mcp-server-fetch` | URL fetching with HTML-to-Markdown conversion |
| git | Python | `mcp-server-git` | Git operations (status, diff, commit, branch, log) |
| time | Python | `mcp-server-time` | Current time and timezone conversion |

## Architecture Notes

- **Monorepo:** npm workspaces at root; each `src/*` directory is a workspace
- **Transports:** TypeScript servers support stdio (all), SSE, and HTTP streaming (everything server). Python servers use stdio.
- **Security:** Filesystem server validates all paths against allowed directories, resolves symlinks. Fetch server warns about internal IP access.
- **Storage:** Memory server persists to `memory.jsonl` (one item per line) with automatic migration from legacy `memory.json`.

## CI/CD

- **TypeScript:** `.github/workflows/typescript.yml` — Node 22, per-package matrix (install → test → build → publish on release)
- **Python:** `.github/workflows/python.yml` — uv package manager, per-package matrix (sync → pytest → pyright → build → PyPI publish on release)
- **Release:** `scripts/release.py` handles version bumps across the monorepo for both npm and PyPI packages

## Contribution Guidelines

- Bug fixes and usability improvements welcome
- Enhancements demonstrating MCP protocol features (Resources, Prompts, Roots) encouraged
- New server implementations should be published to the [MCP Server Registry](https://github.com/modelcontextprotocol/registry) instead
- Server listing PRs to README are no longer accepted
- Use Vitest for TypeScript tests
- See `CONTRIBUTING.md` for full details
