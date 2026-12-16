
# Storage Infrastructure

## Overview

The homelab implements a distributed storage architecture that separates virtualization workloads from centralized persistent data storage.

Proxmox VE utilizes local SSD storage for its operating system, virtual machines, and Linux containers, while a UGREEN NAS provides network-accessible media and backup storage.

## Storage Hardware

| Component | Configuration |
| --- | --- |
| Hypervisor Storage | Kingston 120 GB SATA SSD |
| Hypervisor Filesystem | ZFS |
| NAS Manufacturer | UGREEN |
| NAS Storage Capacity | 4 TB SSD |
| Network Storage Protocol | NFS |
| NAS RAID Configuration | Not configured |

## Storage Architecture

| Storage Layer | Responsibility |
| --- | --- |
| Local SSD | Hypervisor operating system |
| Local ZFS | Virtual machine and container disks |
| Network Media Storage | Persistent media libraries |
| Network Backup Storage | Proxmox workload backups |

## Network Storage Configuration

| Storage Identifier | Type | Reported Capacity |
| --- | --- | --- |
| JellyFin_Storage | NFS | 2 TiB |
| ProxMox_Backups | NFS | 1 TiB |

## Technical Documentation

| Document | Description |
| --- | --- |
| [NAS Infrastructure](nas-infrastructure.md) | NAS configuration and infrastructure responsibilities |
| [Storage Layout](storage-layout.md) | Storage allocation and data placement |
| [NFS Integration](nfs-integration.md) | Network filesystem connectivity and integration |
| [Storage Dependencies](storage-dependencies.md) | Startup sequencing, dependency management, and automated recovery |
| [Backup Storage](backup-storage.md) | Backup destinations, retention, and recovery considerations |

## Reliability and Recovery

The storage architecture incorporates automated workload startup, explicit application storage dependencies, and systemd-based media service recovery.

Virtualization backups are stored externally on the NAS to separate backup data from the local hypervisor disk.

## Architectural Principles

- Separation of compute and persistent data.
- Centralized storage management.
- Efficient storage allocation.
- Independent compute and storage maintenance.
- Automated dependency recovery.
- Documented backup and restoration procedures.

## Current Limitations

- Single NAS appliance.
- No physical storage redundancy.
- Dependence on network connectivity.
- No independent off-site backup destination.
- Limited local hypervisor storage capacity.

## Planned Improvements

- Centralized storage monitoring and alerting.
- Independent secondary backup storage.
- Evaluation of Proxmox Backup Server.
- Storage redundancy assessment.
- Backup verification and restoration testing.
- Higher-speed network connectivity evaluation.

## Related Documentation

- [Infrastructure Architecture](../architecture/)
- [Network Infrastructure](../networking/)
- [Virtualization Infrastructure](../virtualization/)
