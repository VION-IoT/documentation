---
title: VION CLI
description: Install and update the VION CLI, sign in to VION Cloud, and run your first commands.
---

# VION CLI

The VION CLI, `vion`, works with your projects, edge gateways, services and alerts in VION Cloud from your terminal. To develop logic block libraries, use the [Dale CLI](/sdk/installation) instead.

## Install

On Linux, run:

```bash
curl -fsSL https://github.com/VION-IoT/vion-cli/releases/latest/download/install.sh | sh
```

On Windows, run this in PowerShell:

```powershell
irm https://github.com/VION-IoT/vion-cli/releases/latest/download/install.ps1 | iex
```

## Update

Replace the installed version with the latest release:

```bash
vion update
```

## Sign In

Sign in with your browser, then list your tenants with their IDs:

```bash
vion auth login --env production
vion whoami --env production
```

Select the tenant to work with. Later commands use it, and its environment, until you select another:

```bash
vion context use --env production --tenant <tenant-id>
```

## Examples

List the tenant's projects, edge gateways, services and active alerts:

```bash
vion tenant project list
vion tenant edge-gateway list
vion tenant service list
vion tenant alert list --status active
```

Add `--json` for output that a script or an AI assistant can read, and `--fields` to keep only some of it:

```bash
vion tenant edge-gateway list --json --fields id,displayName
```

Every command explains itself with `--help`, and `vion ops` lists the commands that call VION Cloud:

```bash
vion tenant --help
vion ops
```
