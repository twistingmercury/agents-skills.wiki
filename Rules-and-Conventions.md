# Rules and Conventions

## Contents

- [How Rules Load](#how-rules-load)
- [Always-On Rules](#always-on-rules)
  - [Agent Delegation](#agent-delegation)
  - [Builds, CI, and Docker Hygiene](#builds-ci-and-docker-hygiene)
  - [Code Shape](#code-shape)
  - [Git Push](#git-push)
  - [Library Documentation (Context7)](#library-documentation-context7)
  - [Obvious Code](#obvious-code)
  - [Secrets](#secrets)
  - [Working Style](#working-style)
- [Language-Specific Rules](#language-specific-rules)
  - [Go](#go)
  - [Python](#python)
  - [Shell / BATS](#shell--bats)
  - [React and TypeScript](#react-and-typescript)
  - [Docker](#docker)
- [How Standards Live Once](#how-standards-live-once)
- [Clean Architecture](#clean-architecture)
- [Project-Specific Rules](#project-specific-rules)

Coding standards and conventions live in `~/.claude/rules/` as rule files, not in agent prompts. This keeps standards centralized, versioned, and easy to update.

## How Rules Load

**Always-on rules** load every time Claude Code runs. They have no `paths` frontmatter:

- `agent-delegation.md` — How work routes to specialists
- `build-and-ci.md` — Builds, CI, and Docker cleanup
- `code-shape.md` — Language-neutral code style rules
- `git-push.md` — When a push is allowed
- `library-docs.md` — When and how agents fetch current library docs from Context7
- `obvious-code.md` — How code should read
- `secrets.md` — Credentials in the host environment
- `working-style.md` — How agents approach work
- `index.md` — Lists the path-scoped rules and when they load

**Path-scoped rules** load only when you read, write, or edit a matching file type:

| File type | Rule file | Covers |
| --- | --- | --- |
| `*.sh`, `*.bash` | `shell/shell.md` | Shell script structure, naming and quoting, portability |
| `*.bats` | `shell/bats.md` | BATS test structure and assertions |
| `*.go` | `go/go.md` | Go API design, code shape, errors, concurrency, testing, security |
| `*.go`, `go.mod` | `go/architecture.md` | Go architecture: dependency rule, vertical slices, service/CLI layout, API style, CLI conventions |
| `*.py` | `python/python.md` | Python style, error handling, tests, project layout |
| `*.ts`, `*.tsx` | `react/react.md` | React and TypeScript style, components, state and data, security, accessibility, tests |
| `Dockerfile`, `Dockerfile.*`, `*.dockerfile` | `docker.md` | Dockerfile stages, build metadata, runtime and security |

When you create the first `.go` file in a project, the `go/go.md` rule loads automatically. Same for other file types.

[Back to top](#contents)

## Always-On Rules

### Agent Delegation

**What it does:** Routes work to the matching specialist.

**Key points:**

- The main session (you + superpowers) handles design, planning, review, and integration
- Implementation goes to a specialist (go engineer, python engineer, data engineer, etc.)
- Implementation is delegated when the task touches about three or more files, needs a test-fix loop, runs as a task in a `superpowers:subagent-driven-development` plan, or runs in parallel with other work. Other work stays inline.
- API and data architects are consultants; they return specs and hand off
- Specialists may stage and commit their own work; only you push
- Design specs go under `docs/design/` via the `/design-docs-writer` skill

[Full delegation table](https://github.com/twistingmercury/agents-skills/blob/develop/rules/agent-delegation.md).

### Builds, CI, and Docker Hygiene

**What it covers:** Build scripts, CI, and Docker cleanup.

**Key rules:**

- **Local equals CI:** Build scripts give the same result on an ephemeral clean runner and locally.
- **CI calls scripts and tools directly:** Tools run from Docker images pinned to a version tag and digest. Workflows do not depend on the Makefile.
- **Builds are never cached:** Use `docker build --no-cache --pull`.
- **Clean up exactly what a run created:** Use a unique compose project and remove throwaway tags by exact name. Never run `docker system prune`, `docker builder prune`, or `docker volume prune`.
- **Leave unknown containers alone:** Ask before touching a container that appears mid-session.

[Full build-and-ci rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/build-and-ci.md).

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

### Git Push

**What it does:** Limits pushes to the owner's request.

**Key points:**

- Push only when the owner asks for that push. Subagents never push.
- Before a push, run the `check-push-readiness` skill.

[Full git-push rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/git-push.md).

### Library Documentation (Context7)

**What it does:** Tells agents to fetch current library docs instead of relying on training data.

**When it applies:** Writing code, refactoring, code review — anytime a library, framework, SDK, API, CLI tool, or cloud service is involved.

**How it works:** Agents use Context7 MCP to resolve library IDs and query specific APIs, configuration, version migration, and setup instructions.

**Key point:** Takes precedence over any "don't use for" list in other rules. Agents always check current docs before flagging an API as deprecated or misused.

[Full library-docs rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/library-docs.md).

[Back to top](#contents)

### Obvious Code

**What it covers:** How code reads to someone who did not write it. It complements Code Shape, which covers structure.

**Key rules:**

- **Debugger test:** Each meaningful step is a line you can put a breakpoint on and inspect. Break up long method chains and nested closures, and name intermediate values.
- **Explicit over implicit:** No hidden metaprogramming, reflection, macros, operator overloading, or implicit conversions unless the language's standard idiom requires them.
- **Standard patterns only:** Use the construct a textbook would show, even when a clever one is shorter.
- **Concrete over generic:** Add generics or interfaces only when a second concrete use exists today.
- **Names carry the meaning:** Full words, and one name for one thing across the codebase.
- **Read top to bottom:** Public entry points first, helpers after, in call order.

[Full obvious-code rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/obvious-code.md).

### Secrets

**What it covers:** Credentials that live in host environment variables.

**Key rules:**

- Never read, print, log, or write an API key or other credential from a host environment variable.
- Never run `env`, `printenv`, `set`, or `export -p`, because they dump every secret in the environment.
- Use fake values in tests and examples.

[Full secrets rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/secrets.md).

### Working Style

**What it covers:** How agents approach work in every session.

**Key rules:**

- **Simplicity above all:** No variables for values that never change, no checks for things that must exist, and no abstractions for needs that have not appeared. Fail fast.
- **Verify before asking or claiming:** Read the code and docs first. Ask only for decisions that belong to the owner.
- **Deferred findings go to GitHub issues:** Register bugs and deferred items with `gh issue create`. Keep secrets out of the issue, and mark unverified claims as unverified.

[Full working-style rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/working-style.md).

[Back to top](#contents)

## Language-Specific Rules

### Go

Two files:

- **`go/go.md`** — API design, code shape, errors, concurrency, performance, testing, security, and dependencies. Loads when you read/write/edit a `.go` file.
- **`go/architecture.md`** — Architecture rules (dependency rule, vertical slices inside clean architecture, service/CLI/hybrid layout, API style guide, CLI conventions). Loads for `.go` files and `go.mod`.

[Rules directory](https://github.com/twistingmercury/agents-skills/tree/develop/rules/go).

### Python

- **`python/python.md`** — Code style, error handling, tests (pytest), and project layout. Loads when you read/write/edit a `.py` file.

[Python rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/python/python.md).

### Shell / BATS

Two files:

- **`shell/shell.md`** — Shell script structure, naming and quoting, portability, guards and functions. Loads for `*.sh` and `*.bash` files.
- **`shell/bats.md`** — BATS test structure and assertions. Loads for `*.bats` files.

[Rules directory](https://github.com/twistingmercury/agents-skills/tree/develop/rules/shell).

### React and TypeScript

- **`react/react.md`** — Style, components, state and data, security, accessibility, tests, and layout. Loads when you read/write/edit a `.ts` or `.tsx` file.

[React rule](https://github.com/twistingmercury/agents-skills/blob/develop/rules/react/react.md).

### Docker

- **`docker.md`** — Dockerfile stages, build metadata and labels, runtime and security. Loads when you read/write/edit a Dockerfile.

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
