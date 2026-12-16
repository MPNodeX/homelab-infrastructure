
# DNS Infrastructure

## Overview

The homelab utilizes Pi-hole and Unbound to provide centralized DNS resolution, network-level filtering, internal hostname management, and recursive DNS resolution.

DNS infrastructure operates within a dedicated unprivileged Linux container on Proxmox VE, independently of general application workloads.

## Infrastructure Configuration

| Component | Configuration |
| --- | --- |
| DNS Platform | Pi-hole |
| Recursive Resolver | Unbound |
| Virtualization | Proxmox LXC |
| Operating System | Debian Linux |
| CPU | 1 core |
| Memory | 1 GiB |
| Storage | 8 GiB |
| Network Placement | Trusted VLAN |
| Client DNS Port | 53 |
| Recursive DNS Port | 5335 |

## DNS Architecture

Network Clients
    |
Pi-hole
    |
Unbound
    |
Public DNS Hierarchy

## Technical Documentation

| Document | Description |
| --- | --- |
| [Pi-hole Infrastructure](pihole-infrastructure.md) | DNS service deployment and configuration |
| [Unbound Recursive DNS](unbound-recursive-dns.md) | Recursive DNS architecture and validation |
| [DNS Resolution Architecture](dns-resolution-architecture.md) | Client, VLAN, and application DNS integration |
| [DNS Filtering](dns-filtering.md) | Domain filtering and exception management |
| [DNS Troubleshooting](dns-troubleshooting.md) | Diagnostic methodology and documented incidents |

## Design Principles

- Centralized DNS management.
- Separation of filtering and recursive resolution.
- Dedicated infrastructure service isolation.
- Controlled cross-VLAN DNS access.
- Internal hostname resolution.
- Layered troubleshooting.
- Documented configuration management.

## Operational Reliability

DNS infrastructure is configured as the first workload in the Proxmox startup sequence.

Application-specific DNS remediation has been implemented following documented connectivity incidents.

Additional validation is required to confirm DNS behavior across all authorized networks and controlled infrastructure restarts.

## Current Limitations

- Single DNS container.
- Shared Pi-hole and Unbound failure domain.
- No independent secondary DNS resolver.
- Centralized DNS monitoring not implemented.
- IPv6 DNS and filtering coverage require further validation.

## Future Improvements

- Redundant DNS infrastructure.
- Automated DNS availability monitoring.
- IPv4 and IPv6 DNS validation.
- Configuration backup and restoration testing.
- DNS performance monitoring.
- Centralized incident notifications.

## Related Documentation

- [Network Infrastructure](../networking/)
- [Virtualization Infrastructure](../virtualization/)
- [Container Infrastructure](../containers/)
