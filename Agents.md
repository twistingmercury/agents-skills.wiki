# Agents

## Contents

- [API Architect](#api-architect)
- [Data Architect](#data-architect)
- [Go Software Engineer](#go-software-engineer)
- [Python Software Engineer](#python-software-engineer)
- [C# / .NET Software Engineer](#c--net-software-engineer)
- [React Software Engineer](#react-software-engineer)
- [Shell Script Engineer](#shell-script-engineer)
- [Data Engineer](#data-engineer)
- [DevOps Engineer](#devops-engineer)
- [Technical Writer](#technical-writer)
- [RLM Subcall Agent](#rlm-subcall-agent)
- [Relationship Summary](#relationship-summary)

Eleven specialist agents cover implementation, architecture, operations, and documentation. Two are consultants; the rest take the implementer seat and return.

## Architecture Consultants

These agents design and specify. They work from approved brainstorm output, return a recommendation or spec, and hand off to implementers.

### API Architect

**Job:** Design OpenAPI (REST), GraphQL, Protocol Buffer (gRPC), and AsyncAPI (event-driven) API contracts from requirements.

**When to use:**

- API contracts must be designed from requirements
- A complete specification must cover authentication, pagination, and
  error handling
- A hybrid design (REST + gRPC, or REST + async events) needs interface
  mapping

**Output:**

- Architecture summary in `docs/design/04_communication_patterns.md`
- API ADRs appended to `docs/design/02_architectural_decisions.md`
- Machine-readable spec files in `docs/api/` (OpenAPI YAML, GraphQL schema, `.proto` files, or AsyncAPI YAML)

**Preloaded skills:** `design-docs-writer`, `mermaid-diagrams`, `elements-of-style:writing-clearly-and-concisely`

**Rules:** Clean architecture, dependency rule, ports and adapters. See [agent file](https://github.com/twistingmercury/agents-skills/blob/develop/agents/agnostic/api-architect.md).

### Data Architect

**Job:** Select stores and design data models, schemas, index strategies, and migration plans for relational (PostgreSQL, MySQL, SQL Server), document (MongoDB), wide-column (Cassandra), and graph (Neo4j) stores.

**When to use:**

- A database must be chosen and its schema designed
- A data model needs to be designed from access patterns
- Schema design requires a family-specific approach (relational, document, wide-column, or graph)

**Output:**

- Architecture summary in `docs/design/08_data_architecture.md`
- Data ADRs appended to `docs/design/02_architectural_decisions.md`
- Migration plan for the `data engineer` to implement

**Preloaded skills:** `design-docs-writer`, `mermaid-diagrams`, `elements-of-style:writing-clearly-and-concisely`

**Rules:** Clean architecture, storage-only philosophy (databases store data and enforce integrity, not business logic). See [agent file](https://github.com/twistingmercury/agents-skills/blob/develop/agents/agnostic/data-architect.md).

[Back to top](#contents)

## Implementation Specialists

The language engineers and the `devops engineer` are for multi-file or
test-driven work. Small edits stay inline in the main session.

### Go Software Engineer

**Job:** Write production Go code with comprehensive tests from unit through black-box E2E.

**When to use:**

- Implementing new Go features and services
- Refactoring for idiomatic design and maintainability
- Fixing bugs and optimizing performance
- Writing unit, integration, and E2E tests

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:test-driven-development`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`

**Rules:** `~/.claude/rules/go/go.md` (API design, code shape, errors, concurrency, performance, testing, security, and dependencies) and `~/.claude/rules/go/architecture.md` (dependency rule, vertical slices, service/CLI/hybrid layout, API style guide, CLI conventions).

### Python Software Engineer

**Job:** Write production Python code with tests and clean architecture.

**When to use:**

- Implementing new Python services and libraries
- Refactoring for clarity and maintainability
- Writing pytest-based tests
- Building maintainable package structures

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:test-driven-development`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`

**Rules:** `~/.claude/rules/python/python.md` (style, error handling, tests, project layout) and language-neutral code-shape rules.

### C# / .NET Software Engineer

**Job:** Write production .NET 10 code with comprehensive testing.

**When to use:**

- Implementing new .NET services and applications
- Refactoring for clean architecture and maintainability
- Writing xUnit or NUnit tests
- Using modern C# features and nullable reference types

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:test-driven-development`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`

**Rules:** .NET conventions, file-scoped namespaces, nullable reference types, pattern matching, collection expressions, records for immutable types.

### React Software Engineer

**Job:** Build production React 19 applications with TypeScript, Vite, and comprehensive testing.

**When to use:**

- Building or refactoring React applications
- Designing component and route architectures
- Writing Vitest and React Testing Library tests
- Building accessible UIs

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:test-driven-development`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`, `frontend-design:frontend-design`

**Rules:** `~/.claude/rules/react/react.md` (style, components, state and data, security, accessibility, tests, and layout). The rule loads for `*.ts` and `*.tsx` files.

### Shell Script Engineer

**Job:** Write production-grade bash scripts with BATS test coverage.

**When to use:**

- Creating new automation, build, or deployment scripts
- Refactoring scripts for clarity and maintainability
- Building reusable script libraries
- Writing BATS tests (test-driven development)

**Preloaded skills:** `superpowers:test-driven-development`, `superpowers:verification-before-completion`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`

**Rules:** `~/.claude/rules/shell/shell.md` (structure, naming and quoting, portability, guards and functions) and `~/.claude/rules/shell/bats.md` (BATS test structure and assertions).

### Data Engineer

**Job:** Implement approved data designs as native migrations, schema definitions, and data scripts.

**When to use:**

- Writing migrations from an approved data design
- Implementing schema changes in relational, document, wide-column, or graph stores
- Creating data transformation scripts
- Managing native and tool-format migrations (Flyway, Liquibase, golang-migrate, mongosh, CQL, Cypher)

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:systematic-debugging`, `superpowers:receiving-code-review`

**Rules:** Storage-only philosophy, no business logic in the database, working with the project's existing migration format.

### DevOps Engineer

**Job:** Build Dockerfiles, CI/CD pipelines, and deployment infrastructure.

**When to use:**

- Creating or optimizing Dockerfiles and container workflows
- Building CI/CD pipelines (GitHub Actions, Azure DevOps, GitLab CI)
- Implementing build metadata and version injection
- Configuring Kubernetes manifests, Helm charts, or Terraform
- Verifying infrastructure on a local minikube cluster

**Preloaded skills:** `superpowers:verification-before-completion`, `superpowers:systematic-debugging`

**Rules:** `~/.claude/rules/docker.md` (stages, build metadata, runtime and security). Polyglot support (detects `go.mod`, `package.json`, `pyproject.toml`, `.csproj`, etc.).

**Constraints:** Never run `terraform apply` or touch shared/staging/production clusters. `kubectl` and `helm install` only on minikube.

[Back to top](#contents)

## Documentation Specialist

### Technical Writer

**Job:** Create and maintain README, CHANGELOG, and project guides.

**When to use:**

- Creating or updating root README.md
- Maintaining CHANGELOG.md
- Writing guides and getting-started docs
- Documenting release changes accurately
- Enforcing documentation standards

**Preloaded skills:** `mermaid-diagrams`, `elements-of-style:writing-clearly-and-concisely`

**Rules:** Markdown linting (markdownlint), snake_case for new filenames, preserve conventional names (README.md, CHANGELOG.md, LICENSE), no duplicated content (link instead).

[Back to top](#contents)

## Utility Agent

### RLM Subcall Agent

**Job:** Extract what is relevant from one chunk of a long context (text, file path, or a single document from a corpus).

**When to use:** Internally by the `rlm` skill's `llm_query`. Not normally called directly.

**Input:** A file path or chunk text plus a query.

**Output:** Compact JSON with relevant findings, evidence, confidence levels, and suggested follow-up queries.

**Preloaded skills:** None. Works inside the `rlm` skill's persistent loop.

[Back to top](#contents)

---

## Relationship Summary

- Architects (api architect, data architect) **consult** and return specs
- Specialists (language engineers, data engineer, devops engineer) **implement** and return
- superpowers (you + brainstorm, plan, review, finish skills) **orchestrate** the flow
- RLM subcall agent **extracts** from large contexts inside the `rlm` skill

[Full agent list](https://github.com/twistingmercury/agents-skills/blob/develop/agents/ABOUT-THE-AGENTS.md)

[Back to top](#contents)
