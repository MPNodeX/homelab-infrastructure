
# NAS Infrastructure

## Overview

The homelab utilizes a UGREEN Network Attached Storage (NAS) appliance as its primary centralized data storage platform.

Storage responsibilities are separated from the Proxmox virtualization host to reduce local storage requirements and centralize persistent data management.

## Hardware Specifications

| Component | Configuration |
| --- | --- |
| Manufacturer | UGREEN |
| Device Type | Network Attached Storage |
| Storage Capacity | 4 TB |
| Storage Media | SSD |
| RAID | Not configured |
| Storage Protocol | NFS |
| Network Placement | Trusted VLAN |

## Infrastructure Responsibilities

The NAS provides centralized storage for:

- Media libraries and application media data.
- Proxmox virtual machine backups.
- Proxmox LXC backups.
- General file storage.

The Proxmox host maintains its operating system and virtualized workload system disks on local storage.

## Architecture Design

The storage architecture separates compute and persistent data responsibilities.

### Compute Layer

The Proxmox host provides:

- Virtual machine execution.
- Linux container execution.
- Operating system storage.
- Application processing.
- Virtual networking.

### Storage Layer

The UGREEN NAS provides:

- Centralized persistent data storage.
- Network-accessible media libraries.
- Virtualization backup destinations.
- Independent storage management.

## Benefits

- Reduced local storage consumption on the virtualization host.
- Centralized management of persistent data.
- Independent compute and storage maintenance.
- Simplified workload migration and recovery.
- Increased storage flexibility.

## Current Limitations

- No RAID redundancy.
- Single NAS appliance.
- Dependence on network connectivity.
- Potential storage availability issues during infrastructure startup.
- No geographic redundancy.

RAID and storage redundancy are separate considerations from backup and disaster recovery.

## Future Improvements

- Evaluate redundant storage configurations.
- Establish additional independent backup destinations.
- Implement storage health monitoring.
- Evaluate higher-speed network connectivity.
- Document NAS restoration procedures.
