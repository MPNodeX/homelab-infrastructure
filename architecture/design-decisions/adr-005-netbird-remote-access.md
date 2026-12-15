
# ADR-005: NetBird for Secure Remote Access

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Remote Access and Security |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The homelab requires secure remote connectivity
to internal infrastructure resources.

Remote access should be maintained independently
of application hosting and reverse proxy functionality.

The architecture should minimize the need to expose
individual internal applications directly to the internet.

## Decision Drivers

- Encrypted remote network connectivity
- Policy-based access management
- Separation of infrastructure responsibilities
- Reduced need for public application exposure
- Remote infrastructure administration
- Centralized peer management
- Maintainability and future expansion

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Direct port forwarding | Simple individual application access | Increased application exposure and security overhead |
| Standalone WireGuard | Lightweight encrypted connectivity | Manual peer, key, and route administration |
| Tailscale | Centralized overlay network management | Different hosting and management considerations |
| NetBird | WireGuard-based overlay and centralized management | Additional management and connectivity dependencies |

## Decision

Deploy NetBird using a dedicated remote access
gateway virtual machine.

NetBird provides encrypted overlay network connectivity
for authorized devices.

Remote access functionality is maintained separately
from Nginx Proxy Manager and general application workloads.

## Implementation

| Component | Configuration |
| --- | --- |
| Platform | Proxmox Virtual Machine |
| CPU Allocation | 2 vCPU |
| Memory Allocation | 2 GiB |
| Boot Disk | 12 GiB |
| Remote Access Platform | NetBird |
| Encryption Technology | WireGuard |
| Deployment Model | Dedicated gateway workload |

### Separation of Responsibilities

| Technology | Responsibility |
| --- | --- |
| NetBird | Remote network connectivity |
| Nginx Proxy Manager | Web application reverse proxy |
| UniFi | Network routing and firewall administration |
| Pi-hole | Internal DNS resolution and filtering |

## Rationale

A WireGuard-based overlay network provides encrypted
connectivity between authorized peers.

A dedicated gateway separates remote network access
from media and web application responsibilities.

This architecture provides a defined location for
routing authorized internal resources without requiring
individual public application endpoints.

Actual access scope depends on configured routes,
peer groups, and access policies.

## Positive Consequences

- Encrypted remote network connectivity
- Centralized peer management capabilities
- Separation of remote access and application hosting
- Reduced need for individual public port forwarding
- Dedicated remote access infrastructure
- Opportunities for granular access management

## Trade-offs and Limitations

- Remote access depends on gateway availability.
- Overlay management components introduce dependencies.
- Routing and access policies require maintenance.
- Authorized remote endpoints must remain secure.
- Configuration backup and recovery require planning.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Excessive remote access permissions | Validate least-privilege policies | Planned |
| Gateway failure | Document recovery procedures | Planned |
| Unauthorized peer enrollment | Review enrollment controls | Validation planned |
| Configuration loss | Maintain independent configuration backups | Coverage review planned |
| Remote connectivity failure | Implement availability monitoring | Planned |

## Validation

The dedicated NetBird gateway virtual machine was
confirmed running during infrastructure inventory collection.

Previous deployment work established the remote access
gateway.

Detailed validation of peer connectivity, management
components, routing scope, and access policies will
be performed during security documentation.

## Future Considerations

- Document NetBird architecture and routing.
- Validate authorized remote connectivity.
- Review peer groups and access policies.
- Document gateway recovery procedures.
- Evaluate PostgreSQL integration requirements.
- Implement remote connectivity monitoring.

## References

- [NetBird Documentation](https://docs.netbird.io/)
- [Logical Architecture](../logical-architecture.md)
- [Service Inventory](../service-inventory.md)
- [Infrastructure Security](../../security/)
