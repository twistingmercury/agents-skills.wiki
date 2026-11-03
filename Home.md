# Claude Code Agent Ecosystem

Welcome to the agent ecosystem — a catalog of specialized Claude Code
agents and reusable skills for AI-assisted software development.

**Current Version**: v4.4.0 | **Maturity**: Basic (production-ready,
actively evolving)

## What This Is

A reference implementation of an AI-assisted development workflow, not a
framework. It ships:

- **11 specialist agents** covering implementation, architecture,
  operations, and documentation
- **9 portable skills** for common tasks: scaffolding, documentation,
  issues, CI/CD
- **Coding rules** for code shape, clean architecture, library
  documentation, and working style
- **Integration with superpowers** for brainstorming, planning, code
  review, and integration

Adapt agents and rules to fit your project's needs.

## Quick Navigation

- **[[Getting-Started]]** — Install, prerequisites, how to request roles
- **[[Agents]]** — All 11 specialists: what they do, when to use them,
  their preloaded skills and tools
- **[[Skills]]** — The 9 portable skills and when to invoke them
- **[[Per-Project-Settings]]** — Customize agents and skills for your project
- **[[Rules-and-Conventions]]** — Always-on and language-specific rules
- **[[Release-Notes-and-Migration]]** — Releases v2.0.0 through v4.4.0,
  with upgrade paths

## The Flow

The main session (you, plus superpowers) handles design, planning, review,
and integration. You hand implementation to a specialist:

1. **Brainstorm** (superpowers) — Work out intent, requirements, and design
2. **Plan** (superpowers) — Turn the spec into small tasks
3. **Implement** — One specialist per task (Go engineer, data engineer, shell engineer, etc.)
4. **Review** (superpowers) — Check the work
5. **Finish** (superpowers) — Merge, PR, or keep open

## What's in the Repository

See [README.md](https://github.com/twistingmercury/agents-skills/blob/develop/README.md) for:

- **Prerequisites**: plugins, MCP servers, local tools
- **Installation**: `make install`, toolchain scripts
- **Versioning**: Semantic Versioning; check your version with
  `git describe --tags --always`

## About This Catalog

This is an **evolving reference**. Agents point at rule files in
`~/.claude/rules/`, and rules load automatically when you read, write, or
edit a matching file type (`.go`, `.py`, `.sh`, `Dockerfile`, etc.).

The installer copies agents, rules, and skills into `~/.claude/`, never
modifies `~/.claude/CLAUDE.md`, and cannot prune stale copies — you delete
those by hand.

---

[Full repository](https://github.com/twistingmercury/agents-skills) | [Changelog](https://github.com/twistingmercury/agents-skills/blob/develop/CHANGELOG.md)
