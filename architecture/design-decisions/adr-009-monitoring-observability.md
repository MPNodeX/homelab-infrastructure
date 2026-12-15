
# ADR-009: Centralized Monitoring and Observability

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Proposed |
| Category | Monitoring and Observability |
| Implementation | Not Deployed |
| Documented | 2026-12-15 |

## Context

The current infrastructure requires manual investigation
to identify unavailable services and infrastructure
performance issues.

Previous service interruptions demonstrated the need
for centralized availability monitoring, historical
performance metrics, and actionable notifications.

Additional monitoring workloads are deferred until
the planned virtualization host memory upgrade.

## Decision Drivers

- Proactive infrastructure outage detection
- Centralized infrastructure visibility
- Historical resource utilization measurements
- Application availability monitoring
- Improved incident investigation
- Infrastructure capacity planning
- Actionable notifications
- Resource-efficient deployment

## Alternatives

The following alternatives represent candidates
for evaluation.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Manual monitoring | No additional infrastructure requirements | Reactive detection and limited historical visibility |
| Uptime Kuma | Lightweight service availability monitoring | Limited infrastructure performance analysis |
| Prometheus and Grafana | Detailed metrics and visualization | Additional configuration and resource requirements |
| Managed monitoring platforms | Reduced local management requirements | Potential costs and external dependencies |
| Combined availability and metrics monitoring | Broader infrastructure visibility | Multiple components require maintenance |

## Decision

Propose a phased monitoring and observability
architecture utilizing Uptime Kuma, Prometheus,
appropriate metrics exporters, and Grafana.

Deployment will begin after the planned physical
memory upgrade and resource capacity review.

## Proposed Architecture

| Component | Responsibility |
| --- | --- |
| Uptime Kuma | Service availability monitoring |
| Prometheus | Infrastructure metrics collection |
| Metrics Exporters | Expose system and application metrics |
| Grafana | Centralized dashboards and visualization |
| Alerting Components | Actionable infrastructure notifications |

### Proposed Monitoring Scope

- Proxmox virtualization host
- Virtual machines
- Linux containers
- Docker applications
- CPU and memory utilization
- Local storage utilization
- NAS and NFS availability
- Network infrastructure
- DNS infrastructure
- Remote access infrastructure
- Future PostgreSQL workloads

## Rationale

Availability monitoring identifies whether services
are responding as expected.

Infrastructure metrics provide additional insight
into resource utilization, performance trends,
and possible causes of service degradation.

Combining these approaches supports both operational
incident detection and long-term capacity planning.

A phased deployment reduces initial complexity
and allows resource consumption to be measured.

## Expected Positive Consequences

- Earlier detection of infrastructure outages
- Reduced dependence on manual service checks
- Centralized infrastructure dashboards
- Historical performance and utilization baselines
- Improved incident investigation
- Data-driven capacity planning
- Actionable infrastructure notifications

## Trade-offs and Limitations

- Monitoring components consume compute resources.
- Historical metrics require persistent storage.
- Exporters and dashboards require maintenance.
- Incorrect alert thresholds may create excessive notifications.
- Monitoring hosted on the same physical system
  cannot independently detect every host failure.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Insufficient memory capacity | Complete planned RAM upgrade | Planned |
| Excessive monitoring overhead | Deploy components incrementally | Planned |
| Alert fatigue | Establish actionable alert thresholds | Planned |
| Monitoring infrastructure failure | Evaluate independent availability checks | Planned |
| Incomplete infrastructure visibility | Document monitoring coverage | Planned |

## Proposed Implementation Phases

### Phase 1: Infrastructure Capacity

- Complete the virtualization host memory upgrade.
- Verify available compute and memory resources.
- Establish an initial resource utilization baseline.

### Phase 2: Availability Monitoring

- Deploy Uptime Kuma.
- Configure critical service availability checks.
- Configure and validate notifications.

### Phase 3: Metrics Collection

- Deploy Prometheus.
- Configure appropriate infrastructure exporters.
- Establish metrics collection and retention policies.

### Phase 4: Visualization

- Deploy Grafana.
- Build infrastructure dashboards.
- Establish resource utilization baselines.

### Phase 5: Operational Integration

- Establish actionable alerting thresholds.
- Validate monitoring coverage.
- Document monitoring and incident response procedures.

## Validation

The proposed monitoring infrastructure has not
yet been deployed.

Implementation acceptance criteria will include:

- Successful detection of unavailable services
- Verified notification delivery
- Collection of infrastructure metrics
- Functional visualization dashboards
- Documented monitoring resource consumption
- Controlled outage and recovery testing

## Future Considerations

- Add PostgreSQL monitoring following database deployment.
- Evaluate centralized log aggregation.
- Expand network and storage observability.
- Establish infrastructure capacity trends.
- Evaluate independent monitoring infrastructure.

## References

- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Monitoring and Observability](../../observability/)
- [Automated Service Recovery](adr-007-automated-service-recovery.md)
