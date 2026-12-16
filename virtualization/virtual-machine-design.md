
# Virtual Machine Design and Configuration

## Overview

The homelab utilizes KVM-based virtual machines
to separate infrastructure services into
independent operating system environments.

Virtual machines are grouped according to
operational responsibilities, resource requirements,
application dependencies, and maintenance needs.

## Design Objectives

- Independent workload environments
- Separation of infrastructure responsibilities
- Efficient physical resource utilization
- Consistent virtual hardware configuration
- Controlled workload startup and shutdown
- Simplified workload maintenance
- Centralized virtualization management
- Backup and recovery integration

## Virtual Machine Inventory

| Workload | vCPU | Memory | Boot Disk |
| --- | --- | --- | --- |
| Web Services | 2 | 3 GiB | 20 GiB |
| NetBird Gateway | 2 | 2 GiB | 12 GiB |
| Media Server | 3 | 4 GiB | 30 GiB |
| Total | 7 | 9 GiB | 62 GiB |

## Standard Virtual Hardware Configuration

| Component | Configuration |
| --- | --- |
| Virtualization Technology | KVM / QEMU |
| Guest OS Type | Linux |
| CPU Model | x86-64-v2-AES |
| Virtual CPU Sockets | 1 |
| SCSI Controller | VirtIO SCSI Single |
| QEMU Guest Agent | Enabled in Proxmox |
| Start at Boot | Enabled |

All three virtual machines utilize a consistent
virtual CPU model and SCSI controller configuration.

Firmware type, machine type, and individual disk
controller attachments were not explicitly verified.

## Web Services Virtual Machine

### Purpose

Provide centralized internal web application
routing and infrastructure service navigation.

### Resource Allocation

| Resource | Configuration |
| --- | --- |
| CPU | 2 vCPU |
| Memory | 3 GiB |
| Boot Disk | 20 GiB |
| Startup Order | 3 |
| Startup Delay | 30 seconds |
| Shutdown Timeout | 120 seconds |

### Hosted Services

- Docker
- Nginx Proxy Manager
- Homarr

### Design Rationale

Grouping web infrastructure services within
a dedicated virtual machine separates reverse
proxy functionality from media processing,
DNS infrastructure, and remote connectivity.

This simplifies application administration
and maintenance.

## NetBird Gateway Virtual Machine

### Purpose

Provide authorized remote network connectivity
through a dedicated overlay network gateway.

### Resource Allocation

| Resource | Configuration |
| --- | --- |
| CPU | 2 vCPU |
| Memory | 2 GiB |
| Boot Disk | 12 GiB |
| Startup Order | 2 |
| Startup Delay | 15 seconds |
| Shutdown Timeout | 60 seconds |

### Hosted Services

- NetBird
- WireGuard-based overlay connectivity

### Design Rationale

A dedicated virtual machine separates remote
access responsibilities from general application
hosting.

The gateway provides a defined infrastructure
component for remote routing, access management,
and connectivity troubleshooting.

## Media Server Virtual Machine

### Purpose

Provide containerized media applications
and supporting workload services.

### Resource Allocation

| Resource | Configuration |
| --- | --- |
| CPU | 3 vCPU |
| Memory | 4 GiB |
| Boot Disk | 30 GiB |
| Startup Order | 4 |
| Startup Delay | 0 seconds |
| Shutdown Timeout | 180 seconds |

### Hosted Technologies

- Docker
- Docker Compose
- YAMS
- Jellyfin
- Portainer
- Supporting media services

### Storage Integration

The media server utilizes local virtual storage
for its guest operating system and software.

Persistent media data is accessed through an
NFS mount hosted on the UGREEN NAS.

### Design Rationale

Containerized media workloads are grouped within
a dedicated virtual machine to separate application
dependencies, storage requirements, and maintenance
activities from foundational infrastructure services.

The media server receives the largest configured
virtual machine resource allocation.

## Virtual CPU Configuration

All virtual machines utilize the x86-64-v2-AES
virtual CPU model.

A consistent CPU model provides a common virtual
processor feature baseline across the workloads.

CPU resources are scheduled across the physical
processor rather than permanently dedicating
physical cores to each virtual machine.

## Virtual Storage Controller

The VirtIO SCSI Single controller is configured
for all three virtual machines.

VirtIO provides virtualization-oriented device
interfaces designed to reduce emulation overhead.

Actual disk configuration and storage performance
depend on the selected virtual disks, storage
backend, and guest operating system drivers.

## QEMU Guest Agent

QEMU Guest Agent integration is enabled within
the Proxmox configuration for all virtual machines.

Guest agent capabilities may include:

- Guest operating system information
- Network interface reporting
- Improved guest shutdown coordination
- Filesystem freeze and thaw operations
- Hypervisor-to-guest communication

The guest agent must also be installed and
operational inside each virtual machine.

The Proxmox configuration confirms that the
feature is enabled but does not independently
verify guest agent responsiveness.

## Automated Workload Startup

All virtual machines and the DNS Linux container
are configured to start automatically with the host.

| Order | Workload | Delay Before Next Workload |
| --- | --- | --- |
| 1 | DNS Services | 60 seconds |
| 2 | NetBird Gateway | 15 seconds |
| 3 | Web Services | 30 seconds |
| 4 | Media Server | 0 seconds |

The startup sequence establishes an ordering
that brings foundational infrastructure online
before the remaining application workloads.

Configured startup delays provide additional
initialization time between workload starts.

These delays do not independently confirm
application readiness or external storage availability.

## Automated Workload Shutdown

The normal ordered shutdown process reverses
the configured startup sequence.

| Shutdown Order | Workload | Timeout |
| --- | --- | --- |
| 1 | Media Server | 180 seconds |
| 2 | Web Services | 120 seconds |
| 3 | NetBird Gateway | 60 seconds |
| 4 | DNS Services | 180 seconds |

Shutdown timeouts define permitted waiting
periods rather than actual shutdown durations.

Graceful shutdown behavior requires operational
validation within each guest environment.

## Infrastructure Dependencies

| Workload | Primary Dependencies |
| --- | --- |
| Web Services | Network, DNS, Docker, backend services |
| NetBird Gateway | Network and overlay connectivity |
| Media Server | Network, DNS, Docker, NFS storage |

Hypervisor startup ordering is complemented
by operating system-level service management.

The media server utilizes systemd dependency
management and automated recovery to address
network storage startup failures.

## Workload Lifecycle Management

Virtual machine maintenance should account for:

- Guest operating system security updates
- Application compatibility
- Resource utilization
- Persistent storage availability
- Backup coverage
- Graceful shutdown
- Post-maintenance validation
- Infrastructure service dependencies

Virtual machine snapshots may assist with
short-term rollback where supported but are
not a substitute for independent backups.

## Current Limitations

- All virtual machines share one physical host.
- CPU resources are shared across workloads.
- Physical memory constrains additional deployment.
- Virtual machines depend on local storage.
- Media applications depend on NAS availability.
- Guest agent responsiveness requires validation.
- Startup and shutdown behavior requires formal testing.

## Validation

Virtual machine configurations were inspected
during the December 2026 infrastructure inventory.

Verification sources include:

- qm list
- qm config
- Proxmox management interface

The review confirmed CPU and memory allocation,
virtual boot disk capacities, CPU models,
SCSI controller configurations, automatic
startup settings, guest agent configuration,
and startup and shutdown parameters.

Operational performance and recovery tests
remain separate validation activities.

## Future Improvements

- Establish historical workload utilization baselines.
- Validate graceful shutdown behavior.
- Verify guest agent responsiveness.
- Document reusable virtual machine templates.
- Implement Terraform-based provisioning.
- Establish automated Linux configuration workflows.
- Perform documented workload recovery testing.

## References

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox Infrastructure](proxmox.md)
- [Service Inventory](../architecture/service-inventory.md)
- [ADR-001: Virtualization Platform](../architecture/design-decisions/adr-001-virtualization-platform.md)
- [ADR-007: Automated Service Recovery](../architecture/design-decisions/adr-007-automated-service-recovery.md)

## Security Notice

Actual virtual machine identifiers, internal
network addresses, credentials, and sensitive
guest configurations are excluded.
