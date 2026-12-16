
# Backup and Recovery

## Overview

The homelab backup and recovery architecture provides centralized workload backup storage and establishes a framework for infrastructure reconstruction following operational or hardware failures.

Existing Proxmox backup operations utilize NFS-backed NAS storage independently of the local hypervisor system disk.

## Backup Infrastructure

| Component | Configuration |
| --- | --- |
| Backup Platform | Proxmox VE |
| Backup Utility | vzdump |
| Storage Provider | UGREEN NAS |
| Storage Protocol | NFS |
| Reported Backup Capacity | 1 TiB |
| Daily Retention | 7 |
| Weekly Retention | 3 |
| Monthly Retention | 4 |

Retention values reflect previously documented configuration and require periodic verification.

## Technical Documentation

| Document | Description |
| --- | --- |
| [Backup Strategy](backup-strategy.md) | Backup coverage, retention, and failure domains |
| [Proxmox Backups](proxmox-backups.md) | Virtual machine and container backup operations |
| [Configuration Backups](configuration-backups.md) | Infrastructure configuration protection |
| [Disaster Recovery](disaster-recovery.md) | Infrastructure reconstruction and recovery procedures |
| [Proxmox Backup Server](proxmox-backup-server.md) | Planned backup platform expansion |

## Recovery Principles

- Separate backups from primary compute storage.
- Maintain multiple recovery points.
- Preserve infrastructure configuration.
- Protect backup credentials.
- Validate backup integrity.
- Perform controlled restoration testing.
- Reduce shared infrastructure failure domains.

## Recovery Strategy

Infrastructure recovery prioritizes foundational network connectivity, backup storage availability, hypervisor restoration, DNS, remote access, and dependent application services.

Recovery procedures will be tested and refined according to measured operational results.

## Current Limitations

- Single NAS backup destination.
- No complete independent off-site backup strategy.
- No verified full infrastructure restoration.
- No centralized backup failure monitoring.
- Recovery time and recovery point objectives remain unvalidated.
- Proxmox Backup Server has not been deployed.

## Planned Improvements

- Implement independent secondary backup storage.
- Evaluate Proxmox Backup Server.
- Perform recurring restore exercises.
- Establish automated backup verification.
- Monitor backup execution results.
- Implement database-native backup procedures.
- Expand configuration backup coverage.
- Establish a complete 3-2-1 backup strategy.

## Related Documentation

- [Virtualization Infrastructure](../virtualization/)
- [Storage Infrastructure](../storage/)
- [Infrastructure Automation](../automation/)
- [Database Infrastructure](../databases/)
- [Observability](../observability/)
