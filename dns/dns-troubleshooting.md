
# DNS Troubleshooting

## Overview

DNS troubleshooting within the homelab follows a layered diagnostic methodology to distinguish application failures from container, operating system, network, and resolver failures.

This approach reduces unnecessary configuration changes and supports targeted issue resolution.

## Diagnostic Layers

| Layer | Validation |
| --- | --- |
| Physical Network | Network connectivity |
| VLAN and Firewall | Authorized DNS traffic |
| Operating System | Host DNS configuration |
| Pi-hole | DNS service availability and filtering |
| Unbound | Recursive resolution |
| Docker | Container DNS forwarding |
| Application | Application-specific hostname resolution |

## General Diagnostic Workflow

1. Identify the affected client or application.
2. Verify network connectivity.
3. Determine whether the issue affects multiple clients.
4. Validate centralized DNS availability.
5. Validate recursive DNS resolution.
6. Review filtering and query logs.
7. Inspect application-specific DNS configuration.
8. Apply targeted remediation.
9. Verify recovery.
10. Document the incident.

## Pi-hole Validation

Run within the DNS container.

    systemctl status pihole-FTL --no-pager
    pihole-FTL --config dns.interface
    pihole-FTL --config dns.listeningMode
    ip -br address
    dig @127.0.0.1 example.com

## Unbound Validation

    systemctl status unbound --no-pager
    dig @127.0.0.1 -p 5335 example.com

Successful responses help establish whether recursive DNS resolution is operational.

## Incident 001 - Prowlarr DNS Failure

### Symptoms

Prowlarr experienced:

- Failed external hostname resolution.
- Indexer connectivity failures.
- Failed update checks.
- Application notification failures.

The application reported:

    Resource temporarily unavailable

### Investigation Results

| Component | Result |
| --- | --- |
| Pi-hole | DNS resolution successful |
| Unbound | Recursive resolution successful |
| Media Server Network | Connectivity successful |
| Media Server DNS | Resolution successful |
| Prowlarr Container | DNS resolution failed |

The affected Docker container was utilizing the embedded Docker DNS resolver at 127.0.0.11.

Inspection identified the absence of the expected upstream DNS resolver.

### Temporary Recovery

Restarting the affected container restored its DNS resolution.

    docker restart prowlarr

### Persistent Remediation

The application Compose configuration was updated to explicitly specify the intended internal DNS resolver.

A DNS health check was included in the intended configuration.

The change was scoped to Prowlarr rather than applying a global DNS configuration to all containers.

### Validation Commands

    docker exec prowlarr cat /etc/resolv.conf
    docker exec prowlarr getent ahostsv4 prowlarr.servarr.com
    docker inspect prowlarr --format '{{json .HostConfig.Dns}}'
    docker inspect prowlarr --format '{{json .State.Health}}'

### Root Cause Assessment

The immediate failure was associated with missing upstream DNS configuration within the container.

A DNS initialization timing issue was suspected but not conclusively established.

The persistent configuration change was reported implemented, but controlled reboot and final health validation remain outstanding.

## Incident 002 - Pi-hole Interface Warning

### Observed Warning

Pi-hole reported the following DNS interface warning:

    interface eth0 does not currently exist

### Investigation

The configured DNS interface was identified as eth0.

Subsequent observations indicated that the network interface was available and Unbound remained operational.

### Diagnostic Commands

    ip -br link
    ip -br address
    pihole-FTL --config dns.interface
    journalctl -u pihole-FTL --no-pager

### Status

A startup-related interface availability timing issue is a possible explanation.

The underlying cause has not been conclusively verified.

Further investigation should correlate service initialization, interface availability, and DNS query behavior during a controlled restart.

## Engineering Lessons Learned

- A functioning upstream DNS resolver does not guarantee application-level DNS connectivity.
- Diagnostic checks should progress through infrastructure layers.
- Restarting an application can restore functionality without eliminating its underlying cause.
- Persistent configuration changes should be validated after implementation.
- Service warnings must be correlated with operational evidence.
- DNS failures can present as application connectivity or availability issues.

## Future Improvements

- Implement automated DNS availability checks.
- Monitor internal and external DNS resolution.
- Establish container-specific DNS health monitoring.
- Correlate network and application events.
- Validate DNS behavior following controlled infrastructure restarts.
