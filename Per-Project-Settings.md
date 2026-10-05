# Per-Project Settings

## Contents

- [What Your Project Likely Needs](#what-your-project-likely-needs)
- [Example: Python Project](#example-python-project)
  - [What Each Section Does](#what-each-section-does)
- [Automated Setup: Disable Unused Agents and Skills](#automated-setup-disable-unused-agents-and-skills)
- [Re-enable Something Later](#re-enable-something-later)
- [Where the File Lives](#where-the-file-lives)
- [Scope and Precedence](#scope-and-precedence)

When you install the agent ecosystem, all agents and skills load into every session by default. That can burn context on features your project doesn't need.

You can turn off unused agents and skills for your project using `.claude/settings.local.json` — a per-project, gitignored settings file that only you see. This keeps your session lean and helps Claude route requests to the right specialist.

## What Your Project Likely Needs

This is guidance, not a rule. A Python service might keep the Python engineer and devops engineer, but turn off the Go, .NET, and React engineers.

| Project Type | Keep These Agents | Also Consider |
|---|---|---|
| Python service/app | python software engineer | devops engineer, technical writer |
| Go service/app | go software engineer | devops engineer, api architect |
| Shell scripts/tooling | shell script engineer | devops engineer |
| .NET service/app | dotnet software engineer | devops engineer, api architect |
| React frontend | react software engineer | technical writer |

[Back to top](#contents)

## Example: Python Project

Create or edit `.claude/settings.local.json` at the root of your project. Here's what a Python project might look like:

```json
{
  "permissions": {
    "deny": [
      "Agent(dotnet software engineer)",
      "Agent(go software engineer)",
      "Agent(react software engineer)",
      "Agent(api architect)",
      "Agent(rlm subcall agent)"
    ]
  },
  "skillOverrides": {
    "python-uv-starter": "off",
    "rlm": "off"
  },
  "enabledPlugins": {
    "gopls-lsp@claude-plugins-official": false
  }
}
```

### What Each Section Does

**`permissions.deny`** — Claude won't invoke these agents. A Python project doesn't need the Go, .NET, React engineers (those are for other languages), the API architect (if not designing APIs), or the RLM subcall agent (if not using RLM).

**`skillOverrides`** — Controls skill visibility and loading:
- `"python-uv-starter"`: Turn off once you've scaffolded your project (it's only for new projects).
- `"rlm"`: Turn off unless you're building with RLM loops.

**`enabledPlugins`** — Disable plugins you don't need. The `gopls-lsp` plugin is required for Go work (see the README), so non-Go projects can set it to `false` locally.

[Back to top](#contents)

## Automated Setup: Disable Unused Agents and Skills

Rather than manually editing `.claude/settings.local.json`, you can have Claude suggest which agents and skills to turn off based on your project. Copy the prompt below and paste it directly into Claude Code inside your own project — the prompt is a starting point and you should review the proposed list before confirming.

```text
Inspect this project to identify its primary languages and tooling (look at go.mod, pyproject.toml, package.json, *.csproj, Dockerfile, shell scripts, migrations, and any config files that indicate what this project uses). 

List all agents and skills from the catalog that are currently installed in ~/.claude/: 

Agents: shell script engineer, devops engineer, react software engineer, api architect, go software engineer, data architect, data engineer, technical writer, rlm subcall agent, dotnet software engineer, python software engineer

Skills: check-push-readiness, design-docs-writer, docker-first-ci, mermaid-diagrams, prime, python-uv-starter, readme-writer, rlm

Based on what you found about the project, propose which agents and skills should be turned off. For each one, briefly state why (e.g., "go software engineer: project is Python-only"). Give me the full proposed list and STOP — wait for me to confirm or adjust it before writing anything.

Once you have my confirmation or adjustments, write to `.claude/settings.local.json` at the project root:
- Create the file and `.claude/` directory if they don't exist. Do not edit `.claude/settings.json`, `~/.claude`, or any other file.
- If the file already exists, read it first and preserve every existing key and value; only add the new entries I confirmed, and do not duplicate entries already there.
- For each agent to turn off, add "Agent(<name>)" (exact name with spaces, as listed above) to permissions.deny.
- For each skill to turn off, add "<skill-name>": "off" to skillOverrides.
- Touch only the agents and skills I confirmed. Leave plugins, personal skills, other plugins' skills, and every other setting alone.
- Show the resulting JSON (or diff if the file already existed) and remind me that removing a line re-enables it.
```

Review Claude's proposal carefully before confirming so it matches your project's actual needs.

[Back to top](#contents)

## Re-enable Something Later

Just remove the line from your settings file. You're editing a text file, not uninstalling anything.

[Back to top](#contents)

## Where the File Lives

- **Location**: `.claude/settings.local.json` at your project root
- **Gitignored**: Yes — this is personal to your local environment
- **Shared settings**: If you want team-wide settings, use `.claude/settings.json` instead (committed, so the whole team sees it)

[Back to top](#contents)

## Scope and Precedence

Settings at `.claude/settings.local.json` override any shared `.claude/settings.json` in the same project. Both are scoped to your project; they don't affect other projects on your machine. For global settings that apply everywhere, you'd edit `~/.claude/settings.json` (your user-level settings).

[Back to top](#contents)
