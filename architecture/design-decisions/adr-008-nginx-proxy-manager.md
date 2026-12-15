
# ADR-008: Nginx Proxy Manager for Reverse Proxy Services

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Web Infrastructure |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The homelab hosts multiple web-based infrastructure
services and application management interfaces.

These applications utilize independent backend
addresses and service ports.

A centralized reverse proxy provides a consistent
method of accessing configured web applications.

Reverse proxy functionality must remain distinct
from remote network connectivity.

## Decision Drivers

- Centralized web service routing
- Simplified application access
- Centralized proxy configuration management
- Separation of frontend and backend services
- Maintainability
- Internal DNS integration
- Future TLS management capabilities

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Direct address and port access | No additional proxy dependency | Decentralized application access |
| Manually configured Nginx | Detailed configuration control | Additional manual configuration requirements |
| Nginx Proxy Manager | Centralized graphical proxy administration | Additional application dependency |
| Traefik | Dynamic service discovery and automation capabilities | Different configuration and integration requirements |
| Caddy | Simplified configuration and TLS capabilities | Different administration workflow |

## Decision

Deploy Nginx Proxy Manager within the dedicated
Web Services virtual machine.

Utilize centralized reverse proxy configuration
for supported internal web applications.

Maintain Homarr for application navigation and
NetBird for remote network connectivity.

## Implementation

| Component | Configuration |
| --- | --- |
| Platform | Proxmox Virtual Machine |
| CPU Allocation | 2 vCPU |
| Memory Allocation | 3 GiB |
| Boot Disk | 20 GiB |
| Application Runtime | Docker |
| Reverse Proxy | Nginx Proxy Manager |
| Service Dashboard | Homarr |

### Logical Service Responsibilities

| Technology | Responsibility |
| --- | --- |
| Pi-hole | DNS resolution and filtering |
| Nginx Proxy Manager | Web application routing |
| Homarr | Application navigation |
| NetBird | Secure remote network connectivity |

## Rationale

A centralized reverse proxy allows configured
client-facing service names to be separated from
backend application addresses and ports.

Nginx Proxy Manager provides a graphical interface
for administering reverse proxy configurations.

This supports centralized management without
requiring manual Nginx configuration for every
application.

The deployment does not imply that every service
is proxied, externally exposed, or configured
with TLS.

## Positive Consequences

- Simplified access to configured web applications
- Centralized proxy host management
- Separation of frontend and backend endpoints
- Improved application organization
- Consistent administration workflow
- Separation of web routing and remote connectivity

## Trade-offs and Limitations

- Reverse proxy availability affects dependent applications.
- Backend services must remain available.
- DNS resolution remains an infrastructure dependency.
- TLS configuration requires appropriate certificate management.
- Some applications require specialized proxy configuration.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Unintended application exposure | Review network and proxy access configuration | Validation planned |
| Reverse proxy failure | Monitor proxy availability | Planned |
| Backend routing failure | Document service dependencies | Operational procedure |
| Configuration loss | Back up proxy configuration and application data | Coverage review planned |
| DNS resolution failure | Validate DNS and proxy integration | Planned |

## Validation

The Web Services virtual machine was confirmed
running during infrastructure inventory collection.

Existing deployment documentation confirms
Nginx Proxy Manager and Homarr.

Individual proxy hosts, backend routes, DNS records,
TLS settings, and access policies require further
verification.

## Future Considerations

- Document configured proxy hosts.
- Validate internal DNS integration.
- Review TLS configuration.
- Document reverse proxy recovery procedures.
- Monitor proxy and backend application availability.
- Evaluate configuration automation if requirements expand.

## References

- [Nginx Proxy Manager Documentation](https://nginxproxymanager.com/)
- [NetBird Remote Access](adr-005-netbird-remote-access.md)
- [Service Inventory](../service-inventory.md)
- [Container Infrastructure](../../containers/)
