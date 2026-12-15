
# Homelab Infrastructure

## Overview

A personal infrastructure engineering environment focused on
the design, deployment, security, automation, reliability,
and maintenance of self-hosted infrastructure.

This project serves as a hands-on environment for applying
enterprise infrastructure principles, evaluating technologies,
developing operational procedures, and documenting architectural
decisions.

The infrastructure is continuously evolving to incorporate
additional automation, observability, database engineering,
network security, and disaster recovery capabilities.

## Infrastructure Overview

![High-Level Infrastructure Architecture](architecture/diagrams/infrastructure-overview.drawio.svg)

The environment utilizes centralized virtualization,
segmented networking, containerized applications,
secure remote connectivity, recursive DNS resolution,
and network-attached storage.

## Engineering Objectives

- Infrastructure and systems architecture
- Network engineering and segmentation
- Virtualization and resource management
- Containerized application deployment
- Infrastructure security and access management
- Infrastructure as code
- Configuration management
- Service reliability and automated recovery
- Monitoring and observability
- Database infrastructure
- Backup and disaster recovery
- Technical documentation and incident management

## Physical Infrastructure

| Component | Hardware | Responsibility |
| --- | --- | --- |
| Compute | HP EliteDesk 800 G4 DM | Centralized virtualization |
| Network Gateway | UniFi Cloud Gateway Fiber | Routing and firewall |
| Wireless Access Point | UniFi U7 Pro XG | Wireless connectivity |
| Managed Switch | UniFi Flex Mini 2.5G | Network switching |
| Network Storage | UGREEN NASync DXP2800 | Persistent data and backups |

## Technology Stack

### Deployed Technologies

| Category | Technologies |
| --- | --- |
| Networking | Ubiquiti UniFi, VLANs |
| Virtualization | Proxmox VE, KVM, LXC |
| Operating Systems | Debian, Linux |
| Containers | Docker, Docker Compose |
| Storage | ZFS, NFS, UGREEN NAS |
| DNS | Pi-hole, Unbound |
| Remote Access | NetBird, WireGuard |
| Reverse Proxy | Nginx Proxy Manager |
| Service Dashboard | Homarr |
| Media Infrastructure | Jellyfin, YAMS |
| Container Management | Portainer |
| Automation | Systemd services and timers |
| Version Control | Git, GitHub |

### Planned Technologies

| Category | Technologies |
| --- | --- |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Availability Monitoring | Uptime Kuma |
| Metrics Collection | Prometheus |
| Visualization | Grafana |
| Database Infrastructure | PostgreSQL |
| Backup Infrastructure | Proxmox Backup Server evaluation |
| CI/CD | Automated infrastructure validation |

## Infrastructure Capabilities

### Network Engineering

- VLAN-based network segmentation
- Centralized routing and firewall administration
- Wired and wireless network integration
- VLAN-aware virtual networking
- Secure remote connectivity

### Virtualization

- Centralized virtual machine management
- Lightweight Linux container deployment
- Workload-specific resource allocation
- Local ZFS storage
- Network storage integration
- Scheduled workload backups

### Infrastructure Services

- Centralized DNS filtering
- Recursive DNS resolution
- Reverse proxy management
- Containerized application hosting
- Centralized service navigation
- Remote network access

### Reliability and Automation

- Explicit service dependency management
- Network storage startup dependencies
- Systemd-based automated service recovery
- Scheduled infrastructure backups
- Incident investigation and corrective actions

## Documentation

| Section | Description |
| --- | --- |
| [Architecture](architecture/) | Physical and logical architecture, inventories, diagrams, and design decisions |
| [Networking](networking/) | Network topology, VLANs, routing, firewall policies, and connectivity |
| [Virtualization](virtualization/) | Proxmox, virtual machines, Linux containers, and resource management |
| [Storage](storage/) | NAS infrastructure, NFS, ZFS, and persistent storage |
| [Containers](containers/) | Docker, Docker Compose, application deployment, and lifecycle management |
| [DNS](dns/) | Pi-hole, Unbound, DNS resolution, and troubleshooting |
| [Security](security/) | Network isolation, remote access, and infrastructure security |
| [Automation](automation/) | Service recovery, configuration management, and infrastructure as code |
| [Databases](databases/) | Planned PostgreSQL infrastructure and database engineering |
| [Observability](observability/) | Planned monitoring, metrics, dashboards, and alerting |
| [Backup and Recovery](backup-and-recovery/) | Backup strategies, retention, restoration, and disaster recovery |
| [Troubleshooting](troubleshooting/) | Infrastructure incidents, diagnostics, corrective actions, and lessons learned |
| [Roadmap](roadmap/) | Infrastructure improvements and future engineering projects |

## Architecture Decision Records

Architectural decisions are documented through Architecture
Decision Records (ADRs).

Each record captures the technical context, decision drivers,
alternatives, selected approach, rationale, trade-offs,
risks, and validation considerations.

The decision records distinguish implemented infrastructure
from proposed architectural improvements.

[View Architecture Decision Records](architecture/design-decisions/)

## Current Infrastructure Status

| Infrastructure Area | Implementation Status |
| --- | --- |
| Network Segmentation | Deployed |
| Virtualization | Deployed |
| Centralized Storage | Deployed |
| DNS Infrastructure | Deployed |
| Container Infrastructure | Deployed |
| Reverse Proxy | Deployed |
| Remote Access | Deployed |
| Automated Service Recovery | Deployed |
| Scheduled Backups | Deployed |
| Comprehensive Disaster Recovery | In Progress |
| Centralized Observability | Planned |
| PostgreSQL Infrastructure | Planned |
| Infrastructure as Code | Planned |
| Configuration Management | Planned |
| CI/CD Automation | Planned |

Implementation status does not imply that all configurations,
security policies, or recovery procedures have completed
formal validation.

## Documentation Progress

- [x] Repository initialization
- [x] Physical infrastructure architecture
- [x] Logical infrastructure architecture
- [x] High-level infrastructure diagram
- [x] Hardware inventory
- [x] Service and resource inventory
- [x] Architecture decision records
- [ ] Detailed networking documentation
- [ ] Virtualization documentation
- [ ] Storage infrastructure documentation
- [ ] Container infrastructure documentation
- [ ] DNS infrastructure documentation
- [ ] Security documentation
- [ ] Automation documentation
- [ ] Backup and recovery documentation
- [ ] Troubleshooting case studies
- [ ] Monitoring and observability implementation
- [ ] PostgreSQL infrastructure implementation
- [ ] Infrastructure as code implementation

## Design Principles

- Security through logical separation and controlled access
- Separation of infrastructure responsibilities
- Resource-efficient workload deployment
- Separation of compute and persistent storage
- Repeatable and maintainable configurations
- Explicit infrastructure dependency management
- Documented architectural trade-offs
- Incremental automation and continuous improvement
- Data-driven infrastructure capacity planning

## Security and Privacy

This repository contains sanitized infrastructure documentation
intended for professional and educational purposes.

Sensitive information, including credentials, private keys,
internal network addresses, hardware identifiers, and detailed
operational configurations, is intentionally excluded.

Operational runbooks and sensitive infrastructure information
are maintained separately.

## Project Status

Active development and continuous improvement.

Infrastructure documentation is updated as configurations
are verified, architectural decisions are made, and new
capabilities are implemented.

## Author

Michael Patterson | MPNodeX

IT Professional focused on infrastructure, virtualization,
networking, cloud technologies, database systems, and automation.
