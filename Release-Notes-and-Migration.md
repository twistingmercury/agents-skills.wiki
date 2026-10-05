# Release Notes and Migration

## Contents

- [v3.0.0 (October 5, 2026)](#v300-october-5-2026)
  - [What's New](#whats-new)
  - [Breaking Change](#breaking-change)
  - [Upgrade Steps](#upgrade-steps)
- [v2.1.0 (October 5, 2026)](#v210-october-5-2026)
  - [Major Updates](#major-updates)
  - [Added](#added)
  - [Changed](#changed)
  - [Upgrade Steps](#upgrade-steps-1)
- [v2.0.0 (September 30, 2026)](#v200-september-30-2026)
  - [Major Refactor](#major-refactor)
  - [Breaking Changes](#breaking-changes)
  - [Major Changes](#major-changes)
  - [Upgrade Steps](#upgrade-steps-2)
  - [What Stays the Same](#what-stays-the-same)
- [Checking Your Version](#checking-your-version)
- [Full Changelog](#full-changelog)

Track releases and upgrade paths for the agent ecosystem.

**Current version:** v3.0.0 (October 5, 2026)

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
superpowers owns the full workflow, and four agents were retired.

### Breaking Changes

Work that routed to these agents **no longer works**:

- **Solutions architect** — Retired. Superpowers `brainstorming` covers the role with the user present
- **Go software architect** — Retired. Design judgment lives in `rules/go/architecture.md`; superpowers handles planning
- **Code reviewer agent** — Retired. Superpowers owns code review; standalone audits use the `code-review` skill
- **BATS test engineer** — Retired. The `shell script engineer` now owns BATS tests as part of TDD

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
