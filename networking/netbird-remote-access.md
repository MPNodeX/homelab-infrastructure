## DNS Configuration Ownership and Startup Recovery

**Implemented:** 2026-12-25  
**Validation:** Successful VM reboot and remote connectivity test.

### Gateway Configuration

| Component | Configuration |
| --- | --- |
| Proxmox VM | 102 |
| Hostname | netbird-gateway |
| Network Interface | ens18 |
| LAN IP | 10.5.1.230/24 |
| Default Gateway | 10.5.1.1 |
| Upstream DNS | Pi-hole — 10.5.1.15 |
| IP Assignment | UniFi DHCP |
| DHCP Client | dhcpcd |
| Service Manager | systemd |

### Configuration Responsibilities

| Component | Responsibility |
| --- | --- |
| UniFi | DHCP reservations, addressing and network routing |
| dhcpcd | IP assignment, gateway and DHCP lease renewal |
| NetBird | Private remote connectivity and local DNS management |
| Pi-hole | DNS filtering and upstream DNS forwarding |
| Unbound | Recursive DNS resolution |
| systemd | NetBird startup ordering and DNS initialization |

### Prevent DHCP DNS Configuration Conflicts

Back up the original configuration:

```bash
sudo cp -a /etc/dhcpcd.conf /etc/dhcpcd.conf.bak
```

```bash
sudo cp -a /etc/resolv.conf.original.netbird \
/etc/resolv.conf.pre-netbird.bak
```

Edit the DHCP client configuration:

```bash
sudo nano /etc/dhcpcd.conf
```

Append:

```ini
# Prevent DHCP from overwriting NetBird-managed DNS
interface ens18
nohook resolv.conf
```

This prevents dhcpcd from modifying the resolver file without
disabling DHCP-based IP addressing or lease renewal.

### Establish Baseline DNS

Stop NetBird before manually restoring the resolver configuration:

```bash
sudo systemctl stop netbird
```

Restore Pi-hole as the baseline resolver:

```bash
printf 'nameserver 10.5.1.15\n' | sudo tee /etc/resolv.conf
```

Verify external domain resolution:

```bash
getent hosts signal.netbird.io
```

### Persistent DNS Startup Override

Create a systemd service override directory:

```bash
sudo mkdir -p /etc/systemd/system/netbird.service.d
```

Create the override:

```bash
sudo nano /etc/systemd/system/netbird.service.d/dns-bootstrap.conf
```

Configuration:

```ini
[Unit]
Wants=network-online.target
After=network-online.target

[Service]
ExecStartPre=/bin/sh -c 'echo "nameserver 10.5.1.15" > /etc/resolv.conf'
```

Reload systemd and start NetBird:

```bash
sudo systemctl daemon-reload
sudo systemctl start netbird
```

The override initializes the baseline DNS resolver before the
NetBird daemon starts.

Using a systemd drop-in avoids modifying the original
vendor-provided service definition.

### Startup Sequence

1. Debian initializes its network interface.
2. UniFi DHCP provides IP addressing and routing information.
3. The systemd override initializes Pi-hole as the baseline DNS.
4. NetBird starts and establishes cloud connectivity.
5. NetBird configures its local DNS resolver.
6. Subsequent DHCP lease renewals no longer rewrite DNS through
   the disabled dhcpcd hook.

### Verification Commands

```bash
ip route
cat /etc/resolv.conf
sudo netbird status -d
systemctl status netbird --no-pager
systemctl cat netbird
getent hosts signal.netbird.io
```

Review recurring DNS warnings:

```bash
sudo grep 'failed to parse resolv conf' \
/var/log/netbird/client.log | tail -10
```

### Rollback Procedure

Perform rollback through the Proxmox console to avoid losing
remote access.

Stop NetBird:

```bash
sudo systemctl stop netbird
```

Remove the custom systemd override:

```bash
sudo rm /etc/systemd/system/netbird.service.d/dns-bootstrap.conf
```

Restore the original DHCP client configuration, after confirming
that no unrelated changes have been made since the backup:

```bash
sudo cp -a /etc/dhcpcd.conf.bak /etc/dhcpcd.conf
```

Restore the baseline resolver and reload systemd:

```bash
sudo cp -a /etc/resolv.conf.pre-netbird.bak /etc/resolv.conf
sudo systemctl daemon-reload
```

Reboot from the Proxmox console and verify DHCP, DNS and NetBird
connectivity.

### Dependencies and Limitations

- Pi-hole must be reachable for baseline DNS resolution.
- Future DNS server IP changes in UniFi must also be reflected
  in the NetBird systemd override.
- This configuration does not resolve NetBird cloud-side outages.
- Automatic recovery from sustained Signal disconnections has
  not yet been implemented.
- Long-term validation across multiple DHCP renewal cycles
  remains pending.
