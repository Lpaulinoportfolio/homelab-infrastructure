# Home Lab & IT Infrastructure

**A real-world systems administration case study | Luis Paulino**

I maintain a Windows-based home lab that combines containerized services, local AI tooling, media services and remote connectivity. This repository presents a sanitized technical audit of that environment, documents the architecture and operational evidence, and defines the next steps for improving reliability, recoverability and security.

**Baseline:** December 22, 2026 · Read-only audit · Personal learning environment

**Key findings:** Separate container network memberships and health-conditioned startup dependencies are documented. The most important next step is proving recovery through an isolated restore, followed by startup reliability and service-level checks.

> This is a documentation-first portfolio, not a deployable stack. Findings reflect one inspection date, not continuous availability or an enterprise certification. No credentials, addresses, internal endpoints or production configuration are included.

## Environment at a glance

| Area | Evidence from the baseline |
| --- | --- |
| Host | Windows 10 Pro x64; Intel Core i7-5820K (6 cores / 12 threads); 48 GiB RAM |
| Compute acceleration | NVIDIA RTX 3060 (12 GiB) and Quadro P1000 (4 GiB) |
| Storage | Six NTFS volumes totaling about 15 TB, with 6.26 TB free |
| Virtualization | Hypervisor present; Docker Desktop on WSL 2 |
| Containers | 11 total: 9 running (6 healthy, 3 without health status), 2 exited |
| Data services | Two containerized PostgreSQL 16 databases |
| Networking | Distinct Docker networks for development workloads; Tailscale and WireGuard tunnel adapters observed |
| Operations | Scheduled maintenance and monitoring tasks; recovery manifests and database-dump artifacts |

## Architecture

```mermaid
flowchart TB
    N["Home network / remote connectivity"] --- H["Windows host"]
    H --- V["WSL 2 / Docker Desktop"]
    H --- A["Host media and AI applications"]
    V --- E["Development edge network"]
    V --- I["Development internal network"]
    E --- P["Mobile proxy"]
    E --- API["Development API"]
    I --- API
    I --- C["Command center"]
    I --- DB["PostgreSQL database 1"]
    V --- G["Separate gateway network"]
    G --- GW["Gateway (exited at audit)"]
    G --- DB2["PostgreSQL database 2"]
    V --- B["Default bridge"]
    B --- M["Media container group"]
    B --- UI["Open WebUI"]
```

Lines represent observed host/network membership or logical grouping, **not** tested traffic flow. Remote access, routing, firewall enforcement and end-to-end service availability were not tested. See [Architecture & networking](docs/architecture.md) for evidence and limitations.

## Technical skills this project demonstrates

| Competency | Portfolio evidence |
| --- | --- |
| Systems administration | Host inventory, service-state interpretation, scheduled-task review and capacity assessment |
| Networking & virtualization | WSL 2, virtual adapters, tunnel adapters and container-network membership |
| Container operations | Runtime state, health status, persistent storage, restart policies and dependency review |
| Troubleshooting | Distinguishing process state, health checks and actual service availability; prioritized follow-up findings |
| Backup & reliability | Inventorying recovery artifacts and designing a non-disruptive restore validation plan |
| Documentation | Evidence-based architecture, inventory, limitations, and actionable remediation plan |

## Documentation

| Document | What it covers |
| --- | --- |
| [Architecture & networking](docs/architecture.md) | Observed design, network membership, startup dependencies and unverified connectivity |
| [Hardware & storage inventory](docs/inventory.md) | Host, GPUs, virtualization and storage capacity |
| [Container & service operations](docs/operations.md) | Workload state, restart policies, monitoring and operational findings |
| [Backup, recovery & security](docs/recovery-security.md) | Existing artifacts, open questions and publication boundary |
| [Improvement & validation plan](docs/improvement-plan.md) | Prioritized lab work with acceptance criteria and evidence templates |
| [Audit methodology](docs/audit-methodology.md) | Source of evidence, definitions and limitations |

## Current priorities

1. **Recoverability:** map stateful data and configuration to independent backups and validate an isolated restore.
2. **Startup reliability:** determine why a startup task returned a nonzero result and document safe recovery after a planned reboot.
3. **Monitoring and capacity:** establish application-level checks for workloads without health status and track the least-free volume.

All three are planned follow-up items; completion will be documented only after testing. No change was made to the server during the baseline audit.

## About

This lab supports my cybersecurity and digital forensics studies and my transition toward IT support, networking and systems administration. Its purpose is to demonstrate practical, reproducible troubleshooting and clear technical documentation.

[LinkedIn](https://www.linkedin.com/in/luispaulinoit/)
