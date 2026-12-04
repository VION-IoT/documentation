---
title: Getting Started with AI Agents
description: Set up a Dale project for a coding agent and give it a first task.
---

# Getting Started with AI Agents

This page takes you from an empty folder to a logic block that a coding agent wrote and checked. You need a coding agent and the [Dale CLI](/sdk/installation).

## Create the Project

Create a project, or have the agent do it. An agent needs `--no-interactive`, because `dale new` otherwise asks questions it cannot answer:

```bash
dale new MyProject --no-interactive
```

Start the agent in the new folder, where it finds `AGENTS.md`. Add what is specific to your project there, such as your devices and naming rules.

For an existing project without an `AGENTS.md`, create a new project elsewhere and copy the file from it.

## Give It a Task

Describe the behavior you want and how the agent can tell that it works:

```text
Add a logic block that switches a pump on when the tank level falls below 20 %
and off again above 80 %. Write a scenario that covers both, and run it until it passes.
```

## Run Scenarios

To run a scenario, the agent starts the DevHost without a browser and with a virtual clock, so that every run gives the same result:

```bash
dale dev --headless --stepped
```

When the DevHost is ready, it prints a line with its port, such as `{"ready":true,"port":5000}`. The agent passes that port on from a second shell:

```bash
dale scenario run thermostat --port 5000
```

## Review and Publish

Read the scenarios and tests first: they show what the agent took your description to mean. Then publish with [`dale upload`](/sdk/publishing).
