
# Infrastructure Access Control

## Overview

The homelab utilizes distributed access controls to protect network infrastructure, virtualization resources, storage systems, and application management interfaces.

Access control is designed around authorized users, trusted devices, and infrastructure-specific administrative requirements.

## Access Control Layers

| Component | Access Control Responsibility |
| --- | --- |
| UniFi | Network and management access |
| Proxmox VE | Hypervisor and workload administration |
| Linux | Operating system permissions |
| UGREEN NAS | Storage and filesystem access |
| NetBird | Remote peer and resource access |
| Portainer | Container administration |
| Nginx Proxy Manager | Reverse proxy administration |
| Pi-hole | DNS administration |

## Access Control Principles

- Least privilege.
- Separation of administrative and general application access.
- Restricted management interfaces.
- Controlled remote connectivity.
- Protection of service credentials.
- Resource-specific permissions.

## Administrative Access

Infrastructure management interfaces provide control over critical system resources.

Administrative access should be restricted to authorized users and appropriate network locations.

Protected interfaces include:

- UniFi management.
- Proxmox management.
- NAS administration.
- Pi-hole administration.
- Docker and Portainer administration.
- Reverse proxy administration.
- NetBird management.

## Application Access

Application users do not necessarily require administrative access to the infrastructure hosting those applications.

The intended access model separates general application usage from infrastructure administration.

| Access Category | Intended Responsibility |
| --- | --- |
| Infrastructure Administrator | System configuration and maintenance |
| Application User | Authorized application functionality |
| Remote User | Approved remote resource access |
| Guest User | Restricted network connectivity |
| Service Identity | Application-specific integration |

These categories represent the intended access model rather than a completed role-based access control inventory.

## Service Account Management

Application integrations may require dedicated service identities and API credentials.

A service identity has previously been created to support Homarr integration with Proxmox.

Service integrations should be reviewed to ensure permissions remain appropriate for their required functions.

## Credential Protection

Sensitive information excluded from the public repository includes:

- Account passwords.
- API tokens.
- Private encryption keys.
- VPN enrollment credentials.
- Service authentication tokens.
- Application environment secrets.

## Access Validation

Periodic validation should include:

- Reviewing administrative accounts.
- Reviewing application service identities.
- Verifying remote access permissions.
- Removing unused accounts and credentials.
- Reviewing authentication settings.
- Confirming management interfaces are appropriately restricted.

## Future Improvements

- Formalize infrastructure access roles.
- Review multi-factor authentication coverage.
- Establish credential rotation procedures.
- Document service account permissions.
- Validate administrative access restrictions.
- Evaluate centralized identity management.
