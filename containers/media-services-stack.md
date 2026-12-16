
# Media Services Stack

## Overview

The media server virtual machine provides centralized media hosting and supporting media management applications.

The environment is deployed using YAMS and managed through Docker and Docker Compose.

Media processing is performed within the virtual machine, while persistent media libraries are hosted on the UGREEN NAS.

## Host Configuration

| Component | Configuration |
| --- | --- |
| Platform | Proxmox VE |
| Operating System | Debian Linux |
| CPU | 3 vCPU |
| Memory | 4 GB |
| System Disk | 30 GiB |
| Container Runtime | Docker |
| Deployment Framework | YAMS |
| Persistent Media Storage | UGREEN NAS |
| Storage Protocol | NFS |

## Deployed Applications

| Application | Responsibility |
| --- | --- |
| Jellyfin | Media hosting and streaming |
| Radarr | Movie library management |
| Sonarr | Television library management |
| Lidarr | Music library management |
| Bazarr | Subtitle management |
| Prowlarr | Indexer management |
| qBittorrent | BitTorrent client |
| SABnzbd | Usenet client |
| Gluetun | VPN network gateway for designated workloads |
| Portainer | Container management interface |

## Application Architecture

The media environment is divided into functional application groups.

### Media Presentation

Jellyfin provides centralized access to available media libraries and playback functionality.

### Media Management

Radarr, Sonarr, Lidarr, Bazarr, and Prowlarr provide supporting media organization and management capabilities.

### Network Services

Gluetun provides a dedicated VPN connectivity path for designated application traffic.

The VPN utilizes WireGuard and is separate from the NetBird infrastructure used for remote homelab access.

### Container Administration

Portainer provides a graphical interface for managing Docker workloads.

Docker Compose remains the primary deployment configuration mechanism.

## Persistent Storage Architecture

The UGREEN NAS provides persistent media storage through NFS.

The media server mounts the remote filesystem at /srv/media.

Container storage mappings provide applications with access to the mounted media directories.

## Logical Architecture

Proxmox VE
    |
Media Server VM
    |
Docker and Docker Compose
    |
    |-- Media Presentation
    |-- Media Management
    |-- Container Administration
    |-- VPN Network Services
    |
NFS-Mounted Media Storage
    |
UGREEN NAS

## Operational Dependencies

- Proxmox host availability.
- Media server virtual machine availability.
- Network connectivity.
- DNS resolution.
- NFS media storage availability.
- Docker service initialization.
- VPN connectivity for designated workloads.

## Reliability Measures

- Automated virtual machine startup.
- Explicit Docker storage dependencies.
- Automated media service recovery.
- Recurring recovery attempts through systemd.
- Application-specific DNS remediation.

## Documented Incidents

| Incident | Resolution |
| --- | --- |
| NFS unavailable during system startup | Implemented storage dependencies and automated recovery |
| Prowlarr DNS resolution failure | Restored container DNS resolution and applied persistent Compose configuration changes |

Post-change health and controlled reboot validation remain important follow-up activities.

## Future Improvements

- Centralized container health monitoring.
- Application availability alerts.
- Container-level CPU and memory monitoring.
- Persistent configuration backup validation.
- Documented application recovery procedures.
- Controlled infrastructure restart testing.
