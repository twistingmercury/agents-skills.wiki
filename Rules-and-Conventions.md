# Rules and Conventions

## Contents

- [How Rules Load](#how-rules-load)
- [Always-On Rules](#always-on-rules)
  - [Agent Delegation](#agent-delegation)
  - [Code Shape](#code-shape)
  - [Library Documentation (Context7)](#library-documentation-context7)
- [Language-Specific Rules](#language-specific-rules)
  - [Go](#go)
  - [Python](#python)
  - [Shell / BATS](#shell--bats)
  - [Docker](#docker)
- [How Standards Live Once](#how-standards-live-once)
- [Clean Architecture](#clean-architecture)
- [Project-Specific Rules](#project-specific-rules)

Coding standards and conventions live in `~/.claude/rules/` as rule files, not in agent prompts. This keeps standards centralized, versioned, and easy to update.

## How Rules Load

**Always-on rules** load every time Claude Code runs:

- `agent-delegation.md` — How work routes to specialists
- `code-shape.md` — Language-neutral code style rules
- `library-docs.md` — When and how agents fetch current library docs from Context7

**Path-scoped rules** load only when you read, write, or edit a matching file type:

| File type | Rule file | Covers |
| --- | --- | --- |
| `*.sh`, `*.bash` | `shell/shell.md` | Shell script style, readability, portability |
| `*.bats` | `shell/bats.md` | BATS test structure and assertions |
| `*.go` | `go/go.md` | Go code style, error handling, testing |
| `go.mod` | `go/architecture.md` | Go architecture: dependency rule, vertical slices, service/CLI layout, API style, CLI conventions |
| `*.py` | `python/python.md` | Python style, error handling, tests, project layout |
| `Dockerfile` | `docker.md` | Dockerfile structure, multi-stage builds, testing, OCI labels, versioning |

When you create the first `.go` file in a project, the `go/go.md` rule loads automatically. Same for other file types.

[Back to top](#contents)

## Always-On Rules

### Agent Delegation

**What it does:** Routes work to the matching specialist.

**Key points:**
- The main session (you + superpowers) handles design, planning, review, and integration
- Implementation goes to a specialist (go engineer, python engineer, data engineer, etc.)
- API and data architects are consultants; they return specs and hand off
- Specialists may stage and commit their own work; only you push
- Design specs go under `docs/architecture/` via the `/design-docs-writer` skill

[Full delegation table](https://github.com/twistingmercury/agents-skills/blob/develop/rules/agent-delegation.md).

### Code Shape

**What it covers:** Language-neutral style rules that apply everywhere.

**Key rules:**

- **Never-nester:** Handle errors and edge cases first, return early. Keep the happy path at the left margin. Move non-trivial loop and `case` bodies into named functions.
- **Blank line after every `if` block** (except before the enclosing block's closing brace or an `else`).
- **Named callbacks:** A callback longer than one or two lines becomes a named function, not an inline literal.
- **One job per function:** When a function grows long, split it along its seams.
- **Modern standard library:** Prefer current built-ins and stdlib helpers over hand-written equivalents.
- **Comments explain why:** State the reason code exists or has its shape. If code needs a comment to say *what* it does, rewrite the code.
- **Bare minimum:** Build only what the task needs. Ask before adding abstractions, layers, or dependencies.
- **Fix, don't suppress:** Never silence linters or security scanners with inline suppressions (`#nosec`, `//nolint`, `# noqa`, `// eslint-disable`). Fix the code instead.

[Full code-shape rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/code-shape.md).

### Library Documentation (Context7)

**What it does:** Tells agents to fetch current library docs instead of relying on training data.

**When it applies:** Writing code, refactoring, code review — anytime a library, framework, SDK, API, CLI tool, or cloud service is involved.

**How it works:** Agents use Context7 MCP to resolve library IDs and query specific APIs, configuration, version migration, and setup instructions.

**Key point:** Takes precedence over any "don't use for" list in other rules. Agents always check current docs before flagging an API as deprecated or misused.

[Full library-docs rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/library-docs.md).

[Back to top](#contents)

## Language-Specific Rules

### Go

Two files:

- **`go/go.md`** — Code style (imports, naming, error handling, concurrency safety, testing conventions). Loads when you read/write/edit a `.go` file.
- **`go/architecture.md`** — Architecture rules (dependency rule, vertical slices inside clean architecture, service/CLI/hybrid layout, API style guide, CLI conventions). Loads for `.go` files and `go.mod`.

[Rules directory](https://github.com/twistingmercury/agents-skills/tree/develop/rules/go).

### Python

- **`python/python.md`** — Code style (PEP 8, naming, error handling, testing with pytest, project layout). Loads when you read/write/edit a `.py` file.

[Python rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/python/python.md).

### Shell / BATS

Two files:

- **`shell/shell.md`** — Shell script style (POSIX shell, readability, guard clauses, naming, quoting conventions). Loads for `*.sh` and `*.bash` files.
- **`shell/bats.md`** — BATS test structure and assertions. Loads for `*.bats` files.

[Rules directory](https://github.com/twistingmercury/agents-skills/tree/develop/rules/shell).

### Docker

- **`docker.md`** — Dockerfile structure (multi-stage builds, testing, versioning, OCI labels, build args, layer caching). Loads when you read/write/edit a Dockerfile.

[Docker rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/docker.md).

[Back to top](#contents)

## How Standards Live Once

Each rule file is the source of truth. Agents point at rules in `~/.claude/rules/` instead of carrying standards inline. When a standard changes:

1. Update the rule file in the repo
2. Run `make install` to copy it to `~/.claude/rules/`
3. All agents using that rule pick up the change automatically

This prevents drift and reduces duplication.

[Back to top](#contents)

## Clean Architecture

The architecture rules embed clean architecture principles:

- **Dependency rule:** Source-code dependencies point inward, toward business policy, never outward toward frameworks, databases, or delivery mechanisms.
- **Layers:** Entities → use cases → interface adapters → frameworks and drivers.
- **Ports and adapters:** Inner layers declare interfaces; outer layers implement them.
- **Details stay details:** Databases, frameworks, and UIs are replaceable plugins. Business rules build and test without them.
- **Boundary data:** Pass simple data structures across boundaries, never ORM entities or framework types.
- **Vertical slices:** Organize by subdomain (business capability), then by use-case slice. The dependency rule governs how slices connect.
- **Proportion:** The dependency rule is non-negotiable; the number of layers is not. Collapse layers in small services where separation adds no value.

Go projects get a full architecture rule (`go/architecture.md`). Other languages get code-shape guidance and can follow the same principles.

[Back to top](#contents)

## Project-Specific Rules

The rules in this catalog are a reference implementation. Adapt them to your project:

- Add language-specific conventions to rules
- Create new rules for domain-specific standards
- Update agent prompts to point at your project's rules instead of (or in addition to) the installed ones

The installer never modifies `~/.claude/CLAUDE.md`, so you can safely add project-specific guidance there without worrying about updates overwriting it.

[Back to top](#contents)

---

[Agent delegation](https://github.com/twistingmercury/agents-skills/blob/develop/rules/agent-delegation.md) | [Code shape](https://github.com/twistingmercury/agents-skills/blob/develop/rules/code-shape.md) | [Library docs](https://github.com/twistingmercury/agents-skills/blob/develop/rules/library-docs.md) | [All rules](https://github.com/twistingmercury/agents-skills/tree/develop/rules)
