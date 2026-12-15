
# VLAN-Based Network Segmentation

## Overview

The homelab implements Virtual Local Area Networks
to logically separate infrastructure, trusted
endpoints, IoT devices, and guest connectivity.

Network segmentation is centrally managed through
the UniFi network infrastructure.

The architecture establishes separate broadcast
domains while allowing controlled communication
through gateway routing and firewall policies.

## Design Objectives

- Separate devices according to trust requirements.
- Reduce unnecessary lateral network communication.
- Establish logical security boundaries.
- Maintain authorized infrastructure accessibility.
- Support wired and wireless network integration.
- Integrate virtualized workloads.
- Support future network expansion.

## Network Segment Inventory

| Network | Address Space | Responsibility | Status |
| --- | --- | --- | --- |
| Core | Private IPv4 /24 | Core network infrastructure | Deployed |
| Trusted | Private IPv4 /24 | Trusted endpoints and infrastructure services | Deployed |
| IoT | Private IPv4 /24 | Restricted connected devices | Deployed |
| Guest | Private IPv4 /24 | Guest connectivity | Deployed |
| Surveillance | Pending | Dedicated surveillance infrastructure | Planned |

Each deployed network utilizes a dedicated VLAN
and IPv4 subnet.

Actual VLAN identifiers and subnet assignments
are maintained in private operational documentation.

## Core Network

The Core network is intended for foundational
network infrastructure.

### Design Responsibilities

- Core network device management
- Foundational network connectivity
- Separation of infrastructure management traffic

Detailed management interface assignments and
effective access policies require validation.

## Trusted Network

The Trusted network supports authorized personal
endpoints and infrastructure workloads.

### Connected Infrastructure

- Proxmox virtualization host
- Virtual machines and Linux containers
- Network-attached storage
- DNS infrastructure
- Reverse proxy infrastructure
- Remote access gateway
- Authorized personal endpoints

### Design Considerations

Infrastructure services and trusted personal
endpoints currently share the Trusted network.

This simplifies application connectivity but
introduces a shared trust boundary.

A dedicated infrastructure or server network
may be evaluated as future requirements evolve.

## IoT Network

The IoT network provides logical separation
for connected devices with different security
and management requirements.

### Design Responsibilities

- Separate connected devices from trusted infrastructure.
- Restrict unnecessary access to internal resources.
- Maintain required internet connectivity.
- Permit authorized infrastructure service access.
- Support required local service discovery.

Application-specific connectivity may require
controlled firewall exceptions.

## Guest Network

The Guest network provides a dedicated logical
segment for guest connectivity.

### Design Objectives

- Separate guest devices from trusted endpoints.
- Restrict unnecessary infrastructure access.
- Maintain required internet connectivity.
- Preserve network security boundaries.

Effective guest isolation and wireless assignment
require separate validation.

## Surveillance Network

A dedicated surveillance network is planned
for future camera and surveillance infrastructure.

Potential design requirements include:

- Logical separation of surveillance devices
- Controlled access to recording infrastructure
- Restricted internet connectivity where appropriate
- Authorized management access
- Dedicated surveillance security policies

The surveillance network has not yet been deployed.

## VLAN and Subnet Design

Each deployed network utilizes a /24 IPv4 subnet.

A conventional /24 subnet provides 256 total
IPv4 addresses, with 254 usable host addresses.

Available client capacity is further reduced
by gateway addresses, reserved addresses, and
infrastructure assignments.

VLAN identifiers and IP subnet identifiers are
independent configuration attributes.

## Routing Architecture

The UniFi gateway provides Layer 3 routing
between configured networks.

VLANs separate Layer 2 broadcast domains.

Firewall policies regulate routed communication
between security zones and network interfaces.

VLAN segmentation alone does not guarantee
effective network isolation.

## Virtualization Integration

The Proxmox virtualization platform utilizes a
VLAN-aware Linux network bridge.

This architecture supports virtual workload
connectivity and provides a foundation for
future workload-specific VLAN assignments.

Current virtual infrastructure primarily resides
within the Trusted network.

Future workload segmentation will be evaluated
against security and application requirements.

## Infrastructure Service Access

Different network segments may require controlled
access to shared infrastructure services.

| Service | Connectivity Requirement |
| --- | --- |
| DNS | Resolution through authorized DNS infrastructure |
| DHCP | Network address configuration |
| Reverse Proxy | Access to authorized web applications |
| Media Services | Authorized application connectivity |
| Network Storage | Access from approved infrastructure workloads |
| Remote Access | Authorized remote connectivity |
| Service Discovery | Approved cross-network discovery |

Required connectivity should be implemented using
appropriately scoped firewall policies.

## Network Security Principles

- Maintain explicit trust boundaries.
- Restrict unnecessary access between networks.
- Permit required infrastructure services.
- Apply least-privilege access where practical.
- Validate IPv4 and IPv6 behavior.
- Review custom firewall exceptions.
- Document network configuration changes.
- Avoid unnecessary broad access policies.

## Trade-offs and Limitations

- Segmentation increases configuration complexity.
- Cross-VLAN applications may require additional policies.
- Service discovery may require multicast proxying.
- Trusted endpoints and servers share a network.
- Gateway availability affects routed connectivity.
- Effective isolation depends on firewall configuration.

## Validation

The UniFi Networks interface was reviewed on
December 15, 2026.

Configuration inspection confirmed:

- Four deployed logical networks
- Distinct VLAN identifiers
- Dedicated IPv4 subnets
- Consistent /24 subnet sizing
- Centralized gateway administration

Network-to-zone assignments, DHCP configuration,
switch port profiles, and effective isolation
require additional verification.

## Future Improvements

- Validate network-to-zone assignments.
- Review inter-VLAN access policies.
- Evaluate dedicated server segmentation.
- Resolve cross-VLAN service discovery issues.
- Implement the planned surveillance network.
- Establish repeatable network security tests.
- Document network configuration recovery procedures.

## References

- [Network Topology](network-topology.md)
- [Routing and Firewall Policies](routing-and-firewall-policies.md)
- [Multicast and Service Discovery](multicast-and-service-discovery.md)
- [ADR-002: Network Segmentation](../architecture/design-decisions/adr-002-unifi-network-segmentation.md)

## Security Notice

Actual VLAN identifiers, subnet assignments,
gateway addresses, DHCP reservations, and
sensitive operational details are maintained
in private documentation.
