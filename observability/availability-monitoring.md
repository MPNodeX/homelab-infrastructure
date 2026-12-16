
# Service Availability Monitoring

## Overview

Uptime Kuma is planned as the initial centralized service availability monitoring platform.

The objective is to identify unavailable infrastructure services before failures require manual investigation.

## Monitoring Objectives

- Detect application outages.
- Verify network service availability.
- Monitor critical infrastructure dependencies.
- Establish actionable failure notifications.
- Confirm service recovery.
- Reduce reliance on manual connectivity checks.

## Proposed Monitoring Coverage

| Component | Monitoring Method |
| --- | --- |
| Proxmox | Management endpoint availability |
| UniFi Gateway | Network connectivity and management endpoint |
| Pi-hole | DNS resolution and service availability |
| Unbound | Recursive DNS validation |
| Nginx Proxy Manager | HTTP and HTTPS connectivity |
| Homarr | HTTP application availability |
| Jellyfin | Media service availability |
| Portainer | Management interface availability |
| NetBird Gateway | Gateway and authorized remote connectivity |
| UGREEN NAS | Network and storage availability |
| Future PostgreSQL | Database availability |

## Monitoring Check Types

| Check | Purpose |
| --- | --- |
| HTTP | Verify application response |
| HTTPS | Verify encrypted application access |
| TCP Port | Verify service listener availability |
| ICMP | Verify permitted network reachability |
| DNS | Verify hostname resolution |
| Custom Push Check | Report infrastructure-specific health results |

## Critical Dependency Monitoring

### DNS

Verify internal and external resolution separately.

A reachable DNS server does not independently confirm successful DNS resolution.

### NFS Storage

Validate that required filesystems are mounted and available.

NAS network reachability alone does not confirm that an NFS export is mounted successfully.

### VPN Connectivity

Verify designated VPN-associated workload connectivity without assuming container health establishes correct traffic isolation.

### Backup Operations

Evaluate monitoring of actual backup execution results rather than relying solely on backup destination availability.

## Proposed Notification Workflow

Infrastructure Check
    |
Monitoring Platform
    |
Failure Detection
    |
Notification Delivery
    |
Administrative Investigation
    |
Service Recovery
    |
Recovery Notification

## Monitoring and Recovery Separation

Availability monitoring detects and reports service failures.

Existing systemd recovery automation handles configured media service recovery attempts.

Monitoring will not automatically authorize infrastructure modifications or AI-driven remediation.

## Alert Validation

The monitoring platform must be tested to confirm:

- A controlled service failure is detected.
- Appropriate failure notifications are delivered.
- Recovered services are identified.
- Recovery notifications are delivered.
- Maintenance periods do not create unnecessary alerts.

## Future Improvements

- External availability monitoring.
- Internal DNS health checks.
- Coordinated dependency monitoring.
- Backup result notifications.
- VPN connectivity verification.
- Integration with centralized infrastructure dashboards.

## Current Status

Uptime Kuma installation is planned following the physical memory upgrade.

No centralized availability checks or automated notifications have been activated.
