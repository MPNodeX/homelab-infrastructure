
# Infrastructure Backup Strategy

## Overview

The homelab utilizes centralized NAS-backed storage to protect virtualized workloads and support infrastructure recovery.

The backup strategy separates workload backups from the local Proxmox system disk and establishes a foundation for additional independent backup protection.

## Backup Infrastructure

| Component | Configuration |
| --- | --- |
| Backup Platform | Proxmox VE |
| Backup Destination | UGREEN NAS |
| Storage Protocol | NFS |
| Backup Storage Capacity | 1 TiB reported |
| Storage Identifier | ProxMox_Backups |
| Compression | Zstandard, previously reported |

## Backup Coverage

| Infrastructure Component | Protection Method | Status |
| --- | --- | --- |
| Proxmox Virtual Machines | Virtual machine backups | Backup configuration established |
| Pi-hole LXC | Container backup | Previous successful backup recorded |
| Proxmox Host Configuration | Configuration export | Validation required |
| UniFi Configuration | Configuration backup | Coverage review required |
| NAS Persistent Data | Independent data backup | Planned |
| Docker Configuration | Compose and application data backups | Coverage review required |
| NetBird Configuration | Configuration backup | Planned validation |
| PostgreSQL | Database-native backups | Future project |

## Retention Policy

The previously configured retention policy is:

| Retention Category | Recovery Points |
| --- | --- |
| Daily | 7 |
| Weekly | 3 |
| Monthly | 4 |

Active backup job and pruning settings require periodic verification.

Retention rules preserve available recovery points and do not independently establish backup execution frequency.

## Backup Design Principles

- Maintain backups separately from primary compute storage.
- Protect both workload data and infrastructure configuration.
- Maintain multiple recovery points.
- Validate backup execution.
- Perform periodic restoration testing.
- Protect backup credentials.
- Monitor backup storage capacity.

## Backup Architecture

Proxmox Virtualized Workloads
    |
Proxmox Backup Process
    |
NFS Network Connectivity
    |
UGREEN NAS Backup Storage

## Backup Failure Domains

The current architecture protects workload backups from failure of the local Proxmox SSD.

However, the UGREEN NAS remains a shared storage failure domain for media data and virtualization backups.

A failure of the NAS could affect both persistent media data and available workload backups.

## Proposed 3-2-1 Backup Architecture

| Requirement | Current Status |
| --- | --- |
| Three copies of important data | Not fully implemented |
| Two independent storage media or devices | Partially addressed |
| One off-site copy | Not implemented |

The existing backup environment does not yet constitute a complete 3-2-1 backup strategy.

## Backup Validation

Backup validation should confirm:

- Scheduled jobs execute successfully.
- Backup archives are accessible.
- Retention policies operate as intended.
- Backup destination capacity remains sufficient.
- Protected workloads can be restored.
- Externally mounted application data is protected separately.

## Future Improvements

- Independent secondary backup destination.
- Off-site backup protection.
- Automated backup result monitoring.
- Backup integrity verification.
- Periodic restoration testing.
- Proxmox Backup Server evaluation.
- Database-native backup automation.
