
# Proxmox Virtualization Infrastructure

## Overview

The homelab utilizes Proxmox Virtual Environment
as its centralized virtualization platform.

Proxmox provides an integrated environment for
virtual machine management, Linux containers,
virtual networking, storage administration,
resource allocation, and infrastructure backups.

The virtualization platform consolidates multiple
infrastructure workloads onto a single physical
compute host while maintaining separation between
operational responsibilities.

## Design Objectives

- Centralized virtualization management
- Efficient physical resource utilization
- Independent workload environments
- Lightweight Linux container deployment
- VLAN-aware virtual networking
- Network-attached storage integration
- Infrastructure backup and recovery
- Maintainable workload configurations
- Future infrastructure automation
- Infrastructure expansion and capacity planning

## Physical Host Configuration

| Component | Specification |
| --- | --- |
| Manufacturer | HP |
| Model | EliteDesk 800 G4 DM 65W |
| Processor | Intel Core i5-8500 |
| CPU Architecture | x86-64 |
| Physical Cores | 6 |
| Logical Threads | 6 |
| Base CPU Frequency | 3.0 GHz |
| Maximum CPU Frequency | 4.1 GHz |
| Hardware Virtualization | Intel VT-x |
| Installed Memory | 16 GiB DDR4 |
| Memory Speed | 2667 MT/s |
| Memory Slots | 2 |
| Occupied Memory Slots | 1 |
| Local Storage | Kingston 120 GB SATA SSD |
| Network Controller | Intel I219-LM |
| Network Connectivity | 1 GbE |
| Hypervisor | Proxmox VE |

Detailed physical hardware specifications are
maintained in the infrastructure hardware
inventory.

## Hypervisor Architecture

Proxmox VE utilizes a Debian-based Linux host
with integrated virtualization and management
capabilities.

The infrastructure currently operates as a
single-node virtualization environment.

### Virtualization Technologies

| Technology | Responsibility |
| --- | --- |
| KVM | Hardware-assisted virtual machine execution |
| QEMU | Virtual machine device emulation |
| LXC | Operating system-level virtualization |
| Linux Bridge | Virtual workload networking |
| ZFS | Local virtual workload storage |
| NFS | Network-attached storage integration |

Virtual machines provide independent guest
operating system environments.

Linux containers provide lightweight workload
virtualization while sharing the host kernel.

Virtualization technology is selected according
to workload requirements, resource consumption,
and isolation considerations.

## Virtual Workload Inventory

| Workload | Platform | CPU | Memory | Disk |
| --- | --- | --- | --- | --- |
| Web Services | KVM VM | 2 vCPU | 3 GiB | 20 GiB |
| NetBird Gateway | KVM VM | 2 vCPU | 2 GiB | 12 GiB |
| Media Server | KVM VM | 3 vCPU | 4 GiB | 30 GiB |
| DNS Services | LXC | 1 core | 1 GiB | 8 GiB |
| Total | | 8 | 10 GiB | 70 GiB |

Resource values represent configured workload
allocations rather than measured utilization.

## Workload Architecture

### Web Services Virtual Machine

The Web Services VM provides centralized
application access and service navigation.

Hosted technologies include:

- Docker
- Nginx Proxy Manager
- Homarr

Reverse proxy responsibilities are separated
from remote network access and media workloads.

### Remote Access Gateway Virtual Machine

The NetBird Gateway VM provides dedicated
remote network connectivity.

Hosted technologies include:

- NetBird
- WireGuard-based overlay networking

Remote connectivity is maintained independently
of general application hosting.

### Media Server Virtual Machine

The Media Server VM provides containerized
media applications and supporting services.

Hosted technologies include:

- Docker
- Docker Compose
- Jellyfin
- YAMS
- Portainer
- Supporting media applications

Persistent media data is accessed through
network-attached storage using NFS.

### DNS Linux Container

The DNS workload operates within a dedicated
unprivileged Debian Linux container.

Hosted technologies include:

- Pi-hole
- Unbound

The container provides centralized DNS filtering
and recursive resolution independently of
general application workloads.

## Virtual Machine Configuration

All three virtual machines utilize the following
verified configuration characteristics:

- KVM-based virtualization
- Linux guest operating system configuration
- Single virtual CPU socket
- x86-64-v2-AES virtual CPU model
- Workload-specific CPU allocation
- Workload-specific memory allocation
- Dedicated virtual boot disks

Detailed virtual machine configuration and
design considerations are maintained separately.

## Linux Container Configuration

| Component | Configuration |
| --- | --- |
| Workload | DNS Services |
| Operating System | Debian |
| CPU Allocation | 1 core |
| Memory Allocation | 1 GiB |
| Root Filesystem | 8 GiB |
| Swap Allocation | 512 MiB |
| Storage Backend | ZFS |
| Security Model | Unprivileged |

An unprivileged container reduces certain
privilege-related risks by mapping container
user identities to unprivileged host identities.

Containers still share the host operating
system kernel and do not provide the same
isolation model as independent virtual machines.

## Virtual Networking

The Proxmox host integrates with the UniFi
network infrastructure through a physical
Ethernet interface and a VLAN-aware Linux bridge.

### Network Components

| Component | Responsibility |
| --- | --- |
| Physical Network Interface | Host connectivity to the physical network |
| Linux Bridge | Virtual workload network connectivity |
| Virtual Network Interfaces | Guest network connectivity |
| VLAN Awareness | Logical network integration |
| UniFi Gateway | Routing and firewall administration |

The virtualization host and its current
infrastructure workloads primarily utilize
the Trusted network.

Virtual workloads share the underlying physical
host network connection.

Detailed virtual interface settings, VLAN
assignments, and firewall configurations are
documented separately.

## Host Storage Architecture

The virtualization platform integrates local
storage with centralized NAS storage.

### Storage Resources

| Resource | Storage Type | Responsibility |
| --- | --- | --- |
| Local Storage | Directory | Local Proxmox storage |
| Local ZFS | ZFS Pool | Virtual workload storage |
| Media Storage | NFS | Centralized persistent media storage |
| Backup Storage | NFS | Infrastructure backup destination |

The physical compute host utilizes a single
120 GB SATA SSD.

Virtual workload disks are maintained locally,
while large media datasets and infrastructure
backups are maintained on the NAS.

ZFS provides storage management capabilities
but does not provide disk redundancy when
operating on a single physical drive.

Reported logical storage capacities should not
be interpreted as independent physical disks.

## Resource Management

### CPU Allocation

The physical virtualization host provides
six physical CPU cores.

Eight virtual CPU cores are currently configured
across virtual machines and Linux containers.

The resulting configured CPU allocation
ratio is approximately 1.33:1.

CPU overcommitment allows workloads to share
physical processing resources.

Actual resource contention depends on concurrent
workload demand rather than configured CPU
allocation alone.

### Memory Allocation

| Component | Capacity |
| --- | --- |
| Installed Physical Memory | 16 GiB |
| Virtual Machine Allocation | 9 GiB |
| Linux Container Allocation | 1 GiB |
| Combined Workload Allocation | 10 GiB |
| Remaining Nominal Capacity | 6 GiB |

Remaining memory is required for:

- Proxmox host processes
- Virtualization overhead
- ZFS caching
- Infrastructure management services
- Operating system processes
- Future workload expansion

A physical memory upgrade is planned before
deploying additional observability and database
infrastructure.

### Storage Allocation

Current virtual workloads utilize a combined
70 GiB of configured virtual boot disk and
container root filesystem capacity.

Configured virtual disk capacity does not
necessarily represent physical disk consumption.

Storage utilization and growth must be
evaluated using actual filesystem and
storage backend measurements.

## Infrastructure Management

The virtualization platform is administered
through the Proxmox web management interface
and Linux command-line utilities.

### Management Responsibilities

- Virtual machine provisioning
- Linux container provisioning
- Resource allocation
- Storage configuration
- Virtual network configuration
- Workload lifecycle management
- Host maintenance
- Backup administration
- Configuration inspection
- Infrastructure troubleshooting

### Management Utilities

| Utility | Responsibility |
| --- | --- |
| qm | Virtual machine management |
| pct | Linux container management |
| pvesm | Proxmox storage management |
| pveversion | Proxmox software version inspection |
| lscpu | Processor information |
| free | Memory utilization inspection |
| lsblk | Storage device inspection |
| ip | Network interface inspection |
| systemctl | Host service management |
| journalctl | System and service log inspection |

## Security Considerations

The virtualization layer incorporates workload
separation and controlled infrastructure access.

Security considerations include:

- Restricted hypervisor management access
- Network segmentation
- Independent virtual machine environments
- Unprivileged Linux container deployment
- Controlled remote access
- Infrastructure software maintenance
- Separation of sensitive configuration data
- Backup and configuration protection

Effective access controls and host security
configuration require continued validation.

The virtualization platform should not be
directly exposed to unauthorized external
network access.

## Infrastructure Availability

The virtualization platform currently operates
on a single physical host.

| Failure Scenario | Potential Impact |
| --- | --- |
| Physical Host Failure | Loss of hosted virtual workloads |
| Local SSD Failure | Loss of local virtualization storage |
| Physical NIC Failure | Loss of host and workload connectivity |
| Memory Exhaustion | Workload instability or termination |
| NAS Unavailability | Loss of network storage access |
| Hypervisor Maintenance | Temporary workload interruption |
| Configuration Error | Potential infrastructure service disruption |

Compute-level high availability is not
currently implemented.

Infrastructure resilience depends on appropriate
backup coverage, documented recovery procedures,
and controlled maintenance.

## Backup Integration

Proxmox utilizes network-attached storage
as a centralized infrastructure backup
destination.

Scheduled backups provide protection against
certain host and virtual workload failures.

The backup destination is physically separate
from the virtualization host but remains
within the local infrastructure environment.

Formal restore testing and additional
independent backup protection are planned.

Detailed backup schedules, retention policies,
and disaster recovery procedures are maintained
within the dedicated backup and recovery section.

## Operational Reliability

Previous infrastructure incidents demonstrated
the importance of understanding dependencies
between virtual workloads, networking, and
centralized storage.

Existing reliability improvements include:

- Network storage dependency management
- Docker startup dependency configuration
- Systemd-based automated service recovery
- Scheduled infrastructure backups
- Controlled host maintenance

Infrastructure recovery mechanisms are designed
to reduce unnecessary manual intervention.

Formal failure and recovery testing remains
part of the operational validation roadmap.

## Current Infrastructure Limitations

- Single physical virtualization host
- Single physical host SSD
- Single physical network interface
- Limited installed memory capacity
- Shared physical CPU resources
- No compute-level high availability
- Network storage dependencies
- Centralized monitoring pending deployment
- Formal disaster recovery testing pending

These limitations are documented to support
future infrastructure capacity planning and
architectural improvements.

## Validation

Physical host specifications and workload
configurations were reviewed during the
December 2026 infrastructure inventory.

Validation sources included:

- Proxmox management interface
- lscpu
- free -h
- dmidecode
- lsblk
- lspci
- ip
- qm list
- qm config
- pct list
- pct config
- pvesm status

All three virtual machines and the Linux
container were running during inventory
collection.

All configured storage resources reported
an active status.

These observations represent a point-in-time
configuration and availability baseline rather
than continuous monitoring results.

## Future Improvements

- Increase physical memory capacity.
- Establish historical resource utilization baselines.
- Deploy centralized virtualization monitoring.
- Implement Terraform-based workload provisioning.
- Implement Ansible configuration management.
- Evaluate Proxmox Backup Server.
- Establish repeatable workload deployment templates.
- Implement documented recovery testing.
- Evaluate future compute and network expansion.
- Assess high availability requirements as
  infrastructure grows.

## References

- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/)
- [Physical Infrastructure Architecture](../architecture/physical-architecture.md)
- [Hardware Inventory](../architecture/hardware-inventory.md)
- [Service Inventory](../architecture/service-inventory.md)
- [ADR-001: Virtualization Platform](../architecture/design-decisions/adr-001-virtualization-platform.md)
- [Network Infrastructure](../networking/)
- [Storage Infrastructure](../storage/)
- [Backup and Disaster Recovery](../backup-and-recovery/)

## Security Notice

This document provides a sanitized representation
of the virtualization infrastructure.

Actual management addresses, credentials, hardware
identifiers, virtual machine identifiers, and
sensitive operational configurations are excluded
from public documentation.
