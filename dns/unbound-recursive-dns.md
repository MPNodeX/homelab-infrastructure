
# Unbound Recursive DNS

## Overview

Unbound provides recursive DNS resolution for the homelab and operates alongside Pi-hole within the dedicated DNS Linux container.

This architecture separates domain filtering from recursive DNS resolution.

## Service Configuration

| Component | Configuration |
| --- | --- |
| DNS Resolver | Unbound |
| Deployment | Debian LXC |
| Service Bind Address | Loopback |
| Listening Port | 5335 |
| Resolution Method | Recursive DNS |
| Client-Facing DNS | Pi-hole |
| Upstream Configuration | 127.0.0.1#5335 |

## Recursive Resolution

Rather than forwarding all external DNS requests to a single public recursive DNS provider, Unbound can perform recursive lookups through the public DNS hierarchy.

## DNS Resolution Hierarchy

1. Root DNS servers.
2. Top-level domain DNS servers.
3. Authoritative DNS servers.
4. DNS response returned to the requesting resolver.

Cached responses may eliminate the need to repeat portions of this process.

## Logical Resolution Flow

Network Client
    |
Pi-hole
    |
Unbound
    |
Root DNS Servers
    |
Top-Level Domain Servers
    |
Authoritative DNS Servers

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| Pi-hole | Client DNS requests and domain filtering |
| Unbound | Recursive DNS resolution and caching |
| Root DNS | DNS hierarchy entry points |
| Authoritative DNS | Domain-specific DNS records |

## Design Benefits

- Reduced dependence on a single public recursive DNS provider.
- Centralized management of DNS resolution.
- Separation of filtering and recursion.
- Local DNS caching.
- Increased visibility into DNS infrastructure behavior.

## Privacy Considerations

Recursive DNS reduces reliance on a centralized third-party recursive resolver.

However, recursive resolution does not inherently encrypt DNS traffic or provide anonymity.

DNS infrastructure must be considered alongside broader network security and privacy requirements.

## Service Validation

The following commands can be executed inside the DNS container.

    systemctl is-active unbound
    systemctl status unbound --no-pager
    dig @127.0.0.1 -p 5335 example.com

## Expected Validation Results

- Unbound service reports an active state.
- The local recursive resolver responds successfully.
- Valid DNS records are returned.
- Pi-hole forwards permitted queries successfully.

Previous testing confirmed successful DNS responses from the Unbound resolver.

## Current Limitations

- Pi-hole and Unbound share the same LXC failure domain.
- Recursive DNS depends on external DNS infrastructure availability.
- No independent secondary recursive resolver.
- DNSSEC and additional resolver settings require configuration validation.

## Future Improvements

- Monitor recursive DNS availability.
- Evaluate DNS response performance.
- Validate DNSSEC behavior.
- Establish configuration backup procedures.
- Evaluate redundant recursive DNS infrastructure.
