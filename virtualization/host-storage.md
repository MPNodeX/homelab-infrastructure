
# Proxmox Host Storage Architecture

## Overview

The Proxmox virtualization platform utilizes
local solid-state storage and centralized
network-attached storage.

The storage architecture separates virtual
workload operating systems from large persistent
media datasets and infrastructure backups.

## Design Objectives

- Efficient utilization of local storage
- Centralized virtual workload storage management
- Separation of compute and persistent data
- Network-attached storage integration
- Independent backup destinations
- Storage capacity planning
- Infrastructure recoverability

## Physical Storage Hardware

| Component | Configuration |
| --- | --- |
| Manufacturer | Kingston |
| Model | SV300S37A120G |
| Storage Type | SATA SSD |
| Advertised Capacity | 120 GB |
| OS-Reported Capacity | 111.8 GiB |
| Physical Local Drive Count | 1 |

The physical SSD provides the underlying
storage for the virtualization host and
locally maintained virtual workloads.

## Storage Architecture

The environment utilizes two primary
storage approaches.

### Local Storage

Local storage supports:

- Proxmox operating system
- Virtual workload boot disks
- Linux container root filesystems
- Local infrastructure software
- Hypervisor management resources

### Network Storage

The UGREEN NAS provides:

- Centralized persistent media storage
- Proxmox workload backup storage
- Shared network filesystem connectivity

This architecture reduces demand on the
local physical SSD while introducing
network storage dependencies.

## ZFS Storage Architecture

ZFS provides integrated filesystem and logical
storage management capabilities.

Proxmox utilizes a local ZFS storage backend
for virtual infrastructure.

Relevant ZFS capabilities include:

- Dataset and volume management
- Data integrity checking
- Snapshot capabilities
- Storage capacity reporting
- Filesystem caching
- Storage health reporting

The use of ZFS does not independently
provide physical disk redundancy.

## Verified ZFS Pool Configuration

| Attribute | Measurement |
| --- | --- |
| Pool Name | rpool |
| Reported Pool Size | 109 GiB |
| Allocated Capacity | 33.4 GiB |
| Unallocated Capacity | 75.6 GiB |
| Allocation Percentage | Approximately 30.6% |
| Pool Health | ONLINE |

Measurements were collected during
December 2026 using the zpool list utility.

The ONLINE state represents the reported
pool health at the time of inspection.

Detailed device health, checksum errors,
pool topology, and scrub history were
not inspected during this review.

## Proxmox Storage Resource Inventory

| Resource | Backend | Reported Capacity |
| --- | --- | --- |
| Local Storage | Directory | 73.1 GiB |
| Local ZFS | ZFS | 100.3 GiB |
| Media Storage | NFS | 2 TiB |
| Backup Storage | NFS | 1 TiB |

These measurements were collected through
the Proxmox storage management interface
during the earlier infrastructure inventory.

Logical storage resources may share
underlying physical capacity.

The reported capacities should not be
added together to calculate total physical
storage capacity.

## Storage Utilization Baseline

| Resource | Reported Utilization |
| --- | --- |
| Local Storage | 1.17% |
| Local ZFS | 27.98% |
| Media Storage | 1.51% |
| Backup Storage | 20.92% |

These values represent the earlier
point-in-time Proxmox storage inventory.

They may differ from subsequent ZFS pool
measurements due to changes in usage
and differences in storage accounting.

## Local Directory Storage

The directory storage backend provides
a filesystem-based storage resource
managed through Proxmox.

Its permitted content types depend on
the configured storage settings.

Typical Proxmox directory storage content
may include ISO images, container templates,
and other supported file-based resources.

The exact configured content types were
not inspected during this review.

## Local ZFS Storage

The local ZFS backend provides storage
for virtual infrastructure resources.

The DNS Linux container has a verified
ZFS-backed root filesystem.

ZFS storage can provide virtual machine
disk volumes and container filesystems.

Configured virtual disk capacities do not
necessarily represent actual allocated
physical disk capacity.

## Virtual Workload Storage Allocation

| Workload | Configured Disk Capacity |
| --- | --- |
| Web Services VM | 20 GiB |
| NetBird Gateway VM | 12 GiB |
| Media Server VM | 30 GiB |
| DNS Container | 8 GiB |
| Total | 70 GiB |

The combined workload disk capacity represents
configured virtual storage allocations.

Actual physical storage consumption depends
on the storage backend, filesystem behavior,
written data, and allocation settings.

## Network Storage Integration

Proxmox has two active NFS storage resources
associated with the centralized NAS.

### Media Storage

The media storage resource provides
centralized access to persistent media data.

The media server also accesses its required
persistent media directory through an
NFS mount within the guest operating system.

### Backup Storage

The backup storage resource provides
a destination for scheduled Proxmox
virtual machine and container backups.

Separating backup storage from the
physical virtualization host improves
recovery options following host failure.

The NAS remains a shared local infrastructure
dependency and is not an independent
off-site backup destination.

## Storage Dependency Management

Storage-dependent applications require
appropriate startup and recovery behavior.

Previous infrastructure issues demonstrated
that network availability does not always
coincide with NFS mount availability.

Existing reliability mechanisms include:

- Docker storage dependency configuration
- Systemd-based startup ordering
- Automated service recovery timers
- Scheduled infrastructure backups

The detailed NFS failure investigation and
recovery configuration are maintained
within storage and automation documentation.

## Storage Availability and Redundancy

The virtualization host utilizes a single
physical local SSD.

The NAS does not currently implement
RAID redundancy.

| Risk | Potential Impact |
| --- | --- |
| Local SSD Failure | Hypervisor and virtual workload storage loss |
| ZFS Pool Capacity Exhaustion | Workload storage allocation failures |
| NAS Failure | Media and backup storage unavailability |
| Network Failure | NFS connectivity interruption |
| Filesystem Corruption | Potential application or data failure |
| Backup Failure | Reduced infrastructure recovery capability |

Storage availability and data recoverability
are separate operational concerns.

Snapshots, filesystem integrity mechanisms,
and backups provide different forms of
protection.

## Storage Monitoring

Relevant read-only storage inspection
commands include:

    lsblk -d -o NAME,SIZE,MODEL,TRAN,ROTA
    pvesm status
    zpool list -o name,size,alloc,free,health
    zpool status
    zfs list
    df -hT

Storage diagnostics should account for
physical device capacity, pool allocation,
filesystem usage, logical storage resources,
and application data growth.

Sensitive device identifiers and raw private
configuration output should be removed
before publication.

## Capacity Planning

The local ZFS pool currently reports
approximately 30.6% allocated capacity.

Future workload deployment should account for:

- Guest operating system growth
- Application configuration data
- Virtual disk allocation
- Snapshot retention
- Log growth
- Database storage requirements
- Monitoring metrics retention
- ZFS capacity requirements

Reported pool free space does not necessarily
represent space available for every new
workload or dataset.

Capacity decisions should be based on
actual storage usage and operational
requirements.

## Validation

Storage architecture was reviewed during
the December 2026 infrastructure inventory.

Verification commands included:

- lsblk
- pvesm status
- zpool list

The review confirmed the physical SSD,
local storage resources, ZFS pool health,
pool allocation, and configured NFS
storage integration.

Physical disk health, scrub history,
storage performance, and formal recovery
testing remain separate validation activities.

## Future Improvements

- Establish historical storage utilization baselines.
- Monitor ZFS pool health.
- Review disk health and scrub results.
- Establish storage performance measurements.
- Monitor NFS availability.
- Evaluate independent backup storage.
- Perform documented storage recovery testing.
- Evaluate future compute storage expansion.

## References

- [Proxmox VE Storage Documentation](https://pve.proxmox.com/pve-docs/)
- [OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/)
- [Proxmox Infrastructure](proxmox.md)
- [Storage Infrastructure](../storage/)
- [Backup and Disaster Recovery](../backup-and-recovery/)
- [ADR-003: Compute and Storage Separation](../architecture/design-decisions/adr-003-nfs-compute-storage-separation.md)
- [ADR-007: Automated Service Recovery](../architecture/design-decisions/adr-007-automated-service-recovery.md)

## Security Notice

Actual NAS addresses, network filesystem
export paths, hardware serial numbers,
credentials, and private storage
configurations are excluded.
