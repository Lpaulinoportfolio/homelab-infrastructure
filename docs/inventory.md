# Hardware & storage inventory

**Verified baseline: December 22, 2026**

| Component | Observed configuration |
| --- | --- |
| Processor | Intel Core i7-5820K, 3.30 GHz; 6 cores, 12 logical processors |
| Memory | 48 GiB: 2 × 8 GiB and 2 × 16 GiB; configured speed reported as 2133 |
| Operating system | Windows 10 Pro x64 |
| GPUs | NVIDIA GeForce RTX 3060, 12 GiB VRAM; Quadro P1000, 4 GiB VRAM |
| Virtualization | Hypervisor present; Hyper-V management/compute services, WSL service and Docker Desktop WSL 2 distribution running |

## Physical storage and capacity

Windows reported seven healthy physical devices. Device identifiers, volume labels and mappings have been excluded. Sizes and free space below are approximate decimal units.

| Physical inventory | Corresponding observed volume sizes | Free space |
| --- | --- | --- |
| 1 × 1 TB NVMe SSD | 1 TB NTFS | 189 GB |
| 4 × 3 TB SAS HDD | Four 3 TB NTFS volumes | 702 GB, 901 GB, 1,453 GB, 2,753 GB |
| 1 × 2 TB USB HDD | 2 TB NTFS | 266 GB |
| 1 × 30.8 GB USB device | 30.8 GB FAT32 | 27 GB |

Six NTFS volumes had about **6.26 TB free out of 15 TB (42%)** in aggregate. The 2 TB volume had the lowest proportional headroom, approximately 13%. Capacity observations do not establish storage mapping, redundancy or fault tolerance. Windows-reported health is not a full disk diagnostic.

## Capacity follow-up

- Capture a recurring, sanitized free-space measurement per anonymized volume.
- Choose warning and critical thresholds appropriate to each workload, then record the actual thresholds.
- Confirm which workloads consume each volume before taking cleanup actions.
- Document trend, alert response and whether storage health changes.

No cleanup, stress test, configuration change or benchmark was performed in the baseline audit.

[Back to overview](../README.md)
