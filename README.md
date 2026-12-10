# PlanMap for AI agents

This repository gives AI agents [PlanMap](https://planmap.com): the PlanMap MCP server, which lets
an agent read and change your plans, goals and progress, and the `planmap` skill, which teaches
the agent how PlanMap works and how to use it well (turn a goal into a plan, review progress,
plan a week, log finished work, organise a team project). For Claude Code it is a plugin that
also adds five slash commands.

## Quick start

Create a personal API key in PlanMap (**Settings → Agents & API → Create key**) and store it in
the environment variable `PLANMAP_API_KEY` yourself. Then tell your agent:

> Set up PlanMap for me: follow https://planmap.com/agents/setup.md

The agent follows [SETUP.md](SETUP.md) for the host it runs in.

## Install by host

| Host | MCP server | Skill |
|---|---|---|
| Claude Code | `claude plugin marketplace add SapienceSoftware/planmap-plugin` then `claude plugin install planmap@planmap` | included in the plugin |
| Claude Desktop, claude.ai | Customize → Connectors → Add custom connector, URL `https://mcp.planmap.com/mcp`, header `x-api-key` | upload a zip of the skill folder ([how](SETUP.md#claude-desktop-and-claudeai)) |
| OpenCode | `opencode mcp add planmap --url https://mcp.planmap.com/mcp --header 'X-API-Key={env:PLANMAP_API_KEY}'` | `~/.agents/skills` |
| Codex CLI | `[mcp_servers.planmap]` with `env_http_headers` in `~/.codex/config.toml` ([how](SETUP.md#codex-cli)) | `~/.agents/skills` |
| Hermes Agent | `mcp_servers.planmap` with `headers` in `config.yaml` ([how](SETUP.md#hermes-agent)) | `~/.hermes/skills` |
| OpenClaw | `openclaw mcp set planmap '{...}'` ([how](SETUP.md#openclaw)) | `~/.agents/skills` |
| Grok CLI | `grok mcp add --transport http planmap https://mcp.planmap.com/mcp --header 'X-API-Key: ${PLANMAP_API_KEY}'` | `~/.agents/skills` |
| Cursor | `~/.cursor/mcp.json` ([how](SETUP.md#cursor)) | `~/.agents/skills` |
| VS Code + Copilot | `.vscode/mcp.json` with a password input ([how](SETUP.md#vs-code-with-github-copilot)) | `~/.agents/skills` |

Skill install for `~/.agents/skills` (change the path for another skills folder):

```sh
mkdir -p ~/.agents/skills && curl -fsSL https://github.com/SapienceSoftware/planmap-plugin/archive/refs/heads/main.tar.gz | tar -xz -C ~/.agents/skills --strip-components=4 planmap-plugin-main/plugins/planmap/skills/planmap
```

## What is in here

```
.claude-plugin/marketplace.json     Claude Code marketplace "planmap"
plugins/planmap/
  .claude-plugin/plugin.json        Claude Code plugin "planmap"
  .mcp.json                         the PlanMap MCP server (X-API-Key from PLANMAP_API_KEY)
  skills/planmap/                   the portable skill: SKILL.md and references/
  commands/                         /planmap:plan-goal, review, week, log, team
SETUP.md                            setup steps for every host (also at planmap.com/agents/setup.md)
```

The plugin's server URL can be pointed elsewhere with `PLANMAP_MCP_URL` (default
`https://mcp.planmap.com/mcp`).

## Security

The API key acts as you in PlanMap. Keep it in `PLANMAP_API_KEY` (or
your host's secret prompt), never in a file you share or commit, and never paste it into a chat.
The skill tells agents never to ask for it or print it. Revoke a key at any time in **Settings →
Agents & API**.

## Docs

- Agents guide: https://planmap.com/docs/agents
- MCP server and tools: https://planmap.com/docs/mcp
- Privacy: https://planmap.com/privacy

## Licence

MIT, see [LICENSE](LICENSE).
