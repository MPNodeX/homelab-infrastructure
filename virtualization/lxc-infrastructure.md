
# Linux Container Infrastructure

## Overview

The homelab utilizes Linux Containers (LXC)
for lightweight operating system-level
virtualization within Proxmox VE.

LXC provides an alternative to full virtual
machines for workloads that do not require
an independent operating system kernel.

The current LXC deployment hosts centralized
DNS infrastructure.

## Design Objectives

- Efficient resource utilization
- Lightweight infrastructure service deployment
- Separation of DNS responsibilities
- Reduced virtualization overhead
- Controlled container privileges
- Centralized container administration
- Integration with virtual infrastructure backups

## Container Inventory

| Component | Configuration |
| --- | --- |
| Workload | DNS Services |
| Virtualization | LXC |
| Operating System | Debian |
| CPU Allocation | 1 core |
| Memory Allocation | 1 GiB |
| Root Filesystem | 8 GiB |
| Swap Allocation | 512 MiB |
| Storage Backend | Local ZFS |
| Container Type | Unprivileged |
| Nesting | Enabled |
| Keyctl | Enabled |
| Start at Boot | Enabled |
| Startup Order | 1 |
| Startup Delay | 60 seconds |
| Shutdown Timeout | 180 seconds |

## LXC Architecture

Linux containers utilize operating system-level
virtualization to provide isolated application
and userspace environments.

Unlike KVM virtual machines, Linux containers
share the underlying host operating system kernel.

### Technology Comparison

| Characteristic | LXC | KVM |
| --- | --- | --- |
| Kernel | Shared host kernel | Independent guest kernel |
| Resource Overhead | Generally lower | Generally higher |
| Operating System Support | Compatible Linux environments | Independent supported guest operating systems |
| Isolation Model | Operating system-level isolation | Hardware-assisted virtualization |
| Current Use | DNS infrastructure | Web, remote access, and media services |

## Workload Responsibilities

The DNS container hosts two complementary
infrastructure services.

| Service | Responsibility |
| --- | --- |
| Pi-hole | DNS filtering and client query handling |
| Unbound | Recursive DNS resolution |

Separating DNS infrastructure from general
application workloads provides a dedicated
environment for network-wide name resolution.

Detailed resolver configuration is maintained
in the DNS infrastructure documentation.

## Resource Allocation

The container is allocated one CPU core,
1 GiB of memory, and an 8 GiB root filesystem.

The configuration reflects the relatively
lightweight requirements of the deployed
DNS workload.

Actual CPU and memory requirements will
be evaluated using future observability
measurements.

### Swap Configuration

The container has a configured swap
allocation of 512 MiB.

The Proxmox host reported no configured
swap during hardware inventory.

A container swap allowance does not
independently provide physical swap
capacity when none exists on the host.

## Container Privilege Model

The DNS container utilizes an unprivileged
container configuration.

Unprivileged containers map container user
identities to separate host user identities.

This reduces certain risks associated
with privileged container operation.

Unprivileged containers still share the
host kernel and require appropriate security
maintenance and resource access controls.

## Container Feature Configuration

### Nesting

Nesting is enabled in the current
container configuration.

This feature permits certain nested
container or namespace operations.

Enabling additional namespace functionality
can increase exposure to host kernel
interfaces.

The specific application dependency requiring
nesting has not been independently established.

### Keyctl

Keyctl is enabled in the current
container configuration.

This permits supported kernel keyring
operations within the unprivileged container.

The necessity of this feature for the
current DNS deployment requires further
evaluation.

### Feature Review

| Feature | Status | Consideration |
| --- | --- | --- |
| Unprivileged Container | Enabled | Reduced host-level privileges |
| Nesting | Enabled | Review compatibility requirements |
| Keyctl | Enabled | Review application requirements |

Additional container features should be
enabled only where justified by workload
requirements.

No container feature changes were made
during documentation collection.

## Container Storage

The container root filesystem utilizes
an 8 GiB allocation on local ZFS storage.

The dedicated root filesystem separates
DNS application files and configuration
from other virtual workloads.

Storage availability depends on the
underlying Proxmox host and its physical
SSD.

DNS configuration and persistent application
data require appropriate backup coverage.

## Container Network Integration

The DNS workload operates within the
Trusted network.

Clients across authorized network segments
may access the DNS infrastructure through
applicable gateway firewall policies.

Virtual network connectivity depends on
the Proxmox bridge and the physical
UniFi infrastructure.

DNS service accessibility and effective
firewall behavior are validated separately.

## Startup and Shutdown Architecture

DNS infrastructure is assigned the first
position in the host startup sequence.

| Setting | Configuration |
| --- | --- |
| Startup Order | 1 |
| Delay Before Next Guest | 60 seconds |
| Shutdown Timeout | 180 seconds |
| Automatic Startup | Enabled |

Starting the DNS container before other
workloads provides time for foundational
name resolution services to initialize.

A startup delay does not independently
confirm that Pi-hole and Unbound are
fully operational.

The normal reverse shutdown sequence
maintains the DNS container until the
remaining ordered workloads shut down.

## Availability Considerations

The DNS container represents an important
infrastructure service dependency.

| Failure Scenario | Potential Impact |
| --- | --- |
| Container Failure | Loss of centralized DNS services |
| Host Failure | Loss of hosted DNS infrastructure |
| Storage Failure | Loss of container filesystem availability |
| Network Failure | DNS service inaccessible to clients |
| Resolver Failure | External or internal name resolution issues |

Redundant DNS infrastructure is not
currently implemented.

Future monitoring will evaluate container
availability and resolver functionality.

## Container Maintenance

Maintenance should account for:

- Debian security updates
- Pi-hole updates
- Unbound updates
- Container resource utilization
- DNS configuration backups
- Authorized network accessibility
- Container feature requirements
- Post-maintenance DNS validation

Changes should be performed with awareness
of the DNS workload's infrastructure-wide
dependencies.

## Validation

Container configuration was reviewed using:

- pct list
- pct config

The inspection confirmed the Debian operating
system type, unprivileged configuration,
resource limits, ZFS root filesystem,
additional feature settings, and startup
configuration.

The container was reported running during
infrastructure inventory collection.

Operational DNS validation and recovery testing
are maintained as separate activities.

## Future Improvements

- Evaluate nesting and keyctl requirements.
- Monitor container CPU and memory utilization.
- Establish DNS availability monitoring.
- Review DNS configuration backup procedures.
- Evaluate redundant DNS infrastructure.
- Validate container restoration procedures.

## References

- [Proxmox Container Documentation](https://pve.proxmox.com/pve-docs/)
- [Pi-hole Documentation](https://docs.pi-hole.net/)
- [Unbound Documentation](https://unbound.docs.nlnetlabs.nl/)
- [Proxmox Infrastructure](proxmox.md)
- [DNS Infrastructure](../dns/)
- [ADR-004: DNS Infrastructure](../architecture/design-decisions/adr-004-pihole-unbound-dns.md)

## Security Notice

Container identifiers, actual network addresses,
credentials, and sensitive service configurations
are maintained separately from public documentation.
