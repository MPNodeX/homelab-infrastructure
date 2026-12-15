
# ADR-006: Docker and Docker Compose for Application Hosting

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Container Infrastructure |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The homelab hosts multiple web applications, infrastructure
management services, and media applications.

These applications have different software dependencies,
configuration requirements, update cycles, and persistent
storage requirements.

Installing all applications directly on a shared operating
system would increase configuration complexity and
application dependency coupling.

## Decision Drivers

- Standardized application deployment
- Efficient resource utilization
- Application dependency isolation
- Persistent data management
- Repeatable application configurations
- Simplified application lifecycle management
- Separation of infrastructure responsibilities
- Infrastructure automation opportunities

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Native software installations | Direct operating system integration | Application dependency conflicts |
| Separate VM per application | Independent operating system environments | Higher resource requirements |
| Docker and Docker Compose | Lightweight and repeatable application deployment | Container networking and storage complexity |
| Kubernetes | Advanced container orchestration | Additional operational complexity for current requirements |

## Decision

Utilize Docker and Docker Compose for application hosting
within dedicated Linux virtual machines.

Group related applications according to infrastructure
responsibilities.

Maintain persistent application and media data separately
from disposable container writable layers.

## Implementation

### Web Services Virtual Machine

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Nginx Proxy Manager | Reverse proxy services |
| Homarr | Centralized service dashboard |

### Media Server Virtual Machine

| Service | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Docker Compose | Application deployment and configuration |
| YAMS | Media application deployment framework |
| Jellyfin | Media streaming |
| Portainer | Container administration |
| Gluetun | VPN connectivity for designated workloads |
| Supporting Applications | Media library and download management |

### Storage Integration

Persistent media data is maintained on centralized
NAS storage using NFS.

Virtual machine disks remain on local Proxmox storage.

## Rationale

Docker provides a standardized application runtime
while Docker Compose provides declarative definitions
for related containers, networks, and storage mounts.

Grouping applications within dedicated virtual machines
provides operating system separation without requiring
an independent VM for every application.

The current infrastructure does not require the
additional complexity of a Kubernetes cluster.

## Positive Consequences

- Repeatable application deployments
- Reduced application dependency conflicts
- Efficient compute resource utilization
- Simplified application updates and replacement
- Separation of persistent data and application runtime
- Version-controlled configuration opportunities
- Independent web and media workload environments

## Trade-offs and Limitations

- Containers share the guest operating system kernel.
- Container networking requires additional administration.
- Persistent data requires independent backup protection.
- External container image availability introduces dependencies.
- Restart policies do not independently guarantee storage readiness.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Persistent application data loss | Back up application configuration and data | Coverage review planned |
| Storage unavailable during startup | Configure storage dependencies | Implemented for media workload |
| Container startup failure | Automated service recovery | Implemented for media workload |
| Credential exposure | Exclude secrets from public configuration files | Documentation control |
| Application availability issues | Centralized availability monitoring | Planned |

## Validation

The Web Services and Media Server virtual machines
were confirmed running during infrastructure inventory.

Existing deployment documentation confirms Docker,
Docker Compose, and associated application groups.

Individual container health, configuration, persistent
storage mounts, and restart behavior will be verified
during detailed container infrastructure documentation.

## Future Considerations

- Document sanitized Docker Compose configurations.
- Document container networking and storage dependencies.
- Establish container update procedures.
- Improve application configuration backups.
- Implement container availability monitoring.
- Evaluate additional orchestration technologies if
  infrastructure requirements expand.

## References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Service Inventory](../service-inventory.md)
- [Container Infrastructure](../../containers/)
- [Compute and Storage Separation](adr-003-nfs-compute-storage-separation.md)
