
# IP Addressing and DHCP Architecture

## Overview

The homelab utilizes centralized IP addressing and
Dynamic Host Configuration Protocol (DHCP) services
managed through the UniFi Cloud Gateway Fiber.

Each logical network maintains an independent IPv4
subnet and address allocation configuration.

The architecture supports dynamic client addressing,
persistent infrastructure addressing, centralized DNS
distribution, and IPv6 prefix delegation.

## Design Objectives

- Consistent IP addressing across network segments
- Centralized DHCP administration
- Predictable infrastructure addressing
- Separation of logical network address spaces
- Centralized DNS distribution
- IPv4 and IPv6 integration
- Reduced address assignment conflicts
- Simplified network administration
- Future infrastructure expansion

## IPv4 Addressing Architecture

The infrastructure utilizes private IPv4 address
spaces with dedicated /24 subnets for each
deployed logical network.

The following addressing scheme is a sanitized
representation of the deployed architecture.

Example addresses do not represent actual
infrastructure addresses.

| Network | Example Subnet | Subnet Mask | Status |
| --- | --- | --- | --- |
| Core | 10.100.10.0/24 | 255.255.255.0 | Deployed |
| Trusted | 10.100.20.0/24 | 255.255.255.0 | Deployed |
| IoT | 10.100.30.0/24 | 255.255.255.0 | Deployed |
| Guest | 10.100.40.0/24 | 255.255.255.0 | Deployed |
| Surveillance | 10.100.50.0/24 | 255.255.255.0 | Planned Example |

Each deployed subnet provides 256 total IPv4
addresses.

After excluding the network and broadcast addresses,
254 conventional host addresses remain available.

One address is utilized by the network gateway,
leaving 253 potential client addresses before
additional reservations or exclusions.

## Network Security Zone Assignments

| Network | Firewall Zone | Status |
| --- | --- | --- |
| Core | Internal | Deployed |
| Trusted | Internal | Deployed |
| IoT | Untrusted | Deployed |
| Guest | Hotspot | Deployed |
| Surveillance | Pending Design | Planned |

Security zones provide logical boundaries for
centralized firewall policy administration.

VLAN identifiers, IPv4 subnets, and firewall
zone assignments are independently configured
network attributes.

Core and Trusted occupy separate VLANs but
share the Internal firewall zone.

Additional access policies would be required
to restrict communication between these networks
where appropriate.

## Gateway Addressing

The UniFi Cloud Gateway Fiber provides gateway
connectivity for all deployed logical networks.

| Network | Example Gateway |
| --- | --- |
| Core | 10.100.10.1 |
| Trusted | 10.100.20.1 |
| IoT | 10.100.30.1 |
| Guest | 10.100.40.1 |

Gateway addresses shown above are illustrative.

Automatic default gateway assignment is enabled
across all four deployed networks.

## DHCP Architecture

The UniFi gateway provides centralized DHCP
services for all deployed IPv4 networks.

Each network maintains an independent DHCP pool
to distribute addresses within its associated subnet.

### DHCP Responsibilities

- Dynamic IPv4 address assignment
- Subnet mask distribution
- Default gateway distribution
- DNS server distribution
- Address lease management
- Address conflict detection

### DHCP Address Assignment Flow

The DHCP address assignment process follows
the DORA sequence.

| Stage | Responsibility |
| --- | --- |
| Discover | Client requests available DHCP services |
| Offer | DHCP server offers network configuration |
| Request | Client requests the offered address |
| Acknowledge | DHCP server confirms the lease |

The DHCP process provides clients with the
network configuration required to communicate
within their assigned network segment.

## DHCP Address Allocation

The following example ranges preserve the
configured DHCP pool capacities while replacing
actual infrastructure network addresses.

| Network | Example DHCP Range | Pool Capacity |
| --- | --- | --- |
| Core | 10.100.10.6 - 10.100.10.254 | 249 |
| Trusted | 10.100.20.50 - 10.100.20.254 | 205 |
| IoT | 10.100.30.100 - 10.100.30.254 | 155 |
| Guest | 10.100.40.6 - 10.100.40.254 | 249 |
| Total | | 858 |

Dynamic address pools are configured independently
for each logical network.

Addresses outside the DHCP pool may accommodate
manually configured infrastructure addresses,
subject to existing assignments.

## Address Capacity Planning

| Network | Client Address Capacity | DHCP Pool | Outside DHCP Pool |
| --- | --- | --- | --- |
| Core | 253 | 249 | 4 |
| Trusted | 253 | 205 | 48 |
| IoT | 253 | 155 | 98 |
| Guest | 253 | 249 | 4 |
| Total | 1012 | 858 | 154 |

These figures represent configured address capacity
rather than active clients or available leases.

Addresses outside dynamic pools are not necessarily
unused or available for new assignments.

Future address allocation decisions should consider
client growth, infrastructure requirements, and
existing address reservations.

## DHCP Configuration

| Setting | Core | Trusted | IoT | Guest |
| --- | --- | --- | --- | --- |
| DHCP Mode | Server | Server | Server | Server |
| Lease Duration | 24 Hours | 24 Hours | 24 Hours | 24 Hours |
| Automatic Gateway | Enabled | Enabled | Enabled | Enabled |
| Automatic DNS | Disabled | Disabled | Disabled | Enabled |
| DHCP Guarding | Disabled | Disabled | Disabled | Disabled |
| Ping Conflict Detection | Enabled | Enabled | Enabled | Enabled |
| Auto-Scale Network | Disabled | Disabled | Disabled | Enabled |
| Additional IPv4 Addresses | Disabled | Disabled | Disabled | Disabled |
| Advanced IPv4 Configuration | Manual | Manual | Manual | Automatic |

The configured DHCP lease duration is 86400
seconds, equivalent to 24 hours.

Core, Trusted, and IoT utilize manually managed
advanced IPv4 configuration.

The Guest network utilizes automatic advanced
IPv4 configuration and automatic network scaling.

Its current configured subnet remains a /24.

## Network Address Allocation Strategy

### Core Network

The Core network is intended to support
foundational network infrastructure.

The network utilizes centralized DHCP services
and manually configured DNS distribution.

The network belongs to the Internal firewall zone.

### Trusted Network

The Trusted network supports authorized personal
endpoints and infrastructure workloads.

Connected infrastructure includes:

- Proxmox virtualization host
- Network-attached storage
- Virtual machines
- Linux containers
- DNS infrastructure
- Reverse proxy infrastructure
- Remote access infrastructure

Persistent infrastructure addresses support
consistent service connectivity and administration.

The Trusted network provides additional address
space outside its dynamic DHCP pool.

### IoT Network

The IoT network provides independent addressing
for connected devices.

The network belongs to the Untrusted firewall
zone and has network isolation enabled.

A smaller dynamic address pool leaves additional
address space outside automatic allocation.

Authorized infrastructure access is managed
through gateway firewall policies.

### Guest Network

The Guest network provides dynamically assigned
addresses for guest connectivity.

The network belongs to the Hotspot firewall zone
and utilizes automatic DNS distribution.

Guest access restrictions are evaluated through
effective firewall and wireless policies.

### Surveillance Network

A dedicated surveillance network is planned
for future infrastructure expansion.

Address allocation, DHCP requirements, security
policies, and device reservations will be
determined during implementation.

## Infrastructure Address Management

Infrastructure services benefit from predictable
network addresses.

Consistent addressing supports:

- Hypervisor administration
- DNS service accessibility
- Reverse proxy backend configuration
- Network storage connectivity
- Remote access gateway configuration
- Monitoring and observability
- Infrastructure automation

Persistent addresses may be implemented using
DHCP reservations or manually configured
static addresses.

Static assignments and DHCP reservations should
be reviewed to prevent address conflicts.

The specific assignment method for each existing
infrastructure device requires separate verification.

Actual infrastructure addresses and reservation
details are maintained privately.

## DNS Distribution Architecture

Pi-hole and Unbound provide centralized DNS
filtering and recursive resolution.

The UniFi DHCP service supports distribution
of DNS server addresses to network clients.

| Network | DNS Assignment Method |
| --- | --- |
| Core | Manually Configured DNS |
| Trusted | Manually Configured DNS |
| IoT | Manually Configured DNS |
| Guest | Automatic DNS Assignment |

Core, Trusted, and IoT each report one manually
configured DNS server address.

The precise configured resolver address was not
displayed during this configuration review.

Client-level validation is required to confirm
that each network receives and utilizes the
intended DNS infrastructure.

### Logical DNS Resolution Flow

For clients configured to utilize centralized
DNS infrastructure:

Client -> Pi-hole -> Unbound -> DNS Hierarchy

Pi-hole provides centralized DNS filtering
while Unbound performs recursive resolution.

Firewall policies must permit authorized DNS
communication across network boundaries.

### DNS Availability Considerations

- Centralized DNS introduces an availability dependency.
- Incorrect DHCP DNS assignments may affect name resolution.
- Client-specific DNS settings may override DHCP configuration.
- Encrypted DNS may bypass conventional DNS filtering.
- IPv6 DNS behavior requires independent validation.
- Redundant DNS infrastructure remains a future consideration.

## IPv6 Addressing Architecture

IPv6 prefix delegation is configured across
all four deployed logical networks.

Prefix delegation allows the gateway to utilize
delegated IPv6 address space for downstream
network segments when an upstream prefix is
available.

### IPv6 Configuration

| Setting | Core | Trusted | IoT | Guest |
| --- | --- | --- | --- | --- |
| Interface Type | Prefix Delegation | Prefix Delegation | Prefix Delegation | Prefix Delegation |
| Delegation Interface | Internet 1 | Internet 1 | Internet 1 | Internet 2 |
| Automatic Prefix ID | Enabled | Enabled | Enabled | Enabled |
| Advanced Configuration | Automatic | Manual | Manual | Manual |
| Client Address Assignment | SLAAC | SLAAC | SLAAC | Not Verified |
| Router Advertisements | Enabled | Enabled | Enabled | Not Verified |
| Router Priority | High | High | High | Not Verified |

### Stateless Address Autoconfiguration

Stateless Address Autoconfiguration (SLAAC)
allows compatible IPv6 clients to configure
addresses using information advertised by
the network router.

SLAAC is configured on Core, Trusted, and IoT.

Router advertisements provide clients with
relevant IPv6 network and routing information.

### Prefix Delegation Considerations

The Guest network references a different
prefix delegation interface from the other
deployed networks.

The availability of the selected upstream
interfaces and delegated prefixes requires
additional verification.

Configured prefix delegation does not independently
confirm operational IPv6 connectivity.

### IPv6 Security Considerations

IPv6 connectivity must be considered independently
of IPv4 during network security validation.

Required validation includes:

- Upstream prefix availability
- Client IPv6 address assignment
- Router advertisement behavior
- IPv6 DNS distribution
- IPv6 internet connectivity
- Inter-network firewall restrictions

## Network Isolation Configuration

| Network | Firewall Zone | Isolate Network | Internet Access |
| --- | --- | --- | --- |
| Core | Internal | Disabled | Enabled |
| Trusted | Internal | Disabled | Enabled |
| IoT | Untrusted | Enabled | Enabled |
| Guest | Hotspot | Disabled | Enabled |

The network isolation setting represents one
component of the overall security architecture.

Zone-based firewall policies, custom exceptions,
connection-state handling, and wireless client
isolation may also affect effective connectivity.

The disabled network isolation setting on the
Guest network does not independently establish
unrestricted internal network access.

## DHCP Security Considerations

### DHCP Guarding

DHCP guarding is currently disabled across
all deployed networks.

DHCP guarding can restrict unauthorized DHCP
server responses on supported infrastructure.

Its suitability and compatibility may be
evaluated during future network security
improvements.

### Address Conflict Detection

Ping conflict detection is enabled across
all deployed networks.

This provides a mechanism for detecting certain
address conflicts before DHCP allocation.

Ping-based detection does not guarantee that
every conflicting address will be identified.

Accurate address management remains necessary.

## Additional DHCP Options

Advanced DHCP options are not currently enabled
for the reviewed network configurations.

Observed inactive options include:

- Network boot
- NTP server distribution
- DHCP Option 43
- TFTP server distribution
- Time offset
- WPAD URL
- WINS server distribution

These options may be evaluated if future
infrastructure requirements justify their use.

## Infrastructure Dependencies

| Component | Dependency |
| --- | --- |
| DHCP Services | UniFi gateway availability |
| DNS Services | DNS workload and network availability |
| Static Infrastructure Addresses | Accurate address management |
| Inter-VLAN Connectivity | Gateway routing and firewall policies |
| IPv6 Connectivity | Upstream prefix and router advertisements |
| Network Storage | Stable infrastructure addressing and connectivity |

Centralized address management simplifies
network administration but introduces
dependencies on gateway availability.

## Risks and Limitations

| Risk | Consideration |
| --- | --- |
| DHCP Service Failure | New client address allocation may be affected |
| Address Conflicts | Static addresses and reservations require coordination |
| Unauthorized DHCP Services | DHCP guarding is not currently enabled |
| DNS Availability | Centralized resolution introduces a dependency |
| Shared Internal Zone | Core and Trusted require effective access review |
| IPv6 Configuration Gaps | Operational addressing and isolation require validation |
| DHCP Pool Exhaustion | Client growth requires capacity monitoring |
| Configuration Loss | Network configuration backups require review |

## Validation

Network configuration was reviewed on
December 15, 2026, using the UniFi management
interface.

Configuration inspection confirmed:

- Four deployed IPv4 subnets
- Independent DHCP pools
- Consistent /24 subnet sizing
- Centralized DHCP administration
- Automatic default gateway distribution
- Configured DNS assignment methods
- Consistent DHCP lease duration
- Network-to-zone assignments
- Network isolation settings
- IPv6 prefix delegation configuration

This review represents configuration inspection
rather than comprehensive operational testing.

Client address assignments, actual DNS resolver
usage, IPv6 connectivity, effective firewall
behavior, and address reservation coverage
require additional validation.

## Future Improvements

- Maintain a private infrastructure address inventory.
- Verify DHCP reservations and static assignments.
- Review DNS distribution across network segments.
- Validate IPv6 connectivity and isolation.
- Evaluate DHCP guarding requirements.
- Monitor DHCP address utilization.
- Establish network configuration backup procedures.
- Evaluate IP address management tooling as
  infrastructure complexity increases.
- Document repeatable network validation procedures.

## References

- [UniFi Documentation](https://help.ui.com/)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 1918: Private IPv4 Address Allocation](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
- [VLAN Segmentation](vlan-segmentation.md)
- [Network Topology](network-topology.md)
- [Routing and Firewall Policies](routing-and-firewall-policies.md)
- [DNS Infrastructure](../dns/)
- [Service Inventory](../architecture/service-inventory.md)

## Security Notice

This document utilizes sanitized example IP
addresses for professional and educational
documentation.

Actual network addresses, VLAN identifiers,
DHCP reservations, device identifiers, internal
DNS records, and public IPv6 prefixes are
maintained separately.

Example addresses must not be interpreted as
live infrastructure configuration.
