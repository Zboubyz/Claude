# Claude + MCP for solo game development

How I use Claude as an agent to help build a commercial indie game in Unity: it
writes the code, drives Blender and the Unity Editor, generates 3D assets, and
keeps the project notes up to date. I approve the choices that matter.

The game itself is in a private repository. This repository documents the
**method** only: no game source code, no assets, no credentials.

## The setup

| Tool | Role |
|------|------|
| [Claude Code](https://claude.com/claude-code) | The agent: plans, writes C#, runs commands, commits |
| Unity 6 + Unity CLI | Runs editor scripts, reads the console, builds |
| Blender (MCP server) | Imports, checks and fixes 3D models |
| Meshy (MCP server) | Image-to-3D generation |
| Graphify | Code graph: "who depends on this script?" |
| Obsidian | Where I read the design notes, journal and decisions (plain Markdown) |
| Gemini (in the agent's browser) | 2D reference images used as input for Meshy |

## What is in here

- [docs/pipeline.md](docs/pipeline.md): how a request goes from idea to commit
- [docs/mcp-servers.md](docs/mcp-servers.md): what each connection is used for
- [docs/workflows.md](docs/workflows.md): cases taken from real development sessions
- [config/claude_desktop_config.example.json](config/claude_desktop_config.example.json):
  a template with placeholders, to fill in with your own commands and keys

## Three rules that made it work

1. **A human gate before anything costs money.** The agent shows the reference
   image and the credit price, then waits.
2. **Check in the running game, not just in the code.** Screenshot, console,
   and a test build, because the editor can hide bugs.
3. **Write it down in the repository.** The agent starts each session from the
   project notes, not from memory.

## Status

Early and evolving. It is one person's setup, built in spare time. Issues and
suggestions are welcome.

## License

[MIT](LICENSE)
