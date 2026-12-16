
# Infrastructure Security

## Overview

The homelab implements a layered security architecture focused on network segmentation, workload isolation, controlled access, encrypted remote connectivity, and infrastructure protection.

Security controls are distributed across networking, virtualization, operating systems, containerized applications, DNS, and remote access services.

## Security Technology Stack

| Technology | Responsibility |
| --- | --- |
| UniFi Gateway | Firewall policies and network segmentation |
| VLANs | Logical network separation |
| Proxmox VE | Virtualized workload isolation |
| Unprivileged LXC | Linux container privilege isolation |
| Docker | Application isolation |
| Pi-hole | DNS filtering |
| Unbound | Recursive DNS resolution |
| NetBird | Secure remote connectivity |
| Gluetun and WireGuard | Designated application VPN connectivity |
| Nginx Proxy Manager | Centralized application traffic routing |

## Technical Documentation

| Document | Description |
| --- | --- |
| [Security Architecture](security-architecture.md) | Layered security controls and infrastructure risk assessment |
| [Network Security](network-security.md) | Network trust boundaries and firewall policy objectives |
| [Remote Access](remote-access.md) | NetBird remote access infrastructure |
| [Access Control](access-control.md) | Administrative access and credential protection |
| [VPN Isolation](vpn-isolation.md) | Application VPN connectivity and traffic separation |
| [Security Maintenance](security-maintenance.md) | Security reviews and maintenance procedures |

## Security Principles

- Defense in depth.
- Least privilege.
- Network segmentation.
- Workload isolation.
- Controlled remote access.
- Credential protection.
- Documented configuration management.
- Continuous security improvement.

## Existing Security Controls

- VLAN-based network segmentation.
- UniFi gateway firewall policies.
- Dedicated virtual machine workloads.
- Unprivileged DNS container.
- Centralized DNS filtering.
- WireGuard-based remote access infrastructure.
- Designated outbound application VPN connectivity.
- Sanitized public documentation.

Deployment of these controls does not establish that all security policies have been independently validated.

## Current Limitations

- Trusted devices and infrastructure share a network segment.
- Centralized security event monitoring is not implemented.
- Formal vulnerability assessment workflows are not implemented.
- Complete access control validation remains outstanding.
- Independent infrastructure redundancy is limited.

## Planned Improvements

- Dedicated infrastructure network evaluation.
- Isolated networking and penetration testing environments.
- Centralized security monitoring and logging.
- Automated configuration compliance checks.
- Improved credential management.
- Periodic security policy validation.

## Related Documentation

- [Network Infrastructure](../networking/)
- [Virtualization Infrastructure](../virtualization/)
- [Container Infrastructure](../containers/)
- [DNS Infrastructure](../dns/)

## Documentation Policy

This repository intentionally excludes sensitive credentials, private addressing, authentication material, and confidential security configuration details.
