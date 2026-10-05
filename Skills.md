# Skills

## Contents

- [Check Push Readiness](#check-push-readiness)
- [Design Docs Writer](#design-docs-writer)
- [Docker-First CI](#docker-first-ci)
- [Mermaid Diagrams](#mermaid-diagrams)
- [Prime](#prime)
- [Python UV Starter](#python-uv-starter)
- [README Writer](#readme-writer)
- [RLM (Recursive Language Model)](#rlm-recursive-language-model)
- [Skill Invocation](#skill-invocation)

Eight portable skills handle common tasks. Some are invoked explicitly; others are preloaded into agents.

## Check Push Readiness

**Purpose:** Read-only audit of unpushed commits before a push.

**When to use:** Before pushing, or as part of `superpowers:finishing-a-development-branch`.

**What it checks:**
- Resolves the live remote SHA
- Verifies fast-forward state
- Scans the diff for secrets and debug code
- Reviews commit metadata and messages
- Validates the committed tree

**Preloaded by:** No agents (used as a standalone skill).

**Invocation:** Use with the `finishing-a-development-branch` superpowers skill, or invoke directly when you want a readiness audit.

[Back to top](#contents)

## Design Docs Writer

**Purpose:** Create and update versioned architecture documents under `docs/architecture/`.

**When to use:**
- Writing architecture recommendations or ADRs
- Recording design decisions
- Scaffolding the entire `docs/architecture/` directory

**Available documents (numbered 00–08):**

| # | Document | Purpose |
| --- | --- | --- |
| 00 | Overview | High-level system overview and document navigation |
| 01 | Requirements | Problem statement, goals, non-goals, success criteria |
| 02 | ADRs | Architectural Decision Records (Context/Decision/Consequences) |
| 03 | System Architecture | Component breakdown, data flow, boundaries |
| 04 | Communication Patterns | API protocols, endpoints, integration patterns |
| 05 | Deployment Architecture | Deployment topology, infrastructure, scaling |
| 06 | Security Architecture | Auth model, access control, encryption, audit |
| 07 | Observability Architecture | Monitoring, logging, tracing, alerting |
| 08 | Data Architecture | Database stack, data models, storage, migrations |

**Key rule:** Never edit a published document. Copy it to the next version, preserve the original, and make changes only in the successor.

**Preloaded by:** `api architect`, `data architect`.

[Back to top](#contents)

## Docker-First CI

**Purpose:** Implement and harden Docker-first build, test, and release pipelines.

**When to use:**
- Setting up or fixing CI/CD
- Moving quality checks into a Dockerfile
- Adding container-based E2E tests
- Publishing images to a registry
- Hardening release workflows

**Pattern:** One `build/build.sh` entrypoint for both local builds and CI. Dockerfile's `build` stage runs quality gates first, then compiles. E2E tests run in a container against the just-built output.

**Output shapes:** Artifact (binaries, wheels) or image (services). Choose by what the project produces.

**Preloaded by:** No agents (used as a standalone skill).

**Read more:** [Full skill reference](https://github.com/twistingmercury/agents-skills/blob/develop/skills/docker-first-ci/SKILL.md).

[Back to top](#contents)

## Mermaid Diagrams

**Purpose:** Write Mermaid diagrams as local plain-text fenced code blocks, never send to online renderers.

**When to use:** Adding diagrams to documentation.

**Key rule:** Local only. Never paste or send diagram source to mermaid.live, mermaid.ink, Kroki, or any online service.

**How it works:** Diagrams stay in markdown as fenced `mermaid` blocks. Readers (GitHub, etc.) render them using their own theme. The skill provides colors that work in light and dark themes and checks for avoidable line crossings.

**Preloaded by:** `api architect`, `data architect`, `technical writer`.

**Read more:** [Mermaid skill guide](https://github.com/twistingmercury/agents-skills/blob/develop/skills/mermaid-diagrams/SKILL.md).

[Back to top](#contents)

## Prime

**Purpose:** Survey a repository to build working context.

**When to use:** When asked to prime, orient to, familiarize with, or understand a project before starting work.

**What it does:**
- Reads the project's `README.md`
- Lists tracked files with `git ls-files` (or walks the directory for non-git projects)
- Respects `.gitignore` and ignores `_archive/`, `bin/`, `.claude/`, `.github/`, and similar

**Preloaded by:** No agents (commonly invoked at the start of work).

**Read more:** [Prime skill](https://github.com/twistingmercury/agents-skills/blob/develop/skills/prime/SKILL.md).

[Back to top](#contents)

## Python UV Starter

**Purpose:** Scaffold an empty uv-based Python CLI project.

**When to use:** Starting a new Python project with a modern toolchain.

**Output:** A complete src-layout project with:
- `pyproject.toml` and `uv.lock`
- pytest and ruff configured
- Makefile with common tasks (`help`, `test`, `analyze`, `build`, `install`, `uninstall`)
- Docker-first build
- GitHub Actions CI

**Preloaded by:** No agents (used as a standalone skill).

**Read more:** [Python UV Starter](https://github.com/twistingmercury/agents-skills/blob/develop/skills/python-uv-starter/SKILL.md).

[Back to top](#contents)

## README Writer

**Purpose:** Create or update the root README.md from a template baseline.

**When to use:**
- A project needs a new README
- The existing README is stale or incomplete
- README is missing required template sections

**Template sections (minimum required):**
- Maturity level (`Emerging`, `Basic`, or `Mature`)
- Usage
- How it works
- Key Considerations
- Development Considerations (with Quick Start, Testing, and Versioning subsections)

**Key rule:** Keep README concise. If setup content grows large, move details to a dedicated doc and link to it.

**Preloaded by:** Not preloaded (but routed there in delegation table).

**Read more:** [README Writer](https://github.com/twistingmercury/agents-skills/blob/develop/skills/readme-writer/SKILL.md).

[Back to top](#contents)

## RLM (Recursive Language Model)

**Purpose:** Run long-context tasks using a persistent local REPL.

**When to use:**
- The user supplies a context too large to paste into chat
- Analyzing a corpus of PDFs, DOCX, ODT, or text files
- Multiple queries over the same large context

**Mode:** Single-file (one large file) or corpus (directory of documents).

**Workflow:**
1. Initialize state and load context
2. Chunk by character count (default ~200K)
3. Query chunks with the RLM subcall agent
4. Refine with follow-up queries
5. Return results

**Preloaded by:** No agents (used as a standalone skill).

**Read more:** [RLM skill](https://github.com/twistingmercury/agents-skills/blob/develop/skills/rlm/SKILL.md).

[Back to top](#contents)

---

## Skill Invocation

Most skills are preloaded into specific agents (e.g., `design-docs-writer` is preloaded into `api architect` and `data architect`). You can also invoke them directly by name:

- `/design-docs-writer` — Create or update architecture docs
- `/docker-first-ci` — Set up CI/CD
- `/mermaid-diagrams` — Add diagrams
- `/prime` — Survey a project
- `/python-uv-starter` — Scaffold a Python project
- `/readme-writer` — Create or update README
- `/rlm` — Analyze large contexts
- `/check-push-readiness` — Audit unpushed commits

[Full skills directory](https://github.com/twistingmercury/agents-skills/tree/develop/skills)

[Back to top](#contents)
