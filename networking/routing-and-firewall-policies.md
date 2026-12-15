
# Routing and Firewall Architecture

## Overview

The homelab utilizes a UniFi Cloud Gateway Fiber
to provide centralized routing, firewall administration,
and network security policy enforcement.

Zone-based firewalling is used to establish security
boundaries and regulate communication between
network interfaces.

Built-in firewall policies are supplemented by
custom policies supporting infrastructure and
application connectivity requirements.

## Design Objectives

- Controlled communication between network segments
- Protection against unsolicited inbound traffic
- Separation of trusted and untrusted devices
- Stateful firewall policy enforcement
- Restricted infrastructure management access
- Authorized shared infrastructure service access
- Centralized security administration
- Maintainable firewall configuration

## Routing Architecture

The UniFi gateway provides Layer 3 routing between
configured VLANs and network interfaces.

VLAN segmentation establishes separate broadcast
domains, while firewall policies regulate routed
communication between security zones.

## Firewall Configuration

| Component | Configuration |
| --- | --- |
| Firewall Platform | UniFi Cloud Gateway Fiber |
| Firewall Architecture | Zone-Based Firewall |
| Default Security Posture | Block All |
| Connection Tracking | Stateful |
| Custom Policies | Present |
| IPv6 Isolation Policies | Present |
| Policy Administration | Centralized |

The global security posture is configured as
Block All.

This setting does not independently establish
effective access restrictions for every zone
combination.

Built-in policies, custom exceptions, protocol
requirements, and connection-state handling
determine effective traffic behavior.

## Firewall Security Zones

| Zone | General Responsibility |
| --- | --- |
| Internal | Trusted internal resources |
| External | External network connectivity |
| Gateway | Traffic directed to or originating from the gateway |
| VPN | Interfaces assigned to the UniFi VPN zone |
| Hotspot | Guest and hotspot connectivity |
| DMZ | Separately managed application-facing networks |
| Untrusted | Restricted network interfaces |

The presence of a firewall zone does not establish
that an active network is assigned to it.

Detailed network-to-zone assignments require
additional configuration verification.

## Built-in Firewall Policies

Built-in firewall policies provide baseline
traffic management between security zones.

Observed policy categories include:

- Allow All Traffic
- Block All Traffic
- Allow Return Traffic
- Block Invalid Traffic
- Isolated Networks
- Block Unauthorized Traffic
- Post-Authorization Restrictions

Built-in policies are managed by the UniFi
platform.

Custom policies may take precedence according
to their placement within the policy hierarchy.

## Observed Baseline Zone Policies

| Source | Internal | External | Gateway | VPN | Hotspot | DMZ | Untrusted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Internal | Allow | Allow | Allow | Allow | Allow | Allow | Block |
| External | Block | Block | Block | Block | Block | Block | Block |
| Gateway | Allow | Allow | Not Verified | Allow | Allow | Allow | Allow |
| VPN | Allow | Allow | Allow | Allow | Allow | Allow | Block |
| Hotspot | Block | Allow | Block | Block | Block | Block | Block |
| DMZ | Block | Allow | Block | Block | Block | Block | Block |
| Untrusted | Block | Allow | Allow | Block | Block | Block | Block |

This matrix represents observed general built-in
allow and block policies.

It does not represent effective access after
custom policies, stateful return traffic rules,
and protocol exceptions are evaluated.

## Custom Firewall Policy Architecture

Custom policies supplement the default firewall
configuration to support legitimate infrastructure
requirements.

Four custom policies were identified during
configuration inspection.

### Trusted-to-Restricted Connectivity

A custom allow policy supports communication
from the Internal zone toward the Untrusted zone.

The exact matching conditions and access scope
require further verification.

### Centralized DNS Access

A custom DNS access policy supports connectivity
from the Untrusted zone toward internal DNS
infrastructure.

The apparent objective is to maintain centralized
DNS resolution while preserving logical network
segmentation.

### Authorized Media Connectivity

A custom media connectivity policy is present
for application communication from the Untrusted
zone toward the Internal zone.

The policy is associated with Apple TV and
Jellyfin connectivity.

Current device membership and policy matching
conditions require validation.

### Management Access Restrictions

A custom block policy restricts designated
traffic from the Untrusted zone toward gateway
management services.

The exact destination ports and protocol
restrictions require verification.

## Policy Precedence

Custom firewall policies may override built-in
allow and block behavior.

Policy order must be considered when evaluating
effective network connectivity.

A baseline block policy does not necessarily
prevent traffic when an applicable higher-priority
allow policy exists.

Similarly, a custom block policy may restrict
traffic otherwise permitted by a built-in
allow policy.

## Stateful Firewall Behavior

Connection tracking allows the firewall to
distinguish connection states.

Return traffic policies support qualifying
responses associated with permitted connections.

This allows permitted connections to receive
responses without necessarily granting unrestricted
connection initiation in the opposite direction.

Applications requiring independently initiated
connections in both directions may require
additional controlled access policies.

## Infrastructure Protocol Exceptions

Observed built-in exceptions include:

- DHCP
- DHCPv6
- DNS
- Public DNS
- ICMP
- ICMPv6
- IPv6 router advertisements
- IPv6 neighbor discovery
- Hotspot authentication
- Hotspot portal functionality

The presence of a protocol exception does not
independently establish that the associated
feature is actively utilized.

## IPv6 Security

IPv6-related isolation policies are present
within the firewall configuration.

IPv6 addressing and traffic behavior must be
evaluated independently of IPv4 when validating
network isolation.

Active IPv6 addressing and effective IPv6
connectivity have not yet been fully verified.

## DNS Infrastructure Integration

Pi-hole and Unbound provide centralized DNS
filtering and recursive resolution.

Firewall policies support designated access
to internal DNS infrastructure.

DNS access should be limited to the required
services without unnecessarily permitting access
to unrelated internal resources.

Effective DNS access from each network requires
separate validation.

## Remote Access Integration

NetBird provides remote network connectivity
through a dedicated virtual machine.

NetBird operates independently of the UniFi
gateway's native VPN functionality.

Its traffic must be evaluated according to
actual routing, source addressing, and firewall
zone classification.

Nginx Proxy Manager provides application-level
reverse proxy functionality rather than
remote network connectivity.

## Multicast and Application Connectivity

Cross-network service discovery may require
gateway mDNS proxy functionality.

Discovery does not independently authorize
application traffic.

AirPlay and other local media applications may
require additional connectivity between
participating devices.

Required access should be implemented without
unnecessarily weakening network segmentation.

## Security Risks and Limitations

| Risk | Consideration |
| --- | --- |
| Broad Internal Access | Review actual network and device matching conditions |
| Excessive Custom Exceptions | Restrict policies to required services |
| Incorrect Zone Assignment | Verify network-to-zone mapping |
| Management Interface Exposure | Validate management access restrictions |
| Firewall Rule Ordering | Review effective policy precedence |
| IPv6 Policy Gaps | Validate IPv6 connectivity separately |
| Obsolete Application Policies | Review rules when devices change networks |
| Gateway Failure | Centralized routing and firewall dependency |

## Firewall Change Management

Firewall changes should follow a controlled
implementation process.

1. Identify the required communication.
2. Determine the source and destination.
3. Determine required protocols and services.
4. Review existing policies and precedence.
5. Maintain a configuration backup.
6. Implement appropriately scoped access.
7. Validate required connectivity.
8. Validate prohibited connectivity.
9. Review unexpected effects.
10. Document the final configuration.

## Validation

Firewall configuration was reviewed on
December 15, 2026, using the UniFi management
interface.

Configuration inspection confirmed:

- Zone-based firewall architecture
- Block All global security posture
- Built-in allow and block policies
- Stateful return traffic policies
- IPv6-related isolation policies
- Custom infrastructure access policies
- Custom management access restrictions

The interface reported 115 total firewall policies
at the time of inspection.

This review represents configuration inspection
rather than a comprehensive firewall security audit.

Exact policy matching conditions, network-to-zone
assignments, and effective traffic behavior
require further validation.

## Future Improvements

- Verify network-to-zone assignments.
- Review custom firewall policy matching conditions.
- Validate management access restrictions.
- Review DNS and media connectivity exceptions.
- Identify obsolete firewall policies.
- Establish an effective network access matrix.
- Resolve cross-VLAN AirPlay connectivity issues.
- Establish repeatable security validation procedures.
- Maintain firewall configuration backups.

## References

- [UniFi Zone-Based Firewall Documentation](https://help.ui.com/hc/en-us/articles/115003173168-Zone-Based-Firewalls-in-UniFi)
- [UniFi Network Isolation](https://help.ui.com/hc/en-us/articles/18965560820247-Implementing-Network-and-Client-Isolation-in-UniFi)
- [Network Topology](network-topology.md)
- [VLAN Segmentation](vlan-segmentation.md)
- [Multicast and Service Discovery](multicast-and-service-discovery.md)
- [ADR-002: Network Segmentation](../architecture/design-decisions/adr-002-unifi-network-segmentation.md)
- [Infrastructure Security](../security/)

## Security Notice

This document provides a sanitized overview of
the firewall architecture.

Internal addresses, device identifiers, exact
firewall matching conditions, management ports,
and sensitive operational configurations are
maintained separately.
