# Claude Code Customizations

This repository contains custom commands, agents, hooks, and configurations for Claude Code.

## Directory Structure

- `commands/` - Custom slash commands
- `agents/` - Custom agents for specialized tasks
- `hooks/` - Shell command hooks that execute in response to events
- `configs/` - Configuration files
- `plugins/` - Custom plugins (symlinked alongside existing plugins)

## Symlinks

These directories are symlinked to `~/.claude/`:
- `commands` → `~/.claude/commands`
- `agents` → `~/.claude/agents`
- `hooks` → `~/.claude/hooks`
- `configs` → `~/.claude/configs`

Changes made to files in this repository will be immediately available in Claude Code.