---
title: AI-Assisted Development
description: Develop logic blocks with a coding agent that builds, runs, and checks its own work.
---

# AI-Assisted Development

A coding agent such as Claude Code, Codex, Cursor or GitHub Copilot can develop a logic block from your description: it writes the code, runs it in the DevHost, and checks the result before you review it. Any agent that can edit files and run shell commands works.

For work on a running project, give the agent the [VION CLI](/vion-cli/).

## What the Agent Reads

- **Project instructions.** Every project created with `dale new` contains an `AGENTS.md` with the SDK's conventions, and a `CLAUDE.md` that points to it.
- **This documentation.** <a href="https://docs.vion.swiss/llms.txt" target="_blank" rel="noopener">llms.txt</a> lists every page for an agent to pick from, and <a href="https://docs.vion.swiss/llms-full.txt" target="_blank" rel="noopener">llms-full.txt</a> holds them all in one file. Add `.md` to a page's address to get that page as markdown.
- **Working examples.** The [examples in the Dale SDK repository](https://github.com/VION-IoT/dale-sdk/tree/main/examples) are complete projects, among them Modbus, M-Bus, HTTP and energy management.

## How the Agent Checks Its Work

The agent needs no hardware and no browser:

| Command | What the agent learns |
|---------|-----------------------|
| `dale build` | Compile errors, and mistakes in how the SDK is used |
| `dale test` | Failing tests |
| `dale list --output json` | Which logic blocks, properties and contracts the project has |
| `dale scenario run` | Whether the logic blocks behave as a [scenario](/sdk/scenarios) describes, running together in the DevHost |

## Next Steps

- [Getting Started](/agentic/getting-started) — set up a project and give the agent its first task
- [Recipes](/agentic/recipes) — prompts to adapt
