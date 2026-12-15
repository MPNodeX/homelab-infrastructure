
# Wireless Network Infrastructure

## Overview

The homelab utilizes Ubiquiti UniFi wireless
infrastructure to provide centralized wireless
connectivity across logically segmented networks.

The wireless architecture integrates with the
UniFi Cloud Gateway Fiber to support network
segmentation, centralized security policies,
address assignment, and infrastructure services.

## Design Objectives

- Centralized wireless network administration
- Separation of devices according to trust requirements
- Support for multiple wireless technology generations
- Controlled guest network connectivity
- Compatibility with connected IoT devices
- Secure wireless authentication
- Reliable local application connectivity
- Maintainable wireless configuration
- Future wireless infrastructure expansion

## Wireless Hardware

| Component | Configuration |
| --- | --- |
| Access Point | UniFi U7 Pro XG |
| Wireless Standard | Wi-Fi 7 / 802.11be |
| Supported Frequency Bands | 2.4 GHz, 5 GHz, 6 GHz |
| Management Platform | UniFi Network |
| Observed Ethernet Uplink | 1 GbE |
| Access Point Count | 1 |
| Network Gateway | UniFi Cloud Gateway Fiber |

The access point provides wireless connectivity
for multiple logical networks through a shared
physical infrastructure connection.

The observed negotiated Ethernet uplink does not
represent the maximum supported hardware capability.

Detailed physical connectivity is maintained in
the network topology documentation.

## Wireless Network Inventory

Generic wireless network names are used throughout
this documentation to exclude personal SSIDs.

| Wireless Network | Associated VLAN | Firewall Zone | Purpose |
| --- | --- | --- | --- |
| Trusted Wi-Fi | Trusted | Internal | Authorized personal endpoints |
| IoT Wi-Fi | IoT | Untrusted | Connected devices |
| Guest Wi-Fi | Guest | Hotspot | Visitor connectivity |

Each wireless network is associated with its
corresponding logical network segment.

All three wireless networks are configured to
broadcast through all eligible access points.

## Wireless Frequency Configuration

| Configuration | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Selected Radio Bands | 3 | 2 | 1 |
| Frequency Configuration | 2.4/5/6 GHz | Two Selected Bands | 2.4 GHz |
| Application Profile | Standard | Standard | Standard |
| Advanced Configuration | Automatic | Manual | Manual |

The individual IoT radio band selections require
additional verification.

### 2.4 GHz

The 2.4 GHz frequency band generally provides
greater coverage and compatibility with older
wireless devices.

Potential limitations include increased interference
and reduced available channel capacity.

### 5 GHz

The 5 GHz frequency band provides additional
channel capacity and supports higher wireless
throughput under suitable conditions.

Coverage and performance depend on environmental
conditions and client capabilities.

### 6 GHz

The 6 GHz frequency band provides additional
wireless spectrum for compatible devices.

Client hardware capabilities, authentication
requirements, signal conditions, and regulatory
restrictions influence availability.

## Trusted Wireless Network

The Trusted wireless network provides connectivity
for authorized personal endpoints and devices
requiring access to internal infrastructure.

### Supported Device Categories

- Mobile devices
- Tablets
- Personal computers
- Gaming systems
- Authorized media devices
- Other trusted wireless endpoints

### Design Considerations

Trusted wireless clients share a logical network
with internal infrastructure services.

This simplifies authorized service connectivity
but establishes a shared trust boundary between
personal endpoints and infrastructure workloads.

Future infrastructure segmentation may separate
server workloads from personal endpoints.

The Trusted wireless network utilizes automatic
advanced wireless configuration.

## IoT Wireless Network

The IoT wireless network provides dedicated
connectivity for connected devices with different
security and operational requirements.

### Supported Device Categories

- Smart home devices
- Connected appliances
- Smart televisions
- Home automation equipment
- Other internet-connected devices

### Design Considerations

The associated IoT network belongs to the
Untrusted firewall zone.

Network-level isolation is enabled.

Wireless client device isolation is disabled.

These settings represent different security
controls and must be evaluated independently.

Required infrastructure access is managed
through centralized firewall policies.

The wireless configuration supports devices with
different wireless capabilities without forcing
legacy Wi-Fi operation.

## Guest Wireless Network

The Guest wireless network provides independent
wireless connectivity for authorized visitors.

The network is associated with the Guest VLAN
and Hotspot firewall zone.

### Design Considerations

- Dedicated logical network assignment
- Wireless client device isolation
- Independent DHCP address allocation
- Automatic DNS distribution
- Restricted access to internal infrastructure
- Dedicated wireless authentication

Wireless client isolation is enabled to restrict
direct communication between guest wireless clients.

Inter-network access is separately governed by
the gateway firewall configuration.

Effective guest isolation requires operational
connectivity testing.

## Wireless Security Architecture

| Setting | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Security Protocol | WPA2/WPA3 | WPA2/WPA3 | WPA2/WPA3 |
| Protected Management Frames | Optional | Optional | Optional |
| Private Pre-Shared Keys | Disabled | Disabled | Disabled |
| Hidden SSID | Disabled | Disabled | Disabled |
| Client Device Isolation | Disabled | Disabled | Enabled |
| MAC Address Filtering | Disabled | Disabled | Disabled |
| RADIUS MAC Authentication | Disabled | Disabled | Disabled |
| SAE Anti-Clogging | 5 | 5 | 5 |
| SAE Sync Time | 5 | 5 | 5 |

Security settings represent values displayed
within the UniFi management interface.

Actual authentication methods and management
frame protection negotiated by individual clients
have not been independently verified.

### WPA2 and WPA3

Mixed WPA2/WPA3 configuration supports wireless
authentication compatibility across different
client capabilities.

Actual authentication requirements may vary
according to the selected radio band and
supported client technology.

### Protected Management Frames

Protected Management Frames provide protection
for certain wireless management traffic.

The wireless configuration displays optional
PMF across the reviewed wireless networks.

Effective protection depends on the negotiated
security protocol and client capabilities.

## Wireless Isolation Architecture

| Security Control | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Dedicated VLAN | Yes | Yes | Yes |
| Network-Level Isolation | Disabled | Enabled | Disabled |
| Wireless Client Isolation | Disabled | Disabled | Enabled |
| Firewall Zone | Internal | Untrusted | Hotspot |

VLAN segmentation, network isolation, wireless
client isolation, and firewall policies provide
different forms of network traffic control.

Wireless client isolation restricts certain
direct communication between wireless clients.

Zone-based firewall policies regulate routed
communication between network security zones.

Neither configuration independently guarantees
complete device isolation.

## Roaming and Mobility Configuration

| Setting | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Fast Roaming (802.11r) | Disabled | Disabled | Disabled |
| Handoff Suggestions (802.11v) | Enabled | Disabled | Unavailable |
| Band Steering | Enabled | Enabled | Unavailable |
| BSS Transition | Enabled | Enabled | Enabled |

Handoff Suggestions and BSS Transition are
recorded separately as displayed within the
UniFi management interface.

### Fast Roaming

Fast roaming can reduce authentication delays
when compatible clients transition between
access points.

Fast roaming is currently disabled across
all reviewed wireless networks.

The current infrastructure contains a single
wireless access point, limiting the immediate
benefit of inter-access-point roaming.

### Band Steering

Band steering can influence compatible clients
toward alternative frequency bands.

Band steering is enabled on the Trusted
and IoT wireless networks.

The Guest wireless network utilizes a single
radio band and does not support band steering
under its current configuration.

### Handoff Suggestions

The Trusted wireless network utilizes automatic
handoff configuration.

| Setting | Configuration |
| --- | --- |
| Handoff Suggestions | Enabled |
| 5 GHz Handoff Setting | Disabled |
| 6 GHz Handoff Setting | Enabled |
| RSSI Threshold | -88 dBm |

These values represent the displayed
handoff-specific settings.

The RSSI threshold should not be interpreted
as a measured client signal strength or a
global access point disconnect threshold.

## Wi-Fi 7 and Multi-Link Operation

The deployed wireless access point supports
Wi-Fi 7 technology.

Multi-Link Operation allows compatible wireless
devices to utilize multiple wireless links
under supported configurations.

| Wireless Network | MLO Configuration |
| --- | --- |
| Trusted | Disabled |
| IoT | Disabled |
| Guest | Unavailable |

Multi-Link Operation is not currently enabled.

Future evaluation may consider client support,
wireless stability, throughput requirements,
and application performance.

## Multicast and Wireless Traffic Management

| Setting | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Minimum Data Rate Override | Disabled | Disabled | Disabled |
| Multicast Filtering | Off | Off | Off |
| Multicast to Unicast | Disabled | Disabled | Disabled |
| Multicast Suppression | Off | Off | Off |
| Proxy ARP | Disabled | Disabled | Disabled |

Wireless multicast behavior is relevant to
local service discovery, media connectivity,
and connected device communication.

Access point multicast settings operate alongside
gateway mDNS proxy functionality, switch IGMP
snooping, and firewall policies.

The disabled wireless multicast filtering
settings do not independently establish
unrestricted multicast forwarding throughout
the network.

## IoT Optimization Settings

| Setting | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| Lock 2.4 GHz to Channel 6 | Disabled | Disabled | Disabled |
| Force Wi-Fi 4 Mode | Disabled | Disabled | Disabled |
| DTIM Interval Lock | Disabled | Disabled | Disabled |

Legacy compatibility overrides are not currently
enabled on the reviewed wireless networks.

Actual wireless channel assignments, channel
widths, transmit power, and radio utilization
require separate inspection.

## Wireless Behavior Controls

| Setting | Trusted | IoT | Guest |
| --- | --- | --- | --- |
| DNS Assistance | Off | Off | Off |
| UAPSD | Disabled | Disabled | Disabled |
| Wi-Fi Speed Limit | Disabled | Disabled | Disabled |
| Automatic DTIM Period | Enabled | Enabled | Enabled |
| Custom Group Rekey Interval | Disabled | Disabled | Disabled |
| AP Name in Beacon | Disabled | Disabled | Disabled |
| Wi-Fi Blackout Schedule | Disabled | Disabled | Disabled |

The disabled custom group rekey setting does
not establish that wireless encryption keys
are never refreshed.

No explicit per-SSID wireless speed limit
is currently configured.

Actual wireless throughput remains dependent
on radio conditions, hardware capabilities,
network utilization, and upstream connectivity.

## DNS and DHCP Integration

Wireless clients receive network configuration
according to their associated VLAN.

The UniFi gateway provides centralized DHCP
services for all deployed logical networks.

Pi-hole and Unbound provide centralized DNS
filtering and recursive resolution for clients
configured to utilize those services.

DNS Assistance is disabled across all three
reviewed wireless networks.

DNS assignment and resolver usage are maintained
in the IP addressing and DHCP documentation.

## Service Discovery Integration

The wireless infrastructure supports applications
requiring local device discovery and authorized
communication between network segments.

Relevant application requirements include:

- Apple AirPlay
- Local media playback
- Smart home device communication
- Authorized infrastructure service access

Cross-network service discovery depends on
the combined behavior of:

- Wireless access point configuration
- VLAN membership
- Gateway mDNS proxy
- Switch multicast management
- Firewall policies
- Client application requirements

## Known Operational Challenges

Intermittent AirPlay freezing has been observed
within the environment.

The affected architecture includes devices
distributed across the Trusted and IoT networks.

Potential investigation areas include:

- Cross-VLAN service discovery
- Wireless signal quality
- Radio interference
- Wireless retransmissions
- Multicast forwarding behavior
- Application-specific firewall requirements
- Network latency and packet loss

The root cause has not been conclusively
established.

Remediation is outside the scope of this
configuration documentation.

## Wireless Infrastructure Availability

The current infrastructure utilizes a single
wireless access point.

| Failure Scenario | Potential Impact |
| --- | --- |
| Access Point Failure | Loss of wireless connectivity |
| Ethernet Uplink Failure | Loss of upstream wireless connectivity |
| Gateway Failure | Loss of routed services and internet connectivity |
| DHCP Failure | New client address assignment failures |
| DNS Failure | Hostname resolution failures |
| Radio Interference | Reduced performance or connectivity |
| Configuration Error | Authentication or network assignment failures |

Redundant wireless access point infrastructure
is not currently deployed.

## Performance and Capacity Planning

Wireless performance is influenced by multiple
hardware and environmental factors.

Relevant performance measurements include:

- Received Signal Strength Indicator (RSSI)
- Signal-to-Noise Ratio (SNR)
- Channel utilization
- Wireless retransmission rate
- Client connection rates
- Network throughput
- Packet loss
- Network latency
- Access point uplink utilization

The access point currently reports a negotiated
1 GbE Ethernet uplink.

This represents a potential aggregate throughput
constraint under higher wireless utilization.

Actual wireless performance and uplink saturation
have not yet been benchmarked.

## Validation

Wireless network configuration was reviewed on
December 15, 2026, using the UniFi management
interface.

Configuration inspection confirmed:

- Three configured wireless networks
- Wireless-to-VLAN assignments
- Firewall zone associations
- Mixed WPA2/WPA3 security configuration
- Guest wireless client isolation
- Roaming and band steering settings
- Wireless multicast configuration
- IoT compatibility settings
- Wireless behavior controls
- Multi-Link Operation configuration

This review represents configuration inspection
rather than comprehensive wireless performance
or security testing.

Operational validation remains necessary for
client authentication, network assignment,
effective isolation, multicast behavior,
and application connectivity.

## Future Improvements

- Verify individual IoT radio band selections.
- Document access point radio configuration.
- Establish wireless performance baselines.
- Evaluate channel utilization and interference.
- Validate guest wireless client isolation.
- Validate wireless-to-VLAN assignments.
- Resolve intermittent AirPlay connectivity.
- Evaluate access point uplink capacity.
- Evaluate Multi-Link Operation compatibility.
- Integrate wireless infrastructure monitoring.
- Maintain wireless configuration backups.

Future changes will be based on measured
requirements and documented operational results.

## References

- [UniFi Documentation](https://help.ui.com/)
- [UniFi Network Infrastructure](unifi-infrastructure.md)
- [Network Topology](network-topology.md)
- [VLAN Segmentation](vlan-segmentation.md)
- [IP Addressing and DHCP](ip-addressing-and-dhcp.md)
- [Routing and Firewall Policies](routing-and-firewall-policies.md)
- [Multicast and Service Discovery](multicast-and-service-discovery.md)

## Security Notice

This document provides a sanitized representation
of the wireless infrastructure.

Actual wireless network names, authentication
credentials, device identifiers, MAC addresses,
internal network addresses, and sensitive
operational configurations are excluded.

Private configuration backups are maintained
separately from public documentation.
