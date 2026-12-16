
# Backup Storage Infrastructure

## Overview

The homelab utilizes centralized NAS-backed storage as the primary destination for Proxmox virtual machine and Linux container backups.

Backup storage is separated from the physical virtualization host to reduce the risk of losing workload backups during a local disk failure.

## Backup Storage Configuration

| Component | Configuration |
| --- | --- |
| Storage Provider | UGREEN NAS |
| Storage Protocol | NFS |
| Proxmox Storage Identifier | ProxMox_Backups |
| Reported Storage Capacity | 1 TiB |
| Backup Platform | Proxmox VE |
| Storage Location | External NAS |

## Backup Scope

| Workload | Backup Type |
| --- | --- |
| Pi-hole | LXC backup |
| NetBird Gateway | Virtual machine backup |
| Web Services | Virtual machine backup |
| Media Server | Virtual machine backup |

Virtual machine and container backups protect their included system disks and configurations.

Externally mounted application data requires a separate backup strategy and should not be assumed to be included in virtual machine backups.

## Retention Policy

The configured backup retention policy is designed to maintain multiple recovery points while controlling storage consumption.

| Retention Period | Recovery Points |
| --- | --- |
| Daily | 7 |
| Weekly | 3 |
| Monthly | 4 |

Retention policies determine which existing backups are preserved. Backup scheduling is managed separately.

## Backup Architecture

The Proxmox host generates workload backups and transfers backup data to the configured NFS storage destination on the NAS.

This approach separates backup files from the local hypervisor SSD.

## Recovery Scenarios

| Failure Scenario | Recovery Strategy |
| --- | --- |
| Virtual machine corruption | Restore from an available VM backup |
| LXC corruption | Restore from an available container backup |
| Accidental workload deletion | Restore the affected workload |
| Proxmox SSD failure | Rebuild the hypervisor and restore workloads |
| NAS failure | Requires an independent backup destination |

## Operational Considerations

- Monitor backup storage consumption.
- Review backup job execution results.
- Validate backup retention behavior.
- Verify NAS connectivity before backup operations.
- Perform periodic workload restoration tests.
- Maintain separate backups of application data and infrastructure configuration.

## Current Limitations

- Single NAS backup destination.
- No RAID redundancy on the NAS.
- No independent off-site backup destination.
- Backup operations depend on network and storage availability.
- Complete disaster recovery has not been formally validated.

The current architecture provides a separate backup location from the virtualization host but does not yet constitute a complete 3-2-1 backup strategy.

## Future Improvements

- Evaluate Proxmox Backup Server.
- Implement independent secondary backup storage.
- Establish off-site or offline backup copies.
- Introduce automated backup verification.
- Conduct documented restoration exercises.
- Define recovery point and recovery time objectives.
- Expand backup coverage to NAS-hosted application data.
