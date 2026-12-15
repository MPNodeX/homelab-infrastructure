
# UniFi Network Infrastructure

## Overview

The homelab utilizes Ubiquiti UniFi network infrastructure
to provide centralized network administration, routing,
switching, wireless connectivity, and network segmentation.

The network serves as the connectivity foundation for
virtualized workloads, centralized storage, infrastructure
services, trusted endpoints, IoT devices, and guest devices.

## Design Objectives

- Centralized network administration
- Logical network segmentation
- Controlled communication between network segments
- Secure infrastructure connectivity
- Integration with virtualized workloads
- Wired and wireless network management
- Multi-gigabit network expansion
- Maintainability and troubleshooting
- Infrastructure reliability

## Network Hardware

| Device | Model | Responsibility |
| --- | --- | --- |
| Cloud Gateway Fiber | UCG-Fiber | Gateway, routing, and firewall |
| Flex Mini 2.5G | USW-Flex-2.5G-5 | Managed network switching |
| U7 Pro XG | U7-Pro-XG | Wireless network connectivity |

Detailed hardware specifications are maintained in the
central infrastructure hardware inventory.

## Gateway Infrastructure

The Cloud Gateway Fiber provides centralized network
management and serves as the primary network gateway.

### Responsibilities

- Internet connectivity
- Layer 3 routing
- Inter-VLAN routing
- Firewall policy enforcement
- DHCP administration
- Network configuration management
- Network monitoring capabilities

### Design Considerations

Centralizing routing and firewall administration provides
a consistent location for managing network connectivity
and security boundaries.

The gateway represents a critical infrastructure component.
Gateway failure may interrupt internet connectivity and
routed communication between network segments.

## Switching Infrastructure

The Flex Mini 2.5G provides managed wired network
connectivity.

### Responsibilities

- Ethernet switching
- VLAN-aware network connectivity
- Wired endpoint connectivity
- Integration with UniFi network management
- Multi-gigabit Ethernet connectivity

### Design Considerations

Managed switching enables logical network segmentation
without requiring separate physical switching hardware
for every network.

Port configuration and VLAN assignments must remain
consistent with the gateway and connected devices.

## Wireless Infrastructure

The U7 Pro XG provides wireless network connectivity
within the homelab environment.

### Responsibilities

- Wireless client connectivity
- Integration with UniFi network management
- Wireless network configuration
- VLAN-associated wireless connectivity
- Support for multiple device trust categories

### Design Considerations

Wireless network assignments support logical separation
between device categories.

Wireless connectivity and service discovery requirements
must be considered when implementing network isolation.

Detailed wireless network assignments and radio
configuration will be documented separately.

## Network Segmentation

The infrastructure utilizes VLAN-based segmentation
to separate devices according to their responsibilities
and trust requirements.

| Network | Purpose | Status |
| --- | --- | --- |
| Core | Core network infrastructure | Deployed |
| Trusted | Trusted endpoints and infrastructure workloads | Deployed |
| IoT | Internet-connected devices | Deployed |
| Guest | Guest connectivity | Deployed |
| Surveillance | Dedicated surveillance infrastructure | Planned |

VLANs establish separate logical broadcast domains.

Firewall policies determine which routed communications
are permitted between network segments.

Network segmentation alone does not guarantee isolation
without appropriate routing and access controls.

## Virtualization Integration

The Proxmox virtualization platform integrates with
the UniFi network through a VLAN-aware Linux bridge.

This architecture supports virtual machine and Linux
container connectivity while providing a foundation
for future workload-specific network segmentation.

Current infrastructure workloads primarily operate
within the Trusted network.

### Connected Infrastructure

- Proxmox virtualization host
- Pi-hole and Unbound DNS infrastructure
- Web Services virtual machine
- NetBird remote access gateway
- Media Server virtual machine
- UGREEN network-attached storage

## Infrastructure Service Integration

| Service | Network Responsibility |
| --- | --- |
| Pi-hole | Centralized DNS filtering |
| Unbound | Recursive DNS resolution |
| NetBird | Secure remote network connectivity |
| Nginx Proxy Manager | Web application reverse proxy |
| NFS | Network-based storage connectivity |
| Proxmox VE | Virtual workload networking |

Network infrastructure provides the underlying
connectivity required by these services.

Individual service access requirements and dependencies
will be documented within their respective infrastructure
sections.

## Network Security

Network security is approached through logical
segmentation, centralized firewall administration,
and controlled access to infrastructure resources.

### Security Objectives

- Restrict unnecessary inter-network communication.
- Separate devices according to trust requirements.
- Limit unnecessary infrastructure exposure.
- Maintain controlled remote access.
- Validate required application connectivity.
- Preserve infrastructure management access.

Detailed firewall rules and their effectiveness require
separate configuration review and connectivity testing.

## Network Availability

The network currently relies on a single primary gateway,
managed access switch, and wireless access point.

### Availability Considerations

- Gateway failure may affect routed connectivity.
- Switch failure may affect connected wired devices.
- Access point failure may affect wireless connectivity.
- DNS availability affects hostname-based service access.
- Network interruptions may affect NFS-dependent services.
- Cross-network service discovery requires appropriate
  network configuration.

## Known Operational Challenges

Cross-VLAN AirPlay reliability remains an open
troubleshooting item.

The objective is to maintain network segmentation while
allowing required discovery and communication between
authorized devices.

Previous infrastructure startup issues also demonstrated
the importance of network availability for storage-dependent
application workloads.

These issues will be documented separately through
troubleshooting procedures and incident analysis.

## Capacity and Expansion

The deployed network hardware supports future
multi-gigabit network expansion.

Potential improvements include:

- Evaluation of negotiated Ethernet link speeds
- Additional managed switching capacity
- Dedicated infrastructure network segmentation
- Dedicated surveillance network
- Centralized network monitoring
- Improved network configuration backup coverage
- Isolated networking and security testing environments

Future expansion will be based on infrastructure
requirements, measured utilization, and operational
complexity.

## Validation

Physical network hardware was verified through the
UniFi management interface during infrastructure
inventory collection.

All three UniFi network devices were reported online
at the time of inventory collection.

Detailed VLAN assignments, switch port configurations,
firewall policies, DHCP settings, and wireless network
configurations will be verified during subsequent
network documentation.

## References

- [UniFi Documentation](https://help.ui.com/)
- [Hardware Inventory](../architecture/hardware-inventory.md)
- [Logical Infrastructure Architecture](../architecture/logical-architecture.md)
- [ADR-002: Network Segmentation](../architecture/design-decisions/adr-002-unifi-network-segmentation.md)
- [Infrastructure Security](../security/)

## Security Notice

Internal network addresses, MAC addresses, wireless
credentials, device identifiers, and sensitive firewall
configurations are intentionally excluded from this
public documentation.
