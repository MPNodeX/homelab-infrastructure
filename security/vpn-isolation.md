
# Application VPN Isolation

## Overview

The media infrastructure utilizes Gluetun and WireGuard to provide a separate VPN connectivity path for designated container workloads.

This architecture is independent of the NetBird remote access environment.

## Technology Configuration

| Component | Configuration |
| --- | --- |
| VPN Container | Gluetun |
| VPN Protocol | WireGuard |
| Deployment Host | Media Server VM |
| Container Runtime | Docker |
| Associated Workload | qBittorrent |
| VPN Provider | External VPN service |

## Architecture Objectives

- Separate designated application traffic from general infrastructure traffic.
- Centralize VPN connectivity management.
- Maintain independent connectivity for unrelated applications.
- Reduce unintended traffic exposure during VPN connectivity failures.
- Preserve workload-specific DNS behavior.

## Logical Traffic Flow

Designated Application Container
    |
Gluetun Network Environment
    |
WireGuard Tunnel
    |
External VPN Endpoint

Other containerized applications retain their separately configured network connectivity.

## VPN Responsibility Separation

| Technology | Traffic Responsibility |
| --- | --- |
| NetBird | Authorized remote access into the homelab |
| Gluetun | Designated outbound application traffic |
| Nginx Proxy Manager | Application-level HTTP and HTTPS routing |
| Pi-hole | Centralized DNS for applicable network workloads |

NetBird and Gluetun are independent technologies addressing different networking and security requirements.

## DNS Isolation

VPN-associated containers may utilize DNS resolution provided within the VPN network environment.

Standard container DNS configuration should not be applied indiscriminately to VPN-associated applications.

During the documented Prowlarr DNS incident, remediation was scoped to the affected application to avoid modifying Gluetun-associated DNS behavior.

## Operational Dependencies

- Media server availability.
- Docker service availability.
- Functional network connectivity.
- Gluetun container health.
- VPN authentication.
- WireGuard tunnel availability.

## Security Validation Objectives

VPN deployment alone does not guarantee correct traffic isolation.

Validation should confirm:

- The designated application uses the intended VPN connection.
- General infrastructure traffic remains independent.
- DNS resolution follows the intended networking path.
- Application connectivity responds appropriately to VPN failure.
- VPN credentials remain protected.

## Failure Considerations

Loss of VPN connectivity may affect associated application workloads.

The intended security behavior is to prevent designated traffic from unintentionally bypassing the VPN connection.

This behavior requires controlled validation and should not be assumed solely from a healthy container status.

## Credential Protection

The following configuration data is intentionally excluded from public documentation:

- WireGuard private keys.
- VPN authentication credentials.
- VPN endpoint details.
- Sensitive environment variables.
- Provider-specific connection configuration.

## Future Improvements

- Implement VPN connectivity monitoring.
- Perform controlled VPN failure testing.
- Validate traffic separation.
- Document sanitized container network configuration.
- Establish VPN-related service notifications.
