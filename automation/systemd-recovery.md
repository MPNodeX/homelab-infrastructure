
# Systemd Recovery Automation

## Overview

Systemd is utilized within the media server virtual machine to coordinate application dependencies and automate recovery following transient infrastructure failures.

The recovery mechanism was introduced after an infrastructure restart resulted in an unavailable NFS mount and failed Docker initialization.

## Automation Objectives

- Prevent application startup without required persistent storage.
- Reduce manual intervention following transient failures.
- Coordinate service initialization with infrastructure dependencies.
- Provide recurring recovery opportunities.
- Maintain diagnostic visibility through system logging.

## Implemented Automation Components

| Component | Responsibility |
| --- | --- |
| Docker Systemd Override | Defines additional service dependencies |
| Persistent NFS Mount | Provides required media storage |
| media-recovery.service | Executes the recovery procedure |
| media-recovery.timer | Schedules recovery attempts |
| media-recovery.sh | Implements the recovery script |

## Docker Dependency Configuration

Configuration location:

    /etc/systemd/system/docker.service.d/override.conf

Documented configuration:

    [Unit]
    Wants=network-online.target
    After=network-online.target
    RequiresMountsFor=/srv/media

    [Service]
    ExecStartPre=/usr/bin/findmnt --noheadings --mountpoint /srv/media --types nfs,nfs4

## Configuration Responsibilities

| Directive | Purpose |
| --- | --- |
| Wants | Requests network initialization |
| After | Defines network startup ordering |
| RequiresMountsFor | Declares required filesystem mount dependencies |
| ExecStartPre | Verifies the NFS mount before Docker starts |

These directives supplement startup ordering with explicit storage availability checks.

## Recovery Script

The recovery service invokes a Bash script located at:

    /usr/local/sbin/media-recovery.sh

The script provides the configured automated recovery procedure for the media server environment.

The exact script implementation requires source review before publication.

## Timer Configuration

| Setting | Documented Configuration |
| --- | --- |
| Timer | media-recovery.timer |
| Initial Activation | Two minutes after system boot |
| Recurring Interval | One minute after activation |
| Associated Service | media-recovery.service |

## Logical Recovery Process

1. The virtual machine initializes.
2. Docker startup evaluates required dependencies.
3. The NFS filesystem must satisfy the configured mount validation.
4. Docker initialization proceeds when dependencies are available.
5. The recovery timer schedules additional recovery opportunities.
6. Application availability is validated independently.

## Operational Validation

    systemctl status media-recovery.timer --no-pager
    systemctl status media-recovery.service --no-pager
    systemctl list-timers --all
    journalctl -u media-recovery.service
    findmnt /srv/media

## Configuration Inspection

The deployed service definitions can be reviewed using:

    systemctl cat media-recovery.service
    systemctl cat media-recovery.timer
    systemctl cat docker

Configuration and script contents should be reviewed for sensitive information before publication.

## Maintenance Procedure

Before performing intentional Docker maintenance, temporarily suspend the recovery timer.

    sudo systemctl stop media-recovery.timer

Following successful maintenance and validation, restore the timer.

    sudo systemctl start media-recovery.timer

## Limitations

- Recovery automation cannot repair persistent network or storage failures.
- Automated retries require appropriate monitoring.
- Recovery behavior may interfere with intentional maintenance.
- Controlled restart and delayed-storage recovery tests remain outstanding.

## Future Improvements

- Publish a reviewed and sanitized recovery script.
- Implement recovery event notifications.
- Monitor unsuccessful recovery attempts.
- Establish controlled failure testing.
- Integrate recovery visibility with centralized infrastructure monitoring.

## Related Documentation

- [Container Service Recovery](../containers/service-recovery.md)
- [Storage Dependencies](../storage/storage-dependencies.md)
