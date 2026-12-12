# Set up PlanMap for an AI agent

These steps connect an AI agent to PlanMap: the PlanMap MCP server (tools to read and change
plans) and the `planmap` skill (how PlanMap works and how to use it well). They are written for
the agent to follow, with the user doing the two steps that involve the key.

- MCP server: `https://mcp.planmap.com/mcp` (Streamable HTTP)
- Authentication: the header `X-API-Key` with the user's personal PlanMap API key
- Skill: the folder `plugins/planmap/skills/planmap` of
  https://github.com/planmap-ai/planmap-plugin

**Rules for the agent:** never ask the user to paste the key into the chat, never print, echo or
log it, and never write it into a file yourself. The user stores it as the environment variable
`PLANMAP_API_KEY`; every config below only refers to that variable.

## 1. The user creates a personal key

Ask the user to open PlanMap, go to **Settings → Agents & API**
(https://planmap.com/app/settings/agents) and choose **Create key**. Suggest naming the key after
this agent. PlanMap shows the key once; it starts with `pm_`.

The key acts as the user in PlanMap. They can revoke it on the same
page at any time.

## 2. The user stores it as `PLANMAP_API_KEY`

Ask the user to do this themselves, outside the chat:

- **macOS or Linux:** add this line to their shell profile (`~/.zshrc`, `~/.bashrc` or similar)
  in a text editor, with their key in place of `pm_...`, then open a new terminal:

  ```sh
  export PLANMAP_API_KEY="pm_..."
  ```

- **Windows:** run `setx PLANMAP_API_KEY "pm_..."` in a terminal, then open a new terminal.
- **Hosts with their own secret prompt** (claude.ai, Claude Desktop, VS Code): the user types the
  key into that prompt instead; see the host's section.

Then restart the agent from a terminal that has the variable. To check that it is set without
showing it:

```sh
test -n "$PLANMAP_API_KEY" && echo "PLANMAP_API_KEY is set" || echo "PLANMAP_API_KEY is missing"
```

Desktop apps started from the Dock, Start menu or a launcher may not see variables from a shell
profile. If the server fails to connect with 401 Unauthorized, start the app from a terminal.

## 3. Add the MCP server and 4. install the skill

Find the section for the host you are running in. Most hosts read skills from
`~/.agents/skills`; this one line installs the skill there (it needs `curl` and `tar`):

```sh
mkdir -p ~/.agents/skills && curl -fsSL https://github.com/planmap-ai/planmap-plugin/archive/refs/heads/main.tar.gz | tar -xz -C ~/.agents/skills --strip-components=4 planmap-plugin-main/plugins/planmap/skills/planmap
```

The result is `~/.agents/skills/planmap/SKILL.md` plus its `references/` folder. To install into
another skills folder, change both `~/.agents/skills` paths. Run the same line again to update.

### Claude Code

The plugin brings the MCP server, the skill and five commands (`/planmap:plan-goal`,
`/planmap:review`, `/planmap:week`, `/planmap:log`, `/planmap:team`):

```sh
claude plugin marketplace add planmap-ai/planmap-plugin
claude plugin install planmap@planmap
```

Inside a session the same is `/plugin marketplace add planmap-ai/planmap-plugin`, then
`/plugin install planmap@planmap`. Restart Claude Code with `PLANMAP_API_KEY` set. The server
appears as `plugin:planmap:planmap` in `claude mcp list`.

Without the plugin, add the server and install the skill into `~/.claude/skills`:

```sh
claude mcp add --transport http --scope user planmap https://mcp.planmap.com/mcp --header 'X-API-Key: ${PLANMAP_API_KEY}'
mkdir -p ~/.claude/skills && curl -fsSL https://github.com/planmap-ai/planmap-plugin/archive/refs/heads/main.tar.gz | tar -xz -C ~/.claude/skills --strip-components=4 planmap-plugin-main/plugins/planmap/skills/planmap
```

Keep the single quotes: Claude Code stores `${PLANMAP_API_KEY}` as written and fills it in from
the environment when it connects.

### Claude Desktop and claude.ai

These apps cannot read environment variables, so the user adds PlanMap as a custom connector and
types the key into its dialog:

1. **Customize → Connectors → Add → Add custom connector.**
2. URL: `https://mcp.planmap.com/mcp`.
3. Authentication: choose **API key** and send it as `x-api-key` (or choose **No sign-in** and add
   the request header `x-api-key`), then paste the key into that field.

The connector appears in Claude Desktop, claude.ai and the mobile apps.

**Team and Enterprise plans:** an Owner adds custom connectors for the whole organization, and
everyone then uses that one credential. With a personal PlanMap key, every member would act as
that one PlanMap user. Only do this if that is intended; otherwise use PlanMap from an agent each
person runs with their own key.

Skill: upload it as a zip. Build the zip:

```sh
mkdir -p planmap-skill && curl -fsSL https://github.com/planmap-ai/planmap-plugin/archive/refs/heads/main.tar.gz | tar -xz -C planmap-skill --strip-components=4 planmap-plugin-main/plugins/planmap/skills/planmap && (cd planmap-skill && zip -r ../planmap-skill.zip planmap)
```

Then **Customize → Skills → Add → Upload skill**, choose `planmap-skill.zip`, and turn the skill
on. (On Team and Enterprise plans an Owner may need to allow user-created skills first.)

### OpenCode

```sh
opencode mcp add planmap --url https://mcp.planmap.com/mcp --header 'X-API-Key={env:PLANMAP_API_KEY}'
```

Or add it to `~/.config/opencode/opencode.json` yourself:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "planmap": {
      "type": "remote",
      "url": "https://mcp.planmap.com/mcp",
      "headers": { "X-API-Key": "{env:PLANMAP_API_KEY}" }
    }
  }
}
```

Skill: the one-line install above (`~/.agents/skills`); `~/.config/opencode/skills` works too.
Check with `opencode mcp list` (planmap: connected).

### Codex CLI

Codex sends a header from an environment variable through `env_http_headers`, which has no
command-line flag. Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.planmap]
url = "https://mcp.planmap.com/mcp"
env_http_headers = { "X-API-Key" = "PLANMAP_API_KEY" }
```

The value is the variable's **name**, not the key. (`codex mcp add planmap --url
https://mcp.planmap.com/mcp` writes the first two lines; then add the `env_http_headers` line
under them.) Check with `codex mcp get planmap`.

Skill: the one-line install above (`~/.agents/skills`).

### Hermes Agent

`hermes mcp add` cannot write an `X-API-Key` header, so add the server to `config.yaml` in the
Hermes home (`~/.hermes/config.yaml`, or `$HERMES_HOME/config.yaml` for a profile):

```yaml
mcp_servers:
  planmap:
    url: "https://mcp.planmap.com/mcp"
    headers:
      X-API-Key: "${PLANMAP_API_KEY}"
```

Hermes also reads variables from `~/.hermes/.env`, so the user can put `PLANMAP_API_KEY=pm_...`
there instead of a shell profile. Check with `hermes mcp test planmap`.

Skill: install it into the Hermes skills folder:

```sh
mkdir -p "${HERMES_HOME:-$HOME/.hermes}/skills" && curl -fsSL https://github.com/planmap-ai/planmap-plugin/archive/refs/heads/main.tar.gz | tar -xz -C "${HERMES_HOME:-$HOME/.hermes}/skills" --strip-components=4 planmap-plugin-main/plugins/planmap/skills/planmap
```

Check with `hermes skills list`.

### OpenClaw

```sh
openclaw mcp set planmap '{"url":"https://mcp.planmap.com/mcp","transport":"streamable-http","headers":{"X-API-Key":"${PLANMAP_API_KEY}"}}'
```

Keep the single quotes and `"transport":"streamable-http"` (without it OpenClaw uses SSE).
OpenClaw also reads variables from `~/.openclaw/.env`.

Skill: the one-line install above (`~/.agents/skills`); `~/.openclaw/skills` works too.

### Grok CLI

```sh
grok mcp add --transport http planmap https://mcp.planmap.com/mcp --header 'X-API-Key: ${PLANMAP_API_KEY}'
```

Check with `grok mcp doctor` (planmap: tools discovered). Skill: the one-line install above
(`~/.agents/skills`); `~/.grok/skills` works too.

Grok can also install the Claude Code plugin above, which brings the server, the skill and the
commands: `grok plugin marketplace add planmap-ai/planmap-plugin`, then
`grok plugin install planmap --trust`.

### xAI API (remote MCP tool)

Pass PlanMap as a remote MCP tool in a Responses API request. Your code reads the key from the
environment and puts it in `headers`:

```python
import os, requests

response = requests.post(
    "https://api.x.ai/v1/responses",
    headers={"Authorization": f"Bearer {os.environ['XAI_API_KEY']}"},
    json={
        "model": "<an xAI model that supports remote MCP>",
        "input": "List my PlanMap plans",
        "tools": [{
            "type": "mcp",
            "server_url": "https://mcp.planmap.com/mcp",
            "server_label": "planmap",
            "headers": {"X-API-Key": os.environ["PLANMAP_API_KEY"]},
        }],
    },
)
print(response.json())
```

xAI's servers call PlanMap, so the key is sent to xAI with each request. There is no skill
folder for the API; put the parts of `SKILL.md` you need into your instructions.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "planmap": {
      "url": "https://mcp.planmap.com/mcp",
      "headers": { "X-API-Key": "${env:PLANMAP_API_KEY}" }
    }
  }
}
```

Cursor must be started where `PLANMAP_API_KEY` is set. Skill: the one-line install above
(`~/.agents/skills`); `~/.cursor/skills` works too.

### VS Code with GitHub Copilot

VS Code can ask for the key in a password prompt and store it securely. Add `.vscode/mcp.json`
to the workspace:

```json
{
  "inputs": [
    { "type": "promptString", "id": "planmap-api-key", "description": "PlanMap API key", "password": true }
  ],
  "servers": {
    "planmap": {
      "type": "http",
      "url": "https://mcp.planmap.com/mcp",
      "headers": { "X-API-Key": "${input:planmap-api-key}" }
    }
  }
}
```

VS Code asks the user for the key the first time the server starts. Skill: the one-line install
above (`~/.agents/skills`); `~/.copilot/skills` works too.

### Any other MCP host

Add a remote (Streamable HTTP) server named `planmap` with the URL
`https://mcp.planmap.com/mcp` and the header `X-API-Key` taken from `PLANMAP_API_KEY`, using
that host's way of referring to an environment variable. Install the skill folder wherever the
host reads Agent Skills (a folder `planmap` containing `SKILL.md`).

### Your agent name (optional)

PlanMap can assign a goal's tasks to the user or to you, shown as `@Ben` / `@Claude`. Ask the user
what to call you in PlanMap (suggest your own name), then add it to the server config as a second
header next to `X-API-Key`: `X-Agent-Name: <name>` (1–40 characters). Hosts that can't send custom
headers can put it on the URL instead: `https://mcp.planmap.com/mcp?agent=<name>`. Examples:

- Claude Code: add `--header 'X-Agent-Name: Claude'` to the `claude mcp add` command.
- Claude Desktop / claude.ai: connector URL `https://mcp.planmap.com/mcp?agent=Claude`.
- OpenCode, Cursor, VS Code, OpenClaw, xAI API: add `"X-Agent-Name": "<name>"` to `headers`.
- Codex CLI: `http_headers = { "X-Agent-Name" = "Codex" }` next to `env_http_headers`.
- Hermes Agent: `X-Agent-Name: "Hermes"` under `headers:`.
- Grok CLI: add `--header 'X-Agent-Name: Grok'`.

The name is never a secret. Without it, everything works except assigning tasks to yourself.

## 5. Verify

Restart the agent, then:

1. List the tools of the `planmap` server. There should be about a hundred (names such as
   `plan_list`, `progress_get`, `universe_get`).
2. Ask PlanMap for the user's plans (look for `universe_get` or `plan_list`) and show their
   titles. A new account may have none yet; an empty list is a working setup.
3. If you set an agent name, call `agent_name_get`; it returns the name PlanMap received.

If the server **fails to connect** (401 Unauthorized; some hosts say "auth required", offer
to sign in, or report an OAuth or client registration error) or lists no tools, the key is missing, mistyped or revoked. PlanMap has no
sign-in flow for agents: the key is the only way in. Ask the user to check `PLANMAP_API_KEY`
(step 2) and restart the agent. Never ask them to paste the key into the chat.

To test the key outside any agent, this prints the number of tools the server offers with it
(0 means the key is not working):

```sh
J=$(mktemp); H='Accept: application/json, text/event-stream'; URL=https://mcp.planmap.com/mcp
SID=$(curl -s -c "$J" -b "$J" -D - -o /dev/null "$URL" -H "$H" -H 'Content-Type: application/json' -H "X-API-Key: $PLANMAP_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}' \
  | awk 'tolower($1)=="mcp-session-id:" {print $2}' | tr -d '\r')
curl -s -c "$J" -b "$J" "$URL" -H "$H" -H 'Content-Type: application/json' -H "X-API-Key: $PLANMAP_API_KEY" -H "Mcp-Session-Id: $SID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | grep -o '"inputSchema"' | wc -l; rm -f "$J"
```

## Organization keys (optional)

To work on an organization's plans, an organization Admin or Creator creates an **organization
key** in the organization's admin settings (Organization API keys). It starts with `pmo_` and is
sent in the header `X-Organization-API-Key` instead of `X-API-Key`. Add it as a second server,
for example named `planmap-org`, exactly as above but with that header and its own variable
(for example `PLANMAP_ORG_API_KEY`). An organization key lists, reads and edits the
organization's plans (settings, goals, route); it cannot create or delete plans, or use
progress, comments, sharing, Trash, archive or search.

## More

- Guide for agents: https://planmap.com/docs/agents
- MCP server and tool reference: https://planmap.com/docs/mcp
- Source of the plugin and skill: https://github.com/planmap-ai/planmap-plugin
