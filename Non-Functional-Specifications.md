[Home](Home) / [Non-Functional Requirements](Non-Functional-Requirements)

# Non-Functional Requirements

Non-functional requirements (NFRs) apply across the application and define the architectural, operational, security, and quality characteristics of Open Course Cloud. They complement the [Functional Specifications](Functional-Specifications) and provide a common basis for design, implementation, deployment, and acceptance testing.

> **Status notation:** `HP` = high priority; `LP` = lower priority or optional.  
> Unless explicitly stated otherwise, requirements should be validated in the target deployment environment.

## Scalability `HP`

Open Course Cloud operates in an on-demand academic-data environment, where usage can vary significantly and may be difficult to forecast. The architecture should therefore support controlled scaling of compute, application, and supporting resources.

The system should:

- Run on virtual machines (VMs), whether hosted on-premises or in the cloud.
- Support horizontal scaling of stateless client and server components where practical.
- Support vertical scaling when horizontal scaling is not appropriate or available.
- Allow resources to be increased or reduced in line with demand, subject to the capabilities of the hosting environment.
- Avoid unnecessary coupling between application components so that individual components can be scaled, replaced, or disabled independently.
- Support modular components that can be enabled or disabled according to business requirements.
- Permit the addition of new modules without requiring major changes to unrelated modules.
- Document resource assumptions, dependencies, and scaling limitations for each deployment.

Scaling should preserve data consistency, security controls, observability, and compatibility with supported integrations.

## Performance `HP`

Open Course Cloud should provide a responsive and lightweight user experience across supported desktop and mobile devices, including lower-bandwidth connections.

The system should:

- Use responsive web design.
- Minimise page size, unnecessary requests, and client-side processing.
- Support asynchronous processing for operations that do not need to block the user interface.
- Use caching where it reduces latency without serving stale or incorrect academic data.
- Use compression for suitable responses and static assets.
- Optimise database queries, indexes, and payload sizes.
- Avoid making the availability of non-essential services a prerequisite for core page rendering.
- Provide clear feedback when an operation is still being processed.
- Remain usable on current supported browsers and devices.

## Flexibility and Architecture `HP`

Open Course Cloud should use a multi-tier architecture in which specialised responsibilities are separated into independently maintainable components. Tiers should communicate through interfaces and standard protocols.

The architecture should support:

- Independent development and deployment of components where practical.
- Horizontal and vertical scaling.
- Replacement of infrastructure components without unnecessary changes to business logic.
- Clear separation of presentation, business logic, persistence, caching, and integration responsibilities.
- Centralised configuration for environment-specific settings.
- Consistent validation, authentication, authorisation, error handling, and observability across services.

### Server tier

The Server tier is responsible for:

- Handling API and application requests.
- Applying business rules and validation.
- Interacting with databases, caches, and other storage systems.
- Managing routing and, where applicable, sessions.
- Integrating with third-party services.
- Returning consistent responses and errors.
- Enforcing authentication and authorisation where required.
- Protecting against invalid, malformed, or abusive requests.

The proposed implementation is primarily based on [PHP](https://www.php.net/).

### Client tier

The Client tier is responsible for:

- Presenting a responsive and accessible user interface.
- Handling navigation, user interactions, and form submissions.
- Fetching and displaying dynamic content.
- Communicating with the Server tier using HTTP-based interfaces.
- Supporting current, approved browsers and device sizes.
- Conforming to the applicable accessibility target, currently [WCAG 2.1](https://www.w3.org/WAI/WCAG22/quickref/?versions=2.1), unless a deployment specifies a later or stricter standard.

The proposed implementation uses HTML5, CSS, JavaScript, and [Bootstrap](https://getbootstrap.com/).

### Database tier

The Database tier is responsible for:

- Persisting application and synchronised academic data.
- Enforcing data integrity and consistency.
- Supporting secure access through controlled database accounts and permissions.
- Providing efficient querying through appropriate schema design and indexing.
- Supporting backup, restore, migration, and versioning procedures.
- Preventing direct client-side access.

The proposed implementation is based on open-source relational database solutions such as [MariaDB](https://mariadb.org/).

### Cache tier

The Cache tier may temporarily store frequently accessed data, session data, or other suitable values to reduce database load and latency.

Caching must:

- Define appropriate expiry and invalidation rules.
- Avoid exposing data to unauthorised users.
- Avoid serving outdated academic data beyond the permitted freshness window.
- Fail safely when the cache is unavailable.
- Never be treated as the sole source of truth.

The proposed implementation is based on [Memcached](https://memcached.org/).

## Availability `HP`

Open Course Cloud should be suitable for virtualised deployments, including SaaS, cloud-hosted, and on-premises environments.

The recommended deployment target is **High Availability (HA)** rather than Continuous Availability (CA), because the application is not normally classified as mission-critical. The final availability design should be selected according to:

- Business requirements.
- Required RTO and RPO.
- Expected usage.
- Cost.
- Operational capability.
- Dependencies on external systems.

Where justified, the Client and Server tiers may be distributed behind a load balancer. 

Continuous Availability is optional and should only be adopted where its additional cost and operational complexity provide measurable value.

When Open Course Cloud is deployed with [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud/), selected infrastructure components may be shared. Shared infrastructure must not create an unintended runtime dependency: each application should remain independently deployable, maintainable, and recoverable.

### Recovery Time Objective (RTO)

By availing of a consolidated Disaster Recovery (DR) solutions avaialable for virtual environments, it is possibile to optimise the service level for `High Availability` and minimise the duration of time within which the business process must be restored after a disaster in order to avoid unacceptable consequences associated with a break in continuity.

The deployment should define an RTO for the service. Virtualisation snapshots, automated backup and restore may reduce recovery time, but the achievable RTO depends on the hosting environment and the size and availability of the required data.

### Recovery Point Objective (RPO)

RPO (Recovery Point Objective) designates the amount of data that may be lost or need re-entry during service downtime. Since the application functions solely as a viewer for academic data, the RPO becomes largely irrelevant. 

The application primarily presents synchronised academic data and does not normally act as the system of record. The acceptable RPO for academic source data is therefore primarily determined by the systems that own and provide that data.

The Open Course Cloud deployment should nevertheless define an RPO for:

- Application configuration.
- Synchronisation state and logs.
- Locally stored academic data.
- Management and audit records, where applicable.

Scheduled backups, and re-synchronisation procedures may reduce the impact of data loss. 

## Integration `HP`

Open Course Cloud should use open standards and interfaces to support integration, interoperability, and maintainability.

The system should:

- Expose or consume APIs where integration is required.
- Support HTTP-based communication.
- Use JSON for data exchange where appropriate.
- Support [REST](https://en.wikipedia.org/wiki/REST) and/or [JSON-RPC 2.0](https://www.jsonrpc.org/specification) for suitable service interactions.
- Validate all inbound data.
- Apply authentication, authorisation, rate limiting, and transport security to protected interfaces.
- Define timeout, retry, and failure-handling behaviour for integrations.
- Avoid exposing internal implementation details through public interfaces.
- Version interfaces when incompatible changes are introduced.

The timetable integration should use the API of [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud/). Failure or unavailability of that service should not make unrelated course and module information unavailable.

## Auditing and Monitoring `HP`

The system should provide sufficient observability to support operations, troubleshooting, security review, capacity planning, and incident investigation.

Observability should cover:

- **Logging**: application and infrastructure events.
- **Tracing**: selected requests and user/system activities.
- **Metrics and analytics**: operational and usage information, subject to privacy requirements.
- **Alerting**: notification of significant failures or threshold breaches.

Collected information should be protected against unauthorised access and should have defined retention and deletion rules.

### Logging `HP`

The system should support configurable log levels, including:

- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `FATAL`

Development and testing environments may use more verbose logging. Production logging should use an appropriate level that supports diagnosis without generating unnecessary volume or recording sensitive information.

Logs should:

- Include timestamps and sufficient context to correlate related events.
- Use a consistent, documented format.
- Record application and integration failures.
- Support rotation, retention, and archival procedures.
- Remain available when the Database or Cache tier is unavailable, where practical.
- Avoid passwords, authentication secrets, access tokens, and unnecessary personal data.
- Support correlation or request identifiers without exposing sensitive information.

### Tracing `HP`

Selected user and system activities may be recorded to support operational and security investigations. Where stored, records should be limited to the minimum information required.

Possible fields include:

- Date and time
- Anonymised or pseudonymised user identifier
- User privilege or role
- Source IP address
- User-Agent
- API endpoint
- Request status

Retention, access, anonymisation, and deletion rules must be defined before enabling persistent activity tracing.

### Analytics `LP`

Analytics may be integrated to understand system usage and operational behaviour. Analytics must be configured consistently with the Privacy/GDPR requirements.

Potential tools include:

- [GoAccess](https://goaccess.io/) designed to be a fast log analyzer to view Server tier statistics
- [Matomo](https://matomo.org/) a cookie-less alternative to Google Analytics that protects data and users' privacy

Analytics must not be enabled or configured in a way that conflicts with consent requirements, institutional policy, or applicable data-protection obligations.

## Configurability `HP`

Open Course Cloud should support white-label deployments and environment-specific configuration.

The system should allow authorised operators to configure, as applicable:

- Branding and visual style.
- Institutional links and ancillary resources.
- Application notices and operational status.
- Feature and module activation.
- Integration endpoints.
- Cache and synchronisation settings.
- Logging and analytics settings.

Configuration should be:

- Validated before activation
- Protected from unauthorised modification
- Versioned or backed up where operationally important
- Documented with defaults and permitted values
- Applied consistently across instances in a distributed deployment

The proposed front-end styling approach uses [SCSS](https://sass-lang.com/).

## Security `HP`

The system should apply defence-in-depth security controls appropriate to the deployment and the sensitivity of the information processed.

Controls should include, where applicable:

- HTTPS using current TLS configurations.
- Secure administration access, including SSH or an equivalent controlled mechanism.
- SSO integration for protected management functions.
- Role-based access control and least privilege.
- Secure session handling.
- Input validation and output encoding.
- Protection against common web vulnerabilities.
- Firewalling and network segmentation.
- Web Application Firewall (WAF) and DDoS protection where justified.
- Secure secrets management.
- Dependency and operating-system patching.
- Backup protection and restore testing.
- Security logging and incident-response procedures.
- Regular vulnerability assessment and penetration testing according to institutional policy.

Security controls must not rely solely on client-side validation or obscurity.

## Privacy and GDPR `HP`

Open Course Cloud should apply privacy-by-design and data-minimisation principles. The deployment owner remains responsible for confirming the applicable legal basis, notices, retention periods, processor arrangements, and institutional policies.

Unless required for a documented purpose, the system should not collect personal information.

### Technical data

Technical data may include tokens, session identifiers, request metadata, and other information necessary to operate and secure the service. It should be limited, protected, and retained only for as long as necessary.

### User inputs

User inputs should not be collected or retained beyond the operational purpose. Where activity analysis is required, data should be anonymised or pseudonymised where practical.

### Cookies

The system should use only Essential Cookies with appropriate security attributes that are strictly necessary to provide the services. Cookies must be enabled for the services to function.

### Analytics

No analytical information based on personal data should be collected, processed or stored.

### Location

The system should not access or store precise location unless explicitly required and approved. If approximate location is derived from technical data, it should be minimised, anonymised or aggregated where practical.

## Extendibility `HP`

The system should be modular so that features can be enabled, disabled, replaced, or extended with minimal impact on unrelated functionality.

The architecture should:

- Use stable interfaces between modules.
- Provide migration and rollback procedures for schema changes.
- Maintain backward compatibility where practical.
- Document extension points and integration contracts.
- Keep optional integrations isolated from core functionality.
- Support independent deployment or upgrade of components where practical.

Open Course Cloud would be distributed as open-source software under the [AGPL-3.0 licence](https://github.com/bonafide-ngo/opencourse-cloud/?tab=AGPL-3.0-1-ov-file#readme). Contributions, modifications, and redistribution must comply with that licence and any applicable third-party licence obligations.

## Maintainability and Operations `HP`

The project codebase should provide sufficient documentation for reliable operation throughout its lifecycle.

Documentation should cover:

- Codebase structure.
- Pre-requisits.
- Deployment hardening.
- Optional Integrations.
- Configuration and secrets.
- API bootstraping.
- API automation.
- Data model/schema.

Releases should be reproducible where practical and should identify the application version.

## Compatibility and Accessibility `HP`

The application should:

- Support current browsers and devices.
- Remain usable at supported viewport sizes and zoom levels.
- Provide keyboard-accessible interactions.
- Provide meaningful labels, headings, focus states, and error messages.
- Avoid relying solely on colour, motion, or hover interactions.
- Provide accessible alternatives for interactive content.
- Be tested using automated checks and accessibility testing.

The target accessibility standard is [WCAG 2.1](https://www.w3.org/WAI/WCAG22/quickref/?versions=2.1), unless the deployment specifies a later or stricter requirement.

## Data Integrity and Synchronisation `HP`

Synchronised academic data should be handled predictably and safely.

The synchronisation process should:

- Validate complete data transfer before it is made available.
- Preserve referential and business-rule integrity.
- Record synchronisation status, timestamp, source academic year, and outcome.
- Prevent incomplete or failed synchronisations from being published.
- Support repeatable processing where practical.
- Provide a clear rollback or re-synchronisation path.
- Make the publication state distinguishable from staging or draft data.
- Detect source-data changes or structural incompatibilities.
- Protect synchronisation procedure and integration endpoints.

## Testing and Quality Assurance `HP`

The project should use proportionate testing, including:

- Core business rules.
- Integration tests for database, cache, SSO, and external APIs.
- End-to-end tests for critical user journeys.
- Accessibility testing.
- Performance and load testing.
- Security testing and dependency scanning.
- Synchronisation and rollback testing.
- Browser and device compatibility testing.
