[Home](Home) / [Data Architecture](Data-Architecture)

This page presents a data architecture option to syncronise, normalise, denormalise and integrate a bespoke data source with the **Open Course Cloud** application. The data process will work as a `GET` where the application fetches the source data, rather than a `PUT` where the source data is pushed to the application:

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

## Option 4. GET - Sync

A secure VPN connection is created between the Sponsor and the Open Course Cloud infrastructure.
The application will be configured to have both a scheduled ingest of data and the option for on-demand synch of data through the Open Course Cloud - Admin Panel. The data will be consumed into a staging database and an automated process will commence to ingest and transform the data and make it available for the application.

### Pros
- Automated scheduled job with a configurable rate
- The Curriculum Office can access extra features:
  * Trigger on-demand syncs during heavy periods of updates
  * Rollback the data to a specific point in time (aka `time-machine`)
- High resiliency as the data will be accessed away from the transactional system
- High performance and scalability as the data resides within the SaaS / Cloud solution
- High flexibility as the operation is delegated to the SaaS solution
- Providing the closest solution to a `plug & play` scenario, making it most suitable to a SaaS model.
- Insulation of the data-source, decoupling source database from SaaS
- Read-only access via vetted DB-views 
- No privacy / GDPR implications due to fully-anonymised data ingestion / processing
- Ensuring a good level of RTO, RPO, SLA for the SaaS solution

### Cons
- Sponsor must provide a VPN connection to the data-source for read-only syncing operations only.
