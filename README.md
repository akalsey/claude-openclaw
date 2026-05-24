# OpenClaw Skills for Claude Code

A Claude Code plugin with skills for building OpenClaw plugins and working with OpenClaw configuration.

## Skills

- **openclaw-cli** — OpenClaw CLI commands, global flags, health/status, plugin management, and `openclaw.plugin.json` manifest format
- **openclaw-plugin-api** — Full `api.*` registration methods and `api.runtime.*` helpers for writing OpenClaw plugins

## Installation

Add this repo as a marketplace, then install the plugin:

```
/plugin marketplace add akalsey/claude-openclaw
/plugin install openclaw@openclaw
```

## Usage

Skills activate automatically when Claude Code detects you're working with OpenClaw. The `openclaw-cli` skill triggers on CLI and config tasks; the `openclaw-plugin-api` skill triggers when writing plugin code.
