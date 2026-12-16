
# MPNodeX | Homelab Infrastructure

A self-managed infrastructure engineering environment focused on virtualization, network architecture, security, automation, operational reliability, and database engineering.

This repository documents the architecture, implementation, engineering decisions, operational procedures, and continuous improvement of a practical homelab environment.

## Infrastructure Overview

![Virtualization Architecture](virtualization/diagrams/virtualization-overview.drawio.svg)

The environment utilizes Proxmox VE for virtualization, UniFi for segmented networking, and centralized NAS storage for persistent data and workload backups.

Dedicated virtual machines and Linux containers provide isolated environments for network services, remote access, application hosting, and supporting infrastructure services.

## Core Technical Skills

- Infrastructure engineering and architecture
- Linux system administration
- Proxmox virtualization and Linux containers
- Network segmentation and VLAN management
- DNS infrastructure and recursive resolution
- Docker and Docker Compose
- Network-attached storage and NFS
- Firewall policies and secure remote access
- Bash and systemd automation
- Infrastructure troubleshooting and recovery
- Database administration and architecture
- Infrastructure documentation and change management

## Implemented Technology Stack

| Category | Technologies |
| --- | --- |
| Virtualization | Proxmox VE, KVM, LXC |
| Operating Systems | Linux, Debian |
| Networking | UniFi, VLANs, TCP/IP |
| Storage | UGREEN NAS, NFS, ZFS |
| Containers | Docker, Docker Compose, Portainer |
| DNS | Pi-hole, Unbound |
| Remote Access | NetBird, WireGuard |
| Reverse Proxy | Nginx Proxy Manager |
| Automation | Bash, systemd |
| Backup | Proxmox vzdump, Zstandard |
| Documentation | Git, GitHub, Markdown, Draw.io |

## Infrastructure Documentation

| Section | Description |
| --- | --- |
| [Architecture](architecture/) | System design, diagrams, and architectural decision records |
| [Networking](networking/) | Network topology, segmentation, and connectivity |
| [Virtualization](virtualization/) | Proxmox, KVM workloads, LXC, and resource management |
| [Storage](storage/) | NAS, NFS, storage allocation, and dependencies |
| [Containers](containers/) | Docker architecture and application hosting |
| [DNS](dns/) | Centralized DNS, filtering, and recursive resolution |
| [Security](security/) | Network isolation, access control, and remote connectivity |
| [Automation](automation/) | Startup orchestration, recovery automation, and IaC plans |
| [Databases](databases/) | Planned PostgreSQL and knowledge retrieval architecture |
| [Observability](observability/) | Planned monitoring, metrics, logging, and alerting |
| [Backup and Recovery](backup-and-recovery/) | Backup architecture and disaster recovery procedures |
| [Troubleshooting](troubleshooting/) | Documented incidents and technical investigations |
| [Roadmap](roadmap/) | Prioritized infrastructure development projects |

## Engineering Case Studies

Selected operational incidents demonstrate practical troubleshooting and infrastructure improvement.

| Case Study | Engineering Focus |
| --- | --- |
| [NFS Startup Failure](troubleshooting/incident-nfs-startup-failure.md) | Storage dependencies, systemd, and automated recovery |
| [Docker DNS Failure](troubleshooting/incident-docker-dns-failure.md) | Layered diagnostics and container networking |
| [VLAN Connectivity](troubleshooting/incident-vlan-connectivity.md) | Virtual networking and network segmentation |
| [AirPlay Connectivity](troubleshooting/incident-airplay-connectivity.md) | Cross-VLAN communication and service discovery |
| [NetBird Enrollment](troubleshooting/incident-netbird-enrollment.md) | Remote access and routing dependencies |

## Engineering Principles

- Defense in depth and least privilege.
- Separation of infrastructure responsibilities.
- Workload and network isolation.
- Dependency-aware service management.
- Infrastructure reproducibility.
- Evidence-based troubleshooting.
- Controlled configuration changes.
- Operational reliability and continuous improvement.

## Active Development

| Project | Status |
| --- | --- |
| Infrastructure reliability and recovery testing | In Progress |
| Physical memory expansion | Planned |
| Uptime Kuma, Prometheus, and Grafana | Planned |
| Proxmox Backup Server | Under Evaluation |
| PostgreSQL infrastructure | Planned |
| Terraform and Ansible | Planned |
| Infrastructure CI/CD | Planned |
| Local AI with PostgreSQL, pgvector, and MCP | Planned |
| Isolated networking and security labs | Planned |

See the [Infrastructure Roadmap](roadmap/) for detailed development priorities.

## AI Governance

Future AI integration will focus on authorized read-only information retrieval, infrastructure analysis, and troubleshooting assistance.

AI systems will not be granted autonomous permissions to modify databases, deploy infrastructure, execute remediation, or alter security configurations.

All infrastructure changes will remain subject to authorized administrative processes.

## Security and Documentation

Public documentation is designed to exclude sensitive credentials, authentication keys, private infrastructure identifiers, and confidential configuration information.

Implemented capabilities are distinguished from proposed architecture and future development projects.

## Project Status

Active development.

This repository is a living technical record of infrastructure engineering, architecture decisions, operational experience, and ongoing professional development.
