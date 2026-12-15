
# Homelab Infrastructure

A continuously evolving infrastructure engineering
project focused on virtualization, network architecture,
self-hosted services, security, automation, observability,
and operational reliability.

This repository documents the design, implementation,
administration, and continuous improvement of a
privately managed homelab environment.

The project applies infrastructure engineering
principles to a practical environment with real
operational dependencies, resource constraints,
security requirements, and recovery considerations.

## Project Objectives

- Design and maintain scalable infrastructure.
- Implement logical network segmentation.
- Manage virtualized and containerized workloads.
- Establish centralized infrastructure services.
- Implement controlled remote access.
- Improve infrastructure security and reliability.
- Develop repeatable maintenance procedures.
- Establish backup and disaster recovery capabilities.
- Implement infrastructure automation.
- Develop monitoring and observability capabilities.
- Document architectural decisions and trade-offs.
- Establish repeatable infrastructure validation.

## Infrastructure Architecture

![Infrastructure Overview](architecture/diagrams/infrastructure-overview.drawio.svg)

The environment utilizes centralized virtualization,
segmented networking, network-attached storage,
and independently managed infrastructure workloads.

Infrastructure services are separated according
to their operational responsibilities and resource
requirements.

- [Architecture Documentation](architecture/)
- [Logical Architecture](architecture/logical-architecture.md)
- [Hardware Inventory](architecture/hardware-inventory.md)
- [Service Inventory](architecture/service-inventory.md)
- [Architecture Decision Records](architecture/design-decisions/)

## Technology Stack

| Category | Technologies |
| --- | --- |
| Virtualization | Proxmox VE, KVM, LXC |
| Operating Systems | Debian, Linux |
| Containerization | Docker, Docker Compose |
| Networking | Ubiquiti UniFi, VLANs, IPv4, IPv6 |
| Network Security | Zone-Based Firewall, Network Isolation |
| DNS | Pi-hole, Unbound |
| Reverse Proxy | Nginx Proxy Manager |
| Remote Access | NetBird, WireGuard |
| Storage | UGREEN NAS, NFS, ZFS |
| Service Management | systemd |
| Application Management | Portainer |
| Service Dashboard | Homarr |
| Media Infrastructure | Jellyfin |
| Version Control | Git, GitHub |
| Documentation | Markdown, Draw.io |

## Physical Infrastructure

| Component | Hardware | Responsibility |
| --- | --- | --- |
| Virtualization Host | HP EliteDesk 800 G4 DM | Compute and virtual workloads |
| Network Gateway | UniFi Cloud Gateway Fiber | Routing and firewall |
| Managed Switch | UniFi Flex Mini 2.5G | Ethernet connectivity |
| Wireless Access Point | UniFi U7 Pro XG | Wireless infrastructure |
| Network Storage | UGREEN NASync DXP2800 | Persistent storage and backups |

### Virtualization Host

| Specification | Configuration |
| --- | --- |
| Processor | Intel Core i5-8500 |
| Physical CPU Cores | 6 |
| Memory | 16 GB DDR4 |
| Local Storage | 120 GB SATA SSD |
| Network Interface | 1 GbE |
| Hypervisor | Proxmox VE |

Local storage primarily supports the hypervisor,
virtual machine operating systems, and
infrastructure software.

Network-attached storage provides centralized
persistent data and backup storage.

## Virtual Infrastructure

The virtualization environment separates
infrastructure responsibilities into dedicated
virtual machines and Linux containers.

| Workload | Platform | vCPU | Memory | Responsibility |
| --- | --- | --- | --- | --- |
| DNS Services | LXC | 1 | 1 GB | DNS filtering and recursive resolution |
| Web Services | VM | 2 | 3 GB | Reverse proxy and service dashboard |
| Remote Access Gateway | VM | 2 | 2 GB | Encrypted remote connectivity |
| Media Server | VM | 3 | 4 GB | Containerized media services |

Virtual workloads utilize a VLAN-aware
Linux network bridge for connectivity.

Resource allocation is evaluated against
available physical hardware and operational
requirements.

## Network Infrastructure

![Network Topology](networking/diagrams/network-topology.svg)

The network utilizes UniFi-managed routing,
switching, wireless infrastructure, and
zone-based firewall policies.

### Network Segmentation

| Network | Responsibility | Status |
| --- | --- | --- |
| Core | Foundational network infrastructure | Deployed |
| Trusted | Trusted endpoints and infrastructure services | Deployed |
| IoT | Restricted connected devices | Deployed |
| Guest | Visitor connectivity | Deployed |
| Surveillance | Dedicated surveillance infrastructure | Planned |

Network segmentation establishes independent
broadcast domains and supports controlled
communication through gateway firewall policies.

### Networking Capabilities

- VLAN-based network segmentation
- Centralized routing and DHCP administration
- Zone-based firewall policies
- Stateful traffic management
- IPv4 and IPv6 configuration
- Wi-Fi 7 wireless infrastructure
- Guest wireless client isolation
- Centralized DNS distribution
- Multicast and service discovery
- Multi-gigabit storage connectivity
- VLAN-aware virtualization networking

Detailed network configuration, design
considerations, and validation procedures
are maintained in the networking section.

[Explore Network Infrastructure](networking/)

## DNS Architecture

Pi-hole and Unbound provide centralized DNS
filtering and recursive resolution.

The DNS infrastructure operates within
a dedicated Linux container, separating
name resolution responsibilities from
general application workloads.

### DNS Responsibilities

- Centralized DNS filtering
- Recursive DNS resolution
- Internal hostname resolution
- DNS query visibility
- Network-wide resolver administration

Centralized DNS introduces an infrastructure
availability dependency that will be addressed
through future monitoring and resilience work.

[Explore DNS Infrastructure](dns/)

## Application Hosting

Docker and Docker Compose provide containerized
application hosting within dedicated virtual
machine environments.

Application services are separated from
foundational network and DNS infrastructure.

### Application Infrastructure

| Component | Responsibility |
| --- | --- |
| Docker | Container runtime |
| Docker Compose | Multi-container service configuration |
| Nginx Proxy Manager | Application reverse proxy |
| Portainer | Container administration |
| Homarr | Centralized service dashboard |
| Jellyfin | Self-hosted media application |

Persistent application data is managed through
appropriate local and network storage.

Application dependencies and service recovery
requirements are documented separately.

## Remote Access Architecture

NetBird provides encrypted remote network
connectivity through a dedicated virtual
gateway.

Remote access is maintained independently
from application reverse proxy infrastructure.

### Design Objectives

- Authorized remote connectivity
- Encrypted network communication
- Centralized peer management
- Controlled access to internal resources
- Reduced reliance on direct application exposure
- Independent remote connectivity administration

Actual resource access is governed by configured
routes and access policies.

Comprehensive remote access policy validation
remains part of the operational testing roadmap.

## Storage Architecture

The infrastructure utilizes a combination
of local SSD storage and centralized
network-attached storage.

### Storage Responsibilities

| Storage Layer | Responsibility |
| --- | --- |
| Local SSD | Hypervisor and virtual operating systems |
| Local ZFS | Virtual workload storage |
| Network-Attached Storage | Persistent data and backup storage |
| NFS | Network filesystem connectivity |

Network storage supports storage-dependent
application workloads and infrastructure backups.

The environment currently utilizes a 1 GbE
virtualization host connection and multi-gigabit
NAS connectivity.

Storage throughput and performance baselines
remain pending formal measurement.

## Security Architecture

The infrastructure incorporates multiple
security controls across network, virtualization,
application, and remote access layers.

### Security Principles

- Logical network segmentation
- Controlled inter-network access
- Least-privilege access where practical
- Restricted infrastructure administration
- Independent remote access management
- Separation of sensitive operational information
- Configuration review and validation
- Controlled infrastructure changes

Security controls are evaluated according
to their actual configuration and operational
behavior.

The documentation does not represent a
completed security audit.

[Explore Infrastructure Security](security/)

## Backup and Disaster Recovery

The environment utilizes network-attached
storage as a centralized backup destination
for virtual infrastructure.

### Current Capabilities

- Proxmox virtual workload backups
- NFS-based backup storage
- Configured backup retention
- Separation of compute and backup storage
- Documented service recovery considerations

### Future Improvements

- Validate backup restoration procedures.
- Review infrastructure backup coverage.
- Establish configuration backup procedures.
- Evaluate Proxmox Backup Server.
- Evaluate independent off-device and
  off-site backup storage.
- Establish recovery objectives.
- Document repeatable disaster recovery tests.

Backup availability does not independently
establish recoverability.

Restore testing remains an essential component
of future disaster recovery validation.

## Operational Reliability

The infrastructure is maintained through
controlled configuration changes, dependency
management, troubleshooting, and operational
documentation.

Previous operational incidents have identified
opportunities to improve service startup
dependencies and automated recovery.

### Reliability Engineering

- Infrastructure dependency identification
- Network filesystem availability checks
- systemd service dependency management
- Automated service recovery mechanisms
- Configuration validation
- Incident investigation
- Root cause analysis
- Post-maintenance verification

The environment will continue to evolve
based on documented operational findings.

## Monitoring and Observability

Centralized monitoring and observability
represent a planned infrastructure enhancement.

Deployment is scheduled after the planned
virtualization host memory upgrade.

| Technology | Responsibility | Status |
| --- | --- | --- |
| Uptime Kuma | Service availability monitoring | Planned |
| Prometheus | Infrastructure metrics collection | Planned |
| Grafana | Metrics visualization and dashboards | Planned |
| Exporters | Host, workload, and service metrics | Planned |
| Alerting | Actionable infrastructure notifications | Planned |

Monitoring will support infrastructure
availability, troubleshooting, capacity planning,
and historical performance analysis.

[Explore Observability](observability/)

## Infrastructure Automation

Infrastructure automation will be introduced
incrementally to improve configuration
consistency, repeatability, and maintainability.

| Technology | Responsibility | Status |
| --- | --- | --- |
| Docker Compose | Declarative application configuration | Deployed |
| systemd | Service dependencies and recovery | Deployed |
| Terraform | Infrastructure provisioning | Planned |
| Ansible | Configuration management | Planned |
| CI/CD | Configuration validation and automation | Planned |

Automation development will begin with
isolated test workloads before introducing
changes to existing operational services.

[Explore Infrastructure Automation](automation/)

## Architecture Decision Records

Architectural decisions are documented
through Architecture Decision Records.

These records capture:

- Infrastructure context
- Design requirements
- Alternative solutions
- Selected approaches
- Technical rationale
- Trade-offs and limitations
- Operational risks
- Validation requirements
- Future considerations

Architecture Decision Records provide
traceability between infrastructure requirements
and implementation decisions.

[Explore Architecture Decision Records](architecture/design-decisions/)

## Infrastructure Validation

Infrastructure validation is designed to
establish repeatable verification of
configuration and operational behavior.

### Validation Areas

- Network connectivity
- VLAN assignments
- DHCP address distribution
- DNS resolution
- Firewall policy enforcement
- Wireless connectivity
- Network isolation
- Storage availability
- Remote access
- Application availability
- Infrastructure performance

Configuration inspection and operational
testing are treated as separate validation
activities.

[Explore Network Validation](networking/network-validation.md)

## Documentation Index

| Section | Description | Status |
| --- | --- | --- |
| [Architecture](architecture/) | Infrastructure design, inventory, and architectural decisions | Baseline Complete |
| [Networking](networking/) | Routing, switching, VLANs, firewall, wireless, and validation | Baseline Complete |
| Virtualization | Proxmox configuration and workload administration | Detailed Documentation Pending |
| Storage | Local storage, NAS, and NFS architecture | Detailed Documentation Pending |
| [DNS](dns/) | DNS filtering and recursive resolution | Detailed Documentation Pending |
| Container Infrastructure | Docker and application hosting | Detailed Documentation Pending |
| Remote Access | NetBird architecture and administration | Detailed Documentation Pending |
| [Security](security/) | Infrastructure security and access controls | In Progress |
| Backup and Recovery | Backup architecture and recovery procedures | In Progress |
| Troubleshooting | Incident investigation and operational runbooks | In Progress |
| [Observability](observability/) | Monitoring, metrics, dashboards, and alerts | Planned |
| [Automation](automation/) | Infrastructure as Code and configuration management | Planned |

## Project Roadmap

### Phase 1 - Architecture Documentation

- [x] Establish repository structure.
- [x] Document infrastructure architecture.
- [x] Create infrastructure overview diagram.
- [x] Document physical hardware inventory.
- [x] Document virtual workload inventory.
- [x] Establish Architecture Decision Records.

### Phase 2 - Network Documentation

- [x] Document UniFi infrastructure.
- [x] Document physical and logical topology.
- [x] Create detailed network topology diagram.
- [x] Document VLAN segmentation.
- [x] Document routing and firewall architecture.
- [x] Document multicast and service discovery.
- [x] Document IPv4, IPv6, and DHCP configuration.
- [x] Document wireless infrastructure.
- [x] Establish network validation methodology.
- [ ] Complete formal operational network testing.

### Phase 3 - Infrastructure Services

- [ ] Complete Proxmox platform documentation.
- [ ] Document virtual machine configurations.
- [ ] Document Linux container configurations.
- [ ] Complete DNS infrastructure documentation.
- [ ] Document Docker application architecture.
- [ ] Document reverse proxy configuration.
- [ ] Document remote access architecture.
- [ ] Document centralized storage configuration.

### Phase 4 - Operational Reliability

- [ ] Document infrastructure backup procedures.
- [ ] Establish disaster recovery runbooks.
- [ ] Validate backup restoration.
- [ ] Document historical infrastructure incidents.
- [ ] Resolve cross-VLAN service discovery issues.
- [ ] Establish infrastructure performance baselines.
- [ ] Review infrastructure security controls.

### Phase 5 - Monitoring and Automation

- [ ] Upgrade virtualization host memory.
- [ ] Deploy service availability monitoring.
- [ ] Implement infrastructure metrics collection.
- [ ] Develop Grafana dashboards.
- [ ] Configure actionable infrastructure alerts.
- [ ] Develop Terraform provisioning workflows.
- [ ] Develop Ansible configuration workflows.
- [ ] Implement automated configuration validation.

### Phase 6 - Infrastructure Expansion

- [ ] Deploy dedicated PostgreSQL infrastructure.
- [ ] Establish database administration and
      recovery procedures.
- [ ] Evaluate dedicated infrastructure segmentation.
- [ ] Develop an isolated networking lab.
- [ ] Develop an isolated security testing lab.
- [ ] Implement dedicated surveillance networking.
- [ ] Evaluate local AI infrastructure.
- [ ] Explore database-backed knowledge retrieval.

## Engineering Focus Areas

This project demonstrates practical experience
and continued development across:

- Infrastructure engineering
- Infrastructure architecture
- Network engineering
- Linux systems administration
- Virtualization
- Container orchestration and management
- Infrastructure security
- Database infrastructure
- Storage administration
- Disaster recovery
- Operational troubleshooting
- Infrastructure automation
- Monitoring and observability
- Technical documentation

## Project Philosophy

Infrastructure should be understandable,
maintainable, recoverable, and appropriately
secured.

Technology selection is driven by operational
requirements, resource availability, reliability,
security considerations, and long-term
maintainability.

Infrastructure improvements are evaluated
incrementally rather than introducing
unnecessary complexity into working services.

Documentation is maintained as an integral
component of the infrastructure lifecycle.

## Security and Privacy Notice

This repository contains sanitized infrastructure
documentation intended for professional,
educational, and technical reference purposes.

The following information is excluded:

- Authentication credentials
- API tokens and private keys
- VPN enrollment information
- Public IP addresses
- Actual internal network addressing
- Sensitive device identifiers
- Wireless network credentials
- Private configuration backups
- Sensitive firewall matching conditions

Illustrative configurations and example addresses
do not represent live infrastructure configuration.

Operational security is prioritized over
documentation completeness.

## Project Status

Active development and continuous improvement.

Architecture and networking baseline documentation
completed on December 15, 2026.

Additional infrastructure documentation,
operational validation, automation, and
observability capabilities remain in development.

---

Maintained by MPNodeX
