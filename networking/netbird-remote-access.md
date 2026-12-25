# NetBird Remote Access Configuration

## Overview

NetBird provides secure remote access to authorized internal
homelab services through a dedicated Debian virtual machine
hosted on Proxmox.

The gateway operates independently of application hosting,
reverse proxy services, and container VPN connectivity.

## Infrastructure Configuration

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Operating System | Debian 13 |
| CPU | 2 vCPU |
| Memory | 2 GiB |
| Boot Disk | 12 GiB |
| Network | Trusted VLAN |
| IP Assignment | UniFi DHCP reservation |
| DHCP Client | dhcpcd |
| Upstream DNS | Pi-hole + Unbound |
| Service Manager | systemd |
| Remote Access | NetBird |

## Configuration Responsibilities

| Component | Responsibility |
| --- | --- |
| UniFi | DHCP reservations, addressing and network routing |
| dhcpcd | IP assignment, gateway and DHCP lease renewal |
| NetBird | Private remote connectivity and local DNS management |
| Pi-hole | DNS filtering and upstream DNS forwarding |
| Unbound | Recursive DNS resolution |
| systemd | NetBird startup ordering and DNS initialization |

## DNS Configuration Ownership and Startup Recovery

**Implemented:** 2026-12-25

**Status:** Implemented and validated through a complete
virtual machine reboot.

### Background

Historical NetBird logs revealed recurring DNS resolver
configuration warnings that closely correlated with DHCP
lease renewal intervals.

Both dhcpcd and NetBird were responsible for modifying the
system DNS resolver configuration.

To reduce potential configuration conflicts, DHCP-based DNS
file updates were disabled while preserving automatic IP
addressing, gateway assignment and DHCP lease renewal.

A persistent systemd startup override was also implemented
to establish baseline DNS resolution before NetBird starts.

### Configuration Placeholders

The following placeholders represent environment-specific
values intentionally excluded from public documentation.

| Placeholder | Description |
| --- | --- |
| `<NETWORK_INTERFACE>` | Gateway VM network interface |
| `<DNS_SERVER_IP>` | Internal Pi-hole DNS server address |

Replace these placeholders with the appropriate local values
before executing the configuration commands.

## Implementation

### 1. Back Up Existing Configuration

```bash
sudo cp -a /etc/dhcpcd.conf /etc/dhcpcd.conf.bak
```

```bash
sudo cp -a /etc/resolv.conf.original.netbird \
/etc/resolv.conf.pre-netbird.bak
```

### 2. Prevent DHCP DNS Configuration Conflicts

Edit the DHCP client configuration:

```bash
sudo nano /etc/dhcpcd.conf
```

Append:

```ini
# Prevent DHCP from overwriting NetBird-managed DNS
interface <NETWORK_INTERFACE>
nohook resolv.conf
```

This prevents the DHCP client from rewriting the DNS
resolver file without disabling DHCP functionality.

### 3. Establish Baseline DNS Resolution

Stop the NetBird service:

```bash
sudo systemctl stop netbird
```

Restore the internal DNS server as the baseline resolver:

```bash
printf 'nameserver <DNS_SERVER_IP>\n' | sudo tee /etc/resolv.conf
```

Verify external domain resolution:

```bash
getent hosts signal.netbird.io
```

### 4. Create a Persistent systemd Startup Override

Create the service override directory:

```bash
sudo mkdir -p /etc/systemd/system/netbird.service.d
```

Create the override configuration:

```bash
sudo nano /etc/systemd/system/netbird.service.d/dns-bootstrap.conf
```

Add:

```ini
[Unit]
Wants=network-online.target
After=network-online.target

[Service]
ExecStartPre=/bin/sh -c 'echo "nameserver <DNS_SERVER_IP>" > /etc/resolv.conf'
```

The `ExecStartPre` directive initializes the baseline DNS
resolver before the NetBird daemon starts.

Using a systemd drop-in preserves the original vendor-provided
service definition and separates custom configuration from
application-managed files.

### 5. Apply Configuration

```bash
sudo systemctl daemon-reload
sudo systemctl start netbird
```

Verify the service:

```bash
sudo netbird status
systemctl status netbird --no-pager
```

## Startup Sequence

```mermaid
flowchart TD
    A[Debian VM Startup] --> B[Network Interface Initialization]
    B --> C[UniFi DHCP Address Assignment]
    C --> D[Network Online Target]
    D --> E[systemd DNS Initialization]
    E --> F[NetBird Service Startup]
    F --> G[Management and Signal Connectivity]
    G --> H[NetBird DNS Configuration]
    H --> I[Authorized Remote Access]
```

Subsequent DHCP lease renewals continue managing addressing
and routing without rewriting the DNS resolver file through
the disabled dhcpcd hook.

## DNS Resolution Architecture

```mermaid
flowchart TD
    A[Operating System] --> B[NetBird Local DNS Resolver]
    B --> C[Pi-hole]
    C --> D[Unbound]
    D --> E[Public DNS Hierarchy]
```

## Verification Commands

```bash
ip route
cat /etc/resolv.conf
sudo netbird status -d
systemctl status netbird --no-pager
systemctl cat netbird
getent hosts signal.netbird.io
```

Review historical service events:

```bash
sudo journalctl -u netbird --since "7 days ago" --no-pager
```

Identify recurring DNS configuration warnings:

```bash
sudo grep 'failed to parse resolv conf' \
/var/log/netbird/client.log | tail -10
```

## Validation Results

| Test | Result |
| --- | --- |
| DHCP IP assignment | Passed |
| Default gateway connectivity | Passed |
| Baseline DNS resolution | Passed |
| NetBird service restart | Passed |
| Complete VM reboot | Passed |
| Remote service accessibility | Passed |
| Long-term DHCP renewal validation | Pending |

## Rollback Procedure

Perform rollback through the hypervisor console to avoid
losing remote connectivity.

Stop NetBird:

```bash
sudo systemctl stop netbird
```

Remove the custom service override:

```bash
sudo rm /etc/systemd/system/netbird.service.d/dns-bootstrap.conf
```

Restore the original DHCP configuration after confirming
that no unrelated changes have been made since the backup:

```bash
sudo cp -a /etc/dhcpcd.conf.bak /etc/dhcpcd.conf
```

Restore the original baseline resolver configuration:

```bash
sudo cp -a /etc/resolv.conf.pre-netbird.bak /etc/resolv.conf
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Reboot the virtual machine and verify network, DNS and
NetBird connectivity.

## Dependencies and Limitations

- The internal DNS server must be reachable during startup.
- DNS server address changes require updating the systemd
  startup override.
- DHCP remains responsible for IP addressing and routing,
  but no longer automatically updates the DNS resolver file.
- This configuration does not prevent external NetBird
  infrastructure outages.
- The relationship between the DNS configuration conflict
  and the original Signal disconnection remains unconfirmed.
- Long-term validation across multiple DHCP renewal cycles
  remains pending.

## Future Improvements

- NetBird Management and Signal connectivity monitoring.
- DNS availability and response time monitoring.
- Centralized log collection and event correlation.
- Controlled recovery automation with restart limits.
- External remote access availability testing.
- Configuration backup and restoration testing.

## Security Considerations

- Remote access is restricted to authorized peers and resources.
- No additional public-facing application ports are required
  for this remediation.
- Internal IP addresses, peer identities, encryption keys,
  authentication tokens and enrollment credentials are excluded
  from public documentation.
- Environment-specific configuration values are maintained
  separately in private infrastructure documentation.

## References

- [NetBird Documentation](https://docs.netbird.io/)
- [NetBird Service Status](https://status.netbird.io/)
- [Debian dhcpcd Configuration](https://manpages.debian.org/unstable/dhcpcd-base/dhcpcd.conf.5.en.html)
- [systemd Service Configuration](https://manpages.debian.org/trixie/systemd/systemd.service.5.en.html)
