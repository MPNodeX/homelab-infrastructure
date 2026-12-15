
# ADR-002: UniFi and VLAN-Based Network Segmentation

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Networking and Security |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The homelab hosts infrastructure services alongside personal
endpoints, IoT devices, and guest devices.

A flat network would place these different trust categories
within the same broadcast domain and make access boundaries
more difficult to manage.

The network utilizes Ubiquiti UniFi hardware, including a
Cloud Gateway Fiber, U7 Pro XG access point, and
Flex Mini 2.5G managed switch.

## Decision Drivers

- Network segmentation and device isolation
- Centralized network administration
- Inter-VLAN access control
- Integration with virtualized infrastructure
- Wired and wireless network management
- Future network expansion
- Maintainability and troubleshooting

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Flat LAN | Simple initial configuration | Limited device isolation |
| Separate physical networks | Physical network separation | Additional hardware and management overhead |
| VLAN-based segmentation | Logical separation using shared hardware | Requires VLAN and firewall configuration |

## Decision

Implement UniFi-managed VLANs with gateway firewall
policies to establish logical network boundaries.

Integrate the Proxmox virtualization environment using
a VLAN-aware Linux network bridge.

## Implementation

| Network | Responsibility | Status |
| --- | --- | --- |
| Core | Core network infrastructure | Deployed |
| Trusted | Trusted endpoints and infrastructure services | Deployed |
| IoT | Internet-connected devices | Deployed |
| Guest | Guest network connectivity | Deployed |
| Surveillance | Dedicated surveillance devices | Planned |

UniFi provides centralized management of routing,
switching, wireless connectivity, and firewall policies.

VLAN segmentation establishes separate broadcast domains.
Firewall policies regulate communication between networks.

## Rationale

Logical network segmentation allows shared physical
infrastructure to support different security requirements.

Centralized network administration simplifies configuration
management and provides a foundation for future expansion.

Trusted endpoints and infrastructure servers currently
share a network segment. Additional server isolation
may be evaluated as requirements evolve.

## Positive Consequences

- Logical separation of device categories
- Centralized routing and firewall management
- Reduced unnecessary broadcast-domain membership
- Improved network organization
- Integration with virtualized workloads
- Expansion without requiring separate physical networks

## Trade-offs and Limitations

- VLAN configuration increases network complexity.
- Firewall policies require ongoing validation.
- Cross-VLAN service discovery may require additional configuration.
- Trusted endpoints and servers currently share a segment.
- Gateway availability affects routed connectivity.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Unintended inter-VLAN communication | Review firewall policies and validate access | Validation planned |
| Service discovery failures | Investigate multicast and required service flows | In progress |
| Network configuration loss | Maintain configuration backups | Coverage review planned |
| Gateway failure | Document recovery procedures | Planned |

## Validation

UniFi hardware inventory confirms that the gateway,
access point, and managed switch are online.

Existing infrastructure documentation confirms the
configured network segments and VLAN-aware Proxmox bridge.

Detailed firewall validation and cross-network connectivity
testing will be documented separately.

AirPlay reliability across network segments remains
an open troubleshooting item.

## Future Considerations

- Document detailed network topology.
- Validate inter-VLAN firewall policies.
- Resolve cross-VLAN AirPlay reliability issues.
- Evaluate a dedicated server infrastructure network.
- Implement the planned Surveillance network.
- Expand multi-gigabit connectivity.

## References

- [UniFi Documentation](https://help.ui.com/)
- [Logical Architecture](../logical-architecture.md)
- [Hardware Inventory](../hardware-inventory.md)
- [Network Infrastructure](../../networking/)
