
# DNS Resolution Architecture

## Overview

The homelab implements centralized DNS resolution using Pi-hole and Unbound, integrated with segmented UniFi networking.

The architecture supports internal hostname resolution, domain filtering, recursive DNS resolution, and controlled DNS access across authorized network segments.

## Infrastructure Components

| Component | Role |
| --- | --- |
| UniFi Gateway | Network and client DNS configuration |
| Pi-hole | Centralized client-facing DNS |
| Unbound | Recursive DNS resolution |
| Docker Embedded DNS | Container service discovery and forwarding |
| Nginx Proxy Manager | Hostname-based application traffic routing |
| NetBird | Remote network access |

## Logical Network DNS Flow

Authorized Network Client
    |
UniFi Network Infrastructure
    |
Pi-hole
    |
Unbound
    |
Public DNS Hierarchy

## Internal DNS Resolution

Internal DNS records allow clients to resolve infrastructure services using local hostnames.

For an internal service configured through the reverse proxy, the logical architecture is:

Client
    |
Local DNS Lookup
    |
Pi-hole Returns Reverse Proxy Address
    |
Client Connects to Nginx Proxy Manager
    |
Reverse Proxy Routes Request
    |
Backend Application

DNS resolution identifies the service address, while the reverse proxy manages application-level traffic routing.

## Docker DNS Integration

Containerized workloads use Docker networking for internal application communication.

Docker's embedded DNS resolver provides service discovery and external DNS forwarding within applicable container networks.

The general application DNS path is:

Docker Container
    |
Docker Embedded DNS
    |
Configured Upstream Resolver
    |
External DNS Resolution

VPN-associated containers may utilize independent DNS paths.

## VLAN Integration

| Network | DNS Architecture |
| --- | --- |
| Core | Infrastructure DNS access according to network policy |
| Trusted | Access to centralized DNS services |
| IoT | Restricted DNS access to authorized resolver |
| Guest | DNS access according to guest network policy |

These entries describe the intended architecture. Actual resolver distribution and cross-VLAN connectivity require independent verification.

## Gateway DNS Separation

The DNS configuration used by the UniFi gateway itself is separate from the DNS configuration distributed to network clients.

Client DNS behavior depends on the applicable DHCP, IPv6, and device-specific configuration.

## DNS Protocol Distinctions

| Technology | Responsibility |
| --- | --- |
| Conventional DNS | Hostname and domain resolution |
| mDNS | Local network service discovery |
| Reverse Proxy | Application traffic forwarding |
| DHCP | Network configuration distribution |

Multicast DNS and conventional DNS are separate mechanisms.

Successful Pi-hole resolution does not independently confirm that cross-VLAN AirPlay or other multicast service discovery functions correctly.

## Availability Considerations

Centralized DNS simplifies management but introduces an infrastructure dependency.

Failure of the DNS container, hypervisor, or required network connectivity can affect application access even when individual applications remain operational.

## Security Considerations

- Restrict DNS traffic to authorized infrastructure endpoints.
- Permit required DNS traffic without unnecessarily broadening VLAN access.
- Review alternative client DNS configurations.
- Validate IPv6 DNS behavior.
- Restrict DNS administration to authorized users.
- Avoid exposing the recursive resolver to the public internet.

## Future Improvements

- Verify DNS resolution from each authorized VLAN.
- Evaluate independent secondary DNS infrastructure.
- Monitor internal and external DNS resolution.
- Review encrypted DNS bypass considerations.
- Validate remote-access and split-DNS requirements.
