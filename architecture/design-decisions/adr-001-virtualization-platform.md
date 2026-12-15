
# ADR-001: Proxmox VE as the Virtualization Platform

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Virtualization |
| Implementation | Deployed |
| Documented | 2026-12-14 |

## Context

The homelab requires a centralized virtualization
platform capable of hosting multiple infrastructure
services on resource-constrained physical hardware.

The platform must support independent workloads,
centralized management, virtual networking,
network-attached storage, and backup capabilities.

The available compute platform consists of an HP
EliteDesk 800 G4 DM with six physical CPU cores,
16 GiB of memory, and local solid-state storage.

## Decision Drivers

- Efficient utilization of physical hardware
- Support for Linux virtual machines
- Lightweight operating system virtualization
- Centralized infrastructure management
- VLAN-aware virtual networking
- Network-attached storage integration
- Backup and recovery capabilities
- Low licensing overhead
- Infrastructure learning opportunities
- Future automation capabilities

## Alternatives

The following alternatives represent a retrospective
comparison of potential virtualization approaches.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Proxmox VE | Integrated KVM, LXC, storage and management | Requires Linux administration knowledge |
| VMware ESXi | Mature enterprise virtualization ecosystem | Licensing and hardware compatibility considerations |
| Microsoft Hyper-V | Strong Microsoft ecosystem integration | Different management and host platform requirements |
| Bare-metal Linux | Minimal virtualization overhead | Reduced workload separation and centralized VM management |
| Docker-only host | Lightweight application deployment | Does not provide independent guest operating systems |

## Decision

Proxmox VE is the selected virtualization platform
for the homelab infrastructure.

The platform utilizes KVM-based virtual machines
and LXC-based operating system virtualization.

Local ZFS storage supports virtual workload storage,
while NFS provides access to centralized NAS resources.

## Rationale

Proxmox VE provides an integrated environment for
managing virtual machines, Linux containers, storage,
networking, and infrastructure backups.

Its combination of virtualization technologies allows
workloads to be deployed according to their individual
resource and isolation requirements.

Lightweight services can utilize Linux containers,
while workloads requiring independent operating system
environments can utilize virtual machines.

This flexibility supports efficient hardware utilization
without requiring separate physical systems for each
infrastructure service.

## Implementation

The current virtualization environment contains:

| Workload | Platform | CPU | Memory |
| --- | --- | --- | --- |
| Web Services | KVM | 2 vCPU | 3 GiB |
| NetBird Gateway | KVM | 2 vCPU | 2 GiB |
| Media Server | KVM | 3 vCPU | 4 GiB |
| DNS Services | LXC | 1 core | 1 GiB |

Virtual networking utilizes a VLAN-aware Linux bridge
integrated with the UniFi network infrastructure.

Local ZFS storage provides virtual workload storage.

NFS storage provides centralized media storage and
a destination for scheduled infrastructure backups.

## Positive Consequences

- Centralized virtualization management
- Improved physical hardware utilization
- Independent workload environments
- Flexible resource allocation
- Support for virtual machines and Linux containers
- Integrated backup capabilities
- Centralized storage integration
- VLAN-aware virtual networking
- Opportunities for infrastructure automation

## Trade-offs and Limitations

- All virtual workloads depend on a single physical host.
- Physical memory limits additional workload deployment.
- ZFS caching requires consideration during capacity planning.
- CPU resources are shared across virtual workloads.
- Hypervisor maintenance may interrupt hosted services.
- High availability is not currently implemented.
- Administration requires familiarity with Linux,
  virtualization, storage, and networking.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Physical host failure | Scheduled NAS-based workload backups | Implemented |
| Local storage failure | Maintain independent workload backups | Implemented |
| Memory constraints | Increase physical memory capacity | Planned |
| Resource contention | Monitor historical CPU and memory utilization | Planned |
| Configuration loss | Maintain infrastructure documentation | In progress |
| Backup storage failure | Implement additional off-device backups | Planned |
| Unverified recovery capability | Perform documented restore testing | Planned |

## Validation

The virtualization platform has been validated through
the deployment and operation of three virtual machines
and one Linux container.

Inventory verification was performed using:

- lscpu
- free -h
- qm list
- qm config
- pct list
- pct config
- pvesm status

All virtual workloads were running and all configured
storage resources were active during inventory
collection.

Historical performance measurements and formal disaster
recovery validation remain future improvements.

## Future Considerations

- Increase physical memory capacity.
- Establish centralized infrastructure monitoring.
- Implement infrastructure as code.
- Evaluate Proxmox Backup Server.
- Expand compute capacity as workload demand increases.
- Evaluate multi-host virtualization and high availability
  if future requirements justify the additional complexity.

## References

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Physical Architecture](../physical-architecture.md)
- [Logical Architecture](../logical-architecture.md)
- [Hardware Inventory](../hardware-inventory.md)
- [Service Inventory](../service-inventory.md)
