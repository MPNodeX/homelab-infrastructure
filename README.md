
# Virtualization Infrastructure

## Overview

The homelab utilizes Proxmox Virtual Environment (VE) as its primary virtualization platform, supporting both KVM virtual machines and Linux containers (LXC).

The environment is designed around workload isolation, resource efficiency, automated startup sequencing, and separation of compute and persistent data storage.

## Virtualization Architecture

![Virtualization Architecture](diagrams/virtualization-overview.svg)

[View Editable Diagram](diagrams/virtualization-overview.drawio)

## Host Specifications

| Component | Specification |
| --- | --- |
| Hardware | HP EliteDesk 800 G4 DM |
| Processor | Intel Core i5-8500 |
| CPU Cores | 6 |
| Memory | 16 GB DDR4 |
| Local Storage | 120 GB SATA SSD |
| Hypervisor | Proxmox VE |
| Local Filesystem | ZFS |
| External Storage | UGREEN NAS via NFS |
| Networking | VLAN-aware Linux bridge |

## Virtualized Workloads

| Workload | Type | CPU | Memory | Boot Storage |
| --- | --- | --- | --- | --- |
| Pi-hole | LXC | 1 core | 1 GB | 8 GB |
| NetBird Gateway | VM | 2 vCPU | 2 GB | 12 GB |
| Web Services | VM | 2 vCPU | 3 GB | 20 GB |
| Media Server | VM | 3 vCPU | 4 GB | 30 GB |

## Technical Documentation

| Document | Description |
| --- | --- |
| [Proxmox Host](proxmox.md) | Hypervisor configuration and host specifications |
| [Virtual Machine Design](virtual-machine-design.md) | VM configuration and workload isolation |
| [LXC Infrastructure](lxc-infrastructure.md) | Lightweight container architecture |
| [Virtual Networking](virtual-networking.md) | Virtual bridges and VLAN integration |
| [Host Storage](host-storage.md) | ZFS, local storage, and NFS integration |
| [Resource Management](resource-management.md) | CPU and memory allocation strategies |
| [Maintenance and Validation](maintenance-and-validation.md) | Operational checks and maintenance procedures |
| [Diagrams](diagrams/) | Virtualization architecture diagrams |

## Design Principles

- Workload isolation through dedicated virtual machines and containers.
- Efficient allocation of compute resources.
- Separation of system disks and application data.
- Automated startup and shutdown sequencing.
- Centralized network-attached storage.
- Documented maintenance and recovery procedures.
- Reproducible infrastructure configurations.

## Current Limitations

- Single-node virtualization environment.
- Limited physical memory capacity.
- No hypervisor-level high availability.
- Dependence on external NAS availability for NFS-backed workloads.

## Planned Improvements

- Expand physical memory capacity.
- Implement centralized infrastructure monitoring.
- Evaluate Proxmox Backup Server.
- Introduce infrastructure-as-code and configuration management.
- Expand virtualization capacity for database and networking labs.
