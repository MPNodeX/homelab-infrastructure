
# Infrastructure Startup Orchestration

## Overview

The homelab utilizes automated startup sequencing to coordinate virtualized infrastructure services and reduce manual intervention following system restarts.

Proxmox VE provides workload-level startup orchestration, while systemd manages operating system service dependencies.

## Automation Layers

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Virtualization | Proxmox VE | Virtual machine and container startup |
| Operating System | systemd | Service ordering and dependencies |
| Storage | Linux filesystem mounts | Persistent storage availability |
| Application | Docker Compose | Multi-container application management |
| Recovery | systemd timers | Recurring service recovery attempts |

## Proxmox Startup Configuration

All existing virtual machines and the Pi-hole LXC are configured to start automatically with the Proxmox host.

| Order | Workload | Startup Delay | Shutdown Timeout |
| --- | --- | --- | --- |
| 1 | Pi-hole | 60 seconds | 180 seconds |
| 2 | NetBird Gateway | 15 seconds | 60 seconds |
| 3 | Web Services | 30 seconds | 120 seconds |
| 4 | Media Server | 0 seconds | 180 seconds |

## Startup Design Rationale

### Pi-hole

Starts first to improve DNS availability for dependent infrastructure components.

### NetBird Gateway

Starts second to establish remote connectivity infrastructure.

### Web Services

Starts after foundational network services have been given initialization time.

### Media Server

Starts last because its application workloads depend on network connectivity and external storage availability.

## Logical Startup Workflow

Physical Host Initialization
    |
Proxmox VE Initialization
    |
Pi-hole LXC
    |
NetBird Gateway VM
    |
Web Services VM
    |
Media Server VM
    |
Guest Operating System Dependencies
    |
Application Services

## Dependency Management

Startup delays provide additional initialization time between workloads.

However, elapsed time does not guarantee that individual services, network connections, or external storage are available.

Explicit service dependencies are therefore used within the media server to supplement hypervisor-level startup ordering.

## Shutdown Management

Configured shutdown timeouts allow virtualized workloads time to terminate their operating systems and applications.

Shutdown sequencing is managed by Proxmox in reverse startup order.

Actual application shutdown behavior requires controlled validation.

## Configuration Validation

The following commands can be executed on the Proxmox host.

    qm list
    pct list
    qm config 101
    qm config 102
    qm config 103
    pct config 100

Review the onboot and startup configuration fields.

Configuration output should be sanitized before public release.

## Benefits

- Reduced manual startup intervention.
- Predictable infrastructure initialization order.
- Improved coordination of foundational services.
- Documented workload dependencies.
- Improved recovery following host restarts.

## Future Improvements

- Perform controlled infrastructure restart testing.
- Implement dependency availability monitoring.
- Validate graceful workload shutdown.
- Introduce automated infrastructure validation.
- Establish notifications for failed startup operations.
