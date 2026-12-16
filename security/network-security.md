
# Network Security

## Overview

Network security within the homelab is managed through UniFi gateway policies, logical network segmentation, and controlled communication between devices with different trust requirements.

The architecture reduces unnecessary connectivity between personal devices, infrastructure services, IoT devices, and guest clients.

## Network Trust Boundaries

| Network | Security Purpose |
| --- | --- |
| Core | Defined network segment subject to its configured policies |
| Trusted | Authorized personal devices and infrastructure services |
| IoT | Restricted connectivity for lower-trust devices |
| Guest | Separate guest connectivity |
| Surveillance | Planned isolated camera network |

Network names describe their intended roles. Actual access is determined by gateway firewall policies and associated configuration.

## Gateway Security

The UniFi Cloud Gateway Fiber provides centralized routing and network traffic policy management.

### Security Responsibilities

- Regulate traffic between network segments.
- Restrict access to infrastructure management interfaces.
- Maintain network isolation.
- Permit explicitly required application traffic.
- Support controlled DNS connectivity.

## Firewall Policy Architecture

The environment utilizes gateway policies and service-specific exceptions to manage communication between network segments.

Documented configurations include:

- IoT network isolation.
- Trusted network access to required services.
- Restricted access to gateway management interfaces.
- DNS connectivity exceptions.
- Application-specific media access exceptions.

These examples describe existing policy objectives and are not a complete firewall rule inventory.

## Service Accessibility

Service exceptions allow required infrastructure communication without removing network boundaries.

| Service Category | Security Objective |
| --- | --- |
| DNS | Permit authorized clients to resolve domains |
| Media Services | Permit required client playback connectivity |
| Management Interfaces | Restrict administrative access |
| Remote Access | Enable authorized private connectivity |
| Guest Connectivity | Limit access to internal infrastructure |

## Infrastructure Network Protection

Proxmox, DNS services, NAS storage, and virtual machines currently operate within the Trusted network environment.

Virtualized workloads connect through the configured Proxmox Linux bridge.

A dedicated infrastructure network may be evaluated to provide further separation between administrative systems, servers, and trusted personal devices.

## Operational Trade-Offs

Network isolation improves control over infrastructure communication but introduces additional complexity for applications requiring communication across VLAN boundaries.

Multicast service discovery and media connectivity require particular consideration.

Existing AirPlay connectivity issues demonstrate the importance of validating required service communication without unnecessarily weakening isolation.

## Security Validation

The following controls require periodic verification:

- Expected permitted inter-VLAN communication.
- Expected denied inter-VLAN communication.
- Administrative interface accessibility.
- DNS access from authorized networks.
- IPv6 policy behavior.
- Guest access restrictions.
- IoT network isolation.
- Unintended external service exposure.

## Public Documentation Policy

Detailed firewall rule ordering, private addressing, device identifiers, and full gateway configuration exports are excluded from the public repository.

## Future Improvements

- Evaluate dedicated infrastructure and management networks.
- Implement periodic firewall policy reviews.
- Validate and document permitted and denied traffic.
- Establish network security event monitoring.
- Develop isolated security testing infrastructure.
- Expand segmentation for future surveillance workloads.
