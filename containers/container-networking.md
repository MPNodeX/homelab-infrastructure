
# Container Networking

## Overview

The homelab utilizes Docker networking to provide application connectivity, service discovery, and separation between containerized workloads.

Container networks operate within dedicated virtual machines connected to the broader UniFi network infrastructure through Proxmox virtual networking.

## Networking Layers

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Physical Network | UniFi | Network connectivity and segmentation |
| Hypervisor Network | Proxmox Linux Bridge | Virtual machine connectivity |
| Guest Network | Debian Linux | Virtual machine network configuration |
| Container Network | Docker Bridge | Container communication |
| DNS | Pi-hole and Unbound | Network name resolution |
| Reverse Proxy | Nginx Proxy Manager | Application traffic routing |
| VPN | Gluetun and WireGuard | Designated application traffic isolation |

## Docker Network Architecture

Docker provides independent virtual networks within each application host.

The YAMS deployment utilizes its own Docker network to support communication between related media management applications.

### Communication Methods

- Container-to-container communication.
- Container service name resolution.
- Published application ports.
- Host-to-container connectivity.
- Reverse proxy access.
- External network connectivity.

## Container DNS Architecture

Docker containers utilize internal DNS resolution to locate services and resolve external hostnames.

| Component | Responsibility |
| --- | --- |
| Docker Embedded DNS | Container service discovery and DNS forwarding |
| Pi-hole | Filtering and upstream DNS handling |
| Unbound | Recursive DNS resolution |

Docker's embedded DNS resolver is accessible within applicable container networks through 127.0.0.11.

## Logical DNS Flow

Application Container
    |
Docker Embedded DNS
    |
Pi-hole
    |
Unbound
    |
Authoritative DNS Infrastructure

VPN-associated workloads may utilize separate DNS resolution paths.

## VPN Network Isolation

Gluetun provides a dedicated WireGuard VPN connectivity path for designated media application traffic.

The qBittorrent container utilizes the Gluetun network environment.

Other application containers retain their configured standard network connectivity.

This architecture separates VPN-associated application traffic from general infrastructure traffic.

## Remote Access Separation

NetBird and Gluetun provide different networking functions.

| Technology | Responsibility |
| --- | --- |
| NetBird | Controlled remote access to homelab infrastructure |
| Gluetun | VPN connectivity for designated container traffic |
| Nginx Proxy Manager | Application-level reverse proxy routing |

These technologies operate independently and address different infrastructure requirements.

## Documented DNS Incident

Prowlarr experienced DNS resolution failures despite the media server and upstream DNS infrastructure remaining operational.

Investigation identified missing upstream DNS configuration within the affected container.

Restarting the container restored DNS resolution.

A persistent Compose configuration change was subsequently applied to define the intended DNS resolver explicitly.

A startup-related resolver initialization issue was suspected but not conclusively established.

## Network Validation

The following commands provide visibility into Docker networking.

    docker network ls
    docker ps
    docker network inspect yams_network
    docker exec prowlarr cat /etc/resolv.conf
    docker exec prowlarr getent ahostsv4 prowlarr.servarr.com

Network inspection output should be sanitized before external publication.

## Security Considerations

- Limit published application ports to required services.
- Restrict management interfaces through network policy.
- Avoid unnecessary public internet exposure.
- Validate VPN traffic isolation.
- Preserve application-specific DNS requirements.
- Review container subnet allocation for address conflicts.

## Future Improvements

- Review Docker network addressing against RFC1918 private address ranges.
- Document container-to-container communication requirements.
- Implement container network monitoring.
- Validate VPN failure behavior.
- Establish automated DNS availability checks.
