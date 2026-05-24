---
name: openclaw-cli
description: Use when configuring OpenClaw, running openclaw CLI commands, setting up workspaces, managing channels or models, troubleshooting health, or working with openclaw.plugin.json manifests and marketplace configuration.
---

# OpenClaw CLI & Configuration

## Setup Commands

```fish
openclaw setup          # Baseline config/workspace (no full onboarding)
openclaw onboard        # Full guided first-run: gateway, model auth, workspace, channels, skills, health
openclaw configure      # Targeted changes to existing setup
openclaw channels add   # Configure channel accounts (Slack, Teams, etc.)
```

## Health & Status

```fish
openclaw status         # Runtime status
openclaw health         # Health check
openclaw doctor         # Validate config; shows plugin compatibility warnings
openclaw sessions       # Active session list
```

### `openclaw doctor` Signals

| Signal | Meaning |
|---|---|
| `config valid` | Parsing OK, all plugins resolve |
| `compatibility advisory` | Plugin uses an older registration pattern |
| `legacy warning` | Uses deprecated `before_agent_start` hook |
| `hard error` | Invalid config or plugin failed to load |

## Plugin Management

```fish
openclaw plugins inspect <id>   # Show plugin shape, capabilities, and warnings
```

## Gateway & Logs

```fish
openclaw gateway        # Gateway management
openclaw logs           # View logs
openclaw system         # System info
```

## Models & Memory

```fish
openclaw models         # List/manage models
openclaw infer          # Run inference
openclaw memory         # Memory management
openclaw commitments    # Usage commitments
openclaw wiki           # Knowledge wiki
```

## Automation

```fish
openclaw cron           # Cron job management
openclaw tasks          # Task management
openclaw hooks          # Hook configuration
openclaw webhooks       # Webhook management
```

## Network & Security

```fish
openclaw directory      # Node directory
openclaw nodes          # Node management
openclaw security       # Security settings
openclaw secrets        # Secrets management
openclaw proxy          # Proxy configuration
openclaw dns            # DNS settings
openclaw pairing        # Device pairing
```

## Other

```fish
openclaw dashboard      # Dashboard TUI
openclaw tui            # Text UI
openclaw browser        # Browser integration
openclaw sandbox        # Sandbox management
openclaw approvals      # Approval workflows
openclaw mcp            # MCP server management
openclaw acp            # ACP configuration
openclaw agent          # Agent management
openclaw agents         # List agents
```

## Global Flags

| Flag | Effect |
|---|---|
| `--dev` | Isolate state under `~/.openclaw-dev`, shift default ports |
| `--profile <name>` | Isolate state under `~/.openclaw-<name>` |
| `--container <name>` | Target a named container |
| `--no-color` | Disable ANSI colors (`NO_COLOR=1` also works) |
| `--json` / `--plain` | Disable styled output |
| `--update` | Update CLI (source installs only) |
| `-V` / `-v` / `--version` | Print version and exit |

## Chat Slash Commands

Available within OpenClaw chat sessions: `/status`, `/trace`, `/config`, `/debug`

## Plugin Manifest (`openclaw.plugin.json`)

Every OpenClaw plugin needs this at its root:

```json
{
  "id": "my-vendor",
  "name": "My Vendor",
  "version": "1.0.0",
  "entry": "./index.ts"
}
```

## Plugin Shapes

Inspect with `openclaw plugins inspect <id>`:

| Shape | Description |
|---|---|
| `plain-capability` | Registers exactly one capability type |
| `hybrid-capability` | Registers multiple capability types |
| `hook-only` | Registers only hooks (legacy — prefer capability-based) |
| `non-capability` | Registers tools/commands/services, no capabilities |

Hook-only plugins and `before_agent_start` hooks are supported but deprecated — migrate to capability-based registration.
