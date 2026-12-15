
# Network Infrastructure

## Overview

The homelab utilizes Ubiquiti UniFi infrastructure
to provide centralized routing, managed switching,
wireless connectivity, network segmentation, and
firewall policy administration.

The network supports virtualized infrastructure,
containerized applications, centralized DNS,
network-attached storage, and secure remote access.

## Network Topology

![Network Topology](diagrams/network-topology.svg)

- [Editable Draw.io Diagram](diagrams/network-topology.drawio)
- [Detailed Network Topology](network-topology.md)

## Infrastructure Components

| Component | Platform | Responsibility |
| --- | --- | --- |
| Gateway | UniFi Cloud Gateway Fiber | Routing, firewall, and DHCP |
| Managed Switch | UniFi Flex Mini 2.5G | Managed Ethernet connectivity |
| Access Point | UniFi U7 Pro XG | Wi-Fi 7 wireless connectivity |
| Virtualization | Proxmox VE | Virtual workload connectivity |
| Network Storage | UGREEN NASync DXP2800 | Centralized persistent storage |
| DNS Filtering | Pi-hole | Centralized DNS filtering |
| Recursive DNS | Unbound | Recursive DNS resolution |
| Remote Access | NetBird | Encrypted remote connectivity |
| Reverse Proxy | Nginx Proxy Manager | Application-level routing |

## Design Objectives

- Centralized network administration
- Logical network segmentation
- Controlled inter-network communication
- Secure wireless connectivity
- Centralized IP address management
- Independent infrastructure service management
- Reliable storage connectivity
- Repeatable network validation
- Maintainable infrastructure documentation
- Future network expansion

## Logical Network Segmentation

| Network | Security Zone | Responsibility | Status |
| --- | --- | --- | --- |
| Core | Internal | Foundational network infrastructure | Deployed |
| Trusted | Internal | Trusted endpoints and infrastructure services | Deployed |
| IoT | Untrusted | Restricted connected devices | Deployed |
| Guest | Hotspot | Visitor connectivity | Deployed |
| Surveillance | Pending Design | Dedicated surveillance infrastructure | Planned |

Each deployed network utilizes a dedicated
IPv4 /24 subnet.

Network communication is governed by centralized
routing and zone-based firewall policies.

Core and Trusted currently share the Internal
firewall zone despite occupying separate VLANs.

## Network Capabilities

### Routing and Security

- VLAN-based network segmentation
- Zone-based firewall policies
- Stateful connection tracking
- Custom infrastructure access policies
- Management access restrictions
- Guest wireless client isolation
- Network-level IoT isolation

### Address Management

- Centralized DHCP services
- Independent DHCP address pools
- Automatic gateway distribution
- Configurable DNS server distribution
- Persistent infrastructure addressing
- IPv6 prefix delegation configuration

### Wireless Infrastructure

- Wi-Fi 7 access point
- Multiple wireless frequency bands
- Dedicated Trusted, IoT, and Guest networks
- Mixed WPA2/WPA3 security
- Band steering
- Wireless client isolation
- Centralized wireless administration

### Infrastructure Integration

- VLAN-aware Proxmox networking
- NFS-based storage connectivity
- Centralized DNS filtering and recursion
- Application reverse proxy services
- WireGuard-based remote access through NetBird
- Multicast and local service discovery

## Documentation Index

| Document | Description |
| --- | --- |
| [UniFi Infrastructure](unifi-infrastructure.md) | Network hardware and centralized administration |
| [Network Topology](network-topology.md) | Physical and logical network connectivity |
| [VLAN Segmentation](vlan-segmentation.md) | Network segmentation and trust boundaries |
| [Routing and Firewall Policies](routing-and-firewall-policies.md) | Routing architecture and security policies |
| [Multicast and Service Discovery](multicast-and-service-discovery.md) | mDNS, IGMP, and application discovery |
| [IP Addressing and DHCP](ip-addressing-and-dhcp.md) | IPv4, IPv6, DHCP, and DNS distribution |
| [Wireless Infrastructure](wireless-infrastructure.md) | Wireless architecture and security configuration |
| [Network Validation](network-validation.md) | Operational testing and validation methodology |
| [Network Diagrams](diagrams/) | Network diagrams and editable source files |

## Infrastructure Design Decisions

Network architecture decisions are documented
through Architecture Decision Records.

- [ADR-002: UniFi Network Segmentation](../architecture/design-decisions/adr-002-unifi-network-segmentation.md)
- [Architecture Decision Records](../architecture/design-decisions/)

## Current Implementation Status

| Capability | Status |
| --- | --- |
| Physical Network Infrastructure | Deployed |
| VLAN Segmentation | Deployed |
| Zone-Based Firewall | Configured |
| Centralized DHCP | Deployed |
| DNS Infrastructure | Deployed |
| Wireless Infrastructure | Deployed |
| Remote Access Gateway | Deployed |
| IPv6 Prefix Delegation | Configured |
| Network Validation Framework | Documented |
| Comprehensive Operational Testing | Pending |
| Centralized Network Monitoring | Planned |
| Surveillance Network | Planned |

Configuration inspection does not independently
establish successful operational testing.

## Known Limitations

- Centralized gateway represents a potential
  single point of failure.
- Wireless infrastructure utilizes one access point.
- Core and Trusted share the Internal firewall zone.
- Trusted endpoints and server workloads share
  a logical network.
- Proxmox currently utilizes a 1 GbE connection.
- The wireless access point currently negotiates
  a 1 GbE uplink.
- Intermittent AirPlay reliability requires
  further investigation.
- Comprehensive network performance baselines
  have not yet been established.
- Operational IPv6 connectivity requires validation.

## Future Improvements

- Complete operational network validation.
- Establish network performance baselines.
- Implement centralized infrastructure monitoring.
- Review firewall policy scope and effectiveness.
- Resolve cross-VLAN AirPlay reliability issues.
- Evaluate dedicated infrastructure segmentation.
- Evaluate multi-gigabit uplink requirements.
- Implement the planned surveillance network.
- Maintain recoverable network configuration backups.
- Develop repeatable network maintenance procedures.

## Documentation Status

| Documentation Area | Status |
| --- | --- |
| Network Infrastructure Overview | Complete |
| Physical and Logical Topology | Complete |
| Network Diagrams | Complete |
| VLAN Segmentation | Complete |
| Routing and Firewall Architecture | Complete |
| Multicast and Service Discovery | Complete |
| IP Addressing and DHCP | Complete |
| Wireless Infrastructure | Complete |
| Validation Methodology | Complete |
| Operational Test Results | Pending |

Baseline networking documentation completed
on December 15, 2026.

Documentation will evolve alongside infrastructure
changes, operational testing, and remediation.

## Security and Privacy

This documentation provides a sanitized
representation of the deployed infrastructure.

Actual IP addresses, VLAN identifiers, wireless
network names, device identifiers, credentials,
and sensitive operational configurations are
excluded from public documentation.

Illustrative network addresses do not represent
live infrastructure configuration.

## Related Documentation

- [Infrastructure Architecture](../architecture/)
- [DNS Infrastructure](../dns/)
- [Infrastructure Security](../security/)
- [Infrastructure Observability](../observability/)
- [Main Repository](../README.md)
