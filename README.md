# plori Claude Code plugin

Use [Plori](https://plori.ai) in Claude Code to search public X and Reddit posts.
Generate speech and images.
Render HTML scenes as MP4 videos.
Check your prepaid balance.

The plugin connects Claude Code to 8 tools at `https://api.plori.ai/mcp` through `.mcp.json`.
Sign in with OAuth 2.1 or use a Plori API key.
The [bundled skill](skills/plori/SKILL.md) explains how to connect and use the tools.
It matches the [skill served by Plori](https://plori.ai/.well-known/agent-skills/plori/SKILL.md).

The [background monitor](#background-runs) uses the Plori CLI to report runs that finish or pause for input.

## Install

In a Claude Code conversation, add this marketplace and install the plugin:

```text
/plugin marketplace add plori-ai/claude-plugin
/plugin install plori@plori
/reload-plugins
```

The reload command applies the plugin in the current session. Then ask Claude to
connect Plori. It follows the bundled skill and shows a short pairing code when the
client supports it. Open the verification page on your computer or phone, sign in,
and approve the connection.
To verify the connection for free, ask Claude to show your Plori balance with `get_credits`.
Plori charges your prepaid balance at cost for speech and image generation.

For installation from a shell, run:

```sh
claude plugin marketplace add plori-ai/claude-plugin && claude plugin install plori@plori --scope user
```

Then type `/reload-plugins` in the Claude Code conversation.

## Connect without installing a plugin

Paste this into your Claude Code conversation:

> Read https://plori.ai/.well-known/agent-skills/plori/SKILL.md and install/connect Plori over MCP.

Claude reads the setup instructions and configures MCP if needed. If the new server
has not loaded, type `/reload-plugins` when Claude asks, then continue in the same
conversation. With pairing, open the short address Claude shows, enter the code,
sign in, and approve. You can use a phone while Claude Code runs on a remote machine.
No installed skill or plugin is required.

Other MCP clients keep their ordinary OAuth or API-key authentication. See the
[connection guide](https://plori.ai/mcp) for per-client setup.

## Background runs

The `plori-runs` monitor uses the Plori CLI to watch Workspace runs.
It runs `plori watch --events terminal,input`.
Claude Code receives one JSON line for each run that ends or pauses for input.

```json
{"event":"run.completed","status":"completed","run_id":"…","agent_name":"mate","url":"https://plori.ai/agent/…"}
{"event":"run.awaiting_input","status":"awaiting_input","run_id":"…","pending_inputs":[{"tool_call_id":"…","kind":"approval","prompt":"…"}]}
```

Read the result of a finished run with `plori result <agent> <run-id>`.
For a run waiting for input, review the request in the Plori web app.

The monitor needs the plori CLI, version 0.4.0 or later:

```sh
curl -fsSL https://plori.ai/install.sh | sh
plori login
```

Without the CLI on `PATH`, or without stored credentials, the monitor writes one line
to stderr and exits; nothing else about the plugin changes. Monitors run only in
interactive Claude Code CLI sessions, and they run unsandboxed at the same trust level
as hooks.

## MCP timeout settings

`.mcp.json` sets a 30-minute timeout (`1800000` milliseconds) for Plori tool calls.
This field needs Claude Code 2.1.203 or later.

Claude Code moves an MCP call that is still running after two minutes into a
background task, so a long call stops blocking the conversation. To move calls sooner,
set `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "20000"
  }
}
```

The plugin cannot set that for you: a plugin's `settings.json` supports only the
`agent` and `subagentStatusLine` keys. Automatic backgrounding needs Claude Code
2.1.212 or later.

## What is inside

```
.claude-plugin/marketplace.json     # this marketplace, lists the plori plugin
plugins/plori/
  .claude-plugin/plugin.json        # the plugin manifest
  .mcp.json                         # remote MCP server (api.plori.ai/mcp), 30-minute tool timeout
  skills/plori/SKILL.md             # the plori skill
  monitors/monitors.json            # the plori-runs background monitor
  scripts/plori-watch.sh            # what that monitor runs
```

The plugin installs no third-party software. It points Claude Code at the hosted plori
MCP server, adds the skill text, and runs one shell script that calls the plori CLI you
installed yourself. That script starts nothing when the CLI is missing.

## Links

- Site: https://plori.ai
- MCP connect guide: https://plori.ai/mcp
- Agent guide: https://plori.ai/agents.md
- CLI on npm: https://www.npmjs.com/package/@plori/cli
- Questions: dev@plori.ai

## License

MIT
