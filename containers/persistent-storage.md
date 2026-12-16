
# Container Persistent Storage

## Overview

Containerized applications require persistent storage to preserve configuration, application state, and data independently of container replacement.

The homelab separates container execution from persistent storage responsibilities through local virtual machine storage and centralized NAS-backed media storage.

## Storage Architecture

| Storage Layer | Responsibility |
| --- | --- |
| Proxmox Local ZFS | Virtual machine operating system storage |
| Virtual Machine Filesystem | Local container runtime and application storage |
| Docker Volumes | Persistent application data where configured |
| Bind Mounts | Host filesystem access where configured |
| UGREEN NAS | Centralized persistent media storage |

## Docker Storage Methods

### Named Volumes

Docker-managed volumes provide persistent storage independent of individual container lifecycles.

### Bind Mounts

Bind mounts provide containers with access to designated directories on the host filesystem.

### Container Writable Layer

The container writable layer supports temporary runtime changes.

Critical application data should not depend exclusively on this storage layer.

## Media Storage Architecture

The media server utilizes a persistent NFS mount to access centralized media storage.

| Component | Configuration |
| --- | --- |
| Storage Provider | UGREEN NAS |
| Storage Protocol | NFSv3 |
| Virtual Machine Mount Point | /srv/media |
| Persistent Mount Configuration | /etc/fstab |
| Container Access | Docker volume or bind mount mappings |

## Logical Storage Flow

UGREEN NAS
    |
Network File System
    |
Media Server Virtual Machine
    |
/srv/media
    |
Docker Storage Mappings
    |
Application Containers

## Application Data Considerations

| Data Category | Storage Requirement |
| --- | --- |
| Application Configuration | Persistent storage |
| Application Databases | Persistent storage with suitable filesystem support |
| Media Libraries | Centralized NAS-backed storage |
| Temporary Data | Workload-specific storage |
| Deployment Configuration | Protected Compose files and environment settings |

Exact application-level volume mappings require independent configuration validation.

## Storage Dependency Management

The media server Docker service has been configured to depend on the required NFS-mounted storage.

This prevents normal Docker startup when the designated media filesystem is unavailable.

An additional recovery mechanism allows the workload to attempt recovery after infrastructure connectivity is restored.

## Operational Risks

- Application data loss following removal of persistent volumes.
- Incorrect filesystem permissions.
- Missing NFS mounts.
- Unintended writes to the underlying local mount directory.
- Local disk capacity exhaustion.
- Incomplete application configuration backups.

## Storage Validation

The following commands provide visibility into container storage and filesystem availability.

    findmnt /srv/media
    df -h
    docker volume ls
    docker system df
    docker inspect jellyfin --format '{{json .Mounts}}'

Storage inspection should be performed before modifying or removing application volumes.

## Backup Considerations

Virtual machine backups protect included virtual machine disks.

Externally mounted NFS data requires independent protection.

Application configuration directories, Compose files, and persistent volumes should be included in the backup strategy where applicable.

## Future Improvements

- Complete persistent volume inventory.
- Document sanitized application storage mappings.
- Implement application configuration backup verification.
- Monitor storage capacity and mount availability.
- Establish application-specific restoration procedures.
