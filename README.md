# UbuntuTopBarTodoMcp

Todo list management from the Ubuntu GNOME top bar, powered by MCP.

A Python MCP server handles the task data while a JavaScript GNOME Shell extension displays it in the top bar with a polished popup UI for adding, completing, and reordering tasks.

## Goals

- Show list of active projects in the Ubuntu GNOME top bar
- Manage tasks via MCP (AI agents can read/write)
- Maximize information density — top bar real estate is precious
- Clicking the icon displays a polished popup UI for managing the task list

## Requirements

- Top bar shows project statuses at a glance
- Click opens a polished popup to manage the list
- Add, complete, reorder, and delete tasks from the popup
- AI agents can read/write tasks via MCP
- Keyboard navigable, respects light/dark theme
- Low idle footprint, compatible with Ubuntu 26.04
- Python backend (MCP server) + JavaScript (GNOME Extension)
- Use ruff and other Python tooling for linting, formatting, and verification
- Fast dev loop: quick and easy verification for testing the extension during development

## Repo Structure

```
goals/        — Project goals and requirements
mcp/          — Python MCP server
extension/    — GNOME Shell extension (JavaScript)
```
