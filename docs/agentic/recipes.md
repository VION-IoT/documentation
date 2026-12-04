---
title: Recipes
description: Prompts for developing logic blocks with a coding agent.
---

# Recipes

Adapt these prompts to your project. Each one says what should happen and how the agent can check it, and leaves the steps to the agent.

## Create a Logic Block

```text
Create a logic block RoomController with a measured temperature, a setpoint (default 21 °C)
and a heating output. Heat when the temperature is 0.5 °C below the setpoint, and stop when
it reaches the setpoint. Cover both with tests.
```

## Connect a Modbus Device

```text
Add a logic block that reads the meter described in docs/meter-registers.pdf over Modbus RTU
every 2 seconds. Publish voltage per phase and total power with their units, and show when
the meter does not answer. Follow the ModbusRtu example in the Dale SDK repository.
```

## Fix a Bug

```text
The heating stays on after the setpoint is lowered. Write a scenario that shows the bug,
then fix it and run every scenario and test.
```

## Improve the Dashboard View

```text
In BatterySimulation, make the state of charge the primary value, group the power values
under Status, and add a battery state (charging, discharging, idle, fault) as a status indicator.
```

## Prepare a Release

```text
Build the project and run all tests and scenarios. Then write release notes for the changes
since the last version tag, for the people who operate the installations. Do not upload.
```
