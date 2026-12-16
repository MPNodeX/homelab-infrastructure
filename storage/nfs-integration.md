
# Network File System Integration

## Overview

Network File System (NFS) provides centralized storage connectivity between the UGREEN NAS, Proxmox virtualization host, and media server.

NFS enables Linux-based infrastructure components to access remote storage through filesystem mounts.

## Architecture

| Component | Responsibility |
| --- | --- |
| UGREEN NAS | NFS storage provider |
| Proxmox VE | Network storage consumer |
| Media Server VM | Direct NFS client |
| Docker | Application access to mounted media directories |
| UniFi | Network connectivity and segmentation |

## Proxmox Integration

The Proxmox virtualization environment contains two configured NFS storage destinations.

| Storage | Purpose |
| --- | --- |
| JellyFin_Storage | Media storage |
| ProxMox_Backups | Virtualization backup storage |

These storage destinations provide centralized access to NAS-hosted data.

## Media Server Integration

The media server utilizes a direct NFS mount to access its centralized media library.

| Configuration | Value |
| --- | --- |
| Protocol | NFS |
| Media Mount Protocol Version | NFSv3 |
| Mount Configuration | /etc/fstab |
| Local Mount Point | /srv/media |
| Storage Provider | UGREEN NAS |
| Application Platform | Docker |

Docker-based media applications access the NAS-hosted files through the mounted filesystem.

This architecture allows media data to remain independent of the virtual machine operating system disk.

## Logical Data Flow

NAS Storage
    |
    | NFS
    |
Media Server VM
    |
    | /srv/media
    |
Docker Application Containers
    |
    |
Media Applications

## Operational Dependencies

Successful NFS integration requires:

- Available NAS storage.
- Functional network connectivity.
- Appropriate NFS export permissions.
- Accessible filesystem mounts.
- Correct application directory mappings.

Applications that depend on NFS-mounted storage must account for storage availability during startup.

## Reliability Considerations

A previous infrastructure restart encountered an NFS connectivity failure during media server startup.

The resulting storage dependency failure prevented Docker services from initializing normally.

The environment was subsequently updated with:

- Explicit Docker storage dependencies.
- Automated service recovery.
- A systemd recovery timer.
- Improved startup troubleshooting procedures.

## Security Considerations

- Restrict NFS access to authorized infrastructure clients.
- Apply appropriate filesystem permissions.
- Maintain network segmentation.
- Avoid exposing NFS services directly to the public internet.
- Exclude private addressing and sensitive export configuration from public documentation.

## Future Improvements

- Implement centralized NFS availability monitoring.
- Establish storage dependency alerts.
- Evaluate NFS performance.
- Document mount validation and recovery procedures.
