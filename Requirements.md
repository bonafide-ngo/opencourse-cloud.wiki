[Home](Home) / [Requirements](Requirements)

This document resumes the main requirements identified during the **Sprint 1 - Analysis Phase**.

## General `HP`
The project will operate as an interactive application, dynamically generating content from an academic database and providing a user-friendly, interactive interface. The layout will be designed to be flexible, utilizing responsive design principles and supporting customizable themes.

**Steward obs.**
- Client Framework: Bootstrap will be used for developing the client-side framework.
- API-Based Services: Web services will be implemented using standard APIs (JSON-RPC and REST).
- Ajax Interface: An interactive Ajax interface will be enabled to enhance user experience.

**Sponsor obs.**
- Custom Themes: A custom theme must be generated based on a provided style guide.
- Custom Name: Possibility to name the application differently on deployment (i.e. Programme Directory) 

## Data `HP`
The application must be capable of reading from a bespoke academic database, and decoupling the source of data from the presentation layer.

**Steward obs.**
- Universal Data Interface: A universal data interface is required to normalize non-standard data feeds and sources, ensuring compatibility and reliability. 

**Sponsor obs.**
- Risk Minimization: The system should enable the integration of academic data from a custom datamodel while minimizing the risks associated with unconventional data changes. The decoupling of source of data and the presentation layer to be implemented.

## Accessibility `HP`
The application must meet the accessibility standard [WCAG 2.1](https://www.w3.org/WAI/WCAG22/quickref/?versions=2.1) up to level **AA**.

## Multilingual User Interface `HP`
The application must support a multilingual user interface. The system will default to the browser's language setting, but users must be able to change and retain their preferred language.

**Steward obs.**
- Users will be able to retain their chosen language using an essential cookie.
- English will serve as the system's default and fallback language, as well as the basis for translation into additional languages.
- Ideally, the application should enable a multilingual data source aligned with the selected user interface.
- Sponsor's challenge of handling multi-lingual data in their bespoke database.

**Sponsor obs.**
- Initially, the system will require support for English (en) and Irish (ga) `HP`. Further languages can be considered `LP`.
- Although providing a multilingual user interface is mandatory, the system must be flexible enough to accommodate a single neutral language for the data source (i.e., English only). For example, programmes, pathways, subjects and modules may have a single name and description that remains consistent across the educational institute.

## Landing page `HP`
The application requires a sleek landing page containing straight input search across the academic programmes and modules, as well as presenting clearly the selected academic year across all application interfaces. The generated search results will be organised by programme and modules with links to the relevant resource.

**Steward obs.**
- The Department Staff, Curriculum Office and System Administrators must integrate with an authentication mechanism, such as Single Sign-On (SSO).

**Sponsor obs.**
- Do not include external links that are out of the control of the Curriculum Office (i.e. Elective Streams).

## Programme `HP`
The Programme interface allows a user user to view the academic data associated to a specific programme and to drill in and link to the relevant modules, as well as to switch between academic years. 

N.B. The interface may return an error if no programme is found when changing academic year.

**Steward obs.** `HP`
- Data will be sanitised before rendering.

**Sponsor obs.** `HP`
- No prospective data should be displayed against the subjects.
- Data should be formatted according to the original styling coming from the academic database.

## Module `HP`
The Module interface allows a user user to view the academic data associated to a specific module and to eventually link to the relevant timetable, as well as to switch between academic years. 

N.B. The interface may return an error if no module is found when changing academic year. 

**Steward obs.** `LP`
- A potential future enhancement to the application would be to support Student access. This would allow students to view the programmes and modules in which they are enrolled.

**Steward obs.** `HP`
- Data will be sanitised before rendering.

**Sponsor obs.** `HP`
- No prospective data should be displayed against the modules.
- Data should be formatted according to the original styling coming from the academic database.

## Share / Link `HP`
Implement a service to share public data via mobile and desktop. On mobile, use native sharing features (e.g., WhatsApp, Messenger); on desktops, provide shareable links.

## Timetable link `HP`
While embedding timetables may sounds desirable, it must be balanced with displaying issues and security concerns, so a strategy using standard links is more suitable, sustainable and secure. The system must integrate with the [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud) to communicate via APIs and generate a link to the Timetable under each Module, when available.

## Print / PDF `HP`
Enable printing and PDF exporting through the native browser interface.

**Steward obs.**
- Third-party Export to PDF features are unnecessary with modern browser capabilities. Considering a mobile-first approach, the Export to PDF has been surpassed by native screenshots and screensharing features.

## Draft View `HP` 
Allow Admin users (Curriculum Office and System Administrators) to enable a Draft View for the new academic year. 

**Steward obs.**
- This feature would allow Department Staff and Curriculum Office to preview the programmes for the upcoming academic year, minimising publishing risks.

## Management `HP`
Implement a `Management` interface with access restricted to the Curriculum Office and System Administrators only. This interface will be used to monitor the system and configure the application form a business prospective, as required in due course, such as enabling/disabling the access to system, running manual syncs.

**Steward obs.**
- A simple system administration approach is recommended, as configuration changes are infrequent.

**Sponsor obs.**
- A management interface would be ideal, but a trade off between simplicity, cost and effectiveness must be found.
- Have a history of published/synced academic data with the option to rollback to a specific point in time (aka `time-machine`)
- Have the option to suspend / restart on-demand the automated publishing/syncing of academic data

## Admin `HP`
Implement an `Admin` interface with access restricted to System Administrators only. This interface will be used to monitor the system and configure the timetable application form a technical prospective, as required in due course.

**Steward obs.**
- This interface functions mainly as a technical control panel for the SaaS vendor.

## Reporting `HP`
Implementing an automated reporting system to inform about the health status of the system, including the prompt notification of issues.
Get in-depth analytics about the usage of the app, trends and behaviour. Consider integrating a cookie-less analytics system to optimise reporting and minimise the impact on user privacy and GDPR implications.

- Ability to access raw data from Tracing `LP`
- Build automated outputs (eg. graphs) reporting `LP`
- Integration of data back to Sponsor's environment `LP` 

### Analytics
Evaluating the implementation of a cookie-less analytics service is crucial for monitoring the usage of the timetable application. 

- GoAccess `LP` (not available in a load balanced environment or for a continuous availability architecture)
- Matomo `HP`

**Sponsor obs.**
- Privacy Compliance: By not relying on cookies, the service aligns with GDPR and other privacy regulations, ensuring users' personal data is protected.
- User Experience: Simplifies the user experience by removing cookie consent prompts, leading to a smoother interaction with the application.
- Insightful Data: Facilitates comprehensive tracking of user interactions and traffic patterns without compromising privacy, providing valuable insights into how the service is used.
- Targeted Enhancements: Enables data-driven decisions to improve and optimize the application based on user behaviour and preferences.

## Mobile First `HP`
A mobile-first approach delivered through a responsive web application eliminates the need for native mobile apps. This reduces development and maintenance costs while avoiding cross-platform compatibility issues.

**Steward obs.**
- Technological Relevance: Although native mobile apps are often considered the default solution in today's technology-driven environment, they provide limited additional value for an information system that does not require personalised user interaction or device-specific functionality.
- Universal Interface: Prioritizing a responsive, mobile-first web interface provides a consistent user experience across desktops, tablets, and smartphones, ensuring broad accessibility without the overhead of maintaining separate native applications.

## Search Engine Optimisation (SEO) `HP`

**Steward obs.**

Search Engine Optimisation (SEO) remains an essential component of maximising the visibility and accessibility of the institution's publicly available academic information. By ensuring that course pages are well-structured, use appropriate metadata, and follow SEO best practices, the website becomes more discoverable through search engines, making it easier for prospective students and other stakeholders to find accurate and authoritative information. While SEO improves discoverability through traditional web search, it complements AI data readiness initiatives by ensuring that academic content is optimised for both human users and modern digital discovery platforms.

## AI Data Readiness `HP`

**Steward obs.**

To stay ahead of future technological trends, integrating AI data readiness into the Open Course Cloud could significantly enhance its service management and offerings. The following use cases illustrate potential future applications of AI:

### Business importance

The implementation of a **Model Context Protocol (MCP) service** represents a strategic investment in improving the accessibility and value of publicly available academic information. Rather than developing proprietary AI chatbots or AI agents, the objective is to make the institution's academic course data AI-ready so that it can be consumed by a growing ecosystem of external AI applications and digital assistants. As prospective students, researchers, and other stakeholders increasingly use AI-powered tools to discover and compare educational opportunities, exposing academic data through an MCP service ensures that the institution's official information is available, accurate, and easily discoverable. This approach increases the reach and visibility of academic programmes while allowing the institution to retain ownership and governance of its published information.

### Technology importance

From a technology perspective, an MCP service provides a standardized, secure, and scalable mechanism for exposing academic data in a machine-readable format. It enables AI systems to retrieve structured, authoritative information directly from the source rather than relying on web scraping or unstructured web pages. By adopting an open protocol for AI data access, the institution improves interoperability with current and future AI platforms, reduces the complexity of system integrations, and establishes a foundation for consistent data governance. The implementation focuses on making existing academic information accessible and reusable by AI systems without requiring significant changes to existing content management processes.

### Enabling AI rather than building AI

It is important to distinguish this initiative from the development of AI applications. The proposed MCP service is **not** intended to build an institutional AI chatbot, virtual assistant, or autonomous AI agent. Instead, it provides the infrastructure that enables any compliant AI application to securely access publicly available academic information in a standardized manner. This is analogous to publishing a well-designed public API for traditional software applications; however, the MCP service is specifically designed for AI systems that require structured context to answer questions accurately. By focusing on AI data readiness rather than AI application development, the institution creates a future-proof capability that can support a wide range of current and emerging AI technologies without becoming dependent on any single AI platform or vendor.





