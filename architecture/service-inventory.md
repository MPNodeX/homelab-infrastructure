
# Infrastructure Service Inventory

## Overview

This document maintains an inventory of virtual machines,
Linux containers, infrastructure services, and storage
resources deployed within the homelab.

Workloads are separated according to their responsibilities
to improve maintainability, resource management, security,
and troubleshooting.

## Virtualization Platform

Proxmox VE provides centralized management of virtual
machines and Linux containers.

The infrastructure utilizes KVM-based virtual machines
and LXC-based operating system virtualization.

## Virtual Machine Inventory

| Workload | Allocated Memory | Boot Disk | Purpose |
| --- | --- | --- | --- |
| Web Services | 3 GiB | 20 GiB | Reverse proxy and service dashboard |
| NetBird Gateway | 2 GiB | 12 GiB | Secure remote network access |
| Media Server | 4 GiB | 30 GiB | Containerized media applications |
| Total | 9 GiB | 62 GiB | Virtual machine allocation |

## Linux Container Inventory

| Workload | Platform | Purpose |
| --- | --- | --- |
| Pi-hole | LXC | Centralized DNS filtering and resolution |

## Infrastructure Services

### DNS Services

Deployment platform: Linux container (LXC).

| Service | Responsibility |
| --- | --- |
| Pi-hole | DNS resolution and network-wide filtering |
| Unbound | Recursive DNS resolution |

DNS services are maintained independently of application
workloads.

### Web Services

Deployment platform: Virtual machine.

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Nginx Proxy Manager | Reverse proxy and web service routing |
| Homarr | Centralized infrastructure service dashboard |

Web services are grouped together to centralize application
access and service navigation.

### Remote Access Gateway

Deployment platform: Dedicated virtual machine.

| Service | Responsibility |
| --- | --- |
| NetBird | WireGuard-based secure remote connectivity |

Remote access functionality is isolated from general
application workloads.

### Media Server

Deployment platform: Virtual machine.

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Docker Compose | Container lifecycle management |
| YAMS | Media application deployment framework |
| Jellyfin | Media streaming and management |
| Portainer | Container administration |
| Gluetun | VPN connectivity for configured workloads |
| Sonarr | Television library management |
| Radarr | Movie library management |
| Lidarr | Music library management |
| Bazarr | Subtitle management |
| Prowlarr | Indexer management |
| qBittorrent | Download management |
| SABnzbd | Usenet download management |

Persistent media data is maintained on centralized
network-attached storage.

Containerized applications are logically separated
from the underlying virtualization host.

## Storage Resource Inventory

| Storage Resource | Type | Reported Capacity | Purpose |
| --- | --- | --- | --- |
| Media Storage | NFS | 2 TiB | Centralized media storage |
| Backup Storage | NFS | 1 TiB | Infrastructure backups |
| Local Storage | Directory | 73.1 GiB | Local Proxmox storage |
| Local ZFS | ZFS Pool | 100.3 GiB | Local virtual workload storage |

Reported storage capacities represent logical storage
resources and may overlap with underlying physical storage.

## Resource Management

Virtual machine memory and storage allocations are
configured according to workload responsibilities.

Current virtual machine allocations:

- Total configured VM memory: 9 GiB
- Total configured VM boot disk capacity: 62 GiB
- Virtual machines: 3
- Linux containers: 1

Additional resources are required for Linux containers,
hypervisor operations, filesystem caching, and management
services.

## Infrastructure Dependencies

| Workload | Primary Dependencies |
| --- | --- |
| DNS Services | Network connectivity and Unbound |
| Web Services | Docker, DNS and backend applications |
| Remote Access Gateway | Network and NetBird overlay connectivity |
| Media Server | Docker, DNS, network connectivity and NFS |
| Backup Services | Proxmox and NAS availability |

## Capacity Planning

Future infrastructure expansion includes:

- Increasing physical host memory
- Deploying monitoring and observability services
- Provisioning a dedicated PostgreSQL environment
- Expanding infrastructure automation
- Improving backup and disaster recovery capabilities

## Inventory Verification

Virtual workload and storage inventory information was
collected on December 14, 2026, using the following
read-only Proxmox commands:

- qm list
- pct list
- pvesm status

Application service information is based on existing
deployment documentation.

## Security Notice

Internal IP addresses, workload identifiers, credentials,
VPN configuration details, and sensitive operational
information are excluded from this public inventory.
