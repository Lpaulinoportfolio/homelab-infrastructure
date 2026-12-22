# Architecture & networking

**Baseline: December 22, 2026**

## Host and virtualization

One Windows host runs host-native media/AI software and a Docker development stack. A hypervisor was present, Hyper-V management/host compute services and WSL service were running, and Docker Desktop's distribution was running on WSL 2. Direct guest inventory was denied, so no additional VM count or workloads are claimed.

## Observed connectivity

| Layer | Observation | Limit |
| --- | --- | --- |
| Physical Ethernet | Up; 1 Gbps reported link | No throughput test |
| Wi-Fi / Bluetooth PAN | Disconnected | Snapshot only |
| Hyper-V virtual Ethernet | Three adapters up; nominal 10 Gbps reported on each | Virtual link rates are not achieved throughput |
| Tunnel interfaces | Tailscale and WireGuard adapters up; corresponding VPN services present | No remote path, VPN routing or firewall test |

The host has remote-management and file-sharing capabilities. Their access policy, authentication, exposure and actual connectivity were not validated.

## Container network membership

```mermaid
flowchart LR
    subgraph edge["Development edge network"]
        P["Mobile proxy"]
        API["Development API"]
    end
    subgraph internal["Development internal network"]
        C["Command center"]
        DB["PostgreSQL 1"]
    end
    API --- internal
    subgraph gateway["Separate gateway network"]
        G["Gateway (exited)"]
        GDB["PostgreSQL 2"]
    end
    subgraph bridge["Default bridge"]
        W["Open WebUI"]
        D["Dispatcharr (2 entries)"]
        T["Threadfin (2 entries)"]
    end
```

| Network grouping | Verified members |
| --- | --- |
| Development edge | Mobile proxy, API |
| Development internal | API, command center, PostgreSQL 1 |
| Separate gateway | Gateway and PostgreSQL 2 |
| Default bridge | Open WebUI, both Dispatcharr entries, both Threadfin instances |

Only the development API joins both development networks. This demonstrates distinct network membership; it does not prove that traffic is blocked, routed or securely isolated between all workloads. The mobile proxy and development API share an image.

## Documented health-based startup order

```mermaid
flowchart LR
    DB["PostgreSQL healthy"] --> API["Start API"]
    API --> HEALTH["API healthy"]
    HEALTH --> P["Start mobile proxy"]
```

The base Compose file defines these dependency conditions. The active overrides were not verified. The gateway and second database share a network, which suggests a relationship but does not establish an active database connection.

## What to validate next

- Confirm active Compose configuration without exposing raw configuration or environment variables.
- Document intended trust zones and test only approved connectivity paths.
- Verify remote connectivity and authorization in a controlled maintenance session.
- Record resulting observations instead of inferring availability from a running process.

[Back to overview](../README.md)
