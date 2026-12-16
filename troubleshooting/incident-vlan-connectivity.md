
# Incident NET-002 - Proxmox VLAN Connectivity Disruption

## Incident Summary

| Attribute | Details |
| --- | --- |
| Date | Initial infrastructure deployment |
| Category | Virtual Networking and Segmentation |
| Affected Infrastructure | Proxmox Host and Virtualized Workloads |
| Technologies | UniFi, VLANs, Linux Bridges, Proxmox VE |
| Status | Operational following configuration changes |

## Problem Statement

During the implementation of network segmentation, changes to the Proxmox network connection and VLAN placement temporarily disrupted infrastructure connectivity.

The incident required investigation of physical network configuration, management traffic placement, and virtual bridge behavior.

## Observed Symptoms

- Temporary loss of Proxmox management connectivity.
- Virtualized workload connectivity issues during network configuration.
- Inconsistent connectivity following VLAN changes.

## Investigation

The investigation focused on the relationship between:

- UniFi switch port configuration.
- Native VLAN assignment.
- Proxmox management interface configuration.
- Physical network interface connectivity.
- Linux bridge configuration.
- VLAN handling for virtualized workloads.

## Findings

Proxmox host management traffic utilized the configured native VLAN without an explicit management interface VLAN tag.

Changing the switch-side VLAN placement required coordination with the host network configuration.

The Proxmox Linux bridge also required appropriate VLAN-aware configuration to support the intended virtual networking architecture.

## Implemented Configuration

The resulting Proxmox bridge configuration includes:

    auto nic0
    iface nic0 inet manual

    auto vmbr0
    iface vmbr0 inet static
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

Private addressing and gateway information are intentionally excluded.

## Remediation

- Reviewed the physical switch port network assignment.
- Coordinated the native VLAN with the Proxmox management network configuration.
- Enabled VLAN-aware bridge configuration.
- Restored the intended workload connectivity.
- Validated subsequent hypervisor access.

The exact sequence responsible for every initial connectivity failure was not fully retained.

## Validation Commands

Run on the Proxmox host.

    ip -br link
    ip -br address
    ip route
    bridge vlan show

Review virtual machine and container network configuration separately.

## Operational Outcome

The Proxmox host and its virtualized workloads subsequently returned to operational status within the segmented network infrastructure.

Successful host connectivity does not independently validate all inter-VLAN firewall policies.

## Risk Mitigation

Future management network changes should include:

- Local console access.
- Preservation of existing network configuration.
- Review of switch port VLAN assignments.
- One configuration change at a time.
- A documented rollback procedure.
- Management connectivity testing.
- Virtualized workload connectivity testing.

## Lessons Learned

- Native VLAN handling and tagged VLAN handling serve different purposes.
- Hypervisor management connectivity must be protected during network changes.
- Physical switch configuration and virtual bridge configuration must remain coordinated.
- Multiple simultaneous network changes complicate diagnosis.
- Local console access provides a recovery path during management connectivity failures.

## Related Documentation

- [Network Infrastructure](../networking/)
- [Virtual Networking](../virtualization/virtual-networking.md)
- [Network Security](../security/network-security.md)
