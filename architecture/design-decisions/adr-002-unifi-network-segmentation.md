ADR-002: UniFi and VLAN-Based Network Segmentation
Metadata
Attribute	Value
Status	Accepted
Category	Networking and Security
Implementation	Deployed
Documented	2026-12-15
Context
The homelab hosts infrastructure services alongside personal endpoints, IoT devices and guest devices. A flat network would place these different trust categories in the same broadcast domain and make access boundaries harder to manage. The network uses a UniFi Cloud Gateway Fiber, U7 Pro XG access point and Flex Mini 2.5G switch.
Decision Drivers
- Separate devices according to trust and purpose
- Centralize routing, wireless and switching administration
- Control inter-network access without disrupting necessary services
- Support virtual workloads through VLAN-aware networking
Alternatives
The following alternatives are a retrospective engineering comparison, not a record of a formal pre-deployment evaluation.
Alternative	Advantages	Disadvantages
Flat LAN	Simple initial setup	Limited separation between device categories
Separate physical networks	Physical separation	Additional equipment and administrative overhead
VLANs with gateway firewall policies	Logical segmentation on shared hardware	Requires careful tagging, routing and policy configuration
Decision
Use UniFi-managed VLANs to separate Core, Trusted, IoT and Guest networks. Keep Surveillance as a planned network. Integrate Proxmox through its VLAN-aware bridge. Apply gateway firewall policies to regulate inter-VLAN communication; a VLAN alone is not an access-control policy.
Rationale
Logical segmentation allows shared physical infrastructure to serve different security and operational requirements. Centralized management makes changes easier to document and review. Trusted endpoints and infrastructure services are currently grouped together; a dedicated server segment may be evaluated later if warranted.
Positive Consequences
- Clearer network boundaries and device classification
- Reduced unnecessary broadcast-domain membership
- Centralized management of routing and policy
- Ability to expand network segments without new physical infrastructure
Trade-offs and Limitations
- Incorrect firewall or VLAN configuration can disrupt connectivity
- Cross-VLAN service discovery may require additional configuration
- Trusted endpoints and servers currently share a segment
- Gateway availability affects routed connectivity
Risks and Mitigations
Risk	Mitigation	Status
Unintended inter-VLAN access	Review firewall rules and validate permitted and denied traffic	Validation planned
Cross-VLAN discovery issues	Investigate multicast discovery and required service flows without broadly opening access	Open: AirPlay reliability
Configuration loss	Maintain configuration backups and sanitized topology documentation	Backup coverage review planned
Validation
UniFi device inventory confirms the gateway, access point and switch are online. Existing project documentation records the Core, Trusted, IoT and Guest networks and VLAN-aware Proxmox bridge. Detailed firewall behavior, VLAN assignments and cross-segment discovery require separate validation. AirPlay reliability remains an open issue.
Future Considerations
- Document actual VLAN and firewall policies in the networking section
- Validate access from each segment and troubleshoot AirPlay
- Evaluate a dedicated infrastructure VLAN and planned Surveillance network
References
- UniFi Help Center
- [Logical Architecture](../logical-architecture.md)
- [Network Infrastructure](../../networking/)
