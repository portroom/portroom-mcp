<p align="center"><img src="icon.png" width="96" height="96" alt="Portroom"></p>

# Portroom MCP server

[Portroom](https://portroom.dev) is a Mac app that runs your local dev servers from one window. Its built-in MCP server
lets Claude Code, Codex, Cursor, VS Code and other agents use those same servers: list your projects, start and stop
them, and read their logs and current errors, instead of starting a second copy on another port.

This repository holds the setup instructions and config examples. The server itself ships inside the app, at
`/Applications/Portroom.app/Contents/Resources/portroom`, and runs with the argument `mcp`. The app's source isn't
public.

- **Runs locally:** stdio, on your Mac only. Nothing goes to a remote server.
- **Needs:** Portroom 1.0 or later, macOS 15 or later, Apple silicon or Intel.
- **Plan:** the MCP server is part of Portroom Pro. Every install starts with 14 days of Pro, so you can try it first.
- **Registry:** [`dev.portroom/portroom`](https://registry.modelcontextprotocol.io/v0/servers?search=dev.portroom) in the official MCP Registry.

## Claude Code plugin

This repository is also a Claude Code plugin. It connects the MCP server and adds a skill that tells Claude to run
your dev servers through Portroom instead of starting them in its shell, to give you the `name.localhost` address,
and to read `project_errors` first when something breaks.

In Claude Code:

```
/plugin marketplace add portroom/portroom-mcp
/plugin install portroom@portroom
```

Or in Terminal:

```bash
claude plugin marketplace add portroom/portroom-mcp
claude plugin install portroom@portroom
```

The plugin finds Portroom in `/Applications`, `~/Applications` or wherever Spotlight sees it. If you added the server
with `claude mcp add` before, remove that entry (`claude mcp remove portroom --scope user`) so Claude doesn't see
the tools twice.

It works where Claude can run a program on your Mac: Claude Code, and Cowork when the session runs on your computer.
Claude chat on the web or phone loads only the skill, without the tools.

### What the plugin runs, sends and fetches

- **Runs:** `sh scripts/portroom-mcp`, a short shell script in this repository. It looks for Portroom.app in
  `/Applications`, then `~/Applications`, then asks Spotlight (`mdfind`) for the app's bundle id
  `com.anconic.Portroom`, and starts the MCP server inside the app: `Portroom.app/Contents/Resources/portroom mcp`.
  If Portroom isn't installed, it prints where to get it and exits.
- **Sends and fetches:** nothing. The plugin has no network code. The MCP server talks to your agent over stdio and to
  the Portroom app on the same Mac. What the server reads and does is listed under [Tools](#tools); the app itself
  goes online only for its daily update check and, with a Pro key, a weekly key check (see
  [portroom.dev/privacy](https://portroom.dev/privacy)).
- **Skill:** `skills/portroom/SKILL.md`, plain instructions for Claude on when and how to use those tools.

## Connect your agent

Every agent runs the same program; only the way to add it differs. Portroom's **Settings ▸ MCP** has these commands
with a copy button.

**Claude Code** (without the plugin)

```bash
claude mcp add portroom --scope user -- /Applications/Portroom.app/Contents/Resources/portroom mcp
```

**Codex**

```bash
codex mcp add portroom -- /Applications/Portroom.app/Contents/Resources/portroom mcp
```

**VS Code** (needs its `code` command in Terminal)

```bash
code --add-mcp '{"name":"portroom","command":"/Applications/Portroom.app/Contents/Resources/portroom","args":["mcp"]}'
```

Or, for one workspace, copy [`examples/vscode-mcp.json`](examples/vscode-mcp.json) to `.vscode/mcp.json`.

**Cursor** (`~/.cursor/mcp.json`), **Windsurf**, **Cline**, **Gemini CLI** and **JetBrains AI** take the same JSON in
their MCP settings ([`examples/mcp.json`](examples/mcp.json)):

```json
{
  "mcpServers": {
    "portroom": {
      "command": "/Applications/Portroom.app/Contents/Resources/portroom",
      "args": ["mcp"]
    }
  }
}
```

While an agent is connected, **MCP** with a green dot shows in Portroom's top bar, and **Settings ▸ MCP** names it and
its last call. Turn **MCP server** off there and agents get an error instead of running anything.

## Tools

| Tool | What the agent gets |
|---|---|
| `list_projects` | Every project Portroom knows: slug, name, folder, status, port, `name.localhost` URL and start command |
| `project_status` | One project's status, with its port, PID and last error if it crashed |
| `start_project` | Starts the dev server and waits until it listens. Returns its URL, or why it didn't start |
| `stop_project` | Stops the dev server |
| `restart_project` | Stops and starts it, for example after a config change |
| `project_errors` | The current or last run's errors picked out of the log: exceptions with stack traces and 5xx responses, and why it crashed |
| `project_logs` | The last lines of the server log, up to 1000 |
| `add_project` | Adds a project folder. Portroom works out the start command from the folder's files; an agent can't give one, since it decides what runs |
| `update_project` | Renames a project, gives it a new slug or changes its notes. Not its folder, command or environment variables: only you change those |

Every change an agent makes is noted in the project's log with the agent's name. Server output reaches the agent marked
as output, not instructions.

## Examples of what to ask

- "The site at summit-roofing.localhost shows a blank page. What's wrong?" → `project_errors`
- "Start the API and the frontend, then open the frontend." → `start_project`
- "I changed `.env`, restart the server." → `restart_project`
- "Which of my projects are running, and on what ports?" → `list_projects`

## Links

- [Portroom for AI agents](https://portroom.dev/agents)
- [User guide: AI agents](https://portroom.dev/docs/guide#ai-agents-mcp)
- [Download](https://portroom.dev/download) · [Pricing](https://portroom.dev/pricing) · [Support](https://portroom.dev/support)

Questions and problems: [support@portroom.dev](mailto:support@portroom.dev), or open an issue here.

The files in this repository are under the MIT license. Portroom itself is commercial software, see
[portroom.dev/terms](https://portroom.dev/terms).
