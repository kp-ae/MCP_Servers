# AGENTS.md — MCP Reference Servers

## Project Overview

This is the **Model Context Protocol (MCP) Reference Servers** monorepo, maintained by Anthropic. It contains 7 reference server implementations (4 TypeScript, 3 Python) that demonstrate MCP protocol features and best practices.

- **Repository**: `@modelcontextprotocol/servers`
- **Version**: 0.6.2
- **License**: MIT
- **Monorepo**: npm workspaces (TypeScript) + independent Python packages

## Repository Structure

```
src/
├── memory/             # Knowledge graph persistence (TypeScript)
├── filesystem/         # Secure file operations (TypeScript)
├── sequentialthinking/ # Step-by-step reasoning (TypeScript)
├── everything/         # Protocol feature reference/test server (TypeScript)
├── git/                # Git repository operations (Python)
├── fetch/              # Web content fetching (Python)
└── time/               # Timezone operations (Python)
```

## Build & Test Commands

### TypeScript Servers

```bash
# Install dependencies (from root or server directory)
npm ci

# Build all workspaces
npm run build

# Build a specific server
npm run build --workspace=src/memory

# Run tests (vitest)
npm test --workspace=src/memory

# Watch mode
npm run watch
```

Each TypeScript server has its own `package.json` with individual scripts. Node.js 22 is the target runtime.

### Python Servers

```bash
# Install dependencies (from server directory, e.g. src/git)
uv sync --frozen --all-extras --dev

# Run tests
uv run pytest

# Type checking
uv run --frozen pyright

# Build
uv build
```

Python servers require Python 3.10+ and use `uv` as the package manager. Each has its own `pyproject.toml`.

## Code Style

### TypeScript

- ES modules with `.js` extension in import paths (even for .ts source files)
- Target: ES2022, module resolution: Node16
- Strict TypeScript — all functions and variables must be typed
- Zod schemas for tool input validation
- Async/await over callbacks and Promise chains
- 2-space indentation, trailing commas in multi-line objects
- camelCase for variables/functions, PascalCase for types/classes, UPPER_CASE for constants
- Imports grouped: external first, then internal
- Proper cleanup for timers and resources on server shutdown
- Test framework: **vitest**

### Python

- Type hints required (enforced by pyright)
- Pydantic models for data validation
- Linting: ruff
- Test framework: pytest
- Build system: hatchling
- Click for CLI interfaces

## Server Details

### Memory (`src/memory`)
Knowledge graph with entities, relations, and observations. Persists to JSONL format. Supports backward migration from JSON.

### Filesystem (`src/filesystem`)
Secure file operations with configurable access controls. Supports MCP Roots for dynamic directory access. Uses glob for file search, diff for edit operations.

### Sequential Thinking (`src/sequentialthinking`)
Dynamic problem-solving through thought sequences. Supports revision, branching, and dynamic adjustment of thought count.

### Everything (`src/everything`)
Reference server exercising **all** MCP protocol features: tools, resources, prompts, sampling, streaming, progress notifications, annotations, elicitation. Supports stdio, SSE, and streamable HTTP transports. Has its own `CLAUDE.md` with additional development guidelines.

### Git (`src/git`)
Git repository operations via GitPython. Status, diff, commit, branch management, log with date filtering.

### Fetch (`src/fetch`)
Web content fetching with HTML-to-markdown conversion. Supports robots.txt compliance, readability extraction, and chunked reading.

### Time (`src/time`)
Timezone operations using IANA timezone names. Get current time, convert between timezones.

## CI/CD

- **TypeScript CI** (`.github/workflows/typescript.yml`): Auto-detects TS packages, runs tests then builds for each
- **Python CI** (`.github/workflows/python.yml`): Auto-detects Python packages, runs pytest then pyright+build
- **Release** (`.github/workflows/release.yml`): Publishes to npm (TypeScript) and PyPI (Python) on GitHub release events

## Key Dependencies

| TypeScript | Python |
|---|---|
| `@modelcontextprotocol/sdk` ^1.23.0 | `mcp` >=1.0.0 |
| `zod` (validation) | `pydantic` >=2.0.0 |
| `express` (Everything server HTTP) | `gitpython` (Git server) |
| `glob`, `minimatch` (Filesystem) | `httpx` (Fetch server) |
| `diff` (Filesystem edits) | `click` (CLI) |

## Contributing Guidelines

- **Accepted**: Bug fixes, usability improvements, enhancements demonstrating MCP protocol features
- **Selective**: New features outside a server's core purpose
- **Not accepted**: New server implementations (publish to [MCP Server Registry](https://github.com/modelcontextprotocol/registry) instead)
- Keep changes focused and avoid over-engineering
- Use vitest for any new TypeScript tests
