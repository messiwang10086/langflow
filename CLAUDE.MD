# CLAUDE.MD - Development Guide for AI Assistant

This file provides context and guidelines for AI assistants (like Claude) working on the Langflow codebase.

## Project Overview

**Langflow** is a powerful open-source platform for building and deploying AI-powered agents and workflows. It provides developers with a visual authoring experience and built-in API and MCP servers that turn every workflow into a tool that can be integrated into applications.

- **Repository**: https://github.com/langflow-ai/langflow
- **Documentation**: https://docs.langflow.org
- **License**: MIT
- **Version**: 1.7.0
- **Python**: 3.10-3.13

## Architecture

### Project Structure

```
langflow/
├── src/
│   ├── backend/           # FastAPI backend service
│   │   ├── base/          # Core backend logic
│   │   │   └── langflow/  # Main application code, components
│   │   ├── tests/         # Backend tests
│   │   └── langflow/      # Additional backend modules
│   ├── frontend/          # React/Vite frontend application
│   │   ├── src/           # Frontend source code
│   │   └── tests/         # Frontend tests
│   └── lfx/              # Langflow CLI/executable
├── docs/                  # Docusaurus documentation
├── scripts/               # Build and utility scripts
├── docker/                # Docker configurations
└── deploy/                # Deployment configurations
```

### Technology Stack

**Backend:**
- FastAPI (Python web framework)
- SQLAlchemy (ORM)
- Pydantic (data validation)
- LangChain and integrations (OpenAI, Anthropic, Google, Mistral, etc.)
- Vector databases (Qdrant, Weaviate, Chroma, Pinecone, etc.)
- Redis, MongoDB, PostgreSQL support

**Frontend:**
- React
- Vite (build tool)
- Node.js v22.12 LTS
- npm v10.9

**Development Tools:**
- `uv` (Python package manager) >=0.4
- `make` (build automation)
- `pre-commit` (git hooks)

## Development Workflow

### Initial Setup

```bash
# Install dependencies and setup environment
make init

# Quick run from source (builds everything)
make run_cli
```

### Development Mode (Hot Reload)

Run backend and frontend separately for live reloading:

**Terminal 1 - Backend:**
```bash
make backend
# Or with component development mode:
LFX_DEV=1 make backend
```

**Terminal 2 - Frontend:**
```bash
make frontend
```

Access the application:
- Development UI: http://localhost:3000
- Backend API: http://localhost:7860
- Health check: http://localhost:7860/health

### Component Development

**Important:** When developing or modifying components, use `LFX_DEV=1` environment variable:

```bash
# Load all components dynamically
LFX_DEV=1 make backend

# Load only specific component modules (faster)
LFX_DEV=mistral,openai,anthropic make backend
```

Components are located in `src/backend/base/langflow/` subdirectories.

After component changes, the component index is automatically updated by CI in pull requests. To manually rebuild:

```bash
uv run python scripts/build_component_index.py
```

### Code Quality

```bash
# Linting
make lint

# Formatting
make format_backend
make format_frontend

# Unit tests
make unit_tests
```

### Pre-commit Hooks

If using pre-commit hooks (optional but recommended):

```bash
uv sync
uv run pre-commit install

# When committing with hooks enabled:
uv run git commit -m "message"
```

## Key Development Guidelines

### General Practices

1. **Read before modifying**: Always read files before making changes to understand existing patterns
2. **Follow existing patterns**: Match the code style and architecture already in place
3. **Avoid over-engineering**: Only make changes that are directly requested or clearly necessary
4. **Security first**: Watch for vulnerabilities (SQL injection, XSS, command injection, etc.)
5. **Test your changes**: Add or update tests for modified components

### Component Development

1. Components reside in folders under `src/backend/base/langflow/`
2. Tests go in `src/backend/base/tests/unit/components/`
3. Add components to the appropriate `__init__.py` file (alphabetically)
4. Use `LFX_DEV=1` for live reloading during development
5. Components should show "Updates Available" on canvas after backend restart

### Commit Conventions

- Follow [semantic commit conventions](https://www.conventionalcommits.org/)
- Examples: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`
- Reference issues: `Fixes #1234`

### Files That May Change (Don't Commit)

These files may change during development but should generally not be committed:
- `uv.lock` (managed by maintainers)
- `src/frontend/package-lock.json` (managed by maintainers)
- Files in `src/backend/base/langflow/initial_setup/starter_projects` (formatting changes)

To ignore them temporarily:
```bash
git update-index --assume-unchanged uv.lock src/frontend/package-lock.json
```

## Common Tasks

### Adding a New Component

1. Enable component dev mode: `LFX_DEV=1 make backend`
2. Add component file to appropriate subdirectory
3. Update `__init__.py` with import and `__all__` entry
4. Backend auto-restarts; refresh browser to see new component
5. Add unit test or at minimum a `.md` file documenting manual testing steps

### Modifying Existing Component

1. Enable component dev mode: `LFX_DEV=1 make backend`
2. Make changes (often faster to test in UI first, then save to file)
3. Backend auto-restarts on save
4. Refresh browser; component should show "Updates Available"
5. Update or add unit tests

### Building Documentation

```bash
cd docs
yarn install
yarn start
# Opens at http://localhost:3001
```

**Note:** If using dev container, run documentation from host terminal, not inside container.

### Running Specific Tests

```bash
# All unit tests
make unit_tests

# Specific test file
uv run pytest src/backend/tests/unit/test_database.py

# Integration tests (requires additional setup)
make integration_tests
```

## Troubleshooting

### Frontend Build Issues

If encountering build problems or upgrading from older version:

```bash
make run_clic  # Cleans cache and rebuilds from scratch
```

### Component Changes Not Appearing

1. Verify `LFX_DEV=1` is set when running backend
2. Check backend restarted after file save
3. Refresh browser (not just reload canvas)
4. Clear browser cache if needed

### Windows/WSL File Mode Changes

```bash
git config core.filemode false
```

## Important Notes for AI Assistants

1. **Always check existing code first**: Use Read tool before suggesting changes
2. **Use appropriate dev mode**: Enable `LFX_DEV=1` when working on components
3. **Follow the monorepo structure**: Backend and frontend are in `src/` subdirectories
4. **Respect the build process**: Use `make` commands rather than running tools directly
5. **Don't create unnecessary files**: Prefer editing existing files over creating new ones
6. **Security sensitive**: This is a platform that executes user-provided code; security is critical
7. **Test before committing**: Run lint, format, and unit tests before finalizing changes

## Quick Reference

| Task | Command |
|------|---------|
| Setup environment | `make init` |
| Run from source | `make run_cli` |
| Dev backend | `make backend` or `LFX_DEV=1 make backend` |
| Dev frontend | `make frontend` |
| Lint code | `make lint` |
| Format backend | `make format_backend` |
| Format frontend | `make format_frontend` |
| Run unit tests | `make unit_tests` |
| Build component index | `uv run python scripts/build_component_index.py` |
| Clean rebuild | `make run_clic` |

## Resources

- [Contributing Guidelines](./CONTRIBUTING.md)
- [Development Setup](./DEVELOPMENT.md)
- [Security Policy](./SECURITY.md)
- [Release Notes](./RELEASE.md)
- [Component Contribution Guide](./docs/docs/Contributing/contributing-components.mdx)
- [Bundle Contribution Guide](./docs/docs/Contributing/contributing-bundles.mdx)
- [Test Contribution Guide](./docs/docs/Contributing/contributing-component-tests.mdx)

## Community

- Discord: https://discord.gg/EqksyE2EX9
- Twitter: [@langflow_ai](https://twitter.com/langflow_ai)
- YouTube: [@Langflow](https://www.youtube.com/@Langflow)

---

Last Updated: 2026-01-05
