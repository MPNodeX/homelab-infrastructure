
# Storage Layout

## Overview

The homelab implements a distributed storage architecture consisting of local hypervisor storage and centralized network-attached storage.

Storage allocation is based on workload requirements, operational dependencies, and data persistence.

## Local Hypervisor Storage

| Component | Configuration |
| --- | --- |
| Physical Disk | Kingston 120 GB SATA SSD |
| Filesystem | ZFS |
| ZFS Pool | rpool |
| Reported Pool Capacity | 109 GiB |
| Purpose | Host operating system and virtualized workload storage |

## Proxmox Storage Configuration

| Storage | Type | Purpose |
| --- | --- | --- |
| local | Directory | Local Proxmox-managed files |
| local-zfs | ZFS | Virtual machine and container disks |
| JellyFin_Storage | NFS | Network-attached media storage |
| ProxMox_Backups | NFS | Virtualization backups |

## Virtualized Workload Storage

| Workload | Allocated System Disk |
| --- | --- |
| Pi-hole | 8 GiB |
| NetBird Gateway | 12 GiB |
| Web Services | 20 GiB |
| Media Server | 30 GiB |
| Total | 70 GiB |

Allocated virtual disk capacity does not necessarily represent actual physical storage consumption.

## Network Storage Allocation

| Storage Destination | Reported Capacity | Purpose |
| --- | --- | --- |
| Media Storage | 2 TiB | Centralized media data |
| Backup Storage | 1 TiB | Virtual machine and container backups |

Reported NFS capacities represent storage available through the configured exports and do not independently confirm physical disk allocation.

## Data Placement Strategy

| Data Type | Storage Location |
| --- | --- |
| Proxmox operating system | Local SSD |
| Virtual machine operating systems | Local ZFS |
| LXC root filesystems | Local ZFS |
| Application media libraries | UGREEN NAS |
| Proxmox workload backups | UGREEN NAS |

## Design Considerations

- Maintain operating system responsiveness through local SSD storage.
- Avoid unnecessary duplication of large media libraries.
- Centralize backup storage outside the virtualization host.
- Separate application execution from bulk data storage.
- Monitor local storage consumption to prevent capacity exhaustion.

## Current Limitations

The local SSD primarily supports infrastructure and operating system requirements.

Large persistent datasets are stored externally to accommodate the limited local disk capacity.

The current architecture does not provide redundant physical storage for the Proxmox host or NAS.
