
# Network Validation and Testing

## Overview

This document establishes a repeatable validation
methodology for the homelab network infrastructure.

Network validation is intended to confirm that
deployed infrastructure operates according to
its documented architecture, security requirements,
and application dependencies.

Configuration inspection and operational testing
are treated as separate validation activities.

## Validation Objectives

- Verify network connectivity and availability.
- Validate VLAN assignments and segmentation.
- Confirm DHCP address distribution.
- Verify centralized DNS resolution.
- Validate firewall policy enforcement.
- Confirm authorized infrastructure accessibility.
- Validate wireless network isolation.
- Verify remote access connectivity.
- Establish network performance baselines.
- Identify and document operational issues.
- Support post-maintenance validation.

## Validation Status Definitions

| Status | Description |
| --- | --- |
| Verified | Configuration has been inspected |
| Passed | Operational test completed successfully |
| Failed | Operational test did not meet expectations |
| Pending | Operational testing has not been completed |
| Known Issue | Existing operational problem identified |
| Not Applicable | Test does not apply to the current architecture |

Configuration verification does not independently
establish successful operational behavior.

## Configuration Validation

The following infrastructure components have
been reviewed through configuration inspection.

| Component | Validation Method | Status |
| --- | --- | --- |
| Network Hardware | UniFi device inventory | Verified |
| Physical Topology | UniFi topology and port inventory | Verified |
| Ethernet Link Speeds | Negotiated port speeds | Verified |
| VLAN Configuration | Network configuration inspection | Verified |
| IPv4 Subnets | Network address configuration | Verified |
| DHCP Pools | DHCP configuration inspection | Verified |
| Firewall Zones | Network-to-zone assignments | Verified |
| Custom Firewall Policies | Policy list inspection | Verified |
| IPv6 Configuration | Prefix delegation settings | Verified |
| Wireless Network Assignment | Wireless configuration inspection | Verified |
| Wireless Security | Security configuration inspection | Verified |
| Multicast Configuration | Global and wireless settings | Verified |

Detailed firewall matching conditions and effective
network behavior require additional validation.

## Testing Methodology

Operational validation should follow a controlled
and repeatable process.

1. Identify the infrastructure component.
2. Define the expected behavior.
3. Identify the source and destination.
4. Establish the required test conditions.
5. Execute the validation test.
6. Record the observed result.
7. Compare the result against expectations.
8. Investigate unexpected behavior.
9. Document any corrective action.
10. Repeat the test following remediation.

Testing should avoid unnecessary disruption
to operational infrastructure.

## IPv4 Connectivity Validation

IPv4 connectivity testing verifies basic
communication between network clients,
gateways, and authorized infrastructure.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| NET-001 | Client gateway connectivity | Successful connectivity | Pending |
| NET-002 | Internet connectivity | Successful authorized access | Pending |
| NET-003 | Subnet assignment | Correct network address | Pending |
| NET-004 | Default route | Correct gateway assignment | Pending |
| NET-005 | Infrastructure connectivity | Authorized services reachable | Pending |

### Linux Diagnostic Commands

    ip -br addr
    ip route
    ip link
    ping -c 4 <gateway-address>
    ping -c 4 <authorized-destination>

### macOS Diagnostic Commands

    ifconfig
    route -n get default
    ping -c 4 <gateway-address>

### Windows Diagnostic Commands

    ipconfig /all
    route print
    ping <gateway-address>

Replace placeholder values with authorized
infrastructure addresses before execution.

A failed ICMP test does not independently
establish that an application is unavailable.

## DHCP Validation

DHCP testing verifies that clients receive
appropriate network configuration from the
centralized UniFi DHCP service.

### Validation Requirements

- Correct IPv4 address assignment
- Correct subnet mask
- Correct default gateway
- Correct DNS server assignment
- Appropriate DHCP lease duration
- Address assignment within the expected pool

| Test ID | Network | Expected Result | Status |
| --- | --- | --- | --- |
| DHCP-001 | Core | Valid DHCP configuration | Pending |
| DHCP-002 | Trusted | Valid DHCP configuration | Pending |
| DHCP-003 | IoT | Valid DHCP configuration | Pending |
| DHCP-004 | Guest | Valid DHCP configuration | Pending |
| DHCP-005 | Infrastructure | Persistent addresses remain consistent | Pending |

DHCP validation should be performed using
a suitable client connected to each network.

Existing infrastructure addresses should not
be released or modified unnecessarily.

## DNS Validation

Pi-hole and Unbound provide centralized DNS
filtering and recursive resolution.

DNS testing verifies that authorized clients
can resolve hostnames using their intended
DNS infrastructure.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| DNS-001 | External domain resolution | Successful response | Pending |
| DNS-002 | Internal hostname resolution | Correct internal response | Pending |
| DNS-003 | Pi-hole resolver connectivity | Successful DNS response | Pending |
| DNS-004 | DNS filtering | Expected blocking behavior | Pending |
| DNS-005 | Unbound recursive resolution | Successful resolution | Pending |
| DNS-006 | Per-VLAN DNS distribution | Intended resolver assigned | Pending |
| DNS-007 | IPv6 DNS behavior | Expected resolver behavior | Pending |

### DNS Diagnostic Commands

    nslookup example.com
    dig example.com
    dig @<dns-server> example.com
    dig @<dns-server> <internal-hostname>

Direct resolver queries verify accessibility
to a specific DNS service.

Default resolver queries and client configuration
inspection are also required to establish
which DNS service a client normally utilizes.

## VLAN and Firewall Validation

VLAN and firewall testing verifies that
network communication follows the intended
security architecture.

The following network-to-zone assignments
have been verified.

| Network | Firewall Zone |
| --- | --- |
| Core | Internal |
| Trusted | Internal |
| IoT | Untrusted |
| Guest | Hotspot |

Core and Trusted occupy separate VLANs
while sharing the Internal firewall zone.

Their effective communication boundaries
depend on applicable firewall policies.

### Intended Network Access Validation

| Test ID | Source | Destination | Expected Behavior | Status |
| --- | --- | --- | --- | --- |
| FW-001 | Trusted | Authorized infrastructure | Allowed | Pending |
| FW-002 | Trusted | IoT devices | According to custom policy | Pending |
| FW-003 | IoT | Authorized DNS service | Allowed | Pending |
| FW-004 | IoT | Unauthorized internal services | Restricted | Pending |
| FW-005 | IoT | Restricted gateway management | Blocked | Pending |
| FW-006 | Guest | Internal infrastructure | Restricted except approved services | Pending |
| FW-007 | Guest | Internet | Allowed | Pending |
| FW-008 | External | Unsolicited internal connections | Blocked unless explicitly authorized | Pending |
| FW-009 | Core | Trusted | According to Internal zone policies | Pending |
| FW-010 | Trusted | Core | According to Internal zone policies | Pending |

Expected behavior must be confirmed against
the actual firewall policy matching conditions
before executing individual tests.

### Service Connectivity Testing

    nc -vz <authorized-host> <service-port>

    curl -I http://<authorized-host>:<service-port>

For Windows clients:

    Test-NetConnection -ComputerName <host> -Port <port>

Tests should target specifically authorized
infrastructure services rather than performing
unnecessary broad network scans.

Firewall logs should be reviewed when
connectivity does not match expectations.

A failed connection should be investigated
to distinguish firewall enforcement from
service failure or routing problems.

## IPv6 Validation

IPv6 prefix delegation is configured across
the deployed logical networks.

Core, Trusted, and IoT are configured
to utilize SLAAC and router advertisements.

Operational IPv6 behavior requires independent
validation.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| IPv6-001 | Upstream prefix delegation | Valid delegated prefix where supported | Pending |
| IPv6-002 | Client address assignment | Appropriate IPv6 address | Pending |
| IPv6-003 | Router advertisements | Expected routing information | Pending |
| IPv6-004 | IPv6 internet connectivity | Successful authorized connectivity | Pending |
| IPv6-005 | IPv6 DNS resolution | Successful resolution | Pending |
| IPv6-006 | IPv6 network isolation | Intended access restrictions | Pending |

### Linux IPv6 Diagnostic Commands

    ip -6 addr
    ip -6 route
    ping -6 -c 4 example.com
    curl -6 -I https://example.com

Successful DNS resolution of an AAAA record
does not independently establish working
IPv6 connectivity.

IPv6 firewall behavior should be tested
separately from IPv4 firewall behavior.

## Wireless Infrastructure Validation

Wireless validation verifies authentication,
network assignments, connectivity, and
applicable security controls.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| WIFI-001 | Trusted Wi-Fi authentication | Successful connection | Pending |
| WIFI-002 | IoT Wi-Fi authentication | Successful connection | Pending |
| WIFI-003 | Guest Wi-Fi authentication | Successful connection | Pending |
| WIFI-004 | Trusted VLAN assignment | Correct network configuration | Pending |
| WIFI-005 | IoT VLAN assignment | Correct network configuration | Pending |
| WIFI-006 | Guest VLAN assignment | Correct network configuration | Pending |
| WIFI-007 | Guest client isolation | Direct client communication restricted | Pending |
| WIFI-008 | Wireless internet access | Successful authorized connectivity | Pending |
| WIFI-009 | Wireless stability | Stable client connectivity | Pending |

### Wireless Performance Indicators

- Received Signal Strength Indicator (RSSI)
- Signal-to-Noise Ratio (SNR)
- Channel utilization
- Wireless retransmissions
- Client connection rates
- Packet loss
- Network latency
- Access point uplink utilization

Performance measurements should be collected
under representative operating conditions.

## Multicast and Service Discovery Validation

Cross-network service discovery depends on
wireless configuration, gateway mDNS proxying,
multicast forwarding, and firewall policies.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| MDNS-001 | Same-VLAN service discovery | Authorized services discoverable | Pending |
| MDNS-002 | Cross-VLAN service discovery | Authorized services discoverable | Pending |
| MDNS-003 | Restricted network discovery | Unauthorized discovery restricted | Pending |
| MDNS-004 | Media session establishment | Successful application connection | Pending |
| MDNS-005 | Sustained AirPlay playback | Stable playback | Known Issue |

### macOS Service Discovery Commands

    dns-sd -B _airplay._tcp local.
    dns-sd -B _raop._tcp local.

### Linux Service Discovery Commands

Where Avahi utilities are installed:

    avahi-browse -art

Service discovery does not independently
confirm that the subsequent application
connection will succeed.

## Infrastructure Service Validation

Infrastructure services depend on reliable
network connectivity and consistent addressing.

| Test ID | Infrastructure Service | Expected Result | Status |
| --- | --- | --- | --- |
| SVC-001 | Proxmox management | Authorized management access | Pending |
| SVC-002 | Pi-hole | DNS service accessibility | Pending |
| SVC-003 | Unbound | Recursive DNS functionality | Pending |
| SVC-004 | Nginx Proxy Manager | Authorized application routing | Pending |
| SVC-005 | Homarr | Dashboard accessibility | Pending |
| SVC-006 | Jellyfin | Authorized media playback | Pending |
| SVC-007 | NAS | Authorized storage connectivity | Pending |
| SVC-008 | NFS | Required filesystem availability | Pending |
| SVC-009 | Backup Storage | Backup destination accessibility | Pending |
| SVC-010 | NetBird | Authorized remote connectivity | Pending |

Service validation should include application-level
functionality rather than relying exclusively
on network reachability.

## Network Storage Validation

The UGREEN NAS provides centralized persistent
storage and infrastructure backup storage.

NFS connectivity is required by storage-dependent
virtual infrastructure workloads.

### Validation Requirements

- NAS network accessibility
- Expected NFS mount availability
- Correct filesystem mount points
- Authorized filesystem permissions
- Application data accessibility
- Backup destination accessibility
- Recovery following planned infrastructure restarts

### Linux Diagnostic Commands

    findmnt -t nfs,nfs4
    df -hT
    mountpoint /srv/media

### Proxmox Diagnostic Commands

    pvesm status
    qm list
    pct list

Existing filesystem mounts should be verified
without unnecessarily unmounting operational
storage or interrupting dependent applications.

Successful mount detection does not independently
confirm filesystem performance or data integrity.

## Remote Access Validation

NetBird provides authorized remote connectivity
through a dedicated virtual gateway.

Remote access testing should be performed
from an external network rather than relying
exclusively on local network testing.

| Test ID | Validation Test | Expected Result | Status |
| --- | --- | --- | --- |
| VPN-001 | NetBird peer connectivity | Successful peer connection | Pending |
| VPN-002 | Remote routing | Authorized destinations reachable | Pending |
| VPN-003 | Remote DNS resolution | Expected name resolution | Pending |
| VPN-004 | Remote application access | Authorized services accessible | Pending |
| VPN-005 | Remote access restrictions | Unauthorized destinations restricted | Pending |
| VPN-006 | Remote reconnection | Connectivity restored after interruption | Pending |

### NetBird Diagnostic Commands

    netbird status
    netbird status -d

Remote connectivity should be evaluated using
the intended NetBird access policies.

NetBird operates independently of the native
UniFi VPN zone classification.

## Network Performance Validation

Performance testing establishes measurable
infrastructure baselines.

### Observed Physical Link Speeds

| Connection | Negotiated Speed |
| --- | --- |
| Gateway to Managed Switch | 2.5 GbE |
| Managed Switch to NAS | 2.5 GbE |
| Gateway to Proxmox Host | 1 GbE |
| Gateway to Wireless Access Point | 1 GbE |

Negotiated link speeds represent physical
connection capabilities rather than measured
application throughput.

### Performance Test Plan

| Test ID | Measurement | Status |
| --- | --- | --- |
| PERF-001 | Wired network latency | Pending |
| PERF-002 | Wireless network latency | Pending |
| PERF-003 | Wired network throughput | Pending |
| PERF-004 | Wireless network throughput | Pending |
| PERF-005 | NAS transfer performance | Pending |
| PERF-006 | Packet loss | Pending |
| PERF-007 | Remote access throughput | Pending |
| PERF-008 | Wireless channel utilization | Pending |

### Throughput Testing

iPerf3 may be utilized to establish
controlled network throughput measurements.

On an authorized test server:

    iperf3 -s

On an authorized test client:

    iperf3 -c <test-server>

Reverse-direction testing:

    iperf3 -c <test-server> -R

iPerf3 must be installed on both participating
systems.

Testing should be limited to approved internal
systems during suitable maintenance or testing
periods.

Temporary test listeners should be stopped
following validation.

## Known Operational Issues

### Intermittent AirPlay Freezing

Status: Investigation Pending

Intermittent AirPlay playback freezing has
been observed across the existing wireless
and segmented network environment.

Potential investigation areas include:

- Cross-VLAN service discovery
- Application-specific firewall requirements
- Wireless retransmissions
- Radio interference
- Multicast forwarding
- Network latency
- Packet loss

The root cause has not been conclusively
established.

Existing network segmentation should be
preserved during investigation.

### Wireless Uplink Capacity

Status: Future Evaluation

The wireless access point currently negotiates
a 1 GbE Ethernet uplink.

The access point supports higher interface
speeds.

The cause of the current negotiated speed
and its practical performance impact have
not been independently established.

Potential optimization will be evaluated
separately from baseline documentation.

## Post-Maintenance Validation

The following validation procedures should
be performed after relevant infrastructure
maintenance or configuration changes.

| Maintenance Activity | Required Validation |
| --- | --- |
| Gateway Firmware Update | Routing, DHCP, DNS, firewall, and internet access |
| Switch Firmware Update | Port connectivity, VLANs, and NAS access |
| Access Point Update | Authentication, wireless assignment, and stability |
| Firewall Modification | Authorized and prohibited connectivity |
| DHCP Modification | Client addressing and DNS distribution |
| DNS Maintenance | Internal and external resolution |
| Proxmox Restart | Virtual workloads and storage accessibility |
| NAS Restart | NFS mounts and dependent applications |
| NetBird Maintenance | Remote connectivity and access policies |

Maintenance validation should include
dependent infrastructure services.

## Validation Evidence

Operational test results should be recorded
using a consistent format.

| Field | Description |
| --- | --- |
| Test ID | Unique validation identifier |
| Test Date | Date and time of execution |
| Source | Originating network or system |
| Destination | Target network or service |
| Expected Result | Intended operational behavior |
| Actual Result | Observed operational behavior |
| Status | Passed, Failed, or Pending |
| Evidence | Relevant sanitized diagnostic output |
| Corrective Action | Remediation where applicable |
| Retest Result | Result following corrective action |

Sensitive diagnostic output should be
sanitized before publication.

## Validation Acceptance Criteria

Network validation is considered complete
when applicable tests have been executed
and their results documented.

Acceptance criteria include:

- Correct client network assignments.
- Reliable DHCP address distribution.
- Expected DNS resolution.
- Successful authorized service connectivity.
- Effective network access restrictions.
- Verified guest isolation.
- Reliable network storage accessibility.
- Authorized remote connectivity.
- Documented operational limitations.
- Documented unresolved issues.

Unresolved failures should be tracked
through separate remediation activities.

## Current Validation Status

The network configuration baseline was
reviewed on December 15, 2026.

Configuration inspection has established
the documented physical and logical
network architecture.

Formal operational testing remains pending.

This document establishes the validation
framework and does not represent a completed
network security audit or performance assessment.

## Future Improvements

- Automate infrastructure availability checks.
- Establish continuous network monitoring.
- Deploy centralized observability dashboards.
- Establish network performance baselines.
- Implement actionable infrastructure alerts.
- Validate network configuration recovery.
- Develop automated connectivity tests.
- Maintain historical validation results.
- Document operational incidents and remediation.
- Integrate validation into maintenance procedures.

## References

- [UniFi Network Infrastructure](unifi-infrastructure.md)
- [Network Topology](network-topology.md)
- [VLAN Segmentation](vlan-segmentation.md)
- [Routing and Firewall Policies](routing-and-firewall-policies.md)
- [IP Addressing and DHCP](ip-addressing-and-dhcp.md)
- [Wireless Infrastructure](wireless-infrastructure.md)
- [Multicast and Service Discovery](multicast-and-service-discovery.md)
- [UniFi Documentation](https://help.ui.com/)
- [iPerf3 Documentation](https://software.es.net/iperf/)
- [NetBird Documentation](https://docs.netbird.io/)

## Security Notice

This document provides a sanitized network
validation methodology for professional
and educational purposes.

Actual infrastructure addresses, credentials,
device identifiers, firewall matching conditions,
and sensitive diagnostic output are excluded.

Testing is restricted to owned or explicitly
authorized infrastructure.
