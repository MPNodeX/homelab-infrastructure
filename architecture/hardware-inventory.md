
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

### Storage Allocation

| Storage Device | Capacity | Purpose |
| --- | --- | --- |
| Proxmox SATA SSD | 120 GB | Hypervisor and virtual workloads |
| WD_BLACK SN7100 NVMe | 1 TB | Software and application installations |
| NAS SSD | 4 TB | Persistent data, media and infrastructure backups |

### Storage Design

Software installations and persistent data are maintained on separate storage devices to simplify data management, application maintenance, and workload recovery.

NFS provides network-based access to centralized storage for dependent infrastructure services.

RAID redundancy is not currently implemented.

### Availability Considerations

- Individual storage device failure may result in data loss.
- Network connectivity is required for NFS-dependent workloads.
- Scheduled backups provide workload recovery capabilities.
- Additional independent backup protection is planned.


