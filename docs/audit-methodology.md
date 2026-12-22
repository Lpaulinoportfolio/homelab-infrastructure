# Audit methodology and evidence boundary

## Evidence and limitations

The baseline was a read-only audit of a real personal home server on December 22, 2026. The supplied audit report was the source for this portfolio. No independent repeat audit was performed when assembling these documents.

| Evidence category | Source | What it can establish |
| --- | --- | --- |
| Hardware, OS and virtualization | Windows management queries and NVIDIA device reporting | Reported hardware, OS and service state |
| Host applications | Installed software records, process and listener metadata | Installation, process presence and listening sockets |
| Container operations | Selected Docker metadata | Container state, health status, network membership, mounts and restart policy |
| Startup dependencies | Base Compose declarations | Documented conditions; not necessarily active overrides |
| Scheduled jobs | Task Scheduler result records | Reported exit results; not full application success |
| Recovery evidence | Filesystem metadata, recovery manifests and file presence | Artifacts and modification times; not restore success |

**Verified** means observed in host or Docker metadata during the baseline. **Documented** means configuration or files were present on disk. **Inferred** means a plausible relationship was not functionally tested. **Unknown** means evidence is insufficient.

The baseline did not use remote probes, inference requests, restore tests, restarts, installations or configuration changes. A single snapshot cannot establish uptime, performance, resilience or end-to-end availability.

## Public portfolio boundary

The documentation is deliberately separate from live infrastructure and excludes host/account identifiers, network addresses, ports, paths, credentials, raw configuration and private project names. It also omits exact host OS/engine build details and sensitive remote-access configuration from the recruiter-facing documents.

Before publishing or adding future evidence:

- Review all diagrams, screenshots and logs, including metadata and visible URLs.
- Remove credentials, tokens, private endpoints, identifiers, internal paths and configuration secrets.
- Keep raw Compose, environment files, database backups, exports and operational recovery files private.
- Verify claims against evidence and mark tests that have not been run.
- Review Git's staged content before committing; `.gitignore` is a precaution, not a substitute for review.

[Back to overview](../README.md)
