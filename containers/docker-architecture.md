
# Docker Architecture

## Overview

The homelab utilizes Docker and Docker Compose as its primary application containerization platforms.

Containerized applications are deployed within dedicated Linux virtual machines managed by Proxmox VE.

Workloads are grouped by function to provide infrastructure isolation while maintaining efficient use of available compute resources.

## Container Hosts

| Component | Web Services | Media Server |
| --- | --- | --- |
| Virtualization Platform | Proxmox VE | Proxmox VE |
| Operating System | Debian Linux | Debian Linux |
| CPU | 2 vCPU | 3 vCPU |
| Memory | 3 GB | 4 GB |
| System Disk | 20 GiB | 30 GiB |
| Container Runtime | Docker | Docker |
| Deployment Management | Docker Compose | Docker Compose |
| Network Placement | Trusted VLAN | Trusted VLAN |

## Deployment Architecture

### Infrastructure Layer

Proxmox provides virtual machine isolation, resource allocation, virtual networking, and workload startup management.

### Operating System Layer

Dedicated Debian virtual machines provide independent operating system environments for application workloads.

### Container Layer

Docker provides isolated application execution environments with shared guest operating system resources.

### Application Management Layer

Docker Compose defines and manages related application services, container networks, environment variables, and storage mappings.

## Workload Separation

| Workload Group | Responsibility |
| --- | --- |
| Web Services | Reverse proxy and internal service dashboard |
| Media Services | Media hosting, management, and supporting applications |
| DNS Services | Dedicated Proxmox LXC outside Docker |
| Remote Access | Dedicated NetBird virtual machine |

## Design Rationale

Docker containers provide application isolation without requiring an independent virtual machine for every application.

Separating web and media services into dedicated virtual machines improves workload organization and allows independent maintenance.

Docker Compose supports declarative configuration and repeatable application deployments.

## Architectural Benefits

- Efficient utilization of physical resources.
- Application dependency isolation.
- Independent workload maintenance.
- Repeatable deployment configurations.
- Persistent application data management.
- Simplified application replacement and updates.

## Current Limitations

- Single physical virtualization host.
- Shared guest operating system kernel within each Docker host.
- Limited physical memory capacity.
- No cluster-level container orchestration.
- Dependence on external storage for media workloads.
- Centralized container monitoring not yet implemented.

## Future Improvements

- Version-controlled sanitized Compose configurations.
- Automated configuration management.
- Container resource monitoring.
- Application availability monitoring.
- Standardized update and rollback procedures.
- Infrastructure-as-code integration.
