
# Infrastructure Configuration Backups

## Overview

Infrastructure recovery requires protection of both virtualized workload data and configuration information.

The homelab utilizes multiple infrastructure platforms whose configuration must be preserved to support reproducible deployments and recovery following device or storage failures.

## Configuration Backup Inventory

| Component | Configuration to Protect |
| --- | --- |
| UniFi | Networks, firewall policies, wireless settings, and DHCP configuration |
| Proxmox | Host networking, storage definitions, and workload configuration |
| UGREEN NAS | Storage configuration, exports, and access permissions |
| Pi-hole | DNS records, filtering configuration, and application settings |
| Unbound | Recursive resolver configuration |
| NetBird | Gateway registration and remote access configuration |
| Nginx Proxy Manager | Proxy hosts, application data, and certificate configuration |
| Homarr | Dashboard configuration and application data |
| Docker Compose | Application deployment definitions |
| systemd | Service definitions, overrides, and timers |
| Bash | Infrastructure maintenance and recovery scripts |

## Proxmox Configuration Protection

Priority configuration categories include:

- Host networking.
- Linux bridge configuration.
- Storage definitions.
- Virtual machine configuration.
- Linux container configuration.
- Startup sequencing.
- Backup job configuration.

A host configuration backup should supplement workload backups.

## Network Configuration Protection

UniFi configuration backups should preserve network segmentation, routing, access policies, wireless configuration, and address management.

Restoration procedures should account for infrastructure management access during configuration recovery.

## Container Configuration Protection

Container recovery requires protection of deployment definitions and persistent application data.

Priority configuration includes:

- Docker Compose files.
- Required environment variables.
- Persistent application configuration.
- Container network definitions.
- Storage mappings.
- Application databases.
- Service dependencies.

Exact application backup requirements must be verified independently.

## Automation Configuration Protection

The media recovery automation relies on systemd configuration and a Bash recovery script.

Priority configuration paths include:

    /etc/systemd/system/docker.service.d/override.conf
    /usr/local/sbin/media-recovery.sh

The deployed media-recovery.service and media-recovery.timer unit definitions should also be preserved.

## DNS Configuration Protection

Pi-hole and Unbound configuration protection should preserve:

- Local DNS records.
- Filtering policies.
- Upstream resolver configuration.
- DNS service settings.
- Custom resolver configuration files.

## Backup Security

Configuration backups may contain sensitive authentication and infrastructure information.

Private backup archives must be protected from unauthorized access.

Public repository content must exclude:

- Passwords.
- API tokens.
- VPN private keys.
- Application environment secrets.
- Authentication certificates containing private keys.
- Confidential device information.
- Unredacted configuration exports.

## Documentation Versus Backup

Public documentation describes the infrastructure architecture and operational procedures.

Private configuration backups preserve the information required to restore the actual environment.

Public documentation is not a replacement for complete infrastructure configuration protection.

## Proposed Backup Procedure

1. Identify the infrastructure component.
2. Export or preserve the required configuration.
3. Verify that the backup contains the intended configuration.
4. Store the backup in a protected destination.
5. Record the backup date and version.
6. Maintain an independent backup copy.
7. Validate restoration procedures.

## Current Status

Configuration backup requirements have been identified.

Complete backup coverage and restoration validation across all infrastructure components remain outstanding.

## Future Improvements

- Automate supported configuration exports.
- Establish protected configuration archives.
- Maintain versioned sanitized examples.
- Implement configuration backup verification.
- Develop component-specific rebuild procedures.
