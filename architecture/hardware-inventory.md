
## Storage Infrastructure

### Network-Attached Storage

The UGREEN NASync DXP2800 provides centralized persistent storage for virtualized infrastructure, application workloads, and infrastructure backups.

| Component | Specification |
| --- | --- |
| Manufacturer | UGREEN |
| Model | NASync DXP2800 |
| Processor | Intel N100 |
| CPU Cores | 4 |
| CPU Threads | 4 |
| Maximum CPU Frequency | 3.4 GHz |
| Memory | 8 GB DDR5 |
| Drive Bays | 2 |
| M.2 Expansion Slots | 2 |
| Network Interface | 2.5 GbE |
| Primary SSD Capacity | 4 TB |
| Additional NVMe Capacity | 1 TB |
| Storage Protocol | NFS |

### NVMe Storage Hardware

| Component | Specification |
| --- | --- |
| Manufacturer | Western Digital |
| Model | WD_BLACK SN7100 |
| Capacity | 1 TB |
| Form Factor | M.2 2280 |
| Interface | PCIe 4.0 x4 |
| NAND Technology | TLC 3D NAND |

The SSD supports PCIe 4.0 x4. Actual operating speed depends on the NAS interface capabilities.

### Storage Responsibilities

- Centralized persistent storage
- Media library storage
- Proxmox virtual machine and container backups
- NFS-based Linux storage integration
- Separation of compute and persistent data

### Storage Design Considerations

- Centralized storage management
- Separation of compute and storage resources
- Multi-gigabit network connectivity
- Solid-state storage
- Storage expansion capabilities
- Network-dependent service availability

### Storage Pool Configuration

Storage pool configuration, filesystem, redundancy, usable capacity, and NVMe allocation are pending verification.

### Availability Considerations

The NAS represents a shared storage dependency for infrastructure workloads.

Network interruptions or storage unavailability can affect dependent services.

Service dependency management and automated recovery mechanisms are implemented for affected media workloads.

### Planned Improvements

- Validate storage redundancy
- Expand backup coverage
- Implement additional off-device backups
- Establish storage performance monitoring
- Perform documented backup restoration tests
