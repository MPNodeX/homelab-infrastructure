
# Infrastructure Logging and Alerting

## Overview

The homelab utilizes existing operating system, virtualization, network, and application logs for operational troubleshooting.

Centralized logging and automated alerting are planned improvements intended to provide greater visibility across infrastructure components.

## Current Logging Sources

| Source | Responsibility |
| --- | --- |
| systemd Journal | Linux service and operating system events |
| Proxmox Task Logs | Virtualization and backup operations |
| Docker Logs | Container and application events |
| UniFi Logs | Network and client connectivity events |
| Pi-hole Query Logs | DNS activity and filtering events |
| Unbound Logs | Resolver events and diagnostics |
| NetBird Logs | Remote connectivity diagnostics |
| NAS Management | Storage status and operational events |

## Existing Diagnostic Capabilities

Current infrastructure troubleshooting relies on direct inspection of relevant systems.

### Linux Service Logs

    journalctl -u docker
    journalctl -u media-recovery.service
    journalctl -u pihole-FTL
    journalctl -u unbound

### Container Logs

    docker logs prowlarr
    docker logs jellyfin
    docker compose logs --tail=100

### Infrastructure Events

Proxmox and UniFi management interfaces provide additional visibility into infrastructure activity.

## Centralized Logging Architecture

A centralized logging platform may be introduced after initial availability and metrics monitoring have been established.

Proposed logical architecture:

Infrastructure Components
    |
Local Service and Application Logs
    |
Centralized Log Collection
    |
Log Storage and Search
    |
Operational Analysis

The logging platform and retention configuration will be selected according to available infrastructure resources.

## Alerting Objectives

- Detect service outages.
- Identify unexpected resource utilization.
- Identify storage availability failures.
- Report failed infrastructure operations.
- Improve incident response.
- Confirm recovery following service failures.

## Proposed Alert Categories

| Category | Example Condition |
| --- | --- |
| Availability | Required application endpoint unavailable |
| CPU | Sustained elevated utilization |
| Memory | Insufficient available memory |
| Storage | Low filesystem capacity |
| DNS | Failed hostname resolution |
| NFS | Required remote filesystem unavailable |
| VPN | Designated VPN connectivity unavailable |
| Backup | Failed or missing backup execution |
| Recovery | Automated recovery repeatedly unsuccessful |
| Database | Future PostgreSQL connectivity or performance issues |

Actual thresholds will be determined after collecting infrastructure performance baselines.

## Alert Severity Model

| Severity | Description |
| --- | --- |
| Critical | Major infrastructure or essential service failure |
| Warning | Degraded service or approaching resource limits |
| Informational | Routine events and service recovery notifications |

This model represents the proposed notification classification framework.

## Incident Response Workflow

1. Detect an infrastructure or application issue.
2. Deliver an appropriate alert.
3. Identify the affected component.
4. Review relevant logs and metrics.
5. Investigate infrastructure dependencies.
6. Apply authorized remediation.
7. Validate service recovery.
8. Document the incident.

## Alerting Design Considerations

- Alerts should identify actionable conditions.
- Brief transient failures should be evaluated before escalation.
- Repeated alerts should be controlled to reduce notification fatigue.
- Maintenance periods should suppress unnecessary notifications.
- Recovery notifications should confirm restored availability.
- Monitoring should distinguish root dependencies from dependent service failures where possible.

## Read-Only AI Integration

The planned local AI environment may retrieve approved infrastructure logs and monitoring information.

Permitted responsibilities include:

- Summarizing operational events.
- Correlating relevant infrastructure information.
- Identifying patterns requiring investigation.
- Retrieving historical incident documentation.
- Generating remediation recommendations.

AI systems will not be authorized to execute commands, modify configurations, or automatically apply infrastructure changes.

## Data Protection

Logs may contain sensitive information, including network addresses, usernames, authentication details, and application activity.

Log collection and retention must account for:

- Access restrictions.
- Sensitive data redaction.
- Appropriate retention periods.
- Storage capacity.
- Credential protection.
- Restricted AI retrieval permissions.

## Current Status

Individual system and application logs are available.

Centralized log aggregation and automated infrastructure alerting have not yet been deployed.

## Future Improvements

- Establish centralized log collection.
- Configure actionable notification channels.
- Define monitoring and alert thresholds.
- Implement log retention policies.
- Test failure and recovery notifications.
- Integrate infrastructure incident documentation.
