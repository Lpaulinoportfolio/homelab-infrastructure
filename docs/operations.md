# Container & service operations

**Baseline: December 22, 2026**

Docker Engine responded during the audit. Eleven container records were identified: nine running and two exited. Six running containers reported healthy; three running containers reported no health status.

## Workload state

| Workload | Count | Observed state | Persistent mounts observed |
| --- | ---: | --- | --- |
| Development API, mobile proxy, command center | 3 | Healthy | None reported |
| Development database (PostgreSQL 16) | 1 | Healthy | Docker volume |
| Gateway | 1 | Exited | Two bind mounts |
| Gateway-associated database (PostgreSQL 16) | 1 | Healthy | Docker volume |
| Open WebUI | 1 | Healthy | Docker volume |
| Dispatcharr | 2 | One running without health status; one exited | One volume each |
| Threadfin | 2 | Both running without health status | Two bind mounts each |

The four development containers had automatic restart disabled. The other seven were configured with `unless-stopped`. An exited container can be intentionally retained; it is not automatically an incident.

## Services and monitoring

- Host-native media and AI applications were running; selected applications had local TCP listeners.
- Local AI software included Ollama, LM Studio and a llama-server process. Four GGUF model files with Qwen in their filenames were present. Loaded model, GPU utilization, inference throughput, retrieval quality and selected UI backend were not tested.
- Documentation and PowerShell scripts cover media completion handling, imports, staging and recovery; the active completion hook and playback path were not tested.
- Recorded scheduled tasks for media monitoring, audit cleanup, AI health refresh, health snapshots, retrieval-index refresh and local AI startup returned zero on the audit date.
- A separate AI platform startup task had a nonzero latest recorded result; its cause remains unknown. All four development containers were healthy at inspection.

A zero task result is evidence of a recorded successful exit code, not proof that the monitored business function passed.

## Troubleshooting observations

| Observation | Interpretation | Next evidence |
| --- | --- | --- |
| Nine running; six healthy | Runtime and health-check evidence for a point in time | Functional checks at application boundaries |
| Three running without health status | Health status is absent; not necessarily unhealthy | Safe, workload-specific application check |
| Two exited | Intent unclear, not automatically a fault | Confirm intended lifecycle and startup owner |
| Development restart policy disabled | Automatic recovery after host reboot not established | Planned startup ownership and controlled verification |
| Startup task returned nonzero | Historical execution result needs investigation | Review sanitized task history and logs; document cause only if established |

## Service-state reasoning

A running process, a listening socket, a Docker health result and a successful functional test answer different questions. The audit established the first three where available, but did not perform functional probes, inference requests or playback tests.

[Back to overview](../README.md)
