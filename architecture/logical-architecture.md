
# Logical Infrastructure Architecture

## Overview

The homelab implements a segmented network architecture with centralized virtualization, containerized application hosting, recursive DNS resolution, network-attached storage, and secure remote access.

The architecture emphasizes separation of responsibilities, infrastructure maintainability, security, and service reliability.

## Architecture Diagram

![High-Level Infrastructure Architecture](diagrams/infrastructure-overview.drawio.svg)

## Network Architecture

Network infrastructure is managed through UniFi, which provides routing, VLAN segmentation, firewall policies, and centralized network administration.

### Network Segmentation

| Network | Purpose |
| --- | --- |
| Core | Core network infrastructure |
| Trusted | Trusted endpoints, servers, and infrastructure services |
| IoT | Internet-connected devices requiring restricted access |
| Guest | Isolated guest connectivity |
| Surveillance | Dedicated surveillance network (planned) |

Network segmentation is intended to reduce unnecessary lateral communication and establish security boundaries between different device categories.

## Virtualization Architecture

Proxmox VE serves as the centralized virtualization platform.

A VLAN-aware virtual network bridge allows virtual workloads to integrate with the physical network infrastructure.

Workloads are logically separated according to their responsibilities.

| Workload | Responsibility |
| --- | --- |
| DNS Services | DNS resolution and filtering |
| Web Services VM | Reverse proxy and centralized service dashboard |
| Media Server VM | Containerized media applications |
| Remote Access Gateway VM | Secure remote network connectivity |

## DNS Architecture

Pi-hole provides centralized DNS filtering and forwards recursive resolution requests to Unbound.

Unbound performs recursive DNS resolution, reducing dependency on centralized public DNS resolvers.

### Logical Resolution Flow

Client → Pi-hole → Unbound → DNS Hierarchy

## Reverse Proxy Architecture

Nginx Proxy Manager provides centralized reverse proxy functionality for configured internal web applications.

The reverse proxy separates client-facing service access from backend application endpoints.

Homarr provides a centralized dashboard for accessing self-hosted services.

## Remote Access Architecture

NetBird provides secure remote connectivity through a WireGuard-based overlay network.

A dedicated gateway workload supports remote access to authorized internal resources.

Remote connectivity and reverse proxy functionality are maintained as separate architectural responsibilities.

## Container Architecture

Docker and Docker Compose provide application isolation and container lifecycle management.

Containerized workloads include media services, application management tools, reverse proxy services, and infrastructure dashboards.

Persistent application data is maintained separately from container lifecycles where applicable.

## Storage Architecture

The UGREEN NAS provides centralized network-attached storage through NFS.

Primary storage consumers include:

- Media server workloads
- Proxmox virtual machine backups

Separating compute from persistent storage simplifies storage management and workload recovery while introducing network storage dependencies.

## Service Dependencies

| Service | Primary Dependencies |
| --- | --- |
| Pi-hole | Network connectivity, Unbound |
| Unbound | Network and upstream DNS connectivity |
| Nginx Proxy Manager | Network connectivity, backend services |
| NetBird | Network connectivity, overlay network services |
| Media workloads | Docker, network connectivity, NFS storage |
| Proxmox backups | Network connectivity, NAS availability |

## Infrastructure Resilience

Service reliability is improved through:

- Scheduled virtual machine backups
- Explicit service dependency management
- Automated service recovery using systemd
- Separation of application and persistent storage
- Logical workload isolation

## Architectural Limitations

- Single virtualization host
- Centralized DNS introduces a potential single point of failure
- Network storage introduces availability dependencies
- Centralized monitoring and alerting are pending deployment
- Compute-level high availability is not currently implemented

## Planned Architectural Improvements

- Centralized monitoring with Prometheus and Grafana
- Service availability monitoring with Uptime Kuma
- Dedicated PostgreSQL infrastructure
- Infrastructure as code using Terraform
- Configuration management using Ansible
- Enhanced backup and disaster recovery capabilities
- Dedicated network security testing environment

## Security Notice

This document represents a sanitized logical overview. Actual network addresses, credentials, firewall configurations, and sensitive operational information are excluded.
