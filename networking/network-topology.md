
# Network Topology

## Overview

The homelab implements a centralized network topology
using Ubiquiti UniFi routing, managed switching, and
wireless infrastructure.

The topology integrates centralized virtualization,
network-attached storage, wireless endpoints, and
logically segmented networks.

## Network Topology Diagram

![Network Topology](diagrams/network-topology.svg)

## Design Objectives

- Centralized routing and firewall administration
- Logical network segmentation
- Multi-gigabit storage connectivity
- Integration with virtualized infrastructure
- Wired and wireless endpoint connectivity
- Maintainable network configuration
- Infrastructure expansion capabilities

## Physical Network Infrastructure

| Component | Device | Responsibility |
| --- | --- | --- |
| Gateway | UniFi Cloud Gateway Fiber | Routing, firewall, and network administration |
| Managed Switch | UniFi Flex Mini 2.5G | Wired network connectivity |
| Wireless Access Point | UniFi U7 Pro XG | Wireless connectivity |
| Virtualization Host | HP EliteDesk 800 G4 DM | Virtual infrastructure connectivity |
| Network Storage | UGREEN NASync DXP2800 | Centralized persistent storage |

## Physical Connectivity

| Source | Destination | Negotiated Link Speed |
| --- | --- | --- |
| ISP Connection | Cloud Gateway Fiber | Not documented |
| Cloud Gateway Fiber | Flex Mini 2.5G | 2.5 GbE |
| Cloud Gateway Fiber | Proxmox Host | 1 GbE |
| Cloud Gateway Fiber | U7 Pro XG | 1 GbE |
| Flex Mini 2.5G | Network Storage | 2.5 GbE |

Link speeds represent observed negotiated connections
rather than maximum hardware capabilities.

## Gateway Architecture

The Cloud Gateway Fiber serves as the primary
network routing and security platform.

Its responsibilities include:

- Internet connectivity
- Inter-VLAN routing
- Firewall policy enforcement
- DHCP administration
- Network configuration management
- Integration with managed network devices

The virtualization host, managed switch, and wireless
access point connect through the gateway infrastructure.

## Switching Architecture

The Flex Mini 2.5G provides multi-gigabit Ethernet
connectivity.

The managed switch connects to the gateway using
a negotiated 2.5 GbE uplink.

The network-attached storage connection also operates
at a reported 2.5 GbE link speed.

Managed switching supports logical network segmentation
and future wired infrastructure expansion.

## Virtualization Network Integration

The Proxmox virtualization host connects directly
to the UniFi gateway using a physical Ethernet
interface.

A VLAN-aware Linux bridge provides connectivity
for virtual machines and Linux containers.

### Connected Virtual Workloads

| Workload | Platform | Responsibility |
| --- | --- | --- |
| DNS Services | LXC | DNS filtering and recursive resolution |
| Web Services | VM | Reverse proxy and application dashboard |
| Remote Access Gateway | VM | Secure remote connectivity |
| Media Server | VM | Containerized application hosting |

Virtual workloads share the underlying physical
network interface of the virtualization host.

Although UniFi may identify individual virtual
workloads as separate network clients, these
workloads do not represent independent physical
Ethernet connections.

## Wireless Network Architecture

The U7 Pro XG provides centralized wireless
connectivity for personal endpoints and IoT devices.

Separate wireless network configurations support
different device categories.

Observed wireless clients include devices utilizing
multiple generations of Wi-Fi technology.

The access point currently operates with a reported
1 GbE uplink despite supporting higher interface
speeds.

## Logical Network Architecture

| Network | Responsibility | Status |
| --- | --- | --- |
| Core | Core network infrastructure | Deployed |
| Trusted | Trusted endpoints and infrastructure services | Deployed |
| IoT | Restricted connected devices | Deployed |
| Guest | Guest connectivity | Deployed |
| Surveillance | Dedicated surveillance devices | Planned |

Logical network segmentation is implemented using
VLANs and centralized gateway firewall policies.

Detailed VLAN configuration is maintained separately.

## Network Storage Connectivity

The NAS provides centralized persistent storage
and infrastructure backup storage.

NFS provides filesystem connectivity between
storage-dependent workloads and the NAS.

The network storage path includes:

- Virtualization host network interface
- Gateway switching infrastructure
- Managed network switch
- NAS network interface

Although the NAS connection supports 2.5 GbE,
the virtualization host currently connects at
1 GbE.

The virtualization host connection therefore
represents a potential bandwidth constraint for
network storage access.

Actual storage performance has not yet been
benchmarked.

## Network Availability

The current topology contains several potential
single points of failure.

| Component | Potential Impact |
| --- | --- |
| Gateway | Internet and routed network connectivity |
| Managed Switch | Connected wired devices and NAS accessibility |
| Access Point | Wireless client connectivity |
| Proxmox Network Interface | Virtual workload connectivity |
| NAS Network Interface | Network storage availability |

Redundant networking infrastructure is not currently
documented or implemented.

## Capacity Planning

Future network improvements may include:

- Evaluate virtualization host network throughput.
- Investigate access point uplink limitations.
- Establish network storage performance baselines.
- Expand multi-gigabit connectivity.
- Implement centralized network monitoring.
- Evaluate dedicated infrastructure network segments.
- Deploy a dedicated surveillance network.

Infrastructure expansion will be based on measured
requirements rather than hardware capability alone.

## Validation

Physical network connectivity was reviewed on
December 15, 2026, using the UniFi management
interface.

Validation sources included:

- UniFi Topology
- UniFi port inventory
- Negotiated Ethernet link speeds
- Existing Proxmox network interface inventory

Physical connectivity and reported link speeds
were documented.

Detailed port profiles, VLAN tagging, wireless
assignments, and network performance measurements
require additional validation.

## References

- [UniFi Network Infrastructure](unifi-infrastructure.md)
- [VLAN Segmentation](vlan-segmentation.md)
- [Routing and Firewall Policies](routing-and-firewall-policies.md)
- [Hardware Inventory](../architecture/hardware-inventory.md)
- [Service Inventory](../architecture/service-inventory.md)

## Security Notice

This document provides a sanitized representation
of the network topology.

Personal device names, network addresses, MAC
addresses, wireless identifiers, and detailed
operational configurations are excluded.
