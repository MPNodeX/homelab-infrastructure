
# Proxmox Backup Server

## Overview

Proxmox Backup Server is planned for evaluation as an additional backup and recovery platform within the homelab.

The objective is to improve virtualization backup management, storage efficiency, backup verification, and recovery capabilities.

## Implementation Status

| Component | Status |
| --- | --- |
| Proxmox VE Native Backups | Configured |
| NAS-Backed Backup Storage | Configured |
| Proxmox Backup Server | Planned |
| Independent Backup Hardware | Under Evaluation |
| Automated Backup Verification | Planned |
| Off-Site Backup Protection | Planned |

## Evaluation Objectives

- Improve backup storage efficiency.
- Evaluate incremental backup workflows.
- Introduce backup integrity verification.
- Centralize virtualization backup management.
- Improve retention management.
- Establish repeatable restoration procedures.
- Reduce dependence on existing backup failure domains.

## Expected Capabilities

| Capability | Intended Benefit |
| --- | --- |
| Incremental Backups | Reduce unnecessary backup data transfers |
| Deduplication | Improve backup storage efficiency |
| Compression | Reduce stored backup size |
| Verification | Identify backup integrity problems |
| Retention Management | Manage available recovery points |
| Backup Synchronization | Support additional backup destinations |
| Workload Restoration | Recover protected workloads |

Final configuration and supported deployment requirements will be validated during implementation.

## Proposed Architecture

Proxmox VE
    |
Network Backup Connectivity
    |
Proxmox Backup Server
    |
Independent Backup Datastore
    |
Optional Secondary or Off-Site Copy

## Deployment Considerations

Proxmox Backup Server should ideally operate on infrastructure independent of the primary Proxmox host.

Hosting the backup platform on the same physical host would preserve a shared hardware failure domain.

Similarly, storing all backup data on the existing NAS would not independently protect against failure of that NAS.

## Storage Requirements

The backup datastore must provide suitable:

- Capacity.
- Storage performance.
- Filesystem compatibility.
- Reliability.
- Access control.
- Independent failure protection.

The existing NAS storage architecture will be evaluated before selecting a backup datastore.

## Security Considerations

- Restrict backup service access.
- Protect administrative and backup credentials.
- Evaluate backup encryption requirements.
- Protect encryption keys and restoration credentials.
- Limit access to backup deletion operations.
- Maintain independent recovery copies.

## Proposed Implementation Strategy

1. Evaluate available hardware.
2. Assess backup storage requirements.
3. Select a supported deployment configuration.
4. Deploy Proxmox Backup Server.
5. Configure a protected backup datastore.
6. Connect the existing Proxmox hypervisor.
7. Perform an initial workload backup.
8. Verify backup integrity.
9. Restore a non-critical workload.
10. Document recovery results.
11. Expand backup coverage after validation.

## Acceptance Criteria

- Proxmox successfully connects to the backup platform.
- Initial and subsequent backup operations complete.
- Backup integrity verification succeeds.
- Protected workloads can be restored.
- Retention behavior is validated.
- Backup resource utilization is understood.
- Existing workload availability remains unaffected.

## Current Status

Proxmox Backup Server has not yet been deployed.

Existing NAS-backed Proxmox backups will remain in place until the proposed backup platform has been implemented and restoration procedures have been validated.
