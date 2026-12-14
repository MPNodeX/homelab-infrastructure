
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

### Virtualization Host Capacity

| Resource | Specification |
| --- | --- |
| Processor | Intel Core i5-8500 |
| Physical CPU Cores | 6 |
| Logical CPU Threads | 6 |
| Installed Memory | 16 GiB |
| Local Storage | 120 GB SATA SSD |
| Storage Backend | ZFS |
| Network Controller | Intel I219-LM |

## Virtual Machine Inventory

| Workload | vCPU | Memory | Boot Disk | Purpose |
| --- | --- | --- | --- | --- |
| Web Services | 2 | 3 GiB | 20 GiB | Reverse proxy and service dashboard |
| NetBird Gateway | 2 | 2 GiB | 12 GiB | Secure remote network access |
| Media Server | 3 | 4 GiB | 30 GiB | Containerized media applications |
| **Total** | **7** | **9 GiB** | **62 GiB** | |

### Virtual Machine Configuration

All virtual machines utilize:

- KVM virtualization
- Linux guest operating systems
- Single virtual CPU socket
- x86-64-v2-AES virtual CPU model
- Workload-specific resource allocation

Virtual machines provide independent operating system
environments and separate infrastructure responsibilities.

## Linux Container Inventory

| Component | Configuration |
| --- | --- |
| Workload | Pi-hole |
| Virtualization Type | LXC |
| Operating System | Debian |
| CPU Allocation | 1 core |
| Memory Allocation | 1 GiB |
| Root Filesystem | 8 GiB |
| Swap Allocation | 512 MiB |
| Storage Backend | ZFS |
| Security Model | Unprivileged container |
| Purpose | DNS filtering and recursive resolution |

### Container Design Considerations

Pi-hole and Unbound operate within a dedicated Linux
container to provide lightweight DNS infrastructure.

Operating system-level virtualization reduces resource
overhead compared to a dedicated virtual machine.

The unprivileged container provides additional isolation
by mapping container user privileges to unprivileged
host users.

## Infrastructure Services

### DNS Services

Deployment platform: Debian Linux container (LXC).

| Service | Responsibility |
| --- | --- |
| Pi-hole | DNS resolution and network-wide filtering |
| Unbound | Recursive DNS resolution |

DNS services are maintained independently of application
workloads to provide centralized name resolution.

#### Design Considerations

- Lightweight resource allocation
- Centralized DNS management
- Recursive DNS resolution
- Network-wide DNS filtering
- Separation from application workloads

### Web Services

Deployment platform: Dedicated virtual machine.

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Nginx Proxy Manager | Reverse proxy and web service routing |
| Homarr | Centralized infrastructure service dashboard |

Web services are grouped together to centralize application
access and service navigation.

#### Design Considerations

- Centralized reverse proxy management
- Simplified internal web service access
- Separation of frontend and backend services
- Centralized application navigation
- Containerized application deployment

### Remote Access Gateway

Deployment platform: Dedicated virtual machine.

| Service | Responsibility |
| --- | --- |
| NetBird | WireGuard-based secure remote connectivity |

Remote access functionality is isolated from general
application workloads.

#### Design Considerations

- Encrypted remote connectivity
- Dedicated remote access workload
- Access to authorized internal resources
- Separation of remote access and reverse proxy services
- Policy-based access management

### Media Server

Deployment platform: Dedicated virtual machine.

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Docker Compose | Declarative container configuration and lifecycle management |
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

#### Design Considerations

- Containerized application deployment
- Centralized persistent media storage
- Network-based storage integration
- Separation of application and media data
- VPN connectivity for designated workloads
- Automated service recovery
- Simplified application maintenance

## Storage Resource Inventory

| Storage Resource | Type | Reported Capacity | Purpose |
| --- | --- | --- | --- |
| Media Storage | NFS | 2 TiB | Centralized media storage |
| Backup Storage | NFS | 1 TiB | Infrastructure backups |
| Local Storage | Directory | 73.1 GiB | Local Proxmox storage |
| Local ZFS | ZFS Pool | 100.3 GiB | Local virtual workload storage |

Reported storage capacities represent logical storage
resources and may overlap with underlying physical storage.

### Storage Utilization Baseline

Measurements collected on December 14, 2026.

| Storage Resource | Utilization | Status |
| --- | --- | --- |
| Media Storage | 1.51% | Active |
| Backup Storage | 20.92% | Active |
| Local Storage | 1.17% | Active |
| Local ZFS | 27.98% | Active |

These measurements represent a point-in-time snapshot
rather than historical storage utilization trends.

### Storage Architecture

Local ZFS storage supports virtual machine disks and
Linux container filesystems.

Network-attached storage provides persistent media
storage and a centralized infrastructure backup destination.

Separating compute resources from persistent media storage
reduces dependency on local virtualization host capacity.

RAID redundancy is not currently implemented on the NAS.

## Resource Management

### Combined Workload Allocation

| Workload | Platform | CPU | Memory | Disk |
| --- | --- | --- | --- | --- |
| Web Services | VM | 2 | 3 GiB | 20 GiB |
| NetBird Gateway | VM | 2 | 2 GiB | 12 GiB |
| Media Server | VM | 3 | 4 GiB | 30 GiB |
| Pi-hole | LXC | 1 | 1 GiB | 8 GiB |
| **Total** | | **8** | **10 GiB** | **70 GiB** |

### Configured Resource Allocation

| Resource | Host Capacity | Workload Allocation |
| --- | --- | --- |
| CPU Cores | 6 | 8 virtual cores |
| Memory | 16 GiB | 10 GiB |
| Local Physical Storage | 120 GB | 70 GiB configured workload disks |

### CPU Allocation

The infrastructure utilizes a configured CPU allocation
ratio of approximately 1.33:1.

Virtual CPU scheduling allows multiple workloads to share
available physical CPU resources.

Configured CPU allocation does not represent simultaneous
processor utilization.

CPU overcommitment allows more flexible resource allocation
provided concurrent workload demand remains manageable.

### Memory Allocation

Approximately 62.5% of installed physical memory is
assigned to virtual machines and Linux containers.

Remaining physical memory capacity must accommodate:

- Hypervisor operations
- ZFS filesystem caching
- Infrastructure management services
- Operating system processes
- Future workload expansion

Configured memory allocation does not represent actual
memory consumption.

### Storage Allocation

Virtual workloads utilize 70 GiB of configured boot disk
and root filesystem capacity.

Configured virtual disk capacity does not necessarily
represent actual physical storage consumption.

Persistent media data and infrastructure backups are
maintained on network-attached storage.

## Infrastructure Dependencies

| Workload | Primary Dependencies |
| --- | --- |
| DNS Services | Network connectivity and Unbound |
| Web Services | Docker, DNS and backend applications |
| Remote Access Gateway | Network and NetBird overlay connectivity |
| Media Server | Docker, DNS, network connectivity and NFS |
| Backup Services | Proxmox and NAS availability |

### Dependency Management

Service availability depends on the availability of
underlying infrastructure components.

Dependency management is particularly important for
containerized workloads utilizing network-attached storage.

Existing reliability improvements include:

- Explicit Docker startup dependencies
- NFS storage availability requirements
- Systemd-based service recovery
- Automated recovery timers
- Scheduled infrastructure backups

These mechanisms reduce the need for manual intervention
during certain infrastructure startup and recovery scenarios.

## Infrastructure Availability

All three virtual machines and the Pi-hole Linux container
were running at the time of inventory collection.

All configured Proxmox storage resources reported an
active status.

### Current Limitations

- Single physical virtualization host
- Single physical host network interface
- Limited physical memory capacity
- Shared network storage dependencies
- No NAS RAID redundancy
- No compute-level high availability
- Centralized DNS dependency
- Centralized monitoring pending deployment

## Capacity Planning

Future infrastructure expansion includes:

- Increasing physical memory capacity
- Deploying Uptime Kuma for service availability monitoring
- Deploying Prometheus for infrastructure metrics
- Implementing Grafana monitoring dashboards
- Establishing historical resource utilization baselines
- Provisioning a dedicated PostgreSQL environment
- Expanding infrastructure automation
- Implementing Terraform infrastructure as code
- Implementing Ansible configuration management
- Improving backup and disaster recovery capabilities

Future resource allocation decisions will be informed
by measured workload utilization rather than configured
resource capacity alone.

## Inventory Verification

Virtual workload and storage inventory information was
collected on December 14, 2026, using the following
read-only Proxmox commands:

| Command | Purpose |
| --- | --- |
| `qm list` | Virtual machine inventory |
| `pct list` | Linux container inventory |
| `pvesm status` | Storage resource inventory |
| `qm config` | Virtual machine resource configuration |
| `pct config` | Linux container resource configuration |

Application service information is based on existing
deployment documentation and will be verified individually
during detailed subsystem documentation.

Resource allocation and storage utilization measurements
will be updated as infrastructure changes are implemented.

## Related Documentation

- [Physical Infrastructure Architecture](physical-architecture.md)
- [Logical Infrastructure Architecture](logical-architecture.md)
- [Hardware Inventory](hardware-inventory.md)
- [Infrastructure Diagrams](diagrams/)
- [Virtualization](../virtualization/)
- [Container Infrastructure](../containers/)
- [Storage Infrastructure](../storage/)
- [DNS Infrastructure](../dns/)
- [Infrastructure Security](../security/)
- [Monitoring and Observability](../observability/)
- [Backup and Disaster Recovery](../backup-and-recovery/)

## Security Notice

Internal IP addresses, MAC addresses, workload identifiers,
credentials, VPN configuration details, and sensitive
operational information are intentionally excluded from
this public inventory.
