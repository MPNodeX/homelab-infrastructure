
# DNS Filtering

## Overview

Pi-hole provides centralized domain-based filtering for authorized homelab network clients.

DNS filtering reduces unwanted domain resolution requests while providing visibility into network DNS activity.

## Filtering Responsibilities

- Advertisement domain filtering.
- Tracking domain filtering.
- Domain-based access restrictions where configured.
- Local DNS query visibility.
- Centralized management of filtering exceptions.

## Logical Filtering Workflow

Client DNS Request
    |
Pi-hole
    |
Filtering Decision
    |
    |-- Blocked Domain: Return Configured Blocking Response
    |
    |-- Permitted Domain: Resolve Through Cache or Upstream Resolver
    |
DNS Response Returned to Client

## Filtering Components

| Component | Responsibility |
| --- | --- |
| Blocklists | Define domains subject to filtering |
| Deny Rules | Restrict specified domains |
| Allow Rules | Provide exceptions for legitimate services |
| Query Logs | Support DNS activity analysis |
| Client Groups | Support differentiated filtering policies where configured |

Exact blocklist membership and client group policies require configuration inventory validation.

## Network Integration

Centralized DNS filtering is available to clients configured to utilize Pi-hole.

UniFi network segmentation establishes network-level communication boundaries independently of DNS filtering.

DNS filtering does not replace firewall policies, VLAN isolation, endpoint security, or application access controls.

## Encrypted DNS Considerations

Applications and operating systems may utilize alternative DNS resolution methods, including DNS over HTTPS and DNS over TLS.

These methods can create DNS resolution paths outside the centralized Pi-hole architecture.

The environment requires further validation of:

- Alternative client DNS settings.
- IPv6 DNS distribution.
- Application-specific encrypted DNS.
- VPN-based DNS resolution.

## Filtering Exception Procedure

When an application experiences a suspected filtering-related issue:

1. Confirm the application is experiencing a DNS failure.
2. Review relevant Pi-hole query logs.
3. Identify the affected domain.
4. Determine whether the domain is being blocked.
5. Evaluate the purpose of the requested domain.
6. Apply a narrowly scoped exception if appropriate.
7. Validate application functionality.
8. Document the configuration change.

## Privacy Considerations

DNS query logs can reveal information about client devices, application usage, and browsing activity.

Administrative access and retention of these records should be appropriately controlled.

Public documentation excludes client-specific DNS activity and private infrastructure identifiers.

## Limitations

- DNS filtering cannot block all advertisements or unwanted content.
- DNS filtering does not inspect application content.
- Clients using alternative resolvers may bypass centralized filtering.
- Overly restrictive filtering can disrupt legitimate applications.
- Filtering depends on DNS infrastructure availability.

## Future Improvements

- Review active blocklists.
- Document filtering exception policies.
- Evaluate client group requirements.
- Validate encrypted DNS and IPv6 behavior.
- Review query log retention.
- Establish filtering configuration backups.
