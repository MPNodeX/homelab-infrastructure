
# Virtualization Resource Management

## Overview

The homelab utilizes centralized virtualization
to consolidate multiple infrastructure workloads
onto a single physical compute host.

Resource allocation is managed according to
workload responsibilities, available hardware,
operational requirements, and future expansion.

This document establishes the current resource
baseline and capacity planning methodology.

## Design Objectives

- Efficient physical resource utilization
- Appropriate workload resource allocation
- Controlled CPU overcommitment
- Memory capacity management
- Storage utilization monitoring
- Infrastructure performance analysis
- Data-driven infrastructure expansion
- Prevention of resource exhaustion

## Physical Host Capacity

| Resource | Configuration |
| --- | --- |
| Processor | Intel Core i5-8500 |
| Physical CPU Cores | 6 |
| Logical CPU Threads | 6 |
| Installed Memory | 16 GiB |
| Memory Type | DDR4 |
| Physical Storage | 120 GB SATA SSD |
| Physical Network Interface | 1 GbE |
| Hypervisor | Proxmox VE |

## Virtual Workload Resource Allocation

| Workload | Type | CPU | Memory | Disk |
| --- | --- | --- | --- | --- |
| DNS Services | LXC | 1 core | 1 GiB | 8 GiB |
| NetBird Gateway | VM | 2 vCPU | 2 GiB | 12 GiB |
| Web Services | VM | 2 vCPU | 3 GiB | 20 GiB |
| Media Server | VM | 3 vCPU | 4 GiB | 30 GiB |
| Total | | 8 | 10 GiB | 70 GiB |

Configured resource allocations do not necessarily
represent simultaneous physical resource consumption.

## CPU Resource Management

### Configured CPU Allocation

| Resource | Quantity |
| --- | --- |
| Physical CPU Cores | 6 |
| Configured VM vCPUs | 7 |
| Configured LXC CPU Cores | 1 |
| Combined Guest CPU Allocation | 8 |
| Configured Allocation Ratio | 1.33:1 |

The combined configured guest CPU allocation
exceeds the physical core count.

CPU scheduling allows multiple virtual workloads
to share available physical processor resources.

This approach provides greater resource flexibility
when workloads do not simultaneously require their
maximum configured CPU capacity.

The LXC CPU allocation represents a container
resource configuration rather than an independent
physical CPU reservation.

### CPU Performance Considerations

- Concurrent workload demand
- Media processing and transcoding
- Container application activity
- Backup operations
- DNS query processing
- Hypervisor management processes
- Future database workloads

The current allocation ratio does not establish
that CPU contention is occurring.

Historical utilization measurements are required
to evaluate resource scheduling effectiveness.

## Memory Resource Management

### Configured Memory Allocation

| Workload | Allocated Memory | Percentage of Installed Memory |
| --- | --- | --- |
| DNS Services | 1 GiB | 6.25% |
| NetBird Gateway | 2 GiB | 12.5% |
| Web Services | 3 GiB | 18.75% |
| Media Server | 4 GiB | 25% |
| Combined Workloads | 10 GiB | 62.5% |
| Remaining Nominal Capacity | 6 GiB | 37.5% |

Remaining nominal capacity must accommodate
the hypervisor, host operating system, ZFS
caching, and virtualization overhead.

Configured workload memory is not equivalent
to measured workload memory consumption.

### Observed Memory Baseline

| Metric | Measurement |
| --- | --- |
| Installed Physical Memory | 16 GiB |
| Operating System Reported Memory | Approximately 15 GiB |
| Reported Used Memory | 9.8 GiB |
| Reported Free Memory | 2.2 GiB |
| Available Memory | 5.6 GiB |
| Buffer and Cache | 3.8 GiB |
| Host Swap | None |

Measurements were collected during the
December 2026 hardware inventory.

Linux memory accounting distinguishes free
memory, reclaimable memory, available memory,
and application memory consumption.

A single memory snapshot does not establish
sustained resource pressure.

### Memory Constraints

The current host memory capacity limits
additional workload deployment.

Expansion considerations include:

- Dedicated PostgreSQL infrastructure
- Prometheus metrics collection
- Grafana visualization
- Uptime Kuma monitoring
- Additional infrastructure automation services

Future deployments will be introduced
incrementally following a physical memory
upgrade and capacity review.

## Planned Memory Expansion

The physical host contains two memory slots.

| Component | Current Configuration |
| --- | --- |
| Installed Modules | One 16 GiB module |
| Available Slots | One |
| Memory Technology | DDR4 |
| Configured Speed | 2667 MT/s |

A potential expansion approach is to install
an additional compatible 16 GiB memory module.

| Resource | Current | Proposed |
| --- | --- | --- |
| Installed Memory | 16 GiB | 32 GiB |
| Existing Guest Allocation | 10 GiB | 10 GiB |
| Remaining Nominal Capacity | 6 GiB | 22 GiB |
| Guest Allocation Percentage | 62.5% | 31.25% |

The proposed configuration is illustrative
and remains subject to hardware compatibility
and successful upgrade validation.

Actual available memory will be lower than
nominal remaining capacity due to host
processes and virtualization overhead.

## Storage Resource Management

### Local ZFS Pool Baseline

| Metric | Measurement |
| --- | --- |
| Pool Name | rpool |
| Pool Capacity | 109 GiB |
| Allocated Capacity | 33.4 GiB |
| Unallocated Capacity | 75.6 GiB |
| Allocation Percentage | Approximately 30.6% |
| Pool Health | ONLINE |

### Virtual Workload Storage

The combined virtual workload disk
allocation is 70 GiB.

Configured virtual disk capacity and
actual physical storage consumption
represent different storage measurements.

Storage requirements should account for:

- Operating system growth
- Application installation data
- Application logs
- Container images
- Filesystem snapshots
- Database storage
- Monitoring metric retention
- Temporary application data

Persistent media storage and infrastructure
backups are maintained on network-attached
storage to reduce local SSD consumption.

## Network Resource Management

The virtualization host utilizes a single
1 GbE physical Ethernet connection.

All hosted workloads share this connection
for communication outside the host.

Potential network resource consumers include:

- Virtual machine traffic
- NFS storage transfers
- Infrastructure backups
- Media streaming
- Remote access connectivity
- Container application traffic
- Infrastructure administration

Negotiated interface speed does not
independently establish actual network
throughput or congestion.

## Resource Dependency Management

| Resource | Dependent Infrastructure |
| --- | --- |
| CPU | All virtual workloads |
| Memory | Virtual machines, containers, host processes, and ZFS |
| Local Storage | Hypervisor and virtual workload operating systems |
| Network | External connectivity and infrastructure services |
| NAS Storage | Media applications and infrastructure backups |
| DNS | Infrastructure and application name resolution |

Infrastructure resource management requires
consideration of combined workload dependencies.

A resource constraint within one component
may affect multiple hosted services.

## Capacity Planning Methodology

Infrastructure expansion should follow
a repeatable evaluation process.

1. Identify the proposed workload.
2. Establish its resource requirements.
3. Review current infrastructure utilization.
4. Evaluate CPU, memory, storage, and network capacity.
5. Identify potential infrastructure bottlenecks.
6. Determine required capacity improvements.
7. Deploy the workload incrementally.
8. Measure actual resource consumption.
9. Validate existing workload performance.
10. Adjust resource allocations where justified.

Configured resource allocation alone should
not determine infrastructure expansion decisions.

## Resource Monitoring Strategy

The planned observability infrastructure
will collect historical resource measurements.

### Proposed Metrics

| Resource | Metrics |
| --- | --- |
| CPU | Utilization, load, and guest CPU demand |
| Memory | Available memory, utilization, and pressure |
| Storage | Capacity, growth, latency, and operation rates |
| ZFS | Pool capacity, health, and cache behavior |
| Network | Throughput, interface errors, and packet loss |
| Virtual Machines | Guest availability and resource consumption |
| Containers | Resource consumption and service availability |

### Planned Monitoring Technologies

- Uptime Kuma
- Prometheus
- Grafana
- Appropriate infrastructure metrics exporters

Centralized monitoring has not yet been
deployed.

Historical baselines will be established
following implementation.

## Resource Management Utilities

The following utilities support
read-only resource inspection.

| Command | Responsibility |
| --- | --- |
| lscpu | Physical processor information |
| free -h | Host memory information |
| uptime | System uptime and load averages |
| top | Process resource consumption |
| qm list | Virtual machine inventory |
| pct list | Linux container inventory |
| pvesm status | Configured storage utilization |
| zpool list | ZFS pool allocation |
| df -hT | Filesystem utilization |
| ip -s link | Network interface statistics |

Diagnostic measurements should be collected
under representative operating conditions.

## Current Limitations

- Single physical compute host
- Limited installed memory
- Shared physical CPU resources
- Single physical Ethernet connection
- Single local physical SSD
- No configured host swap
- Historical utilization trends unavailable
- Centralized observability pending deployment

## Validation

Resource capacity and configured workload
allocations were reviewed during the
December 2026 infrastructure inventory.

The review included:

- Physical hardware specifications
- Virtual machine CPU and memory settings
- Linux container resource settings
- Configured virtual storage capacity
- Host memory measurements
- ZFS pool capacity and health
- Physical network interface configuration

Resource configuration and point-in-time
measurements have been documented.

Long-term performance analysis, resource
contention testing, and expansion validation
remain future activities.

## Future Improvements

- Complete the planned physical memory upgrade.
- Establish historical resource utilization baselines.
- Implement infrastructure monitoring.
- Evaluate virtual machine resource efficiency.
- Monitor ZFS capacity and cache behavior.
- Establish storage performance measurements.
- Measure host network utilization.
- Evaluate future compute expansion.
- Document capacity improvements before and after upgrades.
- Integrate resource planning with infrastructure automation.

## References

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox Infrastructure](proxmox.md)
- [Virtual Machine Design](virtual-machine-design.md)
- [Linux Container Infrastructure](lxc-infrastructure.md)
- [Host Storage Architecture](host-storage.md)
- [Hardware Inventory](../architecture/hardware-inventory.md)
- [Monitoring and Observability](../observability/)

## Security Notice

This document contains sanitized resource
configuration and infrastructure capacity
information.

Sensitive device identifiers, actual network
addresses, and private diagnostic output
are excluded.
