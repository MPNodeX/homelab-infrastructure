
# ADR-007: Systemd-Based Automated Service Recovery

## Metadata

| Attribute | Value |
| --- | --- |
| Status | Accepted |
| Category | Automation and Reliability |
| Implementation | Deployed |
| Documented | 2026-12-15 |

## Context

During an infrastructure reboot in December 2026,
the media server virtual machine failed to mount
its required NFS storage.

The NFS mount operation reported:

    mount.nfs: Network is unreachable

Docker subsequently failed to start successfully,
resulting in unavailable media applications.

The incident demonstrated a startup dependency
between network connectivity, NAS availability,
NFS storage, and containerized application services.

Manual investigation and service recovery were
required to restore availability.

## Decision Drivers

- Improve infrastructure startup reliability
- Prevent applications from starting without required storage
- Reduce manual recovery requirements
- Handle temporary infrastructure connectivity failures
- Preserve diagnostic information
- Utilize existing Linux service management capabilities
- Maintain controlled recovery during infrastructure maintenance

## Alternatives

The following alternatives represent a retrospective
engineering comparison.

| Alternative | Advantages | Disadvantages |
| --- | --- | --- |
| Manual service recovery | Simple immediate troubleshooting | Requires manual outage detection and intervention |
| Fixed startup delay | Simple implementation | Does not verify actual network or storage readiness |
| Docker restart policies | Useful for container process failures | Cannot independently guarantee host storage availability |
| Systemd dependencies and recovery timers | Explicit service ordering and repeatable recovery | Requires careful configuration and maintenance procedures |

## Decision

Implement systemd-based dependency management
and automated recovery for the media server.

Retain the existing NFSv3 storage configuration.

Configure Docker startup to depend on the required
network storage mount.

Implement a dedicated recovery service and timer
to retry recovery following temporary startup failures.

## Implementation

### Infrastructure Changes

- Updated the Proxmox host kernel.
- Retained the existing NFSv3 configuration.
- Updated Docker startup dependencies.
- Implemented a dedicated media recovery service.
- Implemented a systemd recovery timer.
- Documented maintenance considerations for recovery automation.

### Logical Dependency Flow

Network Connectivity
    -> NAS Availability
    -> NFS Mount Availability
    -> Docker Service
    -> Containerized Applications

### Recovery Components

| Component | Responsibility |
| --- | --- |
| Network readiness | Establish network connectivity |
| NFS mount | Provide required persistent storage |
| Docker service | Host containerized applications |
| Systemd recovery service | Execute service recovery logic |
| Systemd recovery timer | Schedule recovery attempts |

## Rationale

A network-online target provides service ordering
but does not independently guarantee that remote
storage is available.

Explicit storage dependencies allow Docker startup
to account for the required NFS mount.

A recovery timer provides additional recovery
opportunities following temporary network or storage
availability failures.

This approach improves recovery behavior without
introducing a separate orchestration platform.

## Positive Consequences

- Reduced dependence on manual service recovery
- Explicit infrastructure dependency management
- Improved startup reliability
- Repeatable service recovery behavior
- Centralized systemd diagnostic logging
- Improved understanding of service dependencies
- Foundation for additional reliability automation

## Trade-offs and Limitations

- Recovery automation cannot repair persistent hardware failures.
- Persistent network failures may prevent recovery.
- Incorrect recovery conditions may cause repeated restart attempts.
- Planned maintenance requires awareness of the recovery timer.
- Centralized outage notification is not yet implemented.

## Risks and Mitigations

| Risk | Mitigation | Status |
| --- | --- | --- |
| Docker starts without required media storage | Explicit storage dependency | Implemented |
| Temporary startup failure | Automated recovery timer | Implemented |
| Recovery interferes with maintenance | Suspend recovery timer before maintenance | Operational procedure |
| Persistent recovery failure | Centralized monitoring and alerting | Planned |
| Unverified recovery behavior | Controlled reboot and delayed-storage testing | Planned |

## Validation

Previous troubleshooting confirmed an NFS mount
failure and subsequent Docker startup failure.

Corrective actions included a Proxmox kernel update,
Docker dependency configuration changes, and the
implementation of systemd recovery automation.

The precise original cause of the temporary network
unavailability was not conclusively established.

The implemented changes address the observed
dependency and recovery problems.

Formal repeatable reboot, delayed-storage, and
failure recovery testing remains planned.

## Lessons Learned

- Network readiness does not necessarily indicate
  application dependency readiness.
- Storage-dependent applications require explicit
  startup dependency management.
- Container restart policies alone cannot address
  every infrastructure-level failure.
- Automated recovery must be designed with
  maintenance procedures in mind.
- Monitoring and alerting are necessary to identify
  unsuccessful recovery attempts.

## Future Considerations

- Document the complete incident investigation.
- Maintain sanitized systemd configuration examples.
- Implement controlled recovery testing.
- Monitor NFS mount availability.
- Monitor Docker and application availability.
- Integrate actionable recovery notifications.
- Review recovery behavior after infrastructure upgrades.

## References

- [Systemd Unit Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Compute and Storage Separation](adr-003-nfs-compute-storage-separation.md)
- [Infrastructure Automation](../../automation/)
- [Troubleshooting](../../troubleshooting/)
- [Monitoring and Observability](../../observability/)
