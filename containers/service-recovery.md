
# Container Service Recovery

## Overview

The container infrastructure incorporates automated recovery mechanisms to address service initialization failures, external storage dependencies, and application connectivity issues.

These mechanisms were implemented following operational incidents within the media server environment.

## Incident 001 - NFS Startup Failure

### Symptoms

Following an infrastructure restart:

- The media server virtual machine started successfully.
- The required NFS filesystem failed to mount.
- Docker services failed to initialize normally.
- Media applications became unavailable.

### Error

    mount.nfs: Network is unreachable

### Findings

The virtual machine initialized before its required network and storage dependencies were fully available.

Proxmox startup sequencing alone did not guarantee external storage readiness.

### Implemented Remediation

Docker service startup was updated to include explicit network and storage dependencies.

Configuration location:

    /etc/systemd/system/docker.service.d/override.conf

Configured systemd directives:

    [Unit]
    Wants=network-online.target
    After=network-online.target
    RequiresMountsFor=/srv/media

    [Service]
    ExecStartPre=/usr/bin/findmnt --noheadings --mountpoint /srv/media --types nfs,nfs4

## Dependency Configuration

| Directive | Responsibility |
| --- | --- |
| Wants | Requests network initialization |
| After | Orders Docker startup after the network-online target |
| RequiresMountsFor | Establishes the required filesystem mount dependency |
| ExecStartPre | Verifies that the required filesystem is mounted as NFS |

Network-online ordering does not independently guarantee NAS availability.

The explicit mount validation provides an additional safeguard against starting Docker without the intended media storage.

## Automated Recovery Mechanism

A systemd-based recovery mechanism was implemented to retry service recovery.

| Component | Configuration |
| --- | --- |
| Recovery Service | media-recovery.service |
| Recovery Timer | media-recovery.timer |
| Recovery Script | /usr/local/sbin/media-recovery.sh |
| Initial Activation | Two minutes after boot |
| Recurring Interval | One minute after activation |
| Required Storage | /srv/media |

## Logical Recovery Workflow

1. Media server virtual machine initializes.
2. Docker evaluates its required dependencies.
3. Required NFS storage availability is checked.
4. Docker startup proceeds when dependencies are satisfied.
5. The recovery timer provides recurring recovery attempts following startup failures.
6. Application availability is validated separately.

## Incident 002 - Prowlarr DNS Resolution Failure

### Symptoms

Prowlarr experienced failures involving:

- External hostname resolution.
- Application update checks.
- Indexer connectivity.
- Application notifications.

The application reported:

    Resource temporarily unavailable

### Investigation

The investigation compared DNS behavior across infrastructure layers.

| Component | Observed Status |
| --- | --- |
| Pi-hole | Operational |
| Unbound | Operational |
| Media Server Network | Operational |
| Media Server DNS | Operational |
| Prowlarr Container DNS | Failed |

The affected container's embedded DNS configuration did not contain the expected upstream resolver.

### Temporary Resolution

Restarting the affected container restored upstream DNS resolution.

    docker restart prowlarr

### Persistent Remediation

The Prowlarr Docker Compose configuration was updated to explicitly specify the intended internal DNS resolver.

An application-specific DNS health check was also included in the intended configuration.

Deployment configuration location:

    /opt/yams/docker-compose.yaml

The DNS configuration was scoped to Prowlarr to avoid modifying the separate VPN DNS behavior used by Gluetun-associated workloads.

### Root Cause Assessment

Missing upstream DNS configuration within the affected container was confirmed.

A startup-related DNS initialization race was suspected but not conclusively verified.

The persistent configuration change was reported applied. Final container health and controlled reboot validation remain outstanding.

## Recovery Validation

### NFS Availability

    findmnt /srv/media

### Docker Availability

    systemctl status docker --no-pager

### Recovery Timer Status

    systemctl status media-recovery.timer --no-pager
    systemctl list-timers --all

### Recovery Logs

    journalctl -u media-recovery.service

### Container DNS Resolution

    docker exec prowlarr getent ahostsv4 prowlarr.servarr.com

### Container Availability

    docker ps

## Maintenance Considerations

The automated recovery timer should be temporarily suspended before intentional Docker maintenance.

    sudo systemctl stop media-recovery.timer

Following successful maintenance and validation, restore the timer.

    sudo systemctl start media-recovery.timer

This avoids unintended service recovery while administrative changes are being performed.

## Engineering Lessons Learned

- Successful virtual machine startup does not guarantee application readiness.
- Network initialization and storage availability are separate dependencies.
- Container connectivity issues should be isolated by infrastructure layer.
- Explicit dependency management improves operational reliability.
- Recovery automation reduces unnecessary manual intervention.
- Application health checks detect failure but do not inherently restart unhealthy containers.
- Persistent configuration changes are preferred over recurring manual workarounds.

## Future Improvements

- Automated service availability notifications.
- Container DNS health monitoring.
- NFS mount availability monitoring.
- Centralized application logging.
- Controlled recovery testing.
- Prometheus and Grafana integration.
- Uptime Kuma deployment following physical memory expansion.
