
# Physical Infrastructure Architecture

## Overview

This homelab provides a dedicated environment for infrastructure engineering, network design, virtualization, self-hosted services, automation, and disaster recovery.

The infrastructure is designed to operate on resource-efficient hardware while incorporating practices applicable to enterprise IT environments.

## Design Objectives

- Centralized virtualization
- Resource-efficient infrastructure
- Network segmentation
- Centralized storage
- Secure remote access
- Infrastructure scalability
- Service reliability and recoverability

## Compute Infrastructure

### Virtualization Host

| Component | Specification |
| --- | --- |
| Platform | HP EliteDesk 800 G4 Mini |
| Processor | Intel Core i5-8500 |
| Boot Storage | 120 GB SSD |
| Hypervisor | Proxmox VE |

The virtualization host provides centralized compute resources for virtual machines and self-hosted services.

## Storage Infrastructure

| Component | Specification |
| --- | --- |
| Platform | UGREEN NAS |
| Storage | 4 TB |
| Storage Protocol | NFS |
| Purpose | Media storage and virtual machine backups |

Centralized network storage separates persistent data from compute infrastructure.

## Network Infrastructure

The network utilizes UniFi infrastructure to provide centralized network management, VLAN segmentation, routing, and firewall policies.

Network segments are designed to separate trusted devices, infrastructure services, IoT devices, and guest devices.

## Architectural Considerations

- Separation of compute and persistent storage
- Centralized infrastructure management
- Logical isolation through VLAN segmentation
- Efficient utilization of available hardware
- Secure access to internal services
- Scheduled infrastructure backups

## Current Limitations

- Single virtualization host
- No compute-level high availability
- Limited hardware resources
- Monitoring infrastructure pending deployment
- Additional off-device backup protection required

## Planned Improvements

- Virtualization host memory upgrade
- Centralized monitoring and observability
- Enhanced backup infrastructure
- Dedicated PostgreSQL environment
- Infrastructure as code and configuration management

## Security Notice

Sensitive infrastructure identifiers, credentials, and operational configuration details are intentionally excluded from this public documentation.
