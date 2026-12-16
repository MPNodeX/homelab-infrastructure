
# Incident NET-003 - Client VPN Connectivity Conflict

## Incident Summary

| Attribute | Details |
| --- | --- |
| Date | December 2026 |
| Category | Endpoint Networking and VPN Connectivity |
| Affected Device | macOS Workstation |
| Affected Services | Internal Homelab Resources |
| Status | Active VPN identified; recovery validation not recorded |

## Problem Statement

The macOS workstation experienced connectivity failures when accessing internal homelab resources.

A separate workstation retained access, indicating that the problem was not necessarily an infrastructure-wide outage.

## Observed Symptoms

- Proxmox management interface unavailable from macOS.
- Internal ICMP connectivity failures.
- TCP connection timeout when accessing the Proxmox management port.
- Multiple internal infrastructure endpoints unreachable from the affected workstation.

## Investigation

Initial testing evaluated:

- Local IP address assignment.
- Route selection.
- ICMP connectivity.
- Application-specific TCP connectivity.
- Gateway reachability.
- Connectivity to alternative internal services.

## Diagnostic Commands

    ipconfig getifaddr en0
    route -n get default
    netstat -rn
    scutil --nwi

Additional connectivity tests were performed against known internal infrastructure addresses.

## Diagnostic Findings

| Test | Observed Result |
| --- | --- |
| Local IP Address | Assigned successfully |
| Route to Proxmox | Local network interface |
| Proxmox ICMP Connectivity | Failed |
| Proxmox TCP Port 8006 | Connection timeout |
| Internal Gateway Connectivity | Failed |
| Alternative Internal Services | Failed |
| Default Route Interface | utun6 |
| Separate Workstation Connectivity | Operational |

## Relevant Diagnostic Evidence

The macOS routing table reported:

    destination: default
    interface: utun6

The utun interface indicated active tunnel-based networking.

The workstation user subsequently confirmed that a VPN connection was active.

## Findings

The issue was isolated to the affected client rather than all infrastructure clients.

The active VPN was identified as the likely contributing factor to the internal connectivity failure.

The route to the Proxmox address itself still referenced the local interface, so the diagnostic results did not conclusively establish the precise VPN routing or filtering mechanism responsible.

## Remediation

The active client VPN was identified and disabling it was the appropriate next recovery step.

No changes to Proxmox, UniFi firewall policies, or internal DNS infrastructure were required during the investigation.

## Validation Procedure

Following VPN disconnection:

1. Verify the workstation routing configuration.
2. Verify internal gateway connectivity.
3. Test access to the Proxmox management interface.
4. Test additional internal infrastructure services.
5. Confirm expected connectivity.

Post-disconnection test output was not retained.

## Lessons Learned

- Compare behavior across multiple client devices.
- Avoid assuming an infrastructure outage when another client remains operational.
- Review endpoint VPN configuration and routing behavior.
- Test network and application connectivity separately.
- Avoid unnecessary firewall or server changes before isolating the failure domain.

## Future Prevention

- Review VPN local network access settings.
- Include active VPN checks in endpoint connectivity troubleshooting.
- Document intended split-tunnel behavior where applicable.
