# Release Notes and Migration

## Contents

- [v4.4.0 (November 3, 2026)](#v440-november-3-2026)
  - [What's New](#whats-new)
  - [Upgrade Steps](#upgrade-steps)
- [v4.3.0 (November 2, 2026)](#v430-november-2-2026)
  - [What's New](#whats-new-1)
  - [Breaking Change](#breaking-change)
  - [Upgrade Steps](#upgrade-steps-1)
- [v4.2.0 (October 22, 2026)](#v420-october-22-2026)
  - [What's New](#whats-new-2)
  - [Upgrade Steps](#upgrade-steps-2)
- [v4.1.0 (October 8, 2026)](#v410-october-8-2026)
  - [What's New](#whats-new-3)
  - [Upgrade Steps](#upgrade-steps-3)
- [v4.0.0 (October 6, 2026)](#v400-october-6-2026)
  - [Breaking Changes](#breaking-changes)
  - [Upgrade Steps](#upgrade-steps-4)
- [v3.0.0 (October 5, 2026)](#v300-october-5-2026)
  - [What's New](#whats-new-4)
  - [Breaking Change](#breaking-change-1)
  - [Upgrade Steps](#upgrade-steps-5)
- [v2.1.0 (October 5, 2026)](#v210-october-5-2026)
  - [Major Updates](#major-updates)
  - [Added](#added)
  - [Changed](#changed)
  - [Upgrade Steps](#upgrade-steps-6)
- [v2.0.0 (September 30, 2026)](#v200-september-30-2026)
  - [Major Refactor](#major-refactor)
  - [Breaking Changes](#breaking-changes-1)
  - [Major Changes](#major-changes)
  - [Upgrade Steps](#upgrade-steps-7)
  - [What Stays the Same](#what-stays-the-same)
- [Checking Your Version](#checking-your-version)
- [Full Changelog](#full-changelog)

Track releases and upgrade paths for the agent ecosystem.

**Current version:** v4.4.0 (November 3, 2026)

## v4.4.0 (November 3, 2026)

### What's New

- **New skill:** `issue-writer` writes or updates an issue from a fixed Context / The Work / Expected Result template, posting with `gh`. It asks before posting unless explicitly told to create an issue. See [[Skills]].

### Upgrade Steps

1. Update your checkout to v4.4.0.
2. Run `make install` to install `issue-writer`.
3. Restart Claude Code.

[Back to top](#contents)

---

## v4.3.0 (November 2, 2026)

### What's New

- **New skill:** `scaffold-project` stands up a new project from one of the owner's GitHub template repositories, starting with `twistingmercury/scaffold-go-cli`. See [[Skills]].
- **New rule:** `rules/obvious-code.md` is always loaded. It covers how code reads and complements `code-shape.md`. See [[Rules-and-Conventions]].

### Breaking Change

- **Removed skill:** `python-uv-starter`. `scaffold-project` and the template repositories replace the `*-starter` skills.
- **What breaks:** `/python-uv-starter` no longer works.
- **Invocation:** Use `/scaffold-project` for new projects.

### Upgrade Steps

1. Update your checkout to v4.3.0.
2. Run `make install` to copy `obvious-code.md` to `~/.claude/rules/` and to install `scaffold-project`.
3. **Delete the stale copy:** Remove `~/.claude/skills/python-uv-starter/` by hand (the installer never prunes).
4. Restart Claude Code.

[Back to top](#contents)

---

## v4.2.0 (October 22, 2026)

### What's New

Four rules are now always loaded:

- `build-and-ci.md`: local runs equal CI, no build caches, exact Docker cleanup
- `git-push.md`: push only when the owner asks, and run `check-push-readiness` first
- `secrets.md`: never read or print credentials from the environment
- `working-style.md`: simplicity, verify before asking, deferred findings go to GitHub issues

See [[Rules-and-Conventions]].

### Upgrade Steps

1. Update your checkout to v4.2.0.
2. Run `make install` to copy the four rules to `~/.claude/rules/`.
3. Restart Claude Code.

[Back to top](#contents)

---

## v4.1.0 (October 8, 2026)

### What's New

- **React rule:** The React and TypeScript standards live in `rules/react/react.md`, a path-scoped rule for `*.ts` and `*.tsx` files. The `react software engineer` points at it.
- **Delegation threshold:** `rules/agent-delegation.md` has a "When to delegate" section. Implementation is delegated for work that touches about three or more files, needs a test-fix loop, runs under `superpowers:subagent-driven-development`, or runs in parallel. Other work stays inline.
- **Shared git policy:** The git policy lives once in `rules/agent-delegation.md`, not in each agent file.
- **Small edits inline:** The language engineers and the `devops engineer` are described as for multi-file or test-driven work.

### Upgrade Steps

1. Update your checkout to v4.1.0.
2. Run `make install` so the agents and the delegation rule stay in step.
3. Restart Claude Code.

[Back to top](#contents)

---

## v4.0.0 (October 6, 2026)

### Breaking Changes

- **Design document names and versioning:** `design-docs-writer` no longer adds `_vNN` suffixes. Files are named `NN_document_name.md`, and `version`, `date`, and `notes` live in YAML frontmatter. An update edits the document in place and bumps `version`. It never creates a successor file.
- **Design document location:** Documents go under `docs/design/` instead of `docs/architecture/`. The `api architect`, `data architect`, `agents/ABOUT-THE-AGENTS.md`, and `rules/agent-delegation.md` point at the new path.

### Upgrade Steps

1. Update your checkout to v4.0.0.
2. Run `make install`.
3. Move existing `docs/architecture/` files to `docs/design/` by hand.
4. Migrate versioned design documents by hand: rename the latest `NN_document_name_vNN.md` to `NN_document_name.md`, add the `version`, `date`, and `notes` frontmatter, and delete the older `_vNN` copies. Git history keeps them. The skill only finds files named `NN_document_name.md`.
5. Restart Claude Code.

[Back to top](#contents)

---

## v3.0.0 (October 5, 2026)

### What's New

One breaking change: the `arch-docs` skill was renamed to `design-docs-writer`.

### Breaking Change

- **Renamed skill:** `arch-docs` → `design-docs-writer`
- **What breaks:** `/arch-docs` no longer works in Claude Code
- **Invocation:** Use `/design-docs-writer` instead

### Upgrade Steps

1. Update your checkout to v3.0.0
2. Run `make install` to update installed agents, rules, and skills
3. **Delete the stale copy:** Remove `~/.claude/skills/arch-docs/` by hand (the installer never prunes)
4. Restart Claude Code
5. Use `/design-docs-writer` instead of `/arch-docs`

The skill itself is unchanged — only the name. All your existing `docs/architecture/` documents continue to work.

[Back to top](#contents)

---

## v2.1.0 (October 5, 2026)

### Major Updates

Added skills, toolchain scripts, expanded DevOps coverage, and improved
documentation.

### Added

- **`mermaid-diagrams` skill:** Write Mermaid diagrams locally (never to online renderers). Includes colors for light/dark themes and checklist for avoiding line crossings.
- **Toolchain scripts:** Optional `scripts/go_tool_chain.sh`, `scripts/python_tool_chain.sh`, `scripts/node_tool_chain.sh` install language-specific tools globally without modifying projects
- **DevOps expanded:** `devops engineer` now covers Helm charts, Terraform, minikube, and `kubectl` for local verification (never on shared clusters)
- **Docker rule clarified:** `rules/docker.md` now allows `scratch` export stage for artifacts and single-stage test runners
- **Plugin fixes:** `api architect`, `data architect`, and `technical writer` preload the correct `elements-of-style:writing-clearly-and-concisely` plugin (was incorrectly named before)
- **Delegation updated:** Python, .NET, and React projects now route to their dedicated specialists

### Changed

- Agent descriptions include "Use when..." triggers to clarify scope
- README reduced agent name references from hyphenated (e.g., `api-architect`) to spaced (e.g., `api architect`)
- `library-docs.md` now applies to refactoring and review, not only direct questions
- Stale `.mnemonic/rlm_state/` moved to `.rlm/` for the RLM skill

### Upgrade Steps

1. Run `make install` to update agents, rules, and skills
2. Restart Claude Code
3. No breaking changes; existing work continues
4. If you use RLM, the state directory moves from `.mnemonic/rlm_state/` to `.rlm/` — reinitialize with `init` or `init-corpus` if needed

[Back to top](#contents)

---

## v2.0.0 (September 30, 2026)

### Major Refactor

Agents now point at centralized rules, the installer flattens structure,
superpowers owns the full workflow, and five agents were retired.

### Breaking Changes

Work that routed to these agents **no longer works**:

- **Solutions architect** — Retired. Superpowers `brainstorming` covers the role with the user present
- **Go software architect** — Retired. Design judgment lives in `rules/go/architecture.md`; superpowers handles planning
- **Code reviewer agent** — Retired. Superpowers owns code review; standalone audits use the `code-review` skill
- **BATS test engineer** — Retired. The `shell script engineer` now owns BATS tests as part of TDD
- **Go e2e test engineer** — Retired. The `go software engineer` now owns black-box E2E tests under `tests/`

The `shell-script`, `code-review`, and `capture-requirements` skills were also retired.

If your workflows reference these agents, switch to the new flow:

1. **Brainstorm** (superpowers) for design
2. **Plan** (superpowers) for task breakdown
3. **Implement** specialists (language engineers) for code
4. **Review** (superpowers) for code review
5. **Finish** (superpowers) for integration

### Major Changes

- **Installer flattened:** Agent group subdirectories flatten into one `~/.claude/agents/` directory
- **Rules centralized:** `rules/` directory replaces global rules blocks in agent prompts. Agents now point at rule files
- **Superpowers owns the workflow:** Brainstorm, plan, review, and finish happen through superpowers skills with the main session
- **Architecture docs location:** Design specs now live under `docs/architecture/` (not `docs/superpowers/specs/`)
- **Agent tools simplified:** `tools` list reduced to bare tool names (path/command filters were never enforced)
- **Shell engineer updated:** Now owns BATS tests under test-driven-development (not after)
- **RLM skill stabilized:** Now uses a persistent local REPL instead of one-shot inference
- **Skill descriptions improved:** Third-person with "Use when..." triggers following Anthropic best practices

### Upgrade Steps

1. Update your checkout to v2.0.0
2. Run `make install` to update agents, rules, and skills
3. Delete stale copies from an earlier install (the installer never prunes):
   - `~/.claude/agents/` — Delete old agent files if present
   - `~/.claude/rules/` — The installer replaces only entries it ships; old rules stay
   - `~/.claude/skills/shell-script/` — Remove if you had the old shell-script skill
4. Restart Claude Code
5. Update your workflows to use the new superpowers flow

### What Stays the Same

- **`check-push-readiness`** skill still works (now complemented by superpowers `finishing-a-development-branch`)
- **`design-docs-writer`** (was `arch-docs`) continues to scaffold architecture docs
- **Language engineers** (Go, Python, .NET, React, Shell) are unchanged
- **`technical writer`** is unchanged
- All implementation agents still point at their rule files and carry the same standards

[Back to top](#contents)

---

## Checking Your Version

Check which version you have installed:

```bash
git describe --tags --always
```

Or read the `README.md` header:

```bash
head -10 README.md | grep Version
```

[Back to top](#contents)

## Full Changelog

For complete details (including minor changes, fixes, and examples), see the [full CHANGELOG.md](https://github.com/twistingmercury/agents-skills/blob/develop/CHANGELOG.md).

[Back to top](#contents)

---

[Home](Home) | [Getting Started](Getting-Started) | [Agents](Agents)
