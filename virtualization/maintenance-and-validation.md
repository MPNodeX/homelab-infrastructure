
# Proxmox Maintenance and Validation

## Overview

The virtualization infrastructure requires
controlled maintenance, configuration management,
operational validation, and documented recovery
procedures.

This document establishes a maintenance and
validation methodology for the Proxmox host,
virtual machines, Linux containers, networking,
and storage resources.

The objective is to maintain reliable
infrastructure operation while reducing
unnecessary service disruption.

## Maintenance Objectives

- Maintain virtualization host stability.
- Apply appropriate infrastructure security updates.
- Preserve virtual workload availability.
- Validate backup accessibility.
- Monitor physical and virtual resource utilization.
- Maintain documented infrastructure configurations.
- Verify service dependencies.
- Establish repeatable post-maintenance validation.
- Reduce recovery effort following failures.

## Infrastructure Maintenance Scope

| Component | Maintenance Responsibility |
| --- | --- |
| Proxmox Host | Hypervisor, operating system, and kernel |
| Virtual Machines | Guest operating systems and applications |
| Linux Containers | Container operating systems and hosted services |
| Local ZFS | Storage capacity, health, and integrity |
| Virtual Networking | Bridges and virtual interfaces |
| NAS Connectivity | NFS availability and storage access |
| Backup Infrastructure | Backup execution and recovery readiness |
| Recovery Automation | Service dependencies and automated recovery |

## Maintenance Strategy

Infrastructure maintenance should follow
a controlled lifecycle.

1. Review the maintenance requirements.
2. Identify affected infrastructure components.
3. Review service dependencies.
4. Verify available backups.
5. Establish the expected maintenance impact.
6. Record the current operational baseline.
7. Perform the planned maintenance.
8. Validate infrastructure functionality.
9. Investigate unexpected behavior.
10. Document the results.

Maintenance activities should be coordinated
according to workload importance and dependency
relationships.

## Pre-Maintenance Checklist

- [ ] Review planned maintenance changes.
- [ ] Verify infrastructure backup status.
- [ ] Confirm NAS accessibility.
- [ ] Review available local storage capacity.
- [ ] Review ZFS pool health.
- [ ] Review host memory availability.
- [ ] Confirm virtual workload status.
- [ ] Identify remote access dependencies.
- [ ] Establish a maintenance window.
- [ ] Confirm access to recovery procedures.
- [ ] Review automated recovery timers.
- [ ] Prepare post-maintenance validation tests.

Backup existence does not independently
establish successful recoverability.

## Proxmox Host Maintenance

Host maintenance may include:

- Operating system updates
- Proxmox software updates
- Kernel updates
- Firmware maintenance
- Storage health inspection
- Network configuration review
- Resource utilization analysis
- Backup configuration review

Software updates should be evaluated against
workload compatibility, infrastructure
dependencies, and available recovery options.

The single-host architecture means certain
maintenance activities may interrupt every
hosted virtual workload.

High availability and workload migration
to another physical host are not currently
available in this environment.

## Virtual Machine Maintenance

Virtual machine maintenance is performed
according to workload responsibilities.

### Web Services

- Review operating system updates.
- Review Docker application updates.
- Validate reverse proxy configuration.
- Verify backend application connectivity.
- Validate Homarr dashboard availability.

### NetBird Gateway

- Review operating system updates.
- Review NetBird software updates.
- Validate authorized peer connectivity.
- Review routing and access requirements.
- Verify remote access following maintenance.

### Media Server

- Review operating system updates.
- Review Docker and application updates.
- Verify NFS storage availability.
- Review service startup dependencies.
- Verify automated recovery configuration.
- Validate container application functionality.

## Linux Container Maintenance

The DNS Linux container requires coordinated
maintenance due to its infrastructure-wide
name resolution responsibilities.

Maintenance considerations include:

- Debian security updates
- Pi-hole software updates
- Unbound software updates
- DNS configuration backups
- Resource utilization
- Container filesystem capacity
- Listener and resolver configuration
- Authorized DNS client connectivity

DNS maintenance may affect multiple
infrastructure and client workloads.

Post-maintenance testing should verify
both internal and external DNS resolution.

## Controlled Startup Architecture

All three virtual machines and the DNS
Linux container are configured for automatic
startup when the host boots.

| Startup Order | Workload | Configured Delay |
| --- | --- | --- |
| 1 | DNS Services | 60 seconds |
| 2 | NetBird Gateway | 15 seconds |
| 3 | Web Services | 30 seconds |
| 4 | Media Server | 0 seconds |

The startup order prioritizes foundational
infrastructure services before general
application workloads.

Configured delays provide initialization time
but do not guarantee application or storage
readiness.

## Controlled Shutdown Architecture

The normal ordered shutdown process reverses
the configured startup sequence.

| Shutdown Order | Workload | Configured Timeout |
| --- | --- | --- |
| 1 | Media Server | 180 seconds |
| 2 | Web Services | 120 seconds |
| 3 | NetBird Gateway | 60 seconds |
| 4 | DNS Services | 180 seconds |

Shutdown timeouts provide configured waiting
periods for graceful workload termination.

Actual shutdown duration and application
data consistency require operational validation.

## Storage Maintenance

The local virtualization storage utilizes
a ZFS pool backed by a single physical SSD.

Storage maintenance considerations include:

- Pool health inspection
- Storage capacity review
- Physical disk health
- ZFS scrub result review
- Filesystem error inspection
- Snapshot retention review
- Network storage availability
- Backup destination capacity

Storage maintenance must account for
dependent virtual workloads.

Disruptive storage operations should only
be performed during planned maintenance.

## Network Maintenance

Virtual workload networking depends on
the VLAN-aware Proxmox Linux bridge and
the physical UniFi network infrastructure.

Maintenance considerations include:

- Physical network interface availability
- Bridge configuration
- VLAN assignments
- Virtual network interfaces
- Network storage connectivity
- Hypervisor management access
- Remote administration availability

Incorrect network configuration may cause
loss of access to the virtualization host.

Network changes should be performed with
an appropriate recovery access method.

## Automated Service Recovery

The media server utilizes automated recovery
mechanisms to address certain infrastructure
startup and storage connectivity failures.

Existing recovery mechanisms include:

- NFS storage dependency management
- Docker startup dependency configuration
- Systemd recovery service
- Systemd recovery timer

The recovery timer must be considered
during planned media server maintenance.

Recovery automation should be suspended
where appropriate before maintenance and
re-enabled following successful validation.

This prevents unintended recovery attempts
from interfering with planned service changes.

## Host Health Inspection

The following read-only commands provide
an initial host health and resource baseline.

    pveversion
    uptime
    free -h
    lscpu
    lsblk
    df -hT
    ip -br link

These commands provide configuration and
point-in-time operational information.

Historical performance assessment requires
additional monitoring capabilities.

## Virtual Workload Inspection

    qm list
    pct list

Individual guest configurations may be
reviewed using:

    qm config <vmid>
    pct config <container-id>

Configured workload identifiers must be
substituted before execution.

Raw configuration output should be sanitized
before inclusion in public documentation.

## Storage Health Inspection

    pvesm status
    zpool list
    zpool status
    zfs list

Storage inspection should confirm:

- Expected storage resources are available.
- Local storage capacity remains suitable.
- ZFS pool health is acceptable.
- Network backup storage is accessible.
- Media storage is accessible.

Pool availability does not independently
guarantee physical disk health or
successful backup restoration.

## Guest Agent Validation

QEMU Guest Agent integration is enabled
for all three virtual machines.

Guest agent responsiveness may be
verified using:

    qm agent <vmid> ping

The guest agent must be installed and
operational within the guest environment.

An enabled Proxmox configuration does not
independently establish guest agent health.

## System Service and Log Inspection

Relevant host inspection commands include:

    systemctl --failed
    journalctl -b -p warning
    journalctl -k -b

System logs provide information about
operating system behavior, service failures,
kernel events, and infrastructure warnings.

Log entries should be evaluated alongside
observed symptoms rather than treated as
independent evidence of a service outage.

Sensitive log content must be sanitized
before publication.

## Post-Maintenance Validation

| Test ID | Validation Area | Expected Result | Status |
| --- | --- | --- | --- |
| PVE-001 | Host management interface | Accessible | Pending formal testing |
| PVE-002 | Host network connectivity | Operational | Pending formal testing |
| PVE-003 | ZFS pool health | Acceptable pool status | Pending formal testing |
| PVE-004 | Local storage | Available | Pending formal testing |
| PVE-005 | Network storage | Available | Pending formal testing |
| PVE-006 | Virtual machine startup | Expected workloads running | Pending formal testing |
| PVE-007 | Linux container startup | DNS container running | Pending formal testing |
| PVE-008 | Guest agent | Expected response | Pending |
| PVE-009 | DNS functionality | Successful resolution | Pending formal testing |
| PVE-010 | Reverse proxy | Authorized applications accessible | Pending |
| PVE-011 | Remote access | Authorized connectivity | Pending |
| PVE-012 | Media applications | Expected functionality | Pending |
| PVE-013 | Recovery automation | Expected recovery behavior | Pending formal testing |
| PVE-014 | Backup storage | Accessible destination | Pending formal testing |
| PVE-015 | Resource utilization | Within acceptable operating capacity | Pending |

Formal maintenance validation should
include recorded results and appropriate
supporting evidence.

## Maintenance Failure Handling

When a maintenance operation produces
unexpected behavior:

1. Identify the affected infrastructure component.
2. Determine the scope of service disruption.
3. Inspect recent configuration changes.
4. Review relevant system and service logs.
5. Validate resource availability.
6. Verify infrastructure dependencies.
7. Evaluate available rollback or recovery options.
8. Restore affected service functionality.
9. Record the confirmed findings.
10. Document corrective and preventative actions.

Corrective actions should address verified
causes rather than introduce unrelated
configuration changes.

## Known Infrastructure Incident

### NFS and Docker Startup Failure

A previous infrastructure restart resulted
in an NFS mount failure within the media
server virtual machine.

The reported mount error was:

    mount.nfs: Network is unreachable

Docker subsequently failed to start
successfully due to the unavailable
storage dependency.

Implemented improvements included:

- Proxmox kernel maintenance
- Retention of the existing NFSv3 configuration
- Updated Docker service dependencies
- Systemd-based recovery service
- Automated recovery timer

The precise original cause of the temporary
network unavailability was not conclusively
established.

Formal controlled recovery testing remains
a future validation activity.

## Maintenance Evidence Template

| Field | Description |
| --- | --- |
| Maintenance Date | Date and time of activity |
| Component | Affected infrastructure component |
| Maintenance Objective | Reason for the maintenance |
| Previous Configuration | Relevant baseline information |
| Changes | Implemented modifications |
| Expected Result | Intended operational behavior |
| Observed Result | Actual operational behavior |
| Validation Status | Passed, Failed, or Pending |
| Corrective Action | Remediation where required |
| Follow-Up | Remaining tasks or improvements |

## Validation Status

The December 2026 infrastructure inventory
confirmed that all three virtual machines
and the Linux container were running.

All configured Proxmox storage resources
reported an active status.

The local ZFS pool reported ONLINE health.

Configuration inspection confirmed:

- Virtual workload resource allocations
- Automatic startup configuration
- Startup and shutdown ordering
- QEMU Guest Agent configuration
- Unprivileged Linux container configuration
- VLAN-aware virtual networking
- Local and network storage integration

These observations establish a configuration
baseline.

A complete maintenance simulation, security
audit, performance assessment, or disaster
recovery exercise has not been performed.

## Future Improvements

- Establish repeatable maintenance schedules.
- Implement centralized infrastructure monitoring.
- Automate routine availability validation.
- Review physical SSD health.
- Validate ZFS scrub and integrity results.
- Verify guest agent responsiveness.
- Perform controlled workload restart testing.
- Validate backup restoration procedures.
- Establish historical performance baselines.
- Maintain documented infrastructure incident reports.

## References

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox Infrastructure](proxmox.md)
- [Virtual Machine Design](virtual-machine-design.md)
- [Linux Container Infrastructure](lxc-infrastructure.md)
- [Host Storage Architecture](host-storage.md)
- [Resource Management](resource-management.md)
- [Network Validation](../networking/network-validation.md)
- [Backup and Disaster Recovery](../backup-and-recovery/)
- [Troubleshooting](../troubleshooting/)

## Security Notice

This document provides sanitized infrastructure
maintenance and validation procedures.

Actual infrastructure addresses, credentials,
device identifiers, private configurations,
and sensitive diagnostic output are excluded.

Operational maintenance and testing are
restricted to authorized infrastructure.
