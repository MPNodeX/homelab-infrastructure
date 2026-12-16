
# Incident MED-001 - NFS Dependency Failure During Startup

## Incident Summary

| Attribute | Details |
| --- | --- |
| Date | December 2026 |
| Category | Storage and Service Availability |
| Affected Infrastructure | Media Server VM |
| Technologies | Proxmox, Debian, NFS, Docker, systemd |
| Status | Remediation implemented; further validation pending |

## Problem Statement

Following an infrastructure restart, the media server virtual machine initialized successfully, but its required NFS-mounted media storage was unavailable.

Docker failed to initialize normally, resulting in unavailable media applications.

## Observed Symptoms

- Media server virtual machine was running.
- NFS filesystem failed to mount.
- Docker service initialization failed.
- Dependent media applications became unavailable.

## Error Evidence

    mount.nfs: Network is unreachable

## Investigation

The investigation evaluated infrastructure dependencies in the following order:

1. Proxmox virtual machine availability.
2. Guest operating system initialization.
3. Network connectivity.
4. NAS availability.
5. NFS filesystem mounting.
6. Docker service initialization.
7. Application availability.

## Findings

The failure occurred during initialization of the external storage dependency.

The virtual machine being operational did not establish that the network and NAS storage were available.

Docker depended on the media filesystem but required stronger dependency management to coordinate application startup.

The precise trigger for the original network unavailability was not conclusively established.

## Implemented Remediation

- Updated the Proxmox host kernel during troubleshooting.
- Preserved the existing NFSv3 mount configuration.
- Added explicit Docker network dependencies.
- Added required NFS filesystem dependencies.
- Implemented pre-start filesystem validation.
- Created a systemd recovery service.
- Created a recurring systemd recovery timer.

## Implemented Dependency Configuration

    [Unit]
    Wants=network-online.target
    After=network-online.target
    RequiresMountsFor=/srv/media

    [Service]
    ExecStartPre=/usr/bin/findmnt --noheadings --mountpoint /srv/media --types nfs,nfs4

## Recovery Automation

| Component | Responsibility |
| --- | --- |
| media-recovery.service | Executes recovery procedure |
| media-recovery.timer | Schedules recurring recovery attempts |
| media-recovery.sh | Implements recovery logic |

The timer is documented to activate two minutes after boot and repeat at one-minute intervals following activation.

## Validation Commands

    findmnt /srv/media
    systemctl status docker --no-pager
    systemctl status media-recovery.timer --no-pager
    journalctl -u media-recovery.service
    docker ps

## Engineering Outcome

The infrastructure was updated to explicitly represent an application storage dependency rather than relying solely on workload startup ordering.

Automated recovery was introduced to reduce manual intervention during transient startup failures.

## Remaining Validation

- Controlled infrastructure reboot.
- Delayed NAS availability testing.
- Verification of recovery behavior.
- Confirmation of application functionality following recovery.
- Automated failure notifications.

## Lessons Learned

- Virtual machine availability does not guarantee service readiness.
- Network readiness does not guarantee storage readiness.
- External storage dependencies require explicit safeguards.
- Automated recovery should accommodate planned maintenance.
- Root cause conclusions must be supported by diagnostic evidence.

## Related Documentation

- [Storage Dependencies](../storage/storage-dependencies.md)
- [Systemd Recovery Automation](../automation/systemd-recovery.md)
- [Container Service Recovery](../containers/service-recovery.md)
