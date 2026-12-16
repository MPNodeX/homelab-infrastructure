
# Storage Dependencies and Availability

## Overview

The homelab separates compute and persistent data storage between the Proxmox virtualization host and the UGREEN NAS.

This architecture introduces operational dependencies that must be managed to maintain application availability during infrastructure restarts and network interruptions.

## Dependency Map

| Component | Dependency | Impact of Failure |
| --- | --- | --- |
| Proxmox Host | Local SSD and ZFS | Hypervisor or workload availability loss |
| Pi-hole | Local ZFS | Local DNS service disruption |
| NetBird Gateway | Network connectivity | Remote access disruption |
| Web Services | Local storage and networking | Web application disruption |
| Media Server | NAS and NFS connectivity | Media application disruption |
| Backup Operations | NAS availability | Backup job failure |

## Infrastructure Startup Sequence

Proxmox manages automated workload startup using the following configured sequence.

| Order | Workload | Startup Delay | Shutdown Timeout |
| --- | --- | --- | --- |
| 1 | Pi-hole | 60 seconds | 180 seconds |
| 2 | NetBird Gateway | 15 seconds | 60 seconds |
| 3 | Web Services | 30 seconds | 120 seconds |
| 4 | Media Server | 0 seconds | 180 seconds |

Startup delays allow preceding workloads additional initialization time before the next workload is started.

Startup sequencing alone does not guarantee that external storage or application services are operational.

## Media Storage Dependencies

The media server depends on the following components:

1. Physical network connectivity.
2. UGREEN NAS availability.
3. Accessible NFS exports.
4. Successful mounting of /srv/media.
5. Docker service initialization.
6. Media application availability.

## Documented Infrastructure Incident

During an infrastructure restart, the media server encountered an NFS mounting failure.

The operating system reported:

    mount.nfs: Network is unreachable

The unavailable storage dependency prevented Docker services from initializing correctly.

## Root Cause Analysis

The failure was associated with network and storage availability during system initialization.

The incident demonstrated that virtual machine startup did not guarantee the readiness of external infrastructure dependencies.

## Implemented Remediation

The following changes were introduced:

- Explicit Docker dependencies on required storage mounts.
- Network initialization dependencies.
- Automated media service recovery.
- A systemd timer to retry recovery.
- Retention of the existing NFSv3 mount configuration.

## Automated Recovery Components

| Component | Purpose |
| --- | --- |
| media-recovery.service | Executes the configured recovery procedure |
| media-recovery.timer | Schedules recurring recovery attempts |
| Docker systemd dependencies | Coordinates Docker startup with required infrastructure |
| /etc/fstab | Defines persistent NFS mount configuration |

## Operational Validation

The following commands can be used for troubleshooting and validation on the media server.

    findmnt /srv/media
    systemctl status docker
    systemctl status media-recovery.timer
    systemctl list-timers --all
    journalctl -u media-recovery.service

## Maintenance Considerations

Automated recovery should be temporarily suspended during intentional media server maintenance when automatic service recovery is not desired.

The recovery timer should be restored following maintenance.

## Lessons Learned

- Startup ordering is not equivalent to service readiness.
- External infrastructure dependencies must be explicitly managed.
- Recovery automation reduces manual intervention.
- Storage availability must be validated before dependent applications initialize.
- Infrastructure incidents provide opportunities to improve operational reliability.

## Future Improvements

- Centralized storage availability monitoring.
- Automated dependency failure notifications.
- Application health checks.
- Controlled infrastructure restart testing.
- Documented recovery validation procedures.
