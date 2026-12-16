
# MPNodeX | Homelab Infrastructure

## Overview

A self-managed homelab environment focused on infrastructure engineering, network architecture, virtualization, security, automation, database administration, and operational reliability.

This project documents the design, implementation, maintenance, and continuous improvement of an environment built to develop practical infrastructure engineering and solutions architecture skills.

## Project Objectives

- Design segmented and secure network infrastructure.
- Implement virtualization and containerized workloads.
- Separate compute resources from persistent data storage.
- Establish secure remote access.
- Develop backup and disaster recovery strategies.
- Implement infrastructure automation and configuration management.
- Improve system monitoring and observability.
- Document architectural decisions and operational procedures.

## Technology Stack

| Category | Technologies |
| --- | --- |
| Virtualization | Proxmox VE, KVM, LXC |
| Operating Systems | Linux, Debian |
| Networking | UniFi, VLANs, DNS, TCP/IP |
| Storage | UGREEN NAS, NFS, ZFS |
| Containers | Docker, Docker Compose, Portainer |
| DNS | Pi-hole, Unbound |
| Reverse Proxy | Nginx Proxy Manager |
| Remote Access | NetBird, WireGuard |
| Applications | Jellyfin, Homarr |
| Automation | Bash, systemd |
| Documentation | Git, GitHub, Markdown, Draw.io |

## Architecture

The environment uses a single-node Proxmox hypervisor integrated with segmented UniFi networking and centralized NAS storage.

Dedicated virtual machines and Linux containers provide isolated execution environments for network services, remote access, containerized applications, and media workloads.

- [Infrastructure Architecture](architecture/)
- [Network Architecture](networking/)
- [Virtualization Architecture](virtualization/)

## Repository Structure

| Section | Description | Documentation Status |
| --- | --- | --- |
| [Architecture](architecture/) | System design and architectural decisions | Complete |
| [Networking](networking/) | Network topology, segmentation, and traffic management | Complete |
| [Virtualization](virtualization/) | Proxmox, virtual machines, LXC, and resource management | Complete |
| [Storage](storage/) | NAS, NFS, and storage architecture | Upcoming |
| [Containers](containers/) | Docker and application infrastructure | Upcoming |
| [DNS](dns/) | DNS resolution and network-level filtering | Upcoming |
| [Security](security/) | Access controls and security architecture | Upcoming |
| [Automation](automation/) | Service automation and infrastructure-as-code | Upcoming |
| [Databases](databases/) | Database infrastructure and administration | Planned |
| [Observability](observability/) | Monitoring, metrics, and alerting | Planned |
| [Backup and Recovery](backup-and-recovery/) | Backup strategies and disaster recovery | Upcoming |
| [Troubleshooting](troubleshooting/) | Incident analysis and operational troubleshooting | Upcoming |
| [Roadmap](roadmap/) | Infrastructure expansion and future improvements | Upcoming |

## Engineering Principles

- Defense in depth
- Network segmentation
- Workload isolation
- Separation of compute and storage
- Least privilege
- Infrastructure reproducibility
- Operational reliability
- Continuous improvement

## Future Development

- Expanded virtualization resources.
- Dedicated PostgreSQL infrastructure.
- Terraform and Ansible integration.
- CI/CD pipelines.
- Prometheus and Grafana monitoring.
- Automated infrastructure validation.
- Enhanced backup and disaster recovery capabilities.
- Isolated networking and security experimentation environments.
- Local AI and database-backed knowledge retrieval.

## Security and Privacy

This repository contains sanitized infrastructure documentation.

Sensitive information, including credentials, authentication tokens, public IP addresses, private host addressing, and confidential configuration values, is excluded from public documentation.

## Project Status

Active development and continuous improvement.

This environment serves as a practical platform for infrastructure engineering, systems administration, architectural design, and technical experimentation.
