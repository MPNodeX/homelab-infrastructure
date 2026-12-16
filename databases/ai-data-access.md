
# Read-Only AI Database Integration

## Overview

The homelab will implement a local artificial intelligence environment capable of retrieving and analyzing authorized information stored within PostgreSQL.

The AI environment is intended to function as a knowledge retrieval and analytical assistant rather than an autonomous database or infrastructure administrator.

## Proposed Technology Stack

| Component | Technology | Status |
| --- | --- | --- |
| AI Host | Mac | Available |
| Local Model Runtime | Ollama | Planned Integration |
| Language Model | Qwen | Proposed |
| Integration Protocol | MCP | Planned |
| Database Platform | PostgreSQL | Planned |
| Vector Search | pgvector | Planned |
| AI Database Permissions | Read-Only | Required |

## Project Objectives

- Retrieve information from a locally managed database.
- Analyze structured infrastructure information.
- Search technical documentation.
- Assist with infrastructure troubleshooting.
- Summarize authorized monitoring and operational data.
- Maintain separation between analytical and administrative capabilities.

## Proposed Architecture

User
    |
Local AI Interface
    |
Ollama and Qwen
    |
Restricted MCP Integration
    |
Read-Only Database Identity
    |
PostgreSQL
    |
Authorized Information Sources

## Model Context Protocol

MCP will be evaluated as the integration layer between the local AI environment and approved information retrieval services.

The MCP implementation will expose only authorized tools required for information retrieval.

Privileged database administration, infrastructure modification, and deployment tools will not be exposed to the AI.

## Permitted Use Cases

- Retrieve infrastructure documentation.
- Search historical troubleshooting records.
- Analyze approved database metrics.
- Retrieve application configuration references.
- Summarize infrastructure inventory.
- Identify relevant technical information.
- Generate recommendations for human review.

## Prohibited Capabilities

- Insert, update, or delete database records.
- Modify database schemas or permissions.
- Execute infrastructure commands.
- Restart infrastructure services.
- Modify source control repositories.
- Execute deployment pipelines.
- Automatically remediate identified issues.
- Access privileged administrative credentials.

## Database Access Enforcement

The AI integration will utilize a dedicated database identity with restricted permissions.

Access will be limited to approved information sources and read-only operations.

Additional restrictions will address database function execution, query scope, resource consumption, and unauthorized access to sensitive information.

Read-only enforcement will be implemented at the database and integration layers rather than relying exclusively on model instructions.

## Separation of Responsibilities

| Component | Responsibility |
| --- | --- |
| AI Model | Information analysis and response generation |
| MCP Integration | Controlled information retrieval |
| Database Reader | Authorized read-only access |
| Knowledge Ingestion Service | Separately authorized data storage |
| Database Administrator | Database configuration and permission management |
| Infrastructure Administrator | Approved infrastructure changes |

## Security Validation

The AI integration will require testing to confirm:

- Authorized information can be retrieved.
- Unauthorized information cannot be retrieved.
- Database modification operations are rejected.
- Privileged administrative functions are unavailable.
- Infrastructure execution tools are unavailable.
- Access credentials remain appropriately restricted.

Retrieved documents and database content will be treated as untrusted information rather than executable instructions.

## Current Status

The local AI database integration is a planned project.

PostgreSQL connectivity, MCP tooling, and read-only access controls must be implemented and validated before operational use.
