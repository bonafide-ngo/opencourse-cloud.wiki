[Home](Home) / [Data Architecture](Data-Architecture)

# Data Architecture

This page describes an option for synchronising, normalising, denormalising, and integrating a bespoke academic data source with **Open Course Cloud**.

The proposed model uses a **`GET – Sync`** approach: Open Course Cloud retrieves data from the source system. The source system does not push data directly into Open Course Cloud through a `PUT` or equivalent operation.

> **Scope:** This document describes a proposed integration pattern. Final implementation details depend on the source database, network policies, data model, governance requirements, and operational capabilities that will need to be agreed by the participating stakeholders in latest stages.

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

## Logical Data Model and Data Flow

### What this is

A **logical** model: entities, their attributes and the relationships between them. It describes what the data means, not how it is stored.

It is the high-level overview described in the Phase 1 scope. It is expected to be refined during build as source data is examined in detail, and that refinement is normal rather than a deviation.

### What this is not

| Not covered | Where it belongs |
|---|---|
| Physical design — tables, data types, keys, indexing, partitioning | Technical design |
| Denormalised read structures and caching strategy | Technical design, informed by performance testing |
| Source-to-target field mapping | Phase 2, once source views are built against the live schema |
| Validation thresholds and error handling rules | Phase 2, to be agreed with the Curriculum Office |

### Scope assumption

This model assumes **prospective students are not a user group**, per the position agreed after Sprint 1. Accordingly it contains no entities for entry requirements, points, fees, application routes, careers or accreditation.

If that position changes, the model changes with it — those would attach to Programme and would be a material addition. This assumption should be confirmed before the model is relied on.

---

### Entity model

```mermaid
erDiagram
    ACADEMIC_YEAR ||--o{ PROGRAMME_INSTANCE : "scopes"
    ACADEMIC_YEAR ||--o{ SYNC_BATCH : "targets"

    PROGRAMME ||--o{ PROGRAMME_INSTANCE : "published as"
    PROGRAMME_INSTANCE ||--|{ PROGRAMME_YEAR : "breaks down into"

    PROGRAMME_YEAR ||--o{ PATHWAY : "offers"

    PATHWAY ||--o{ TIMETABLE_GROUP : "organises choice through"
    TIMETABLE_GROUP ||--o{ SUBJECT_GROUP : "contains"
    SUBJECT_GROUP ||--|{ SUBJECT_CURRICULUM : "labels"
    SUBJECT_CURRICULUM ||--o{ SUBJECT : "comprises"

    SUBJECT ||--|{ MODULE_CURRICULUM : "comprises"
    MODULE ||--o{ MODULE_CURRICULUM : "listed via"
    DEPARTMENT ||--o{ MODULE : "owns"

    SYNC_BATCH ||--|| PUBLICATION_STATE : "has"
```

### Entities

#### Curriculum structure

**ACADEMIC_YEAR**
The scoping dimension for all published content. Everything a user sees is a view of one academic year.

| Attribute | Note |
|---|---|
| Year identifier | e.g. 2026/2027 |
| Is current active year | The year shown by default when none is specified |
| Is publicly viewable | Past years remain viewable; the user selects a year as an input |
| Is open for draft | Whether staff may preview it ahead of publication |

Past academic years stay publicly available rather than being withdrawn. A user reaches them by supplying a year; with no year supplied, the current active year is shown.

**PROGRAMME**
The enduring identity of a programme of study, independent of any one year.

| Attribute |
|---|
| Qualification code |
| Programme name |
| CAO / MU Apply code (optional; may be shared across programmes) |
| Award type and NFQ level |
| Undergraduate / Postgraduate |

**PROGRAMME_INSTANCE**
A programme as published for a specific academic year. Structure and content can differ year to year, so the year-specific view is a distinct entity from the programme itself.

**PROGRAMME_YEAR**
A year of study within a programme instance — Year 1, Year 2 and so on.

Programme duration is held as an attribute of PROGRAMME_INSTANCE rather than derived from the count of years, since part-time and variable-duration programmes will not satisfy the assumption that one programme year equals one calendar year.

**PATHWAY**
A route through a programme year, where the programme offers alternatives (for example a single major or a joint route). A programme year has at least one pathway; where no choice exists it has exactly one.

**TIMETABLE_GROUP**
A teaching slot: a set of subjects scheduled concurrently. Because everything within a timetable group is taught at the same time, **a student may select at most one subject from it.**

A timetable group contains **many subject groups**. 

**The constraint therefore spans disciplines.** A student choosing within one timetable group is choosing Geography *or* History *or* another discipline in that slot — not one subject from each.

| Attribute |
|---|
| Group name or identifier |
| Selection rule — at most one subject across the whole group |

> **This is the highest-risk rendering requirement in the structure.** A student sees several discipline headings inside one timetable group. Unless the choose-one boundary is drawn around the timetable group and made visible, the natural reading is that each discipline is separately available — which is wrong, and wrong in a way that affects module registration. Any design for the programme page has to solve this before anything else on it.

**SUBJECT_GROUP**
A soft, presentational grouping that gathers subject codes under a readable discipline name. *Geography*, for example, contains GY2MJ, GY1V30 and others; each of those subjects in turn contains its own modules.

**It carries no selection semantics.** The choice constraint sits at timetable group, not here. A subject group exists so that a student sees a discipline name rather than a flat list of opaque codes, and it should be rendered as a label rather than as a decision point.

| Attribute |
|---|
| Group name — a discipline label, e.g. Geography |
| Display order |

**SUBJECT**
A named grouping of modules, identified by a subject code such as GY2MJ. A subject holds many modules.

Compulsory status is **not** held here — they belong to the listing of the subject against a pathway, because both can differ between pathways. See SUBJECT_CURRICULUM.

| Attribute |
|---|
| Subject code |
| Subject name |
| Notes |

#### Modules

**MODULE**
A taught unit, and everything true of it in its own right. The substance of a module lives here, not on its placement.

| Attribute |
|---|
| Module code |
| Module name |
| Owning department |
| Credits |
| Semester — 1, 2 or year-long |
| Graded or ungraded |
| Pass standard |
| Whether the result can be capped |
| Whether resit registration is permitted |

Its narrative content, coordinators, delivery hours, assessment components and dependencies all attach here as separate entities, described below.

**MODULE_CURRICULUM**
The relationship between a module and a specific subject, for a given academic year. It holds **only** what is true of the module *in that subject* — nothing about the module itself.

| Attribute |
|---|
| Academic year |
| Compulsory — in this subject |
| Required — in this subject|

The same module listed by two subjects produces two MODULE_CURRICULUM rows with potentially different flags, and one MODULE record shared between them. Its content, credits and assessment are stored once.

The model has two placement associations, one at each level of the structure, and they work the same way:

| Association | Places | Within | Carries |
|---|---|---|---|
| SUBJECT_CURRICULUM | a subject | a pathway | compulsory, credits |
| MODULE_CURRICULUM | a module | a subject, for a year | compulsory, required, international |

**MODULE_CONTENT**
Typed narrative sections attached to a module: overview, learning outcomes, teaching and learning methods, assessment narrative, autumn supplemental and resits, additional reading.

The **section types are known and fixed**; the **content within each is free-form text in the source system**. Sections are carried through as text without parsing, structure extraction or content validation, and the model must tolerate a section being empty, inconsistently formatted, or carrying markup from the source.

Modelled as typed rows rather than fixed columns so that a new section type can be added without a structural change.

| Attribute |
|---|
| Section type |
| Free-form text content |
| Display order |

**DELIVERY_HOURS**
Structured teaching effort by method, with a total.

| Attribute |
|---|
| Delivery method — lectures, labs and practicals, tutorials, planned learning activities, independent student activities |
| Hours |

**ASSESSMENT_COMPONENT**
Structured assessment breakdown.

| Attribute |
|---|
| Assessment type — continuous assessment, university scheduled written examination, other |
| Option — for example on-campus |
| Weighting percentage |
| Duration |

Attributes held on MODULE alongside these: graded or ungraded, pass standard, whether the result can be capped, penalties note, and whether resit registration is permitted.

**Structured and unstructured content coexist on a module**

A module carries both, and the boundary does not fall neatly between sections — it runs *through* them. Several sections pair a free-form narrative with a structured table, so a section cannot be treated as wholly one or the other.

| Section | Structured | Unstructured |
|---|---|---|
| Header | Credits, semester, department, coordinators (all on MODULE); international flag (on MODULE_CURRICULUM) | — |
| Overview | — | Narrative |
| Learning outcomes | — | Narrative |
| Teaching and learning | Hours by delivery method, with total | Narrative note on how the module is taught |
| Assessment | Components with weighting and duration and their total; graded or ungraded; pass standard; capped flag | Description of the continuous assessment; penalties note |
| Resits | Whether registration is permitted; examination duration and mode | Description of the resit arrangements |
| Additional reading | — | Narrative |
| Timetable | Derived at runtime from Open Timetable Cloud | — |


**MODULE_DEPENDENCY**
A typed relationship from one module to another — pre-requisite or co-requisite. Self-referencing on module.

#### People and organisation

**DEPARTMENT**
Owns modules, and nothing else.

There is **no relationship between department and programme** in this model, stored or derived. Programmes are shared across departments; departments own modules; and a department's modules appear in many programmes. Grouping programmes by department is therefore not meaningful and is not supported.

Department is presented at module level only.


**STAFF**
Named individuals appearing as module coordinators.

**MODULE_COORDINATOR**
The association between staff and a module. Multi-valued — a module can have several coordinators, each with their own department.

> This is personal data. It should appear explicitly in the processing inventory rather than being covered by a general statement that no personal data is collected.

#### Publication and versioning

**SYNC_BATCH**
One execution of the ingestion process.

| Attribute |
|---|
| Batch identifier |
| Target academic year |
| Trigger — scheduled or on-demand |
| Started and completed timestamps |
| Outcome — success, validation failure, error |
| Record counts by entity |

**PUBLICATION_STATE**
The lifecycle position of a batch's output: staged, draft, published or superseded.

Exactly one batch per academic year is published at any time, but **many academic years are published simultaneously.** Publishing 2026/2027 does not withdraw 2025/2026 — past years remain publicly viewable and are reached by supplying a year.

*Superseded* therefore means an earlier sync of the **same** academic year, retained as a rollback target. It does not mean a previous academic year.


### Relationships worth stating explicitly

| Relationship | Cardinality | Note |
|---|---|---|
| Programme to CAO / MU Apply code | Many to one, optional | Several programmes may share a code; some have none |
| Module to subject | Many to many, via MODULE_CURRICULUM | The same module appears in many subjects, on different terms in each |
| Module to academic year | One to many, via MODULE_CURRICULUM | The year qualifies the module's placement in a subject, not the module itself |
| Module to module | Many to many, typed | Pre-requisites and co-requisites |
| Staff to module | Many to many | Multiple coordinators per module, held once regardless of placement |

---

### Data flow

#### Ingestion

```mermaid
flowchart TD
    A[Scheduled trigger or Sync Now] --> B[GET]
    B --> C[Federated read of source views<br/>over Site-to-Site VPN]
    C --> D[Land raw rows into integration schema<br/>stamped with batch identifier]
    D --> E[VALIDATE]
    E -->|Pass| F[BUILD]
    E -->|Fail| G[Halt ingestion<br/>log failure<br/>leave published version untouched]
    F --> H[Normalise and promote<br/>into application schema<br/>as a new version]
    H --> I[State: staged]
    I --> J{Auto-Publish on?}
    J -->|Yes, scheduled sync only| K[Publish]
    J -->|No| L[Await manual action]
    L --> M[View / Draft / Publish / Rollback]
    K --> N[Prior version of same year<br/>marked superseded]
    M --> N
```

#### The three steps

**GET.** A scheduled job or an on-demand Sync Now, with an academic year selector, triggers the pull. The application reads the source views through federated table definitions over the encrypted Site-to-Site VPN. Access is read-only. Every row lands in the integration schema stamped with the batch identifier, and an archived copy is retained so a batch can be reprocessed without going back to source.

**VALIDATE.** A gate between staging and promotion. Its purpose is that a bad source extract can never reach the published site. On failure the batch halts, the outcome is logged, and the currently published version is left entirely untouched.

The rules themselves need agreeing with the Curriculum Office — specifically whether an incomplete record is omitted, published partially, or blocks the whole batch, and at what threshold. That is a Phase 2 conversation, but the gate's existence is settled.

**BUILD.** A second stored procedure transforms the staged rows into the application schema as a new, complete version of the academic year. Nothing is published by this step; the version arrives in a staged state.

#### Publication lifecycle

| State | Visible to | Reached by |
|---|---|---|
| Staged | Nobody | Successful BUILD |
| Draft | Authenticated staff via SSO, per their permissions | Draft action, or Draft mode toggle for a future year |
| Published | General public | Publish action, or Auto-Publish after a scheduled sync |
| Superseded | Restorable only | Replaced by a newer published version **of the same academic year**. Previous academic years are not superseded; they remain published. |

Rollback restores a superseded version of that academic year to published. Because each batch produces a complete version rather than a set of changes, rollback is a state change rather than a reconstruction.

Auto-Publish applies only to scheduled syncs. A manual Sync Now always requires a manual Publish, so an operator who syncs during a busy period cannot publish by accident.

#### Source views

Three read-only views, written by Bona Fide NGO and deployed by MU into the academic database:

| View | Supplies |
|---|---|
| Curriculum framework | Programmes, programme years, pathways, timetable groups, subject groups |
| Subjects | Subjects, their credits and compulsory status, and their module membership |
| Modules | Modules, content sections, delivery hours, assessment components, coordinators, dependencies |

Placing the business logic in views on the source side keeps the integration layer thin and leaves the interpretation of the curriculum where the domain knowledge sits.

**Open point:** the views originate with Bona Fide NGO but will sit inside MU's database under MU's change control. Maintenance responsibility when the academic database schema changes, and accountability if a view breaks after an upgrade, need to be agreed.

#### Runtime integrations

Neither of these forms part of the sync.

**Open Timetable Cloud.** The module page queries the timetable service by API at page render to establish whether a timetable exists for that module and year. Where one does, a link and venue location are generated. Where none exists, the section renders in its empty state. No timetable data is stored.

**Azure SSO.** Authenticates Curriculum Office and departmental staff and supplies the group membership that determines draft visibility and management permissions.

----

### Note on refinement

This model is drawn from the published Functional Specification and Data Architecture, from the behaviour of the existing Course Finder, and from the agreed sync design. It has not yet been validated against the academic database.

Validation against source will almost certainly change some cardinalities and add attributes — particularly around pathways and timetable groups, where the academic database's own structure will be the deciding factor. That is expected. The purpose of a high-level logical model at this stage is to establish that the requirements are coherent and to give the build something to be measured against, not to be final.


## Risks and Mitigations

| Risk | Mitigation | Severity |
| --- | --- | --- |
| Source database, source views, or connector become unavailable | Decoupling the source database from the SaaS solution enable continuity of access to the data from the Web, even in the event of missing the source DB or ODBC. Keep a previously published dataset available; monitor synchronisation health; define an escalation and recovery process | Low to Medium |
| VPN becomes unavailable | Use a stable and standard Site-To-Site VPN to be implemented, aimed to reduce complex networking configurations and limiting to DB tunnelling only. The Saas decoupled solution enable continuity of access to the data from the Web, even in the event of missing the VPN | Low to Medium |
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

> **Note:** References to AWS and Maynooth University in this diagram are illustrative examples only. The same architecture and security model can be implemented using other cloud providers and remote database or hosting environments, with equivalent services and controls.

For availability considerations, see [Non-Functional Specifications – Availability](https://github.com/bonafide-ngo/opencourse-cloud/wiki/Non-Functional-Specifications#availability-hp).

### High-Availability SaaS Cloud Architecture

<img alt="High-availability infrastructure" src="https://github.com/user-attachments/assets/317ab3ac-75df-4855-bf5c-ba9856119e1c" />

#### Overview

This diagram illustrates a high-availability architecture for a vendor-hosted SaaS application running in AWS and connecting to a remote database environment.

Users access the SaaS application through the web. Incoming traffic is assigned to a reserved public IP address and passes through multiple security layers before reaching the application instance hosted in AWS.

The application runs inside an AWS high-availability environment and includes:

- The application server
- An ODBC connection to the remote database
- Local database and application caching
- Backup storage
- Snapshot-based recovery

#### Request flow

1. **Web users** connect to the SaaS application over the internet.
2. Traffic reaches the AWS **reserved public IP address**.
3. **AWS Shield** provides network-level protection against common denial-of-service attacks.
4. Traffic passes through the **AWS firewall**, including DDoS protection and configured LFD security controls.
5. An **IPsec VPN tunnel** provides encrypted connectivity between AWS and the remote database environment.
6. The AWS application instance communicates with the remote database through the VPN tunnel using ODBC and database links.
7. The application uses local caching to improve performance and reduce repeated database requests.

#### Remote database environment

The remote database is hosted in the MU Campus environment rather than in AWS. Database traffic is protected by multiple security layers:

- Database firewall
- Internal firewall
- FortiGate perimeter firewall
- Database links between database systems

The FortiGate device establishes or protects the connection to the AWS environment through the IPsec VPN tunnel.

#### High availability and recovery

The AWS environment is designated as a **High Availability Instance**. The application instance is supported by:

- Database and application caching
- Scheduled backups
- Storage snapshots
- Network and DDoS protection
- Encrypted private connectivity to the remote database

Backups and snapshots provide recovery options in the event of application, storage, or infrastructure failure.

#### Security model

Security is implemented in layers:

- AWS Shield for DDoS protection
- AWS firewall controls
- Additional firewall and LFD protections
- IPsec encryption for traffic between AWS and the remote database
- FortiGate and internal firewalls on the database side
- Restricted database connectivity through ODBC and database links

#### Summary

The architecture separates the public web-facing SaaS application from the remote database environment. AWS provides the externally accessible application hosting, traffic protection, high-availability compute, backups, and snapshots, while the MU Campus environment retains control of the database systems. Encrypted IPsec connectivity securely links both environments for application-to-database communication.

The design is vendor-neutral in principle: AWS, Maynooth University, FortiGate, and the named AWS security services can be replaced with equivalent cloud, hosting, firewall, VPN, backup, and monitoring services from other providers.


### Hybrid Continuous-Availability and High-Availability SaaS Architecture

<img alt="Hybrid infrastructure" src="https://github.com/user-attachments/assets/c6ce6c8f-16f0-4079-956e-4702b9704fe8" />

#### Overview

This diagram illustrates a hybrid architecture that combines **continuous availability (CA)** for the public-facing SaaS application with **high availability (HA)** for private application and database services.

The vendor-hosted SaaS solution runs in the AWS Cloud and provides web access to users. It connects securely to a remote database environment hosted in the MU Campus environment. The architecture uses multiple application instances, load balancing, layered security controls, encrypted connectivity, backups, and snapshots to support resilience and operational continuity.

#### Public-facing continuous availability

Web users access the SaaS application through the internet. Incoming traffic follows this path:

1. Users connect through the **Web** entry point.
2. Traffic is inspected and protected by **AWS Shield**.
3. Requests are directed to a reserved **Public IP**.
4. The **AWS Load Balancer** distributes traffic across multiple ephemeral application instances.
5. Each application instance is protected by firewall controls that include **DDoS protection and LFD** safeguards.

The public-facing application tier is labelled **CA (Continuous Availability) – Public Facing**. Multiple ephemeral instances can serve requests concurrently, allowing traffic to continue to be processed if an individual instance becomes unavailable.

The load balancer provides traffic distribution and supports the addition, removal, or replacement of ephemeral instances without requiring users to connect directly to a specific server.

#### Private-facing high availability

The private-facing tier is labelled **HA (High Availability) – Private Facing**. It contains a protected application or database instance that supports private connectivity to the remote database environment.

Traffic to this tier passes through:

- AWS Shield
- A second reserved public IP
- A firewall with DDoS and LFD controls
- An IPsec connection

The private-facing instance provides ODBC connectivity, database access, and caching capabilities. This tier is separated from the public-facing application instances and is intended for controlled backend communication rather than direct user access.

#### Remote database environment

The remote database environment is hosted in the MU Campus example environment. It includes:

- Database systems
- Database links
- A database firewall
- An internal firewall
- A FortiGate perimeter firewall

The FortiGate device provides the network boundary for the remote environment and connects to the AWS infrastructure through the IPsec-secured path.

Database communication is therefore protected by multiple firewall layers and encrypted connectivity between the vendor-hosted AWS environment and the remote database systems.

#### Security controls

Security is implemented in multiple layers across both public and private traffic paths:

- **AWS Shield** for protection against common denial-of-service attacks
- **AWS Load Balancer** for controlled distribution of public traffic
- **Firewall controls** on the public-facing instances
- **DDoS and LFD protections**
- **IPsec encryption** for private connectivity
- **FortiGate perimeter security**
- **Internal firewall controls**
- **Database firewall protection**
- Restricted database communication through ODBC and database links

#### Backup and recovery

The architecture includes both **backup storage** and **snapshots** to support recovery and operational resilience.

- **Backup** provides a recoverable copy of application or database-related data.
- **Snapshots** provide point-in-time recovery of the relevant AWS-hosted resources.
- Snapshots can be used to restore or recreate ephemeral instances when required.
- Backup and snapshot capabilities complement the availability design by supporting recovery from data corruption, configuration errors, or infrastructure failure.

#### Continuous availability and high availability relationship

The two availability models serve different purposes:

##### Continuous availability

The public-facing tier uses multiple ephemeral instances behind an AWS Load Balancer. This allows the service to continue accepting web requests while instances are added, removed, replaced, or recovered.

##### High availability

The private-facing tier uses a protected, persistent instance and redundant network security controls to maintain reliable access to backend services and the remote database.

##### Combined model

Together, the CA and HA tiers provide:

- Resilient public web access
- Distribution of traffic across multiple application instances
- Separation of public and private workloads
- Secure connectivity to the remote database
- Reduced impact from individual instance failures
- Backup and point-in-time recovery capabilities
- A foundation for continuous operations

#### End-to-end request and data flow

1. A user accesses the SaaS application through the web.
2. AWS Shield protects the incoming traffic.
3. The reserved public IP receives the request.
4. The AWS Load Balancer distributes the request across available ephemeral application instances.
5. The selected instance processes the request and communicates with backend services as required.
6. Private backend traffic passes through the private-facing security controls and IPsec connection.
7. The remote database environment receives authorized requests through the FortiGate, internal firewall, and database firewall layers.
8. Database responses return through the secured connection to the AWS-hosted application services.
9. Backups and snapshots provide recovery options for the hosted components.

#### Summary

This architecture combines a continuously available public-facing application tier with a highly available private-facing backend tier. AWS provides the vendor-hosted web access, traffic protection, load balancing, application instances, backups, and snapshots, while the remote database environment remains protected within the MU Campus example environment.

The design supports continuous operations by distributing public traffic across multiple ephemeral instances, while maintaining secure and resilient private connectivity to backend database services. The AWS and MU Campus references are examples only; equivalent services and controls can be implemented across different cloud vendors and enterprise hosting environments.

