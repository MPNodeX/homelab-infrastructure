
# Incident NET-001 - AirPlay Connectivity and Service Discovery

## Incident Summary

| Attribute | Details |
| --- | --- |
| Category | Network Connectivity and Service Discovery |
| Affected Devices | Apple TV, HomePod, iPhone |
| Technologies | UniFi, VLANs, mDNS, AirPlay |
| Priority | High |
| Status | Under Investigation |

## Problem Statement

AirPlay connectivity experienced intermittent freezing and disconnection while operating within the segmented homelab network.

The objective is to restore reliable functionality without removing established network security boundaries.

## Observed Symptoms

- Intermittent AirPlay disconnections.
- Media playback freezing.
- Inconsistent connectivity between Apple devices.
- Service discovery and playback behavior requiring further investigation.

## Investigation Areas

| Component | Investigation Objective |
| --- | --- |
| VLAN Segmentation | Verify required cross-network connectivity |
| Firewall Policies | Identify permitted and denied application traffic |
| mDNS | Verify multicast-based service discovery |
| Wireless Network | Investigate reconnects, roaming, and signal conditions |
| Client Devices | Compare behavior across individual endpoints |
| IPv6 | Evaluate addressing and connectivity behavior |

## Diagnostic Considerations

AirPlay utilizes multiple networking mechanisms.

Successful initial service discovery does not guarantee reliable playback connectivity.

Conventional DNS resolution through Pi-hole is separate from multicast DNS service discovery.

The investigation must therefore distinguish:

- Service discovery failures.
- Initial connection failures.
- Established session interruptions.
- Wireless connectivity problems.
- Firewall-related communication restrictions.

## Proposed Diagnostic Procedure

1. Confirm current VLAN assignments for affected devices.
2. Reproduce the issue under the normal network configuration.
3. Record the failure time and affected devices.
4. Review UniFi client events and traffic flows.
5. Perform a controlled same-VLAN comparison test.
6. Restore the original network placement.
7. Investigate required communication across network boundaries.
8. Modify individual settings only when supported by diagnostic evidence.
9. Repeat playback testing.
10. Document the results.

## Security Constraints

The troubleshooting process should preserve existing IoT network isolation.

Broad inter-VLAN access should not be introduced as a permanent workaround without evaluating the resulting security exposure.

## Acceptance Criteria

- Reliable repeated AirPlay sessions.
- Successful playback to Apple TV and HomePod.
- No unexpected disconnections during extended playback tests.
- Required cross-network connectivity is documented.
- Existing network isolation remains appropriately enforced.

## Root Cause Status

The underlying cause has not been conclusively established.

Potential influences include service discovery, firewall policies, wireless behavior, and cross-VLAN application connectivity.

## Lessons Learned

- Service discovery and application connectivity require separate validation.
- Security segmentation introduces application-specific communication requirements.
- Intermittent failures require repeated controlled testing.
- Network functionality and network security must be evaluated together.
- Broad access exceptions can conceal underlying configuration problems.

## Next Actions

- Correlate failure timestamps with wireless and firewall events.
- Validate multicast discovery behavior.
- Confirm current device network placements.
- Test individual configuration changes.
- Document the final resolution when verified.
