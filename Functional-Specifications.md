[Home](Home) / [Functional Specifications](Functional-Specifications)

Functional Specifications outline the Open Course Cloud's expected behavior and functionalities. They also providing a clear guide for developers and stakeholders to ensure the final product meets user needs and function as intended. 

## Header `HP`

A consistent header is provided across all system pages. The header provides 3 content types:

- Logo
- Navigation
- Language selector
- Breadcrumb + Academic Year selector

N.B. The year selector allows the general public to select a relevant current or past academic year they wish to view. Authenticated staff, with the relevant permission, has the option to select the next academic year currently being drafted.

## Footer `HP`

A consistent footer is provided across all system pages. The footer provides 5 content types, each of them having a configurable list of links. Examples:

- About
  * Link to the institutional website
  * Campus Map
  * Privacy Policy
  * License
- Programmes
  * Search
- Support
  * Contact us
  * Report a bug
  * Open Source Repository
- Stewardship 
  * Link

## Landing Page / Home / Search `HP`

The Landing Page, aka Home, is the main entry point to the application. It provides the main navigation menu with an easy and intuitive search functionality. The search is a free-text input and is accompanied by a card with some basic search tips. Additionally, to provide extra clarify to the user, the search will avail of an additional selector for the academic year.

While the academic year dropdown selector is always available in the Header section for ease of identification and swithc, it gets also repeated next to the search input to enhance the user experience. 

Links to ancillary resources can be configured. Examples:

- Sudent Guide
- Department Guide
- Venues and Campus Map
- Timetables

## Search results `HP`

Search results will be dynamically dysplayed below the search input, rather than opening a new page, to provide a smooth user experience with fewer clicks. 

The search results will be organised using a 2-tab system: 

* Programmes
* Modules

The `Programmes` tab contains the following table, where each row is linking to the relevant Programme:

* Code
* Name
* CAO/MU Apply
* Qualification

The `Modules` tab contains the following table, where each row is linking to the relevant Module:

* Code
* Name
* Department
* International

## Programme / Course structure `HP`

This page contains the information relevant to the selected Programme and Year.

* Programme Name
* Award Type and NFQ Level
* Course code
* CAO/MU Apply
* Notes
  * Required module
  * International module
* Years breakdown

The break down of years may be display as a standard structure or using a more granular and tab-based structure according to eventual Pathways.

### Standard structure
* List of Subjects
  * Subject notes, code, credits, compulsory flag
  * Table of modules

### Pathway structure
* Timetable groups
  * List of Subjects
    * Subject notes, code, credits, compulsory flag
    * Table of modules

### Table of modules
This table contains the following columns, where each row is linking to the relevant Module:

* Code
* Name 
* Credits
* Semester
* Compulsory flag
* International flag

## Module `HP`

This page contains the information relevant to the selected Module and Year. Please note that most of the content is dynamically generated and based on predefined business logic coming from the acedemic database.

* Module name
* Module code
* Credits
* Semester
* Department
* International
* Coordinator
* Overview
* Learning outcomes
* Teaching & Learning methods
* Assessment
* Autumn Supplementals/Resits
* Co-Requisites
* Timetable

N.B. The Tiemtable section will query via API the [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud/) service to interrogate the existance of a relevant timetable. If avaialble, a link to the timetable and venue location will be dynamically generated.

## Management

This area is restrictured to the `Registry Staff` and `System Administrators`. Here it will be possible to perform the following essential and routing business operations:

- General `HP`
  * Toggle the General `On/Off` status for the application. When `Off`, access to all data is disabled
  * Provide a General `Notice` message for the application, mandatory when the General toggle is `Off`, optional otherwise

- Draft `MP`
  * Toggle the Draft `On/Off` status for the Draft mode. This allows the authorised pesonnell to review the draft version of the new academic year. Privileges depend on the information available from the SSO account.

- Auto-Sync `HP`
  * Toggle the Auto-Sync `On/Off` to automatically syncronise the academic data source based on the latest available academic year.

- Auto-Publish `HP`
  * Toggle the Auto-Publish `On/Off` to automatically publish after a successfull **Auto-Sync**. Please note it does not apply to the manual **Sync Now** operation which requires a manual **Publish**.

- Sync Now `HP`
  * This is an on-demand button, accompanied by a academic year dropdown selector, to manually trigger the syncronisation with the academic data source base don the selected academic year. Once synced, the staging data is automatically normalised and stored into the live application database, ready for review and publishing.

- Sync Logs + View / Draft / Publish / Rollback `MP`
  * Logs of scheduled and on-demand sync precesses with the timestamp and status information. Each record features the follwoing options:
    - **View** - Preview the selected version
    - **Draft** - Share the selected version with the Departments for preview
    - **Publish** - Make the selected version public
    - **Rollback** - Restore and publish a previously archived version
