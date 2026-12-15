
# ADR-003: Separation of Compute and Storage Using NFS

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Storage Infrastructure |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The Proxmox virtualization host utilizes a single
120 GB SATA SSD.

Local storage capacity is limited relative to the
requirements of media workloads, persistent application
data, and infrastructure backups.

A dedicated UGREEN NAS provides centralized storage
independently of the virtualization host.

## Decision Drivers

- Separation of compute and persistent storage
- Efficient utilization of local host storage
- Centralized media storage
- Centralized backup storage
- Linux filesystem compatibility
- Simplified workload recovery
- Storage expansion capabilities

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Local storage only | Simple configuration and direct access | Limited capacity and shared compute failure domain |
| NFS | Native Linux integration and shared filesystem access | Network and NAS dependencies |
| SMB | Broad operating system compatibility | Different Linux permission and mount semantics |
| iSCSI | Block-level network storage | Additional storage administration complexity |

## Decision

Maintain virtual machine disks and Linux container
filesystems on local Proxmox storage.

Utilize NFS shares hosted on the UGREEN NAS for
centralized media storage and infrastructure backups.

The media server uses an NFSv3 mount to access
persistent media data.

## Implementation

| Storage Component | Responsibility |
| --- | --- |
| Proxmox SATA SSD | Hypervisor and virtual workloads |
| Local ZFS | Virtual machine and container storage |
| NAS NVMe SSD | Software and application installations |
| NAS 4 TB SSD | Persistent data, media, and backups |
| NFS Media Storage | Centralized media library access |
| NFS Backup Storage | Proxmox workload backups |

## Rationale

NFS provides a standard network filesystem suitable
for Linux-based infrastructure workloads.

Separating persistent media storage from the
virtualization host reduces local storage requirements
and allows application workloads to be rebuilt without
relocating the entire media library.

The NAS also provides a backup destination separate
from the physical compute host.

However, NAS-based backups do not constitute an
independent off-site backup strategy.

## Positive Consequences

- Reduced local storage consumption
- Centralized persistent data management
- Separation of application and media data
- Simplified workload redeployment
- Centralized backup storage
- Standard Linux filesystem integration

## Trade-offs and Limitations

- Network connectivity is required for NFS access.
- NAS availability affects dependent workloads.
- Storage mount ordering introduces startup dependencies.
- RAID redundancy is not currently implemented.
- Media data and backups share the NAS failure domain.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| NFS mount unavailable during startup | Explicit Docker storage dependencies | Implemented |
| Temporary storage connectivity failure | Automated service recovery | Implemented |
| NAS hardware failure | Additional independent backups | Planned |
| Storage configuration errors | Document mount configuration and permissions | Planned |
| Unverified recovery capability | Perform documented restore testing | Planned |

## Validation

Proxmox storage inventory confirmed that both media
and backup NFS resources were active on December 14, 2026.

The media server utilizes an NFSv3 mount for persistent
media storage.

Scheduled Proxmox backups utilize NAS-based storage.

A previous infrastructure startup incident demonstrated
the importance of explicit storage dependencies and
automated service recovery.

Long-term storage performance measurements and formal
restore testing remain planned improvements.

## Future Considerations

- Implement centralized storage monitoring.
- Document NFS mount configuration and permissions.
- Establish storage utilization and performance baselines.
- Implement additional independent backup destinations.
- Perform documented recovery testing.
- Evaluate future storage capacity and redundancy requirements.

## References

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Hardware Inventory](../hardware-inventory.md)
- [Service Inventory](../service-inventory.md)
- [Storage Infrastructure](../../storage/)
- [Automated Service Recovery](adr-007-automated-service-recovery.md)
