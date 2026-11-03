# Skills

## Contents

- [Check Push Readiness](#check-push-readiness)
- [Design Docs Writer](#design-docs-writer)
- [Docker-First CI](#docker-first-ci)
- [Issue Writer](#issue-writer)
- [Mermaid Diagrams](#mermaid-diagrams)
- [Prime](#prime)
- [README Writer](#readme-writer)
- [RLM (Recursive Language Model)](#rlm-recursive-language-model)
- [Scaffold Project](#scaffold-project)
- [Skill Invocation](#skill-invocation)

Nine portable skills handle common tasks. Some are invoked explicitly; others are preloaded into agents.

## Check Push Readiness

**Purpose:** Read-only audit of unpushed commits before a push.

**When to use:**

- Before any push; the `git-push` rule requires it
- As part of `superpowers:finishing-a-development-branch`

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

**Purpose:** Create and update architecture documents under `docs/design/`.

**When to use:**

- Writing architecture recommendations or ADRs
- Recording design decisions, such as an approved design from brainstorming
- Appending ADRs to `02_architectural_decisions.md`
- Scaffolding `docs/design/`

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

**Naming and versioning:** Files are named `NN_document_name.md`, with no version suffix. Each document starts with YAML frontmatter holding `version`, `date`, and `notes`.

**Key rule:** Update in place. The skill never creates a successor file. Each update increments `version`, sets `date`, and summarizes the change in `notes`. Git history keeps earlier versions.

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

## Issue Writer

**Purpose:** Write or update an issue in the project's tracker from a fixed template.

**When to use:** Filing a bug, enhancement, or deferred finding, or when asked to open, write, or update an issue.

**Template sections:** Context, The Work, Expected Result.

**How it works:**

- Posts with `gh issue create` or `gh issue edit`, passing the body with `--body-file`. Asks which tracker to use if the repo has no GitHub remote.
- Writes a short, imperative title kept out of the body.
- Shows the draft and asks before posting unless it was explicitly told to create or update an issue.
- Uses only existing labels and assigns no one unless asked.
- Marks unverified claims as unverified, writes "Unknown" instead of guessing, and never includes secrets.
- Ends the body with the Claude Code attribution line.

**Requires:** `gh` (GitHub CLI).

**Preloaded by:** No agents (used as a standalone skill).

**Read more:** [Issue Writer skill](https://github.com/twistingmercury/agents-skills/blob/develop/skills/issue-writer/SKILL.md).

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
- Respects `.gitignore` and skips `_archive/`, `bin/`, `.claude/`, and `.github/`, plus any directory whose name ends in an underscore

**Preloaded by:** No agents (commonly invoked at the start of work).

**Read more:** [Prime skill](https://github.com/twistingmercury/agents-skills/blob/develop/skills/prime/SKILL.md).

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
- Development Considerations (with Quick Start, Testing, and Versioning subsections, as in the template)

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

## Scaffold Project

**Purpose:** Stand up a new project from one of the owner's GitHub template repositories.

**When to use:** Starting a new project, app, CLI, service, or repo, including requests such as "use my template". Each template's README is the source of truth for its setup.

**Templates:**

| Template repo | Use it for |
| --- | --- |
| `twistingmercury/scaffold-go-cli` | Go command-line apps installed and run locally |

If no row fits the request, the skill says so and asks how to proceed.

**How it works:**

- Reads the chosen template's README Usage section for its variables.
- Confirms the repo name, owner, visibility (private by default), local path, and variables before creating anything.
- Creates and clones the repo with `gh repo create --template`, then runs the template's `scaffold_project.sh` inside the clone.
- Runs the next steps the script prints, including the signed initial commit and tag.
- Leaves `DELETE_GIT_DIR` and `GIT_INIT_DEVELOP` unset, because the new repo already has its own history and remote.

**Pushes:** Pushes only when the request asks for it. A requested push runs `check-push-readiness` first and stops if that finds anything. Otherwise the skill stops after the tag and asks before pushing.

**Adding a template:** Add a row to the template table. The template must provide `scaffold_project.sh` at its root and list its variables in its README Usage section.

**Requires:** `gh` (GitHub CLI), listed in the README's local tools.

**Preloaded by:** No agents (used as a standalone skill).

**Read more:** [Scaffold Project skill](https://github.com/twistingmercury/agents-skills/blob/develop/skills/scaffold-project/SKILL.md).

[Back to top](#contents)

---

## Skill Invocation

Most skills are preloaded into specific agents (e.g., `design-docs-writer` is preloaded into `api architect` and `data architect`). You can also invoke them directly by name:

- `/check-push-readiness` — Audit unpushed commits
- `/design-docs-writer` — Create or update architecture docs
- `/docker-first-ci` — Set up CI/CD
- `/issue-writer` — Write or update an issue
- `/mermaid-diagrams` — Add diagrams
- `/prime` — Survey a project
- `/readme-writer` — Create or update README
- `/rlm` — Analyze large contexts
- `/scaffold-project` — Start a new project from a template repo

[Full skills directory](https://github.com/twistingmercury/agents-skills/tree/develop/skills)

[Back to top](#contents)
