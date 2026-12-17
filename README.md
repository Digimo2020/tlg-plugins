# TLG plugins

Shared Claude plugins for the TLG team. This repository is a plugin marketplace with one plugin so far.

## TLG Design Tools (version 0.1.0)

Connects Claude to these programs on your own computer:

- **Blender**, through the Blender MCP add-on
- **CADcraft**, through `cadcraft-cli`
- **Unreal Engine**, through the project's MCP plugin on port 8000

Revit and AutoCAD will be added once the team picks an MCP add-in for each.

## For the organization admin (once)

1. Put this folder in a private GitHub repository.
2. In Claude, open **Plugins → Add → Add marketplace** and enter the repository (for example `your-org/tlg-plugins`).
3. Make the plugin available to the organization, so it shows under **From your organization**.

## For each team member

1. Install the programs you use:
   - Blender, plus the Blender MCP add-on, plus `uv` (https://docs.astral.sh/uv/)
   - `cadcraft-cli` (ask your team lead for the installer)
   - Unreal Engine, plus the team's Unreal MCP plugin (ask your team lead)
2. In Claude, open **Plugins**, find **TLG Design Tools** under From your organization, and install it.
3. Open the program you want to use, then start a new Claude session. The tools connect by themselves.

If a tool does not connect, ask Claude: "Why isn't Blender connecting?" The plugin includes a setup skill that walks through the checks.

## What is inside

```
.claude-plugin/marketplace.json            the marketplace list
plugins/tlg-design-tools/
  .claude-plugin/plugin.json               plugin name and version
  .mcp.json                                the three tool connections
  skills/tlg-design-tools-setup/SKILL.md   setup and troubleshooting help
```

No passwords, keys or tokens are stored here. Do not add any.
