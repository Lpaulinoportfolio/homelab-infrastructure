# Backup, recovery & security

**Baseline: December 22, 2026**

## Existing recovery evidence

| Observed artifact | What is established | What is not established |
| --- | --- | --- |
| General backup tree | 5,111 files; a recovery manifest and records relating to configuration, firewall, scheduled tasks, media and AI settings | Latest successful backup, completeness or independent copy |
| AI project recovery | Backup script, six nonempty dump files and 13 JSON files; newest dump modified December 15, 2026 | Contents, consistency or successful restoration |
| Media and maintenance backups | Importer, automation, application and GPU driver backup directories present | Scope, retention and usable recovery process |
| Windows backup mechanisms | File History, Windows Backup, block-level backup engine and Volume Shadow Copy services stopped at inspection | On-demand services may be idle; backup schedule unknown |
| Docker persistent storage | Volumes and bind mounts observed | Persistence is not a backup |

The general backup tree's newest observed file modification was October 5, 2026. A file modification time is not a verified backup completion time.

## Recovery posture

A recurring full-host backup, encryption, independent/off-site copies, retention, recovery point objective (RPO), recovery time objective (RTO) and successful restore evidence were not confirmed. The next objective is to map data and configuration to backup jobs, validate independence and perform an isolated restore without modifying live data.

## Security scope

- Distinct Docker network memberships and remote-access tunnel adapters were observed.
- Firewall enforcement, authentication, share permissions, VPN routing, external exposure and patch status were not validated.
- The audit did not perform security scans, remote probes, credential collection or access-control testing.
- No security certification or compliance claim is made for this personal environment.

The public portfolio intentionally omits sensitive access information and exact live configuration. The operational recovery artifacts and security policy remain private.

[Back to overview](../README.md)
