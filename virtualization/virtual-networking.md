
# Proxmox Virtual Networking

## Overview

The Proxmox virtualization platform integrates
with the physical UniFi network infrastructure
through a VLAN-aware Linux network bridge.

Virtual networking provides connectivity for
virtual machines, Linux containers, and the
hypervisor management interface.

## Design Objectives

- Centralized virtual workload connectivity
- Integration with physical network infrastructure
- VLAN-aware networking
- Predictable infrastructure management addressing
- Controlled network segmentation
- Efficient physical interface utilization
- Future workload-specific network assignments

## Physical Network Interface

| Component | Configuration |
| --- | --- |
| Network Controller | Intel I219-LM |
| Host Interface | nic0 |
| Physical Link Speed | 1 GbE |
| Interface Addressing Mode | Manual |
| Connected Bridge | vmbr0 |

The physical Ethernet interface provides
connectivity between the virtualization
host and UniFi network infrastructure.

Host IP addressing is configured on the
logical Linux bridge rather than directly
on its physical bridge port.

## Linux Bridge Configuration

| Setting | Configuration |
| --- | --- |
| Bridge Interface | vmbr0 |
| Addressing Mode | Static IPv4 |
| Physical Bridge Port | nic0 |
| VLAN Awareness | Enabled |
| Configured VLAN Range | 2-4094 |
| Spanning Tree Protocol | Disabled |
| Forwarding Delay | 0 seconds |
| Automatic Interface Activation | Enabled |

The Linux bridge provides Layer 2 connectivity
between the physical network and virtual
workload network interfaces.

## Sanitized Bridge Configuration

The following configuration represents the
verified host bridge settings with example
management addresses.

    auto lo
    iface lo inet loopback

    iface nic0 inet manual

    auto vmbr0
    iface vmbr0 inet static
        address 10.100.20.14/24
        gateway 10.100.20.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

The IP address and gateway are illustrative
and are not live infrastructure configuration.

This example is provided for architectural
documentation rather than direct deployment.

## VLAN-Aware Networking

VLAN awareness enables the Linux bridge
to support VLAN-tagged virtual networking.

Virtual workload interfaces can be assigned
appropriate VLAN configurations according
to infrastructure requirements.

The configured bridge VLAN range is 2-4094.

This range does not establish that all VLANs
are deployed, permitted on physical switch
ports, or assigned to virtual workloads.

Effective VLAN connectivity depends on:

- Physical switch and gateway configuration
- Port profiles
- Bridge configuration
- Guest network interface configuration
- VLAN tagging
- Applicable security policies

## Current Network Integration

The Proxmox management interface and the
existing infrastructure workloads primarily
operate within the Trusted network.

| Workload | Network Responsibility |
| --- | --- |
| Proxmox Host | Virtualization administration |
| DNS Container | Centralized DNS services |
| Web Services VM | Internal application routing |
| NetBird Gateway VM | Remote network access |
| Media Server VM | Application and storage connectivity |

Individual virtual interface tagging and
adapter types were not collected during
this configuration review.

## Virtual Network Interfaces

Virtual machines commonly utilize host-side
virtual network interfaces connected to
the Linux bridge.

Linux containers utilize virtual Ethernet
interfaces to integrate with host networking.

These virtual interfaces share the underlying
physical host connection.

Previous interface inspection confirmed
the presence of virtual machine TAP interfaces,
container virtual Ethernet interfaces, and
Proxmox firewall-related interfaces.

Their presence does not independently confirm
effective firewall rule enforcement.

## Layer 2 and Layer 3 Responsibilities

| Component | Responsibility |
| --- | --- |
| Linux Bridge | Layer 2 virtual network connectivity |
| Physical NIC | Ethernet connectivity |
| UniFi Gateway | Layer 3 routing and network policies |
| Pi-hole | Client DNS resolution and filtering |
| NetBird | Authorized overlay network connectivity |

Network segmentation spans both physical
and virtual infrastructure.

A VLAN-aware bridge does not independently
provide routed firewall policy enforcement.

## Network Performance Considerations

The physical host interface operates at
a negotiated 1 GbE link speed.

All virtual workloads share this physical
network connection for external connectivity.

Potential bandwidth consumers include:

- Virtual machine network traffic
- Container network traffic
- NFS media storage transfers
- Proxmox backup transfers
- Remote access connectivity
- Infrastructure management traffic

Virtual traffic between workloads on the same
host may remain within the virtual networking
infrastructure.

Actual forwarding paths depend on the
destination and network configuration.

## Network Availability

The virtualization host currently utilizes
one physical network interface.

Network interface bonding and physical
network redundancy are not deployed.

| Failure Scenario | Potential Impact |
| --- | --- |
| Physical NIC Failure | Loss of host network connectivity |
| Incorrect Bridge Configuration | Loss of management or workload connectivity |
| VLAN Configuration Error | Incorrect network assignment or isolation |
| Gateway Failure | Loss of routed connectivity |
| Network Congestion | Reduced workload network performance |
| NAS Network Failure | Loss of dependent network storage access |

## Network Administration

Relevant read-only diagnostic commands include:

    ip -br link
    ip -br addr
    ip route
    bridge link
    bridge vlan show

Configuration inspection can be performed
using the Proxmox management interface
or the host network interfaces file.

Network modifications should account for
the possibility of losing remote access
to the virtualization host.

## Validation

The host network configuration was reviewed
during December 2026.

Inspection confirmed:

- Static bridge addressing
- Physical interface association
- Automatic bridge activation
- VLAN-aware bridge configuration
- Configured VLAN range
- Disabled spanning tree
- Zero configured forwarding delay

Individual guest interface assignments,
effective VLAN forwarding, and virtual
firewall behavior require further validation.

No network configuration changes were
performed during documentation collection.

## Future Improvements

- Document individual guest network interfaces.
- Validate VLAN configuration and port profiles.
- Evaluate dedicated server network segmentation.
- Establish virtual network performance baselines.
- Monitor host network interface utilization.
- Evaluate additional network interface capacity.
- Document network configuration recovery procedures.

## References

- [Proxmox VE Network Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox Infrastructure](proxmox.md)
- [Network Topology](../networking/network-topology.md)
- [VLAN Segmentation](../networking/vlan-segmentation.md)
- [Routing and Firewall Policies](../networking/routing-and-firewall-policies.md)

## Security Notice

This document contains sanitized example
network configurations.

Actual management addresses, device identifiers,
guest interface details, and sensitive access
policies are maintained separately.
