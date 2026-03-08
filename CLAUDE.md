# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Roblox game project — a skate park game developed and run entirely within **Roblox Studio**. There is no traditional build system, package manager, or CI/CD pipeline. All game logic runs in Studio via the integrated Claude Code MCP plugin.

## Development Workflow

All development happens through the **Roblox Studio MCP integration**. Use the available `mcp__robloxstudio__*` tools to:

- Read/write scripts: `get_script_source`, `set_script_source`, `edit_script_lines`
- Inspect the scene: `get_project_structure`, `get_services`, `get_instance_children`
- Create/modify objects: `create_object`, `set_property`, `execute_luau`
- Test: `start_playtest`, `stop_playtest`, `get_playtest_output`, `capture_screenshot`

**Prefer `execute_luau` for bulk operations** (creating many parts, querying scene state) — much faster than individual `create_object` calls.

## Game Architecture

The skate park game is structured across Roblox services:

| Location | Type | Purpose |
|---|---|---|
| `ServerScriptService.Script` | Script | Server: RemoteEvents setup, scoring, board template spawning |
| `StarterPlayer.StarterPlayerScripts.SkateboardController` | LocalScript | Client: movement, tricks, HUD rendering |
| `ReplicatedStorage.SkateboardModel` | Model | Board model template (spawned at runtime) |
| `ReplicatedStorage.SkateRemotes` | Folder | RemoteEvents: `MountSkateboard`, `DoTrick`, `UpdateScore` |
| `Workspace.SkatePark` | Folder | All park geometry |

## Luau Scripting Conventions

- Multi-line strings must use `[[]]` syntax — never literal newlines inside double-quoted strings
- When using `edit_script_lines`, `\n` in `newContent` is interpreted as actual newlines; use `[[]]` for block strings
- Use `task.wait()` / `task.spawn()` over legacy `wait()` / `spawn()`
- Guard remote calls with `pcall` for resilience

## Local Files

`WinPartScript.server.lua` — standalone server script for a celebratory touch interaction (rainbow flash, spin, sound, teleport to spawn). Place in `ServerScriptService` and ensure a `CoolPart` exists in Workspace.
