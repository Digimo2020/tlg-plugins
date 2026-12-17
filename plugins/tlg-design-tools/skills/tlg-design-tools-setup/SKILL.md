---
name: tlg-design-tools-setup
description: Use when a TLG team member asks why Blender, CADcraft or Unreal Engine is not connecting to Claude, or how to set up the TLG Design Tools plugin on their computer.
---

# TLG Design Tools: setup and troubleshooting

This plugin connects Claude to three programs that run on the team member's own computer. Claude only talks to them while they are open and set up as below. Nothing is shared between computers.

## What each tool needs

| Tool | Needs on this computer | How to check |
|---|---|---|
| Blender | Blender open, with the Blender MCP add-on turned on, and `uv` installed (it provides the `uvx` command) | `uvx --version` works in a terminal; in Blender, the add-on shows as connected |
| CADcraft | The `cadcraft-cli` program installed and on the PATH (for example in `~/.local/bin`) | `cadcraft-cli --help` works in a terminal; the plugin starts CADcraft on 127.0.0.1:7979 by itself |
| Unreal Engine | Unreal open, with the project's MCP plugin turned on and listening on port 8000 | Visiting http://localhost:8000/mcp gives an answer (any answer) while Unreal is open |

## When a tool will not connect

1. Ask which tool failed and read the exact error.
2. Check that the program is open. Blender and Unreal must be running before Claude can reach them.
3. Run the check from the table for that tool, and report what it showed.
4. If the command is missing (`command not found`), the program is not installed or not on the PATH. Tell the person to install it; do not install software for them without asking.
5. If the port is in use or refused, another program may be using 7979 or 8000, or the add-on or plugin is turned off.
6. After a fix, the person restarts the Claude app or session so the tools reconnect.

## Rules

- Before any 3D, Blender or Unreal modelling work, follow the team's `global-3d-architectural-rules` skill if it is installed.
- Never put passwords, API keys or tokens into this plugin's files. Each person uses their own.
