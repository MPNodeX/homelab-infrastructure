
# Incident DNS-001 - Docker Container DNS Resolution Failure

## Incident Summary

| Attribute | Details |
| --- | --- |
| Date | December 2026 |
| Category | DNS and Container Networking |
| Affected Application | Prowlarr |
| Technologies | Docker, Pi-hole, Unbound, Debian |
| Status | Remediation applied; controlled validation pending |

## Problem Statement

Prowlarr experienced external hostname resolution failures while the underlying virtual machine and centralized DNS infrastructure remained operational.

Application connectivity, update checks, and notifications were affected.

## Observed Symptoms

- Indexer connectivity failures.
- Failed application update checks.
- Failed external hostname resolution.
- Application notification failures.

## Error Evidence

    Resource temporarily unavailable

Container DNS diagnostics also identified:

    # NO EXTERNAL NAMESERVERS DEFINED

## Investigation Methodology

The incident was investigated across multiple infrastructure layers rather than assuming the centralized DNS service was responsible.

| Diagnostic Layer | Observed Result |
| --- | --- |
| Physical Network | Connectivity available |
| Media Server Network | Connectivity available |
| Media Server DNS | Resolution successful |
| Pi-hole | Resolution successful |
| Unbound | Recursive resolution successful |
| Prowlarr Container | Resolution failed |

## Findings

The affected container was utilizing Docker's embedded DNS resolver at 127.0.0.11.

The container lacked the expected upstream DNS resolver configuration.

Other infrastructure components demonstrated successful DNS resolution.

The diagnostic results isolated the immediate failure to the affected container's DNS path.

## Temporary Recovery

The affected container was restarted.

    docker restart prowlarr

Following the restart, the expected upstream DNS resolver reappeared and hostname resolution was restored.

## Persistent Remediation

The following Compose configuration was updated:

    /opt/yams/docker-compose.yaml

The remediation introduced an explicit internal DNS resolver configuration for the Prowlarr service.

An application-specific DNS health check was included in the intended configuration.

The modification was limited to the affected application to avoid interfering with unrelated containers and VPN-associated DNS behavior.

## Root Cause Assessment

The immediate failure was confirmed as missing upstream DNS resolver configuration within the affected container.

A startup-related DNS initialization timing issue was suspected.

The underlying trigger has not been conclusively established.

## Validation Commands

    docker exec prowlarr cat /etc/resolv.conf
    docker exec prowlarr getent ahostsv4 prowlarr.servarr.com
    docker inspect prowlarr --format '{{json .HostConfig.Dns}}'
    docker inspect prowlarr --format '{{json .State.Health}}'

## Engineering Outcome

The investigation isolated an application-specific networking problem without unnecessarily modifying operational Pi-hole and Unbound infrastructure.

A targeted configuration change reduced the need for repeated manual container restarts.

## Remaining Validation

- Confirm final deployed Compose configuration.
- Verify container DNS configuration following recreation.
- Validate application connectivity.
- Verify the configured health check.
- Perform controlled virtual machine restart testing.

## Lessons Learned

- Application DNS failures do not necessarily indicate upstream DNS failures.
- Docker networking introduces an additional resolution layer.
- Successful host connectivity does not guarantee container connectivity.
- Restart-based recovery is not necessarily a permanent resolution.
- Configuration changes should be targeted to the affected workload.
- Health checks detect failures but do not automatically remediate them.

## Related Documentation

- [Container Networking](../containers/container-networking.md)
- [DNS Troubleshooting](../dns/dns-troubleshooting.md)
- [Container Service Recovery](../containers/service-recovery.md)
