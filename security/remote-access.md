
# Secure Remote Access

## Overview

The homelab utilizes NetBird to provide encrypted remote connectivity to authorized internal infrastructure resources.

Remote access responsibilities are separated from application hosting through a dedicated Proxmox virtual machine.

## Infrastructure Configuration

| Component | Configuration |
| --- | --- |
| Remote Access Platform | NetBird |
| Networking Technology | WireGuard-based overlay |
| Virtualization Platform | Proxmox VE |
| Operating System | Debian Linux |
| CPU | 2 vCPU |
| Memory | 2 GiB |
| System Disk | 12 GiB |
| Automatic Startup | Enabled |
| Startup Priority | Second |

## Remote Access Objectives

- Provide controlled connectivity to internal infrastructure.
- Reduce dependence on direct application port forwarding.
- Separate remote network access from reverse proxy functionality.
- Restrict remote access to authorized resources.
- Centralize peer enrollment and access management.

## Logical Remote Access Architecture

Authorized Remote Device
    |
NetBird Encrypted Overlay
    |
Dedicated NetBird Gateway VM
    |
Authorized Internal Infrastructure

Access to individual resources depends on configured routes, peer authorization, and applicable access policies.

## Infrastructure Responsibilities

| Component | Responsibility |
| --- | --- |
| Remote Client | Initiates authorized remote communication |
| NetBird Overlay | Provides encrypted peer connectivity |
| Gateway VM | Provides configured access to internal resources |
| UniFi Gateway | Applies applicable network security policies |
| Internal Application | Provides the requested service |

## Intended Access Model

Remote access is designed around authorized resource access rather than unrestricted connectivity to every internal network.

Separate access requirements include:

- Infrastructure administration.
- Internal dashboard access.
- Authorized application access.
- Potential restricted household media access.

Individual access groups and permissions require end-to-end validation.

## Remote Access Separation

| Technology | Purpose |
| --- | --- |
| NetBird | Remote connectivity to internal infrastructure |
| Nginx Proxy Manager | Application-level traffic routing |
| Gluetun | VPN connectivity for designated containers |

These technologies provide separate functionality within the infrastructure.

## Documented Operational Incidents

### Enrollment Issue

An earlier gateway enrollment issue was associated with an expiring setup key.

Gateway enrollment was subsequently reconfigured.

### Routing Dependency Issue

A gateway peer could not be removed while it remained associated with a network routing configuration.

This demonstrated the importance of reviewing routing dependencies before removing or replacing infrastructure peers.

## Operational Validation

The following commands can be executed within the gateway virtual machine.

    sudo netbird status
    ip route
    systemctl status netbird --no-pager

Remote connectivity should also be validated from an authorized external client.

## Security Considerations

- Restrict remote routes to required resources.
- Review enrolled devices regularly.
- Remove unused authorization credentials.
- Protect setup keys and authentication tokens.
- Validate access restrictions for individual peer groups.
- Verify unauthorized access is denied.
- Avoid assuming that an encrypted overlay protects all device traffic.

## Current Limitations

- Gateway availability depends on the Proxmox host.
- Exact remote access policy scope requires periodic validation.
- Remote DNS behavior requires further testing.
- Administrative and household user access separation requires formal validation.

## Future Improvements

- Establish documented remote access groups.
- Implement gateway availability monitoring.
- Validate remote application access.
- Document gateway recovery procedures.
- Evaluate future NetBird management and database requirements.
