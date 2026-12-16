
# Pi-hole Infrastructure

## Overview

Pi-hole provides centralized DNS resolution, network-level filtering, and local hostname management for the homelab.

The service is deployed within a dedicated Linux container on Proxmox VE, independently of the Docker application environments.

## Infrastructure Configuration

| Component | Configuration |
| --- | --- |
| Platform | Proxmox VE |
| Virtualization Type | LXC |
| Operating System | Debian Linux |
| Container Security | Unprivileged |
| CPU | 1 core |
| Memory | 1 GiB |
| Root Filesystem | 8 GiB |
| Network Placement | Trusted VLAN |
| DNS Upstream | Unbound |
| Automatic Startup | Enabled |
| Startup Priority | First |

## Service Responsibilities

- Centralized DNS resolution.
- Network-level domain filtering.
- Local DNS record management.
- DNS query visibility.
- DNS caching.
- Forwarding permitted uncached queries to Unbound.

## Service Interfaces

| Protocol | Port | Responsibility |
| --- | --- | --- |
| TCP | 53 | DNS resolution |
| UDP | 53 | DNS resolution |

## Deployment Rationale

Pi-hole is deployed independently of general application workloads to establish DNS as a dedicated infrastructure service.

Using an LXC container reduces resource overhead compared with a dedicated virtual machine.

The container is configured as the first workload in the Proxmox startup sequence to improve DNS availability during infrastructure initialization.

## Network Integration

The UniFi network infrastructure distributes DNS configuration to clients through applicable network settings.

Authorized clients within segmented VLANs require network connectivity to the Pi-hole DNS service.

DNS access does not require unrestricted communication between VLANs.

Cross-VLAN DNS availability must be validated independently for each authorized network.

## Local DNS Management

Pi-hole provides local DNS records for internal applications and infrastructure services.

Local records support hostname-based connectivity without requiring public DNS registration.

The environment utilizes the home.arpa naming convention for applicable internal services.

A successful internal Homarr hostname lookup was previously verified.

## Administrative Validation

The following commands can be executed inside the Pi-hole container.

    systemctl is-active pihole-FTL
    pihole-FTL --config dns.listeningMode
    dig @127.0.0.1 example.com

## Security Considerations

- Restrict DNS access to authorized networks.
- Protect administrative interfaces.
- Maintain appropriate VLAN access controls.
- Avoid exposing recursive DNS services publicly.
- Protect DNS query logs and client information.
- Exclude private DNS records from public documentation.

## Current Limitations

- Single Pi-hole instance.
- Dependence on the Proxmox host.
- No independent secondary DNS service.
- End-to-end resolution across all authorized VLANs requires further validation.

## Future Improvements

- Establish redundant DNS infrastructure.
- Implement DNS availability monitoring.
- Validate DNS configuration across IPv4 and IPv6.
- Document Pi-hole configuration backups.
- Perform DNS recovery testing.
