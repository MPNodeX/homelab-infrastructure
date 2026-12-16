
# Security Architecture

## Overview

The homelab implements a layered security architecture designed to reduce unnecessary access, separate workloads according to their responsibilities, and protect infrastructure management services.

Security controls are distributed across networking, virtualization, application hosting, DNS, and remote access infrastructure.

## Security Objectives

- Reduce unnecessary network exposure.
- Separate devices according to trust requirements.
- Protect infrastructure management interfaces.
- Establish controlled remote connectivity.
- Isolate application workloads.
- Protect authentication credentials and persistent data.
- Maintain documented security configurations.

## Security Layers

| Layer | Technology | Security Function |
| --- | --- | --- |
| Network Perimeter | UniFi Gateway | Traffic filtering and routing |
| Network Segmentation | VLANs | Logical network separation |
| Virtualization | Proxmox VE | Workload isolation |
| Linux Containers | Unprivileged LXC | Reduced container privileges |
| Application Hosting | Docker | Application isolation |
| DNS | Pi-hole and Unbound | Centralized filtering and resolution |
| Remote Access | NetBird | Encrypted remote connectivity |
| Application VPN | Gluetun and WireGuard | Designated application traffic isolation |
| Reverse Proxy | Nginx Proxy Manager | Centralized application traffic routing |

## Defense in Depth

The infrastructure utilizes multiple security layers rather than depending on a single security control.

Network policies regulate communication between network segments.

Virtualization separates infrastructure workloads.

Containerization separates application execution environments.

Remote access policies provide additional control over external connectivity.

Each security layer addresses a different category of infrastructure risk.

## Protected Assets

| Asset | Protection Objective |
| --- | --- |
| Hypervisor | Protect administrative control |
| Network Gateway | Protect routing and security policies |
| NAS | Protect stored data and backups |
| DNS Infrastructure | Maintain trusted name resolution |
| Remote Access Infrastructure | Prevent unauthorized remote connectivity |
| Application Hosts | Limit unwanted access and workload interference |
| Deployment Configuration | Protect credentials and infrastructure settings |

## Risk Assessment

| Risk | Mitigation | Status |
| --- | --- | --- |
| Unwanted cross-VLAN access | Network segmentation and firewall policies | Deployed |
| Unauthorized remote connectivity | NetBird peer and access management | Deployed; policy validation required |
| Unwanted domain resolution | Pi-hole filtering | Deployed |
| Application dependency conflicts | Dedicated VMs and Docker containers | Deployed |
| Credential exposure | Sanitized public documentation | Documentation control |
| Infrastructure availability loss | Backups and service recovery automation | Partially addressed |
| Compromised trusted endpoint | Additional internal segmentation | Under evaluation |

## Current Limitations

- Trusted infrastructure and personal devices share a network segment.
- The environment uses a single virtualization host.
- Centralized security event monitoring is not implemented.
- Complete access policy enforcement testing remains outstanding.
- No formal penetration testing environment is currently deployed.

## Future Improvements

- Evaluate dedicated infrastructure and management VLANs.
- Implement centralized security monitoring.
- Establish configuration auditing.
- Expand access policy validation.
- Develop an isolated network security testing environment.
- Improve credential and configuration backup management.
