[Home](Home) / [Data Architecture](Data-Architecture)

This page presents a data architecture option to syncronise, normalise, denormalise and integrate a bespoke data source with the **Open Course Cloud** application. The data process will work as a `GET - Sync` where the application fetches the source data, rather than a `PUT` where the source data is pushed to the application:

## Matrices

### Effort
| Stakeholder | Level | Example |
| --- | --- | --- |
| Sponsor's IT Infrastructure | _Low_ | Providing VPN or firewall config |
| Sponsor's IT Management | _Low_ | Manage the parties |
| Sponsor's Curriculum Office | _Low_ | Manage the App's Admin Panel |
| Stewardhip | `High` | Implement, run and support the SaaS solution | 

### Responsability

| Stakeholder | Level | Example |
| --- | --- | --- |
| Sponsor's IT Infrastructure | _Low_ | Maintain a good VPN or firewall service |
| Sponsor's IT Management | _Low_ | Project success |
| Sponsor's Curriculum Office | _Low_ | Trigger the Suspend / Rollback |
| Stewardhip | `High` | Ensure a good SLA for the SaaS solution | 

## GET - Sync

A secure VPN connection is created between the Sponsor and the Open Course Cloud infrastructure.
The application will be configured to have both a scheduled ingest of data and the option for on-demand synch of data through the Open Course Cloud - Admin Panel. The data will be consumed into a staging database and an automated process will commence to ingest and transform the data and make it available for the application.

### Pros
- Automated scheduled job with a configurable rate
- The Curriculum Office can access extra features:
  * Trigger on-demand syncs during heavy periods of updates
  * Rollback the data to a specific point in time (aka `time-machine`)
- High resiliency as the data will be accessed away from the transactional system (decoupling)
- High performance and scalability as the data resides within the SaaS / Cloud solution
- High flexibility as the operation is delegated to the SaaS solution
- Providing the closest solution to a `plug & play` scenario, making it most suitable to a SaaS model.
- Insulation of the data-source, decoupling source database from SaaS
- Direct DB-to-DB secure connectivity, with SaaS's API orchestration 
- Read-only access via vetted DB-views 
- No privacy / GDPR implications due to fully-anonymised data ingestion / processing
- Ensuring a good level of RTO, RPO, SLA for the SaaS solution

### Cons
- Sponsor must provide a VPN connection to the data-source for read-only syncing operations only.

## Overview
- Data moves from the source DB to the SaaS DB via a direct database connection over an encrypted Site-to-Site VPN. 
- The SaaS DB provides an `ODBC - CONNECT` capability to creates federated table definitions pointing at source tables. 
- The SaaS API triggers the sync — either on a schedule or ad hoc, by calling two stored procedures in sequence: one to pull data from source into the integration schema, and one to process and promote that data into the application schema. No other external orchestration services are involved. 

## Considerations
| Risk | Mitigation | Severity |
| --- | --- | --- |
| Single source + point of failure of data at source + ODBC | Decoupling the source database from the SaaS solution enable continuity of access to the data from the Web, even in the event of missing the source DB or ODBC | Low |
| Single VPN + point of failure | Highly stable and standard Site-To-Site VPN to be implemented, aimed to reduce complex networking configurations and limiting to DB tunneling only. The Saas decoupled solution enable continuity of access to the data from the Web, even in the event of missing the VPN | Low |

## Infrastructure diagrams

Two examples showcasing potential infrastructures between the Sponsor's and SaaS solution.

See reasoning in [Non Functional Specifications - Availability](https://github.com/bonafide-ngo/opencourse-cloud/wiki/Non-Functional-Specifications#availability-hp)

<img width="1550" height="666" alt="HA Infrastructure" src="https://github.com/user-attachments/assets/317ab3ac-75df-4855-bf5c-ba9856119e1c" />

<img width="1550" height="1423" alt="Hybrid Infrastructure" src="https://github.com/user-attachments/assets/c6ce6c8f-16f0-4079-956e-4702b9704fe8" />
