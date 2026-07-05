[Home](Home) / [Functional Specifications](Functional-Specifications)

Functional Specifications outline the Open Course Cloud's expected behavior and functionalities. They also providing a clear guide for developers and stakeholders to ensure the final product meets user needs and function as intended. 

## Header `HP`

A consistent header is provided across all system pages. The header provides 3 content types:

- Logo
- Navigation
- Language selector
- Breadcrumb + Year selector

N.B. The year selector allows the general public to select a relevant current or past academic year they wish to view. Authenticated staff, with the relevant permission, has the ption to select the next academic year currently being drafted.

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

The Landing Page, aka Home, is the main entry point to the application. It provides the main navigation menu with an easy and intuitive saerch functionality. The search is a free-text input and is accompanied by a car with some basic search tips.

Links to ancillary resources can be configured. Examples:

- Sudent Guide
- Department Guide
- Venues and Campus Map
- Timetables

## Search results `HP`

Search results will be dinamically dysplayed below the search input, rathen than opening a new page, to provide a smooth user experience with fewer clicks. 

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

The break down of years may be display as a standard structure or using a more granular and tab-based structure accordign to eventual Pathways.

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

The Venues timetable has an unrestricted access and it allows a public user to search the timetable by venue. The page presents a brief introductory text, followed by a multi-step process in a hierarchical order:

- Step 1 - Select Venue(s)
- Step 2 - Select Period(s) (All / Semesters / Weeks)

On submission, the selected criteria get presented in read-only mode and the timetable rendered using a responsive output with tab-days. The user can change the previously selected steps, view the full-week timetable, share or print the timetable.

**Sponsor Obs.** `LP`
Restrict access to the `Academic Departments`. This depends on the information available from the SSO account.

## Departments `HP`

The Departments timetable has an unrestricted access and it allows a public user to search the timetable by department. The page presents a brief introductory text, followed by a multi-step process in a hierarchical order:

Step 1 - Select Department(s)
Step 2 - Select Course(s)
Step 3 - Select Period(s) (All / Semesters / Weeks)
Step 4 - Select Module(s)

On submission, the selected criteria get presented in read-only mode and the timetable rendered using a responsive output with tab-days. The user can change the previously selected steps, view the full-week timetable, share or print the timetable.

## Students `HP`

Access to the Students timetable is a permitted only to registered students. The student is required to login using their Single Sing-On (SSO) credentials. The page presents a brief introductory text, followed by a single-step process:

Step 4 - Select Period(s) (All / Semesters / Weeks)

On access, the Period will default to the current Week if possibile and auto-generate the relevant timetable.
On submission, the selected criteria get presented in read-only mode and the timetable rendered using a responsive output with tab-days. The user can change the previously selected step, view the full-week timetable or print the timetable. 

`N.B.` A student timetable is a personal resource and it is not possible to directly share it. 

## Management

This area is restrictured to the `Timetable Staff` and `System Administrators`. Here is possible to perform the following essential and routing business operations:

- General `HP`
  * Toggle the General `On/Off` status for all timetables. When `Off`, access to all timetables is disabled
  * Provide a General `Notice` message for all timetables, mandatory when the General toggle is `Off`, optional otherwise

- Student `HP`
  * Toggle the Student `On/Off` status for the Student timetables. When `Off`, access to Student timetables is disabled
  * Provide a Student `Notice` message for the Student timetables, mandatory when the specific toggle is `Off`, optional otherwise

- Draft `MP`
  * Toggle the Draft `On/Off` status for the Draft mode. The General and Student toggles must be both `Off` when switching the Draft toggle to `Off`, providing access to the Lectures, Venues, Departments timetables only to Academic Departments, Timetable Staff and System Administrators. This is allow the authorised pesonnell to review the draft version of the timetables. This depends on the information available from the SSO account.

- Auto-Sync `HP`
  * Toggle the Draft `On/Off` to automatically syncronising between the several timetable data sources and the application staging area. .

- Auto-Publish `HP`
  * Toggle the Draft `On/Off` to automatically publish after a successfull **Auto-Sync**. Please note it does not apply to the manual **Sync Now** operation which requires a manual **Publish**.

- Sync Now `HP`
  * This is an on-demand button to manually trigger the syncronisation between the several timetable data sources and the application staging area. Once synced, the staging data is automatically normalised and stored into the live application database, ready for review and publishing.

- Sync Logs + View / Draft / Publish / Rollback `MP`
  * Logs of scheduled and on-demand sync precesses with the timestamp and status information. Each record features the follwoing options:
    - **View** - Preview the selected timetable version
    - **Draft** - Share the selected timetable version with the Departments for preview
    - **Publish** - Make the selected timetable version public and available to registered Students
    - **Rollback** - Restore and publish a previously archived timetable version
