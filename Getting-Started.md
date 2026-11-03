# Getting Started

## Contents

- [Windows users: use WSL2](#windows-users-use-wsl2)
- [Prerequisites](#prerequisites)
  - [Claude Code plugins and skills](#claude-code-plugins-and-skills)
  - [MCP server: Context7](#mcp-server-context7)
  - [Local tools](#local-tools)
- [Installation](#installation)
- [After Installation: Restart Claude Code](#after-installation-restart-claude-code)
- [Using Agents](#using-agents)
  - [Request a specialist by name](#request-a-specialist-by-name)
  - [The superpowers flow](#the-superpowers-flow)
- [What Happens If a Skill Is Missing](#what-happens-if-a-skill-is-missing)
- [Learn More](#learn-more)

## Windows users: use WSL2

This repository uses bash scripts and GNU make. The installation
instructions assume macOS or Linux. Windows users should run Claude Code
inside WSL2 and clone the repository there (under your home directory,
not `/mnt/c/`). Follow the Linux instructions below.

To set up WSL2, run this command in PowerShell as Administrator:

```powershell
wsl --install
```

This enables WSL2 and installs Ubuntu. Restart your machine if prompted.
See [WSL installation](https://learn.microsoft.com/en-us/windows/wsl/install)
for more details.

[Back to top](#contents)

## Prerequisites

Before installing, make sure you have:

### Claude Code plugins and skills

| Plugin/Skill | Status | For |
| --- | --- | --- |
| `superpowers` | **Required** | Design, planning, review, and integration flow |
| `gopls-lsp` | **Required** | Go code intelligence and refactoring |
| `pyright-lsp` | **Required** | Python type checking and code intelligence |
| `python-debugpy` | **Required** | Interactive Python debugging |
| `elements-of-style` | Optional | Better writing (helps api architect, data architect, technical writer) |
| `frontend-design` | Optional | React-specific design help |

Install plugins inside Claude Code:

```text
/plugin install superpowers@claude-plugins-official
/plugin install gopls-lsp@claude-plugins-official
/plugin install pyright-lsp@claude-plugins-official
/plugin marketplace add obra/superpowers-marketplace
/plugin install elements-of-style@superpowers-marketplace
/plugin install frontend-design@claude-plugins-official
```

For `python-debugpy`: copy the folder from `marco9442/openclaw-skills` into `~/.claude/skills/`, or use `npx skillfish add marco9442/openclaw-skills` (but that installs many unrelated skills — keep only `python-debugpy`).

### MCP server: Context7

Agents fetch current library documentation from Context7 instead of relying on training data. Install per the Context7 Claude Code guide:

```bash
npx ctx7 setup --claude
```

Or manually: `claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY`

### Local tools

See [README prerequisites](https://github.com/twistingmercury/agents-skills/blob/develop/README.md#prerequisites) for complete install instructions by OS.

Quick list:

- `bash`, `git`, `make`, Python 3.11+, `bats`
- `shellcheck`, `markdownlint` (for linting)
- `docker` (with Compose and buildx)
- `gh` (GitHub CLI, used by `issue-writer` and `scaffold-project`)
- Language toolchains as needed (Go, Python, Node.js, .NET)

[Back to top](#contents)

## Installation

Clone or update your checkout, then run the installer from the repository root:

```bash
make install
```

The installer runs three phases:

1. Installs agent definitions to `~/.claude/agents/`
2. Installs rules to `~/.claude/rules/`
3. Installs skills to `~/.claude/skills/`

Files are copied, not symlinked, so installed content survives moving or deleting the repo.

**Important:** The installer never prunes. If you rename or remove an agent or skill, you must delete the stale copy from `~/.claude/` by hand. Some releases rename or remove items, and the stale copies must be deleted by hand. For example, `~/.claude/skills/python-uv-starter/` was removed in v4.3.0. See [[Release-Notes-and-Migration]] for each release's upgrade steps.

[Back to top](#contents)

## After Installation: Restart Claude Code

Reload Claude Code to pick up the new agents and skills.

[Back to top](#contents)

## Using Agents

### Request a specialist by name

Tell Claude Code what you want and name the specialist:

> "Use the go software engineer to add error handling to the database package."

Or let Claude route automatically:

> "Add error handling to the database package."

Claude recognizes the task and picks the matching specialist. For a task with a known owner that skips the full workflow (like "update the README for the new flag"), you can ask the `technical writer` directly.

### The superpowers flow

For work that changes behavior or adds a feature, start at the top:

> "I want a user management REST API in Go"

1. **Brainstorm** (you + superpowers) — Settle scope, auth, data shape
2. **Plan** (superpowers) — Break into tasks
3. **Implement** — superpowers hands each task to a specialist (go engineer, data engineer, devops engineer, etc.)
4. **Review** (superpowers) — Check the work
5. **Finish** (superpowers) — Merge, PR, or keep open

[Back to top](#contents)

## What Happens If a Skill Is Missing

Claude Code skips missing optional skills with only a debug-log warning, so agents degrade but do not break. Required skills are few: `superpowers`, `gopls-lsp`, `pyright-lsp`, and `python-debugpy`.

[Back to top](#contents)

## Learn More

- **[[Per-Project-Settings]]** — Turn off unused agents and skills for your project
- **[[Agents]]** — Meet each specialist
- **[[Skills]]** — Portable tools you can invoke explicitly
- **[[Rules-and-Conventions]]** — How coding standards work
- **[[Release-Notes-and-Migration]]** — What changed in each release and the upgrade steps
- **[Full README](https://github.com/twistingmercury/agents-skills/blob/develop/README.md)** — Toolchain installation tables, versioning, testing

[Back to top](#contents)
