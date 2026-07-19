[Home](Home) / [Functional Specifications](Functional-Specifications)

Functional Specifications outline the Open Course Cloud's expected behavior and functionalities. They also providing a clear guide for developers and stakeholders to ensure the final product meets user needs and function as intended. 

## Header `HP`

A consistent header is provided across all system pages. The header provides 3 content types:

- Logo
- Navigation
- Language selector
- Breadcrumb + Academic Year selector

N.B. The year selector (defaulting to the current academic yeat) allows the general public to select a relevant current or past academic year they wish to view. Authenticated staff, with the relevant permission, has the option to select the next academic year currently being drafted/previewed.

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

The Landing Page, aka Home, is the main entry point to the application. It provides the main navigation menu with an easy and intuitive search functionality. The search is a free-text input and is accompanied by a card with some basic search tips. To provide extra clarify to the user, the search will avail of an additional selector for the academic year, defaulting to the current academic year.

While the academic year dropdown selector is always available in the Header section for ease of identification and switch, it also can get repeated next to the search input to enhance the user experience. 

Links to ancillary resources can be configured. Examples:

- Sudent Guide
- Department Guide
- Campus Map
- Timetables
- Visiting Students
- Glossary
- Disclaimer

## Search results `HP`

Search results will be dynamically dysplayed below the search input, rather than opening a new page, to provide a smooth user experience with fewer clicks. Users can search for programmes, subjects and modules, using natual language thanks to the proposed usage of a semantic search engine.

The search results will be organised using a 2-tab system of Programmes and Modules. Please note that searching for subjects will produce a list of relevant programmes and modules instead of returning a list of subjects, a subject are rather consider a sort of virtual aggregator of modules by a programme.

Unique matches of a programme code or module code will generate a list of relevant associated records, such as programmes and modules, rather than taking the user directly to the signle record.

The `Programmes` tab contains the following table, where each row is linking to the relevant Programme:

* Code
* Name
* CAO/MU Apply
* Under/Post Graduate flag
* Qualification

The `Modules` tab contains the following table, where each row is linking to the relevant Module:

* Code
* Name
* Credits 
* Semester
* Department
* International

## Programme / Course structure `HP`

This page contains the information relevant to the selected Programme and Year.

* Programme Name
* Award Type and NFQ Level
* Qualification code
* CAO/MU Apply
* Glossary of terms
  * Required module
  * International module
* Years breakdown

The break down of years will display a page structure adapting to the academic structure and business logic of the academic database. In general, this is the full hierarchy:

* Pathways
  * Timetable Groups
    * Subject Groups
      * Subjects (Code, Name, Notes, Credits, Compulsory flag)
        * Table of Modules

### Table of modules
This table contains the following columns, where each row is linking to the relevant Module:

* Code
* Name 
* Credits
* Semester
* Compulsory flag
* International flag
* Required flag

## Module `HP`

This page contains the information relevant to the selected Module and Year. Please note that most of the content is dynamically generated and based on predefined data structure and business logic defined in the acedemic database.

* Module name
* Module code
* Credits
* Semester
* Department
* International
* Coordinator
* Overview
* Pre-requisites
* Learning outcomes
* Teaching & Learning methods
* Assessment
* Autumn Supplementals/Resits
* Additional Reading
* Co-Requisites
* Timetable

N.B. The Tiemtable section will query via API the [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud/) service to interrogate the existance of a relevant timetable. If avaialble, a link to the timetable and venue location will be dynamically generated.

## Management

This area is restrictured to the `Curriculum Office` and `System Administrators` via SSO group management. Here it will be possible to perform the following essential and routing business operations:

- General `HP`
  * Toggle the General `On/Off` status for the application. When `Off`, access to all data is disabled
  * Provide a General `Notice` message for the application, mandatory when the General toggle is `Off`, optional otherwise

- Draft `HP`
  * Toggle the Draft `On/Off` status for the Draft mode. This allows the authorised pesonnell to review the draft version of the new academic year. Privileges depend on the information available from the SSO account.

- Auto-Sync `HP`
  * Toggle the Auto-Sync `On/Off` to automatically syncronise the academic data source based on the latest available academic year. The automatic selection of the latest academic year is to facilitate the management and minimise risks during busy periods (i.e. Feb-July).

- Auto-Publish `HP`
  * Toggle the Auto-Publish `On/Off` to automatically publish after a successfull **Auto-Sync**. Please note it does not apply to the manual **Sync Now** operation which requires a manual **Publish**.

- Sync Now `HP`
  * This is an on-demand button, accompanied by a academic year dropdown selector, to manually trigger the syncronisation with the academic data source base don the selected academic year. Once synced, the staging data is automatically normalised and stored into the live application database, ready for review and publishing.

- Sync Logs + View / Draft / Publish / Rollback `HP`
  * Logs of scheduled and on-demand sync precesses with the timestamp and status information. Each record features the follwoing options:
    - **View** - Preview the selected version
    - **Draft** - Share the selected version with the Departments for preview
    - **Publish** - Make the selected version public
    - **Rollback** - Restore and publish a previously archived version
