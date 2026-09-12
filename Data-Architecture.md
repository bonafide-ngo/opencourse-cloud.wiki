[Home](Home) / [Data Architecture](Data-Architecture)

# Data Architecture

This page describes an option for synchronising, normalising, denormalising, and integrating a bespoke academic data source with **Open Course Cloud**.

The proposed model uses a **`GET – Sync`** approach: Open Course Cloud retrieves data from the source system. The source system does not push data directly into Open Course Cloud through a `PUT` or equivalent operation.

> **Scope:** This document describes a proposed integration pattern. Final implementation details depend on the source database, network policies, data model, governance requirements, and operational capabilities that will need to be agreed by the participating stakeholders in latet stages.

## Stakeholder Matrices

### Estimated Effort

| Stakeholder | Level | Example |
| --- | --- | --- |
| Sponsor’s IT Infrastructure | _Low_ | Provide and maintain VPN, firewall, routing, and access-control configuration |
| Sponsor’s IT Management | _Low_ | Coordinate participating parties, approvals, and operational ownership |
| Sponsor’s Curriculum Office | _Low_ | Operate the application’s administration panel and review synchronisation outcomes |
| Stewardship | `High` | Implement, operate, monitor, and support the SaaS solution |

### Responsibility

| Stakeholder | Level | Example |
| --- | --- | --- |
| Sponsor’s IT Infrastructure | _Low_ | Maintain a stable and restricted VPN or firewall service |
| Sponsor’s IT Management | _Low_ | Support project governance and overall delivery |
| Sponsor’s Curriculum Office | _Low_ | Review, suspend, publish, or roll back synchronised versions, where authorised |
| Stewardship | `High` | Provide and maintain the agreed SaaS service levels, support model, and operational controls |

> **Note:** The effort and responsibility classifications are indicative. They should be confirmed during implementation planning and service-level definition.

## GET – Sync

A secure, restricted network connection is established between the Sponsor’s infrastructure and the Open Course Cloud infrastructure. The preferred implementation is a site-to-site VPN with database access limited to the required source host, port, database, and read-only objects.

Open Course Cloud is configured to support:

- Scheduled data ingestion at a configurable interval
- On-demand synchronisation initiated through the Open Course Cloud Admin Panel
- Ingestion into a staging or integration schema
- Automated validation, normalisation, and transformation
- Promotion of successfully processed data into the application schema
- Versioning of synchronised datasets to support review and rollback, where implemented
- Operational logging of synchronisation attempts, results, and failures

The source system remains the system of record. Open Course Cloud consumes a read-only representation of the required data and does not update the source database.

### Processing Flow

1. The scheduler or an authorised administrator initiates a synchronisation.
2. The integration layer connects to the source through the restricted network path.
3. Source data is read through approved read-only database views or equivalent interfaces.
4. The retrieved data is stored in the staging or integration schema.
5. Validation checks are performed, including structural, referential, and business-rule checks where applicable.
6. Valid data is normalised and transformed into the application data model.
7. The processed dataset is made available for review or publication according to the configured workflow.
8. The synchronisation result is recorded in the logs.
9. If processing fails, the previously published dataset remains available unless an authorised operator explicitly changes its status.

## Advantages

- Scheduled synchronisation with a configurable interval
- On-demand synchronisation for periods of frequent source-data changes
- Controlled review, publication, suspension, and rollback capabilities for authorised users
- Reduced runtime dependency on the transactional source system after successful ingestion
- Improved application performance because published data is stored within the SaaS or cloud environment
- Separation between source-system operations and public web access
- A read-only integration model that limits the actions available to Open Course Cloud
- Direct database connectivity over an encrypted network path, with application-level orchestration
- Use of vetted database views or equivalent restricted interfaces
- A deployment pattern well suited to SaaS operation
- Support for dataset versioning and recovery, subject to the implemented retention policy
- Reduced exposure of source-system infrastructure to public application traffic

### Data Protection Consideration

The integration should transfer only the fields required by Open Course Cloud. Where personal or sensitive data is not required for the public course catalogue, it should be excluded at source or removed during ingestion.

The statement that the integration has no privacy or GDPR implications should not be treated as unconditional. The actual obligations depend on the data fields transferred, the legal roles of the parties, retention periods, access controls, logs, backups, and applicable institutional policies.

## Limitations

- The Sponsor must provide and maintain the required secure network connectivity.
- The source database must expose an approved read-only interface, preferably through dedicated views or an equivalent controlled mechanism.
- Changes to the source schema, views, credentials, network policies, or business rules may require integration changes.
- Synchronisation latency depends on the configured schedule, source-system availability, network performance, and processing duration.
- The architecture requires operational monitoring so that failed or incomplete synchronisations are detected and addressed.

## Architecture Overview

- Data moves from the source database to the SaaS database through an encrypted site-to-site VPN.
- The SaaS database may use an ODBC connection or another supported database connector to expose controlled federated or integration definitions for the required source objects.
- The SaaS API or application scheduler initiates scheduled or on-demand synchronisation.
- The synchronisation workflow executes the required extraction and processing operations in a controlled sequence.
- Extracted data is first stored in an integration or staging schema.
- Validated and transformed data is then promoted into the application schema.
- The public application reads from the published application schema rather than querying the transactional source system.
- No external orchestration service is required for this proposed pattern, unless introduced by the final implementation design.

### Logical Data Flow

```text
+-----------------------+        Encrypted VPN        +-------------------------+
| Sponsor Source System | --------------------------> | Open Course Cloud       |
|                       |                             |                         |
| Read-only DB views    |                             | Integration / Staging  |
| or approved interface |                             | Validation & Transform  |
+-----------------------+                             | Published App Schema   |
                                                      +------------+------------+
                                                                   |
                                                                   v
                                                      +-------------------------+
                                                      | Public Web Application  |
                                                      +-------------------------+
```

## Risks and Mitigations

| Risk | Mitigation | Severity |
| --- | --- | --- |
| Source database, source views, or connector become unavailable | Decoupling the source database from the SaaS solution enable continuity of access to the data from the Web, even in the event of missing the source DB or ODBC. Keep a previously published dataset available; monitor synchronisation health; define an escalation and recovery process | Low to Medium |
| VPN becomes unavailable | Use a stable and standard Site-To-Site VPN to be implemented, aimed to reduce complex networking configurations and limiting to DB tunneling only. The Saas decoupled solution enable continuity of access to the data from the Web, even in the event of missing the VPN | Low to Medium |
| Source schema or view changes | Version and document the integration contract; test changes before deployment; notify the Stewardship team of planned changes | Medium |
| Incomplete or invalid source data | Validate data in staging before promotion; reject or quarantine failed imports; provide actionable error logs | Medium |
| Duplicate or overlapping synchronisations | Use job locking or idempotent processing to prevent concurrent runs from corrupting the published dataset | Medium |
| Credentials are compromised | Use dedicated least-privilege credentials; restrict source access by network and database object | High |
| Sensitive data is transferred unintentionally | Minimise fields at source; use approved views; apply data validation and privacy review; avoid unnecessary retention | High |
| Rollback data is unavailable when required | Define retention, backup, and versioning policies; test restoration procedures periodically | Medium |

## Operational Requirements

The implementation should consider the following:

- Synchronisation frequency and expected completion time
- Timeout, retry, and failure-handling behaviour
- Rules for partial imports and publication eligibility
- Dataset retention and rollback duration
- Ownership of source views and integration credentials
- Notification channels for failed synchronisations
- Change-management procedures for source-schema changes
- Monitoring and alerting thresholds
- Access permissions for viewing, drafting, publishing, suspending, and rolling back datasets
- Backup and restoration procedures for staging and published data

## Infrastructure Diagrams

The following diagrams show potential infrastructure arrangements between the Sponsor’s environment and the SaaS solution.

For availability considerations, see [Non-Functional Specifications – Availability](https://github.com/bonafide-ngo/opencourse-cloud/wiki/Non-Functional-Specifications#availability-hp).

### High-Availability Infrastructure

<img alt="High-availability infrastructure" src="https://github.com/user-attachments/assets/317ab3ac-75df-4855-bf5c-ba9856119e1c" />

### Hybrid Infrastructure

<img alt="Hybrid infrastructure" src="https://github.com/user-attachments/assets/c6ce6c8f-16f0-4079-956e-4702b9704fe8" />
