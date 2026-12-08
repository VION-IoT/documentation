---
title: Dashboard Setup
description: Configuring and managing an edge gateway after onboarding through the VION Dashboard.
---

# Dashboard Setup

After [onboarding](/edge-gateway/onboarding), you manage your edge gateway through the Dashboard. This page covers the key tasks after your gateway is connected.

## Navigating to Your Gateway

After onboarding completes, you'll be redirected to your project's logic configuration page. To find your gateway later:

1. Select your **tenant** and **project** from the navigation
2. Go to **Project → Edge Gateways** to see all connected gateways

## Logic Configuration

The logic configuration editor lets you:

- **Deploy logic block libraries** — select and install libraries on the gateway
- **Create logic block instances** — instantiate blocks from deployed libraries
- **Wire contracts** — connect logic block contracts to service provider implementations
- **Link interfaces** — connect logic block interfaces to enable inter-block communication, also between edge gateways of one project (see [Linking Across Edge Gateways](#linking-across-edge-gateways))
- **Configure properties** — set initial values for configurable properties

Changes to the logic configuration are pushed to the gateway in real time.

## Linking Across Edge Gateways

In a logic configuration, you can link an interface of a logic block on one edge gateway to an interface of a logic block on another edge gateway of the same project. The two edge gateways then exchange the messages directly over the local network, without VION Cloud in the path. The link between their two brokers is a bridge, one in each direction.

A bridge needs:

- Both edge gateways in the same project
- For physical edge gateways, each able to reach the other's broker on TCP port 8883 over the local network

Two simulated edge gateways of one project bridge to each other inside VION Cloud. Nothing is set up by hand. A physical edge gateway reports the IPv4 addresses of its own network adapters, and the other edge gateways of its project dial them; an edge gateway with two addresses is dialled on either. The connection is mutual TLS with the edge gateways' device certificates. The Dashboard shows a physical edge gateway's addresses in the edge gateway tables.

Keep in mind:

- **A simulated and a physical edge gateway cannot bridge to each other**, since the device cannot reach the simulation's broker.
- **Rules and schedules act on their own edge gateway only.** To make something happen on another edge gateway, link to a logic block there that does it.

### Bridges

The edge gateways page of a tenant and of a project has a **Bridges** tab beside **Edge Gateways**. It lists one row per pair of edge gateways, with one state per direction:

| State | Meaning |
|-------|---------|
| `Connected` | The bridge is up. |
| `Disconnected` | The bridge is down. |
| `Unknown` | The edge gateway the direction starts from holds no state for the bridge, as right after its Mesh or its broker started. |

Each direction is reported by the edge gateway it starts from, about every 15 seconds, so a shorter interruption may not show. When that edge gateway is offline, its direction is marked "last known". The tab also lists the system events of bridging.

## Monitoring Gateway Status

The Dashboard shows the current status of each gateway:

- **Connection state** — online / offline
- **Deployed software** — versions of all deployed components
- **Service providers** — registered hardware interfaces
- **Logic block status** — running instances and their health

## Software Updates

Updates are deployed from the platform level over the air. Two update lanes run independently:

- **OS and firmware updates** replace the full root filesystem through Mender's A/B partition swap, with automatic rollback if the new system fails to boot. These are infrequent, roughly one or two per year.
- **Application updates** deliver the Dale runtime, Mesh, and related services as docker-compose artifacts, deployed per device by VION Cloud. These are more frequent, roughly monthly.

Both lanes flow through Mender but serve different purposes: the OS lane swaps the whole rootfs, while the application lane updates the containers on the data partition without touching the OS.

An SSH key you place under `/root` by hand survives OS updates. This feature was introduced in v1.8.0 so a key placed on a device with an older release has to be added again after updating to a version > v1.8.0.

The device is identified by a stable identifier derived from its hardware, so it keeps the same identity across reflashes and OS updates. During onboarding you can watch each commissioning stage; the [onboarding commissioning status](/edge-gateway/onboarding#commissioning-status) table lists what each stage means.
