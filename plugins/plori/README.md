# plori

Use [Plori](https://plori.ai) in Claude Code to search public X and Reddit posts.
Generate speech and images.
Render HTML scenes as MP4 videos.
Check your prepaid balance.

The plugin connects Claude Code to 8 tools at `https://api.plori.ai/mcp` through `.mcp.json`.
Sign in with OAuth 2.1 or use a Plori API key.
The [bundled skill](skills/plori/SKILL.md) explains how to connect and use the tools.
It matches the [skill served by Plori](https://plori.ai/.well-known/agent-skills/plori/SKILL.md).

The background monitor runs `scripts/plori-watch.sh` to report Workspace runs that finish or pause for input.
It uses the Plori CLI if you have it installed.
The plugin installs no third-party software.
Plori charges your prepaid balance at cost for speech and image generation.

Install, connection, and timeout details: see the
[repository README](https://github.com/plori-ai/claude-plugin#readme) and the
[connection guide](https://plori.ai/mcp). Questions: dev@plori.ai.

## License

MIT
