
# Web Services Stack

## Overview

The Web Services virtual machine hosts centralized application access and internal infrastructure management interfaces.

Docker Compose is used to manage the web application deployment.

The primary applications are Nginx Proxy Manager and Homarr.

## Host Configuration

| Component | Configuration |
| --- | --- |
| Platform | Proxmox VE |
| Operating System | Debian Linux |
| CPU | 2 vCPU |
| Memory | 3 GB |
| System Disk | 20 GiB |
| Container Runtime | Docker |
| Management | Docker Compose |

## Deployed Applications

| Application | Responsibility |
| --- | --- |
| Nginx Proxy Manager | Reverse proxy and web traffic management |
| Homarr | Centralized infrastructure dashboard |

## Nginx Proxy Manager

Nginx Proxy Manager provides a centralized interface for managing reverse proxy configurations.

### Responsibilities

- Route web requests to configured backend applications.
- Manage internal application access.
- Simplify hostname-based application connectivity.
- Manage TLS termination where configured.
- Centralize reverse proxy administration.

### Service Ports

| Port | Purpose |
| --- | --- |
| 80 | HTTP traffic |
| 443 | HTTPS traffic |
| 81 | Administrative interface |

These ports represent application service interfaces and do not indicate public internet exposure.

## Homarr

Homarr provides a centralized dashboard for accessing infrastructure services and applications.

### Responsibilities

- Centralized application navigation.
- Infrastructure dashboard presentation.
- Service integration and visibility.
- Simplified access to internal management interfaces.

### Infrastructure Integrations

- Proxmox VE.
- Pi-hole.
- UniFi integration under evaluation.
- Internal application services.

## Logical Access Flow

Internal Client
    |
    | Local DNS Resolution
    |
Nginx Proxy Manager
    |
    | Reverse Proxy Routing
    |
Configured Backend Application

Direct application access remains available where permitted by network policy.

## Security Considerations

- Restrict administrative interfaces to authorized clients.
- Maintain network segmentation.
- Protect API credentials and integration tokens.
- Avoid publishing authentication secrets.
- Validate TLS configurations before relying on encrypted access.
- Avoid unnecessary public exposure of management services.

## Documented Operational Issue

Homarr previously experienced browser performance and responsiveness issues.

The application remained reachable, and browser hardware acceleration changes improved the observed behavior.

This incident demonstrated the importance of distinguishing client-side performance issues from application and infrastructure failures.

## Future Improvements

- Complete service integration validation.
- Establish automated web service availability monitoring.
- Review TLS certificate management.
- Document sanitized reverse proxy examples.
- Standardize application backup and update procedures.
