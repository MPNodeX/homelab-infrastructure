
# ADR-004: Pi-hole and Unbound for DNS Infrastructure

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | DNS Infrastructure |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

The homelab requires centralized DNS resolution,
network-wide filtering, and local control over
DNS infrastructure.

DNS services must operate independently of general
application workloads while maintaining a lightweight
resource footprint.

## Decision Drivers

- Centralized DNS administration
- Network-wide DNS filtering
- Recursive DNS resolution
- Reduced dependency on public recursive resolvers
- Efficient resource utilization
- Separation from application workloads
- Local DNS management
- DNS troubleshooting capabilities

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Public DNS resolver | Minimal administration | Limited local control and filtering |
| Pi-hole with public upstream DNS | Centralized filtering | Dependency on an external recursive resolver |
| Pi-hole with Unbound | Local filtering and recursive resolution | Additional configuration and maintenance |
| AdGuard Home | Integrated DNS filtering capabilities | Migration and recursive resolver integration require evaluation |

## Decision

Deploy Pi-hole and Unbound within a dedicated,
unprivileged Debian Linux container on Proxmox.

Pi-hole provides centralized client DNS resolution
and filtering.

Unbound provides recursive DNS resolution.

## Implementation

| Component | Configuration |
| --- | --- |
| Virtualization Platform | Proxmox LXC |
| Operating System | Debian |
| CPU Allocation | 1 core |
| Memory Allocation | 1 GiB |
| Root Filesystem | 8 GiB |
| Swap Allocation | 512 MiB |
| Security Model | Unprivileged container |
| DNS Filtering | Pi-hole |
| Recursive Resolver | Unbound |

### Logical DNS Resolution Flow

Client -> Pi-hole -> Unbound -> DNS Hierarchy

Pi-hole processes client DNS requests, applies
configured filtering policies, and forwards permitted
uncached requests to Unbound.

## Rationale

A dedicated Linux container provides a lightweight
environment for infrastructure DNS services.

Separating DNS from Docker application workloads
reduces application-level dependencies.

Unbound performs recursive DNS resolution rather than
relying exclusively on a centralized public recursive
DNS provider.

Recursive resolution does not inherently encrypt
DNS traffic to authoritative servers or provide anonymity.

## Positive Consequences

- Centralized DNS filtering
- Local recursive DNS infrastructure
- Reduced dependence on public recursive resolvers
- Lightweight virtualization overhead
- Independent DNS service management
- Improved DNS visibility and troubleshooting

## Trade-offs and Limitations

- A single DNS container introduces an availability dependency.
- DNS failures can affect multiple infrastructure services.
- Filtering policies may require exceptions.
- Recursive resolution requires additional administration.
- DNS availability must be monitored independently.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| DNS container failure | Monitor DNS availability | Planned |
| Incorrect interface configuration | Verify listener interfaces and resolver health | Open verification |
| Legitimate domains blocked | Review logs and filtering exceptions | Operational procedure |
| DNS configuration loss | Maintain configuration backups | Coverage review planned |
| Single DNS dependency | Evaluate redundant DNS infrastructure | Planned |

## Validation

The Proxmox inventory confirms that the dedicated
unprivileged DNS container is running.

Previous deployment documentation confirms the integration
of Pi-hole with a local Unbound recursive resolver.

Earlier DNS interface warnings require additional
verification.

A running Linux container does not independently
confirm end-to-end DNS availability.

Detailed DNS resolution and filtering validation will
be documented in the DNS infrastructure section.

## Future Considerations

- Validate DNS resolution from each permitted network.
- Review DNS listener configuration.
- Monitor Pi-hole and Unbound availability.
- Evaluate redundant DNS infrastructure.
- Document local DNS records and troubleshooting procedures.
- Expand DNS observability.

## References

- [Pi-hole Documentation](https://docs.pi-hole.net/)
- [Unbound Documentation](https://unbound.docs.nlnetlabs.nl/)
- [Service Inventory](../service-inventory.md)
- [DNS Infrastructure](../../dns/)
