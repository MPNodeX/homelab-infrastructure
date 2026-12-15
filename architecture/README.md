
# Infrastructure Architecture

## Overview

This section documents the physical and logical architecture
of the homelab infrastructure, including hardware resources,
virtual workloads, service dependencies, network integration,
and architectural design decisions.

The architecture prioritizes resource efficiency, workload
isolation, centralized management, infrastructure reliability,
maintainability, and future scalability.

## High-Level Infrastructure Architecture

![High-Level Infrastructure Architecture](diagrams/infrastructure-overview.drawio.svg)

The infrastructure combines segmented networking,
centralized virtualization, containerized services,
network-attached storage, and secure remote access.

## Architecture Layers

| Layer | Technologies | Responsibility |
| --- | --- | --- |
| Physical Infrastructure | HP EliteDesk, UniFi, UGREEN NAS | Compute, networking, and storage |
| Network Infrastructure | UniFi, VLANs | Routing, segmentation, and firewall administration |
| Virtualization | Proxmox VE, KVM, LXC | Virtual workload management |
| Storage | ZFS, NFS | Virtual disks, persistent data, and backups |
| Application Infrastructure | Docker, Docker Compose | Containerized application hosting |
| DNS Infrastructure | Pi-hole, Unbound | DNS filtering and recursive resolution |
| Web Infrastructure | Nginx Proxy Manager, Homarr | Reverse proxy and service navigation |
| Remote Access | NetBird, WireGuard | Secure remote connectivity |
| Reliability | Systemd, scheduled backups | Service recovery and workload protection |
| Observability | Uptime Kuma, Prometheus, Grafana | Planned monitoring and metrics |

## Architecture Documentation

| Document | Description |
| --- | --- |
| [Physical Infrastructure Architecture](physical-architecture.md) | Physical hardware, infrastructure design, and architectural limitations |
| [Logical Infrastructure Architecture](logical-architecture.md) | Network segmentation, workload relationships, and service dependencies |
| [Hardware Inventory](hardware-inventory.md) | Verified hardware specifications, resource capacity, and expansion considerations |
| [Service Inventory](service-inventory.md) | Virtual machines, Linux containers, deployed services, and resource allocations |
| [Infrastructure Diagrams](diagrams/) | Visual infrastructure documentation and editable diagram source files |
| [Architecture Decision Records](design-decisions/) | Technology selections, design rationale, alternatives, and trade-offs |

## Virtual Infrastructure Summary

| Workload | Platform | CPU | Memory | Responsibility |
| --- | --- | --- | --- | --- |
| Web Services | VM | 2 vCPU | 3 GiB | Reverse proxy and service dashboard |
| NetBird Gateway | VM | 2 vCPU | 2 GiB | Secure remote access |
| Media Server | VM | 3 vCPU | 4 GiB | Containerized media applications |
| Pi-hole | LXC | 1 core | 1 GiB | DNS filtering and recursive resolution |

The infrastructure utilizes dedicated workloads to separate
operating environments and infrastructure responsibilities.

## Architecture Decision Records

| ID | Decision | Status |
| --- | --- | --- |
| [ADR-001](design-decisions/adr-001-virtualization-platform.md) | Proxmox VE virtualization | Accepted |
| [ADR-002](design-decisions/adr-002-unifi-network-segmentation.md) | UniFi and VLAN segmentation | Accepted |
| [ADR-003](design-decisions/adr-003-nfs-compute-storage-separation.md) | Compute and storage separation | Accepted |
| [ADR-004](design-decisions/adr-004-pihole-unbound-dns.md) | Pi-hole and Unbound | Accepted |
| [ADR-005](design-decisions/adr-005-netbird-remote-access.md) | NetBird remote access | Accepted |
| [ADR-006](design-decisions/adr-006-docker-application-hosting.md) | Docker application hosting | Accepted |
| [ADR-007](design-decisions/adr-007-automated-service-recovery.md) | Automated service recovery | Accepted |
| [ADR-008](design-decisions/adr-008-nginx-proxy-manager.md) | Nginx Proxy Manager | Accepted |
| [ADR-009](design-decisions/adr-009-monitoring-observability.md) | Monitoring and observability | Proposed |
| [ADR-010](design-decisions/adr-010-infrastructure-as-code.md) | Infrastructure as code | Proposed |

## Architectural Design Principles

### Workload Separation

Infrastructure services are separated into dedicated virtual
machines and Linux containers according to their operational
responsibilities.

### Network Segmentation

VLAN-based segmentation establishes logical network boundaries
between infrastructure, trusted endpoints, IoT devices, and
guest devices.

### Compute and Storage Separation

Local virtualization storage is maintained independently
of centralized persistent media storage and NAS-based backups.

### Infrastructure Reliability

Service dependencies, automated recovery mechanisms, and
scheduled backups support infrastructure recoverability.

### Maintainability

Infrastructure documentation and architectural decisions
are maintained through version control to preserve
configuration context and engineering rationale.

### Scalability

Future expansion is evaluated against resource capacity,
operational complexity, infrastructure requirements,
and measured workload utilization.

## Current Architectural Limitations

- Single physical virtualization host
- No compute-level high availability
- Limited physical memory capacity
- Centralized DNS dependency
- Shared NAS failure domain
- No NAS RAID redundancy
- Centralized monitoring pending deployment
- Formal disaster recovery testing pending

These limitations inform future infrastructure improvements
and architectural decisions.

## Planned Architectural Improvements

- Increase virtualization host memory capacity
- Deploy centralized service availability monitoring
- Implement infrastructure metrics and dashboards
- Provision dedicated PostgreSQL infrastructure
- Implement Terraform-based infrastructure provisioning
- Implement Ansible configuration management
- Expand independent backup protection
- Perform documented disaster recovery testing
- Develop isolated networking and security environments

## Documentation Status

- [x] Physical infrastructure architecture
- [x] Logical infrastructure architecture
- [x] High-level infrastructure diagram
- [x] Hardware inventory
- [x] Service inventory
- [x] Architecture decision records
- [x] Architecture documentation navigation

Detailed subsystem documentation and additional technical
diagrams will be maintained within their respective
infrastructure documentation sections.

## Diagram Source

- [High-Level Infrastructure Diagram](diagrams/infrastructure-overview.drawio.svg)
- [Editable Draw.io Source](diagrams/infrastructure-overview.drawio)

## Security Notice

Architecture documentation is sanitized to exclude
sensitive network identifiers, credentials, private keys,
and operational configuration details.

## Navigation

[Return to Main Repository](../README.md)
