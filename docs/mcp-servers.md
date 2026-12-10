# Connections

[MCP](https://modelcontextprotocol.io) (Model Context Protocol) lets the agent
call tools in other programs. Not everything here goes through MCP.

## Blender (MCP)

Runs Python (`bpy`) inside a running Blender, with the MCP add-on enabled.
Used to import generated models, inspect them and fix them before export.

Tip: after a file reset, operator calls (`bpy.ops`) can fail because the context
is empty. Building the geometry with `bmesh` and the data API avoids that.

## Meshy (MCP)

Turns an approved reference image into a 3D model. The agent checks the credit
balance before and after, and logs the spend in the project journal.

## Graphify (code graph)

Used locally on the project, and as a remote MCP connector
(`https://api.graphify.com/mcp`) for the indexed repository. The remote graph
only knows what has been pushed and indexed, so for uncommitted work the local
graph is the one to trust.

## Unity (command line, not MCP)

The agent drives the Editor with the Unity CLI, for example to run a C# script:

```powershell
unity command script run --file AgentScripts/YourAudit.cs
```

## Obsidian (no server)

The notes are Markdown files in the repository. No plugin or server is needed
for the agent to use them.
