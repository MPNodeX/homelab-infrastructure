
# Infrastructure Monitoring Architecture

## Overview

The homelab will implement centralized observability to improve infrastructure availability, performance analysis, capacity planning, and incident detection.

The proposed monitoring architecture addresses limitations identified during previous DNS, storage, and application availability incidents.

## Technology Stack

| Technology | Responsibility | Status |
| --- | --- | --- |
| Uptime Kuma | Service availability monitoring | Planned |
| Prometheus | Infrastructure metrics collection | Planned |
| Grafana | Metrics visualization and dashboards | Planned |
| Beszel | Lightweight host and container monitoring | Under Evaluation |
| Homarr | Centralized infrastructure dashboard | Implemented |
| systemd Journal | Linux service diagnostics | Available |
| Docker Logs | Container diagnostics | Available |
| UniFi | Network infrastructure visibility | Implemented |

## Proposed Monitoring Host

| Component | Initial Planning Configuration |
| --- | --- |
| Virtualization Platform | Proxmox VE |
| Operating System | Debian Linux |
| CPU | 2 vCPU |
| Memory | 2 GiB |
| System Disk | 20 GiB |
| Network Placement | Trusted VLAN |
| Deployment Status | Deferred until memory upgrade |

The initial allocation is intended for lightweight monitoring workloads.

Additional metrics collection, retention, and visualization components will require independent resource assessment.

## Monitoring Architecture

Infrastructure Components
    |
    |-- Proxmox
    |-- Linux Virtual Machines
    |-- Docker Containers
    |-- UniFi Network
    |-- NAS Storage
    |-- DNS Services
    |-- Remote Access Services
    |-- Future PostgreSQL Infrastructure
    |
Monitoring and Metrics Collection
    |
Dashboards and Alerting
    |
Infrastructure Administrator

## Observability Objectives

- Detect service availability failures.
- Collect historical infrastructure metrics.
- Identify resource utilization trends.
- Improve incident investigation.
- Establish infrastructure performance baselines.
- Monitor external workload dependencies.
- Support capacity planning.

## Monitoring Layers

| Layer | Monitoring Objective |
| --- | --- |
| Availability | Determine whether required services respond |
| Performance | Measure resource utilization and response behavior |
| Dependencies | Identify unavailable DNS, storage, and network services |
| Logging | Review application and infrastructure events |
| Alerting | Notify administrators of actionable failures |

## Implementation Strategy

1. Expand physical host memory.
2. Assess available infrastructure resources.
3. Deploy a dedicated lightweight monitoring environment.
4. Configure service availability checks.
5. Validate notification delivery.
6. Introduce infrastructure metrics collection.
7. Establish visualization dashboards.
8. Expand monitoring to future database workloads.

### NetBird Reliability Monitoring

- [ ] Monitor NetBird Management connectivity.
- [ ] Monitor NetBird Signal connectivity.
- [ ] Monitor relay availability.
- [ ] Monitor Pi-hole DNS response time and query failures.
- [ ] Collect NetBird logs through centralized logging.
- [ ] Correlate VPN failures with UniFi WAN connectivity events.
- [ ] Implement controlled recovery for sustained disconnections.
- [ ] Apply restart limits and maintenance-mode safeguards.
- [ ] Validate remote access from an independent external network.

## Design Considerations

Monitoring components will be introduced incrementally to limit unnecessary resource consumption.

Monitoring databases and application state will utilize suitable persistent local storage.

Monitoring services hosted on the same Proxmox node share its failure domain and cannot independently report every hypervisor outage.

## Future Improvements

- Independent external availability checks.
- Centralized application and infrastructure logging.
- Historical performance analysis.
- Automated capacity reporting.
- Read-only AI-assisted monitoring analysis.
- Database observability integration.

## Current Status

Centralized monitoring has not yet been deployed.

Implementation is deferred until physical memory capacity has been expanded and resource usage has been reassessed.
