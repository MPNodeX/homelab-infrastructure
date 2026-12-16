
# Container Infrastructure

## Overview

The homelab utilizes Docker and Docker Compose to deploy and manage application workloads within dedicated Proxmox virtual machines.

The container architecture emphasizes workload isolation, persistent storage management, network segmentation, repeatable application deployment, and automated service recovery.

## Container Hosts

| Host | CPU | Memory | Storage | Responsibility |
| --- | --- | --- | --- | --- |
| Web Services | 2 vCPU | 3 GB | 20 GiB | Reverse proxy and infrastructure dashboard |
| Media Server | 3 vCPU | 4 GB | 30 GiB | Media applications and supporting services |

## Technology Stack

| Technology | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Docker Compose | Declarative application configuration |
| Portainer | Container administration |
| YAMS | Media application deployment |
| Nginx Proxy Manager | Reverse proxy |
| Homarr | Infrastructure dashboard |
| Jellyfin | Media hosting |
| Gluetun | Application VPN connectivity |
| WireGuard | VPN protocol |
| NFS | Persistent media storage |
| systemd | Service dependencies and recovery automation |

## Technical Documentation

| Document | Description |
| --- | --- |
| [Docker Architecture](docker-architecture.md) | Container hosting architecture and workload separation |
| [Web Services Stack](web-services-stack.md) | Reverse proxy and infrastructure dashboard |
| [Media Services Stack](media-services-stack.md) | Media application infrastructure |
| [Container Networking](container-networking.md) | Container connectivity, DNS, and VPN isolation |
| [Persistent Storage](persistent-storage.md) | Container volumes and NAS-backed storage |
| [Container Lifecycle](container-lifecycle.md) | Application deployment and maintenance |
| [Service Recovery](service-recovery.md) | Automated recovery and documented infrastructure incidents |

## Architecture Principles

- Dedicated virtual machines for separate application groups.
- Declarative application configuration.
- Separation of application runtime and persistent data.
- Controlled application network connectivity.
- Explicit infrastructure dependency management.
- Automated recovery of dependent services.
- Documented operational procedures.

## Implemented Reliability Improvements

- Automated virtual machine startup sequencing.
- Docker network initialization dependencies.
- Explicit NFS mount requirements.
- Pre-start filesystem validation.
- Automated media recovery timer.
- Application-specific DNS remediation.

## Current Limitations

- Single physical virtualization host.
- Limited physical memory capacity.
- No centralized container monitoring.
- No automated deployment pipelines.
- Container volume and restart policy inventory require further validation.

## Planned Improvements

- Uptime Kuma availability monitoring.
- Prometheus and Grafana integration.
- Version-controlled sanitized Compose configurations.
- Automated configuration management through Ansible.
- CI/CD deployment validation.
- Application backup and recovery testing.

## Related Documentation

- [Infrastructure Architecture](../architecture/)
- [Virtualization Infrastructure](../virtualization/)
- [Network Infrastructure](../networking/)
- [Storage Infrastructure](../storage/)
