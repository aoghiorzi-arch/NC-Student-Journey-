# CLAUDE.md — NC Student Journey

This file provides guidance for AI assistants (Claude and others) working in this repository. It documents the project structure, development workflows, and conventions to follow.

## Project Overview

**Repository:** `NC-Student-Journey-`
**Purpose:** A platform tracking and supporting the academic journey of students in North Carolina.

> **Note:** This repository was newly initialized. As the codebase grows, update this file to reflect the actual structure, stack, and conventions in use.

---

## Repository Structure

```
NC-Student-Journey-/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Project overview and setup instructions
├── .github/
│   └── workflows/     # CI/CD pipeline definitions
├── src/               # Primary source code
├── tests/             # Test suites
├── docs/              # Documentation
└── scripts/           # Utility and automation scripts
```

> Update this tree as the actual directory structure is established.

---

## Development Workflow

### Branch Strategy

- **Main branch:** `main` — production-ready code only
- **Feature branches:** `feature/<short-description>`
- **Bug fixes:** `fix/<short-description>`
- **AI-assisted branches:** `claude/<task-description>-<session-id>`
- Never push directly to `main` without a reviewed pull request.

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation only
- `refactor` — code restructuring without behavior change
- `test` — adding or updating tests
- `chore` — build process, dependency updates, tooling

**Examples:**
```
feat(student-profile): add progress tracking dashboard
fix(auth): resolve token expiry edge case
docs(api): update endpoint documentation
```

### Pull Request Process

1. Create a feature branch from `main`
2. Implement changes with clear, atomic commits
3. Ensure all tests pass before opening a PR
4. Write a descriptive PR title following commit conventions
5. Reference any related issues in the PR body
6. Request review from at least one team member

---

## Code Conventions

### General

- Prefer clarity over cleverness — code is read more than it is written
- Keep functions small and focused on a single responsibility
- Avoid magic numbers and strings; use named constants
- Write self-documenting code; add comments only where intent is non-obvious

### Naming

| Construct | Convention | Example |
|-----------|-----------|---------|
| Files | `kebab-case` | `student-profile.ts` |
| Classes | `PascalCase` | `StudentProfile` |
| Functions/methods | `camelCase` | `getStudentProgress()` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_CREDIT_HOURS` |
| Variables | `camelCase` | `enrollmentDate` |
| Database tables | `snake_case` | `student_enrollments` |
| Environment vars | `SCREAMING_SNAKE_CASE` | `DATABASE_URL` |

### Error Handling

- Always handle errors explicitly; never swallow exceptions silently
- Use typed errors where the stack supports it
- Log errors with sufficient context for debugging
- Return meaningful error messages to clients (without leaking internals)

---

## Testing

### Approach

- Write tests before or alongside new features (TDD/BDD preferred)
- Aim for high coverage on business logic; avoid testing trivial wiring
- Tests should be deterministic and independent of each other

### Test Types

| Type | Location | Purpose |
|------|----------|---------|
| Unit | `tests/unit/` | Individual functions/classes in isolation |
| Integration | `tests/integration/` | Component interactions |
| End-to-end | `tests/e2e/` | Full user workflows |

### Running Tests

```bash
# Run all tests
npm test        # or: pytest / cargo test / etc.

# Run with coverage
npm run test:coverage

# Run a specific file
npm test -- path/to/test-file
```

> Update these commands once the actual stack is decided.

---

## Environment Setup

### Prerequisites

Document required tools and versions here as they are established (e.g., Node.js, Python, Docker).

### Local Development

```bash
# Clone the repository
git clone <repo-url>
cd NC-Student-Journey-

# Install dependencies
npm install     # or: pip install -r requirements.txt

# Copy environment variables
cp .env.example .env
# Edit .env with your local values

# Start development server
npm run dev
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| _(to be documented)_ | | |

> Add all environment variables to `.env.example` with placeholder values and document them here.

---

## CI/CD

### Pipeline Stages

As CI is configured, document stages here. Common pattern:

1. **Lint** — static analysis and code style
2. **Test** — unit and integration tests
3. **Build** — compile/bundle the application
4. **Deploy** — deploy to staging/production environments

### Deployment Environments

| Environment | Branch | Purpose |
|-------------|--------|---------|
| Development | feature/* | Local development |
| Staging | main | Pre-production validation |
| Production | _(tagged release)_ | Live system |

---

## AI Assistant Instructions

When working in this repository, AI assistants should:

### Always

- Read existing code before suggesting modifications
- Follow the naming conventions documented above
- Write tests for new functionality
- Keep changes minimal and focused on the requested task
- Commit with clear, descriptive messages following Conventional Commits
- Push to the designated feature branch, never directly to `main`

### Never

- Add unnecessary abstractions, helpers, or utilities for one-time use
- Introduce security vulnerabilities (SQL injection, XSS, command injection, etc.)
- Commit secrets, credentials, or environment-specific values
- Rewrite or refactor code that was not part of the requested change
- Add comments explaining what code does when the code is already self-evident
- Skip tests or lint checks to force a passing build

### Security

- Validate all user input at system boundaries
- Use parameterized queries for all database operations
- Never log sensitive data (passwords, tokens, PII)
- Follow the principle of least privilege for permissions and API keys

### When Uncertain

- Prefer asking a clarifying question over guessing
- If requirements are ambiguous, implement the simplest interpretation and note the assumption
- Flag potential architectural or security concerns before implementing

---

## Key Contacts & Resources

> Populate with team contacts, internal wikis, architecture diagrams, or design docs as the project grows.

---

*Last updated: 2026-03-13. Keep this file current as the project evolves.*
