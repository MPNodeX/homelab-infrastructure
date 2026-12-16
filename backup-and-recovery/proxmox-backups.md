
# Proxmox Backup Infrastructure

## Overview

Proxmox VE provides native virtual machine and Linux container backup functionality.

The homelab utilizes an NFS-backed NAS storage destination to maintain workload backups independently of the local hypervisor storage.

## Backup Configuration

| Component | Configuration |
| --- | --- |
| Backup Utility | vzdump |
| Backup Destination | ProxMox_Backups |
| Storage Type | NFS |
| Storage Provider | UGREEN NAS |
| Schedule | Nighttime, exact schedule requires verification |
| Compression | ZSTD, previously reported |
| Daily Retention | 7 |
| Weekly Retention | 3 |
| Monthly Retention | 4 |

## Workload Inventory

| Workload | Type | Allocated System Disk |
| --- | --- | --- |
| Pi-hole | LXC | 8 GiB |
| NetBird Gateway | Virtual Machine | 12 GiB |
| Web Services | Virtual Machine | 20 GiB |
| Media Server | Virtual Machine | 30 GiB |

Current backup job selections must be verified against the workload inventory.

## Backup Process

1. Proxmox initiates the configured backup operation.
2. Required workload data is collected.
3. Backup data is compressed according to job configuration.
4. The archive is written to the configured NFS destination.
5. Backup results are recorded in Proxmox task logs.
6. Applicable retention policies remove expired recovery points.

## Previously Documented Backup Issue

An earlier Pi-hole LXC backup encountered a temporary-directory or storage-related problem.

Following remediation, a successful LXC backup was recorded.

This incident demonstrated the importance of verifying backup execution rather than relying exclusively on scheduled job configuration.

## Backup Inspection

The following commands can be executed on the Proxmox host.

    pvesm status
    pvesm list ProxMox_Backups --content backup
    findmnt
    qm list
    pct list

Additional configuration and task history can be reviewed through the Proxmox management interface.

## Administrative Review Locations

| Interface Section | Purpose |
| --- | --- |
| Datacenter > Backup | Review configured backup jobs |
| Datacenter > Storage | Review backup destination settings |
| Task History | Inspect backup operation results |
| Backup Storage Content | Review available recovery points |

## Backup Scope Limitations

Virtual machine backups protect included virtual machine disks.

LXC backups protect included container filesystems according to backup configuration.

External NFS-mounted application data and excluded storage mappings require independent backup consideration.

A successful workload backup does not independently establish recoverability of every application dependency.

## Proposed Restore Validation

A controlled restoration exercise should utilize a non-critical workload and an unused virtual machine or container identifier.

The restored workload should remain isolated from existing services until network identity and configuration have been reviewed.

This prevents duplicate addresses, service conflicts, or unintended impact on the original workload.

## Restore Acceptance Criteria

- Backup archive is accessible.
- Restore operation completes successfully.
- Restored operating system initializes.
- Expected configuration and data are present.
- Application functionality is verified.
- Original infrastructure remains unaffected.
- Recovery results and duration are documented.

## Current Limitations

- Complete workload restoration has not been formally validated.
- Backup coverage requires periodic review.
- Backup success monitoring is not centralized.
- The backup destination remains dependent on a single NAS appliance.

## Future Improvements

- Establish recurring restore drills.
- Monitor backup execution and failures.
- Document recovery durations.
- Expand independent backup protection.
- Evaluate Proxmox Backup Server.
