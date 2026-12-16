
# Incident VPN-001 - Remote Access Enrollment and Routing Dependencies

## Incident Summary

| Attribute | Details |
| --- | --- |
| Category | Remote Access Infrastructure |
| Affected Component | NetBird Gateway |
| Technologies | NetBird, WireGuard, Debian, Proxmox |
| Status | Enrollment reconfigured; end-to-end validation pending |

## Problem Statement

During implementation of the remote access infrastructure, the NetBird gateway experienced enrollment and configuration management issues.

These incidents involved setup key expiration and dependencies between registered peers and network routing configuration.

## Incident A - Enrollment Credential Expiration

### Symptoms

Gateway enrollment or configuration became affected by an expiring setup credential.

### Investigation

The investigation reviewed:

- Setup key validity.
- Gateway registration state.
- NetBird service availability.
- Peer connectivity.
- Authentication configuration.

### Remediation

Gateway enrollment was reconfigured using the appropriate registration process.

The exact credential values and enrollment details are excluded from public documentation.

## Incident B - Routing Dependency

### Symptoms

An attempt to remove an existing gateway peer returned the following error:

    412: Peer is linked to a network router

### Findings

The peer remained associated with a network routing configuration.

The routing relationship prevented direct removal of the peer.

This demonstrated that peer lifecycle operations may depend on existing resource routing assignments.

## Recovery Considerations

Before replacing or removing a routing peer:

1. Identify associated network resources.
2. Review existing routing assignments.
3. Evaluate the impact on authorized remote clients.
4. Establish an alternative routing configuration if required.
5. Remove or migrate references through the appropriate management workflow.
6. Validate authorized remote connectivity.

## Diagnostic Commands

Run within the NetBird gateway virtual machine.

    sudo netbird status
    systemctl status netbird --no-pager
    ip route

## Security Considerations

- Protect enrollment credentials.
- Avoid exposing peer identities and private keys.
- Remove unused credentials and peers where appropriate.
- Maintain intended resource access restrictions.
- Validate denied access alongside permitted access.

## Engineering Outcome

The incidents highlighted the distinction between peer authentication, device registration, network routing, and resource authorization.

Remote access management requires awareness of relationships between infrastructure components rather than treating peer deletion as an isolated operation.

## Remaining Validation

- Authorized external client access.
- Internal hostname resolution from remote clients.
- Current peer and routing assignments.
- Least-privilege resource access.
- Gateway recovery procedures.

## Lessons Learned

- Enrollment credentials and operational connectivity are separate concerns.
- Removing infrastructure identities requires dependency analysis.
- Remote access success must be validated from the intended client.
- Routing configuration changes can affect dependent resources.
- Authentication secrets must remain outside public documentation.

## Related Documentation

- [Secure Remote Access](../security/remote-access.md)
- [Infrastructure Access Control](../security/access-control.md)
