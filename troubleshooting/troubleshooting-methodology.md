
# Infrastructure Troubleshooting Methodology

## Overview

Infrastructure troubleshooting follows a structured diagnostic methodology designed to isolate failure domains, evaluate evidence, minimize unnecessary configuration changes, and establish repeatable recovery procedures.

The methodology has been developed through operational troubleshooting across virtualization, networking, storage, DNS, containerization, and remote access infrastructure.

## Engineering Principles

- Establish the scope of the failure.
- Collect evidence before making configuration changes.
- Evaluate infrastructure dependencies.
- Isolate the affected component.
- Distinguish symptoms from root causes.
- Apply targeted remediation.
- Validate service recovery.
- Document findings and preventive improvements.

## Diagnostic Workflow

Identify Incident
    |
Determine Impact and Scope
    |
Collect Diagnostic Evidence
    |
Isolate Failure Domain
    |
Evaluate Potential Causes
    |
Apply Targeted Remediation
    |
Validate Recovery
    |
Document Incident
    |
Implement Preventive Improvements

## Failure Domain Analysis

| Layer | Diagnostic Focus |
| --- | --- |
| Physical Infrastructure | Hardware availability and physical connectivity |
| Network Infrastructure | VLANs, routing, firewall policies, and connectivity |
| Virtualization | Hypervisor and workload availability |
| Operating System | Service status and resource utilization |
| Storage | Filesystem availability and mount dependencies |
| DNS | Name resolution and upstream connectivity |
| Containers | Container networking, application state, and logs |
| Application | Application-specific functionality |
| Endpoint | Client configuration, local routing, and browser behavior |

## Diagnostic Toolset

| Tool | Purpose |
| --- | --- |
| ping | Basic permitted network connectivity testing |
| ip | Linux interface and routing inspection |
| route | Endpoint route investigation |
| dig | DNS resolution testing |
| nslookup | DNS lookup validation |
| nc | TCP connectivity testing |
| ss | Network listener inspection |
| findmnt | Filesystem mount validation |
| df | Filesystem capacity inspection |
| free | Memory availability inspection |
| systemctl | Operating system service management |
| journalctl | System service log analysis |
| docker inspect | Container configuration inspection |
| docker logs | Container application diagnostics |
| Proxmox Task History | Virtualization operation analysis |
| UniFi Traffic Flows | Network communication investigation |

## Evidence-Based Diagnosis

Diagnostic evidence must distinguish between:

- Observed symptoms.
- Confirmed configuration problems.
- Suspected contributing factors.
- Verified root causes.
- Successful temporary recovery.
- Validated permanent remediation.

Restoring service functionality does not independently establish the underlying cause of an incident.

## Change Management

Configuration changes should be performed in a controlled manner.

1. Preserve the existing configuration.
2. Identify the intended change.
3. Evaluate affected dependencies.
4. Establish a rollback procedure.
5. Apply the targeted change.
6. Verify the expected result.
7. Review related infrastructure functionality.
8. Document the change.

Multiple simultaneous changes should be avoided where possible because they can complicate determining which change resolved the issue.

## Incident Classification

| Severity | Description |
| --- | --- |
| Critical | Essential infrastructure unavailable |
| High | Major service disruption |
| Medium | Limited functionality or degraded performance |
| Low | Minor issue without significant operational impact |

These classifications provide a proposed operational prioritization framework.

## Incident Documentation Template

    Incident Identifier:
    Incident Date:
    Incident Category:
    Affected Infrastructure:
    Severity:
    Status:

    Problem Statement:

    Observed Symptoms:

    Diagnostic Evidence:

    Investigation:

    Confirmed Findings:

    Suspected Factors:

    Remediation:

    Validation Results:

    Remaining Work:

    Lessons Learned:

## Incident Closure Criteria

An incident should be considered resolved when:

- Expected service functionality has been restored.
- Relevant dependencies have been validated.
- The remediation has been documented.
- Required security boundaries remain preserved.
- Follow-up testing has been completed where necessary.

Incidents with pending validation should retain an appropriate open or monitoring status.

## AI-Assisted Troubleshooting

Future read-only AI integration may assist with:

- Retrieving technical documentation.
- Summarizing diagnostic evidence.
- Reviewing authorized logs and metrics.
- Identifying relevant historical incidents.
- Generating troubleshooting recommendations.

AI systems will not be authorized to execute remediation commands or modify infrastructure.

All operational changes will remain subject to authorized administration and review.

## Continuous Improvement

Completed incidents provide opportunities to improve:

- Infrastructure architecture.
- Service dependencies.
- Configuration documentation.
- Monitoring coverage.
- Recovery automation.
- Backup procedures.
- Operational reliability.
