# Contributing to AgentRQ

Thank you for your interest in contributing to AgentRQ! This guide will help you get started.

## Quick Links

- [Architecture Overview](ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Agent Instructions](AGENTS.md)
- [Discord Community](https://discord.gg/xFSMaEA2b2)

## Getting Started

### 1. Fork the Repository

```bash
gh repo fork agentrq/agentrq --clone
cd agentrq
```

### 2. Set Up Development Environment

**Prerequisites:**
- Go 1.21+ (see `backend/go.mod` for current version, now 1.25)
- Node.js 18+ (`node --version`)
- Google OAuth2 credentials (see [SETUP.md](SETUP.md))

**Install dependencies:**
```bash
make install
```

**Start development servers:**
```bash
make dev
```
- Frontend: http://localhost:5173
- Backend: http://localhost:3000

### 3. Create a Branch

```bash
git checkout -b fix/your-fix-description
# or
git checkout -b feat/your-feature-description
# or
git checkout -b docs/your-doc-change
```

## Finding Work

- Check [open issues](https://github.com/agentrq/agentrq/issues) for tasks needing help
- Issues labeled with **help wanted** are good starting points
- Ask questions in [Discord](https://discord.gg/xFSMaEA2b2)
- If you find a bug or have an idea, [open an issue](https://github.com/agentrq/agentrq/issues/new)

## Making Changes

### Code Standards

**API Naming:** All JSON fields in API requests and responses MUST use `camelCase`
(e.g., `workspaceId`, `createdAt`). Never use `snake_case` in the API surface.

**Backend Layers:** Follow the view-entity-model separation:
- `view` — API request/response schemas (in `internal/data/view/api/`)
- `entity` — internal data structures (in `internal/data/entity/crud/`)
- `model` — database models (in `internal/data/model/`)

Always use controllers for business logic; avoid using repositories directly from handlers.

**Error Handling:** All API errors should return structured JSON responses. Use the mapper
layer (`internal/mapper/api/error.go`) for consistent error formatting.

### Running Tests

```bash
# Generate mocks (required before tests)
make mocks

# Run all backend tests
make test

# Run specific package tests
cd backend && go test ./internal/handler/...
cd backend && go test ./internal/controller/crud/...

# Run a single test
cd backend && go test -run TestName ./internal/handler/api/
```

**Note:** `make mocks` requires `mockgen`. Install it with:
```bash
go install github.com/golang/mock/mockgen@v1.6.0
```

### Frontend

```bash
cd frontend
npm install
npm run dev     # Start dev server
npm run build   # Production build
```

## Committing

**Commit format:**
```
type: short description

Optional longer description with details.

Task: #issue-number
```

**Types:** `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`, `perf`

**Examples:**
```
fix: reject invalid workspace ids when listing tasks

Task: #192
```

```
feat: add GitHub OAuth login option

Task: #196
```

## Pull Request Process

1. **Before opening a PR:**
   - [ ] Code compiles: `cd backend && go build ./...`
   - [ ] Tests pass: `make test`
   - [ ] Frontend builds: `cd frontend && npm run build`
   - [ ] No merge conflicts with main

2. **Open a pull request** against the `main` branch
   - Provide a clear description of what the PR does
   - Reference related issues with `Closes #issue` or `Task: #issue`
   - Include verification steps

3. **Review process:**
   - Maintainers will review your PR
   - Address review feedback in additional commits
   - Once approved, a maintainer will merge

## Reporting Issues

When opening an issue, please include:

- **Bug reports:** Steps to reproduce, expected vs actual behavior, environment
- **Feature requests:** Clear description of the feature, use case, and why it's valuable
- **Questions:** Context about what you're trying to accomplish

## Security

If you find a security vulnerability, DO NOT open a public issue. Contact the maintainers
directly via Discord or email.

This project uses automated security scanning (Sentinel) to detect OAuth and CSRF
vulnerabilities. Security fixes are tracked separately.

## Code of Conduct

- Be respectful and constructive
- Focus on technical merits, not personal preferences
- Help others learn and grow
- Welcome newcomers and questions

## Additional Resources

- [ARCHITECTURE.md](ARCHITECTURE.md) — System design and data flow
- [AGENTS.md](AGENTS.md) — Codebase notes for AI assistants
- [SETUP.md](SETUP.md) — Self-hosting with Docker
- [ROADMAP.md](ROADMAP.md) — Project direction and priorities
- [Discord](https://discord.gg/xFSMaEA2b2) — Community chat
