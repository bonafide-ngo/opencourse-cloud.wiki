[Home](Home) / [Functional Specifications](Functional-Specifications)

# Open Course Cloud — Functional Specifications

Functional Specifications outline the Open Course Cloud's expected behavior and functionalities. They also provide a clear guide for developers and stakeholders to ensure the final product meets user needs and functions as intended.

> The wireframes below are lightweight, low-fidelity front-end sketches are just indicative to support a visual understanding.

---

## Header `HP`

A consistent header is provided across all system pages. The header provides:

- Logo
- Navigation
- Language selector
- Breadcrumb
- Academic Year selector

The year selector defaults to the current academic year and allows the general public to select a relevant current or past academic year. Authenticated staff, with the relevant permission, may also select the next academic year currently being drafted or previewed.

### Wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ OPEN COURSE CLOUD                                             Home   [EN ▾]  │
├──────────────────────────────────────────────────────────────────────────────┤
│ Home / Search                                      Academic Year: [2026/27 ▾]│
└──────────────────────────────────────────────────────────────────────────────┘
```

## Footer `HP`

A consistent footer is provided across all system pages. The footer provides configurable groups of links.

### Example footer links

- **About**
  - Link to the institutional website
  - Campus Map
  - Privacy Policy
  - License
- **Programmes**
  - Search
- **Support**
  - Contact us
  - Report a bug
  - Open Source Repository
- **Stewardship**
  - Configurable link

### Wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ About              Programmes       Support              Stewardship         │
│ ─────              ──────────       ───────              ───────────         │
│ Main website       Search           Contact us           Stewardship link    │
│ Campus Map                          Report a bug                             │
│ Privacy Policy                      Open Source Repository                   │
│ License                                                                      │
├──────────────────────────────────────────────────────────────────────────────┤
│ © Copyrigths / Trademarks                                     [Language: EN ▾]    │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Landing Page / Home / Search `HP`

The Landing Page, also known as Home, is the main entry point to the application. It provides the main navigation menu and an intuitive search experience.

The search is a free-text input accompanied by:

- Academic Year selector
- Search tips card
- Configurable links to ancillary resources

While the academic year dropdown selector is always available in the Header section for ease of identification and switch, it also can get repeated next to the search input to enhance the user experience.

Links to ancillary resources can be configured. 

### Example configurable ancillary resources

- Student Guide
- Department Guide
- Campus Map
- Timetables
- Visiting Students
- Glossary
- Disclaimer

### Wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Header                                                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                         Open Course Cloud                                    │
│              Find programmes, subjects and modules                           │
│                                                                              │
│ Search                                                                       │
│ ┌──────────────────────────────────────────────┐  Academic Year              │
│ │ Search by name, code or keyword...           │  [2026/27 ▾]                │
│ └──────────────────────────────────────────────┘  [ Search ]                 │
│                                                                              │
│ Search tips                                                                  │
│ • Try a programme or module code                                             │
│ • Search using natural language                                              │
│ • Search results include related records                                     │
│                                                                              │
│ Useful resources                                                             │
│ [Student Guide] [Department Guide] [Campus Map] [Timetables]                 │
│ [Visiting Students] [Glossary] [Disclaimer]                                  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ Footer                                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Search results `HP`

Search results are dynamically displayed below the search input rather than opening a new page. This provides a smoother user experience with fewer clicks.

Users can search for:

- Programmes
- Subjects
- Modules

A semantic search engine is proposed to supports natural-language queries.

The search results will be organised using a 2-tab system of Programmes and Modules. Please note that searching for subjects will produce a list of relevant programmes and modules instead of returning a list of subjects, a subject are rather consider a sort of virtual aggregator of modules by a programme.

Unique matches of a programme code or module code will generate a list of relevant associated records, such as programmes and modules, rather than taking the user directly to the signle record.

### Wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Search                                                                       │
│ ┌──────────────────────────────────────────────┐  Academic Year              │
│ │ Search by name, code or keyword...           │  [2026/27 ▾]                │
│ └──────────────────────────────────────────────┘  [ Search ]                 │
│                                                                              │
│ Search results for “computer science”                                        │
│                                                                              │
│ [ Programmes (12) ]  [ Modules (38) ]                                        │
│                                                                              │
│ PROGRAMMES                                                                   │
│ ┌────────┬──────────────────────┬────────────┬──────────────┬──────────────┐ │
│ │ Code   │ Name                 │ CAO/MU     │ Level        │ Qualification│ │
│ ├────────┼──────────────────────┼────────────┼──────────────┼──────────────┤ │
│ │ CS001  │ Computer Science     │ Yes        │ Undergraduate│ BSc          │ │
│ │ CS002  │ Computing            │ No         │ Postgraduate │ MSc          │ │
│ └────────┴──────────────────────┴────────────┴──────────────┴──────────────┘ │
│                                                                              │
│ [1] [2] [3] …                                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

Each programme row links to the relevant Programme page.
The `Programmes` tab contains the following table, where each row is linking to the relevant Programme:

* Code
* Name
* CAO/MU Apply
* Under/Post Graduate flag
* Qualification

### Programmes table

| Code | Name | CAO/MU Apply | Under/Post Graduate | Qualification |
|---|---|---|---|---|
| CS001 | Computer Science | Yes | Undergraduate | BSc |
| CS002 | Computing | No | Postgraduate | MSc |

The `Modules` tab contains the following table, where each row is linking to the relevant Module:

* Code
* Name
* Credits 
* Semester
* Department
* International


### Wireframe

```text
┌────────┬──────────────────────┬─────────┬──────────┬────────────┬───────────────┐
│ Code   │ Name                 │ Credits │ Semester │ Department │  International│
├────────┼──────────────────────┼─────────┼──────────┼────────────┼───────────────┤
│ CS101  │ Programming 1        │ 10      │ Autumn   │ Computing  │ No            │
│ CS204  │ Web Development      │ 5       │ Spring   │ Computing  │ Yes           │
└────────┴──────────────────────┴─────────┴──────────┴────────────┴───────────────┘
```

### Modules table

| Code | Name | Credits | Semester | Department | International |
|---|---|---:|---|---|---|
| CS101 | Programming 1 | 10 | Autumn | Computing | No |
| CS204 | Web Development | 5 | Spring | Computing | Yes |

Each module row links to the relevant Module page.


## Programme / Course structure `HP`

This page contains information relevant to the selected Programme and Academic Year.

It includes:

- Programme Name
- Award Type and NFQ Level
- Qualification code
- CAO/MU Apply
- Glossary of terms
  * Required module
  * International module
- Years breakdown

The programme structure adapts to the academic structure and business logic of the academic database.

The general hierarchy is:

- Pathways
  - Timetable Groups
    - Subject Groups (Code, Name, Notes, Credits, Compulsory flag)
      - Subjects
        - Table of Modules

### Wireframe

```text
┌───────────────────────────────────────────────────────────────────────────────────────┐
│ Home / Programmes / CS001                                                             │
├───────────────────────────────────────────────────────────────────────────────────────┤
│ Computer Science                                                                      │
│                                                                                       │
│ BSc Computer Science                                                                  │
│ Award: Bachelor of Science       NFQ Level: 8                                         │
│ Qualification Code: BSc-CS       CAO/MU Apply: Yes                                    │
│ Academic Year: [2026/27 ▾]                                                            │
│                                                                                       │
│ Glossary                                                                              │
│ [Required module] [International module]                                              │
│                                                                                       │
│ Years                                                                                 │
│ [Year 1] [Year 2] [Year 3] [Year 4]                                                   │
│                                                                                       │
│ ▼ Year 1                                                                              │
│   ▼ Pathway.                                                                          │
│     ▼ Timetable Group                                                                 │
│       ▼ Subject Group                                                                 │
│                                                                                       │
│       Subjects                                                                        │
│       [Code] [Name] [Notes] [Credits] [Compulsory]                                    │
│                                                                                       │
│       Modules                                                                         │
│       ┌────────┬───────┬─────────┬──────────┬────────────┬───────────────┬──────────┐ │
│       │ Code   │ Name  │ Credits │ Semester │ Compulsory │ International │ Required │ │
│       ├────────┼───────┼─────────┼──────────┼────────────┼───────────────┼──────────┤ │
│       │ CS101  │ XYZ   │ 10      │ Autumn   │ Yes        │ Yes           │  Yes     │ │
│       └────────┴───────┴─────────┴──────────┴────────────┴───────────────┴──────────┘ │
└───────────────────────────────────────────────────────────────────────────────────────┘
```

### Table of modules

The module table contains the following columns. Each row links to the relevant Module page.

| Code | Name | Credits | Semester | Compulsory | International | Required |
|---|---|---:|---|---|---|---|
| CS101 | Programming 1 | 10 | 2 | Yes | No | Yes |

---

## Module `HP`

This page contains information relevant to the selected Module and Academic Year. Most content is dynamically generated from predefined academic database structures and business logic.

It includes:

- Module name
- Module code
- Credits
- Semester
- Department
- International
- Coordinator
- Overview
- Pre-requisites
- Learning outcomes
- Teaching & Learning methods
- Assessment
- Autumn Supplementals/Resits
- Additional Reading
- Co-Requisites
- Timetable

### Wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Home / Programmes / CS001 / Modules / CS101                                  │
├──────────────────────────────────────────────────────────────────────────────┤
│ Programming 1                                                                │
│                                                                              │
│ Module Code: CS101       Credits: 10       Semester: 2                       │
│ Department: Computing    International: No                                   │
│ Coordinator: Dr. A. Smith                                                    │
│ Academic Year: [2026/27 ▾]                                                   │
│                                                                              │
│ [Overview]                                                                   │
| [Pre-requisites]                                                             │
│ [Learning Outcomes]                                                          │
| [Teaching & Learning methods]                                                │
| [Assessment]                                                                 │
| [Autumn Supplementals/Resits]                                                │
| [Additional Reading]                                                         │
| [Co-Requisites]                                                              │
| [Timetable]                                                                  │
│                                                                              │ 
└──────────────────────────────────────────────────────────────────────────────┘
```

### Timetable integration

The Timetable section queries the [Open Timetable Cloud](https://github.com/bonafide-ngo/opentimetable-cloud/) service through an API to determine whether a relevant timetable exists.

If available, the system dynamically provides:

- Link to the timetable
- Venue location
- Relevant timetable status

### Timetable states

```text
Timetable available:
[View timetable] [View venue location]
```

```text
Timetable unavailable:
No timetable is currently available for this module.
```

# Management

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

### General management wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Management [User]                                                            │
├──────────────────────────────────────────────────────────────────────────────┤
│ Management navigation                                                        │
│ [General] [Draft] [Auto-Sync] [Auto-Publish] [Sync Now] [Sync Logs]          │
│                                                                              │
│ System status                                                                │
│                                                                              │
│ General availability                                                         │
│ [ ON  ○──────── ]                                                            │
│                                                                              │
│ General notice                                                               │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ Optional notice shown to users                                           │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│ Draft mode                                                                   │
│ [ OFF ○──────── ]                                                            │
│                                                                              │
│ Auto-Sync                                                                    │
│ [ ON  ○──────── ]                                                            │
│                                                                              │
│ Auto-Publish                                                                 │
│ [ OFF ○──────── ]                                                            │
│                                                                              │
│                                                                  [Sign out]  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Application disabled wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ OPEN COURSE CLOUD                                                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                         Service unavailable                                  │
│                                                                              │
│ [Optional notice shown to users].                                            │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Sync Now wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Management / Sync Now                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│ Manual synchronisation                                                       │
│                                                                              │
│ Academic Year                                                                │
│ [2026/27 ▾]                                                                  │
│                                                                              │
│ This will synchronise the selected academic year and prepare it for review.  │
│                                                                              │
│ [ Sync Now ]                                                                 │
│                                                                              │
│ Status                                                                       │
│ ○ Ready                                                                      │
│ ○ Running                                                                    │
│ ✓ Completed                                                                  │
│ ✕ Failed                                                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Sync status examples

```text
Ready:
No synchronisation is currently running.
[Sync Now]
```

```text
Running:
Synchronisation in progress…
[████████████░░░░░░░░]
```

```text
Completed:
Synchronisation completed successfully.
The selected version is ready for review and publishing.
```

```text
Failed:
Synchronisation failed.
[View error details] [Try again]
```


## Sync Logs + View / Draft / Publish / Rollback `HP`

The system provides logs for scheduled and on-demand synchronisation processes.

Each record includes:

- Timestamp
- Academic Year
- Operation type
- Status
- Available actions

Available actions:

- **View** — Preview the selected version.
- **Draft** — Share the selected version with Departments for preview.
- **Publish** — Make the selected version public.
- **Rollback** — Restore and publish a previously archived version.

### Sync logs wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Management / Sync Logs                                                       │
├──────────────────────────────────────────────────────────────────────────────┤
│ Filters: [Academic Year ▾] [Status ▾] [Date range ▾]                         │
│                                                                              │
│ ┌──────────────┬───────────┬───────────┬────────────┬──────────────────────┐ │
│ │ Timestamp    │ Year      │ Type      │ Status     │ Actions              │ │
│ ├──────────────┼───────────┼───────────┼────────────┼──────────────────────┤ │
│ │ 2026-09-10   │ 2026/27   │ Auto-Sync │ Success    │ View Draft Publish   │ │
│ │ 2026-09-08   │ 2026/27   │ Manual    │ Success    │ View Draft Publish   │ │
│ │ 2026-09-01   │ 2025/26   │ Manual    │ Archived   │ View Rollback        │ │
│ └──────────────┴───────────┴───────────┴────────────┴──────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

### View preview wireframe

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Version preview: 2026/27                                                     │
├──────────────────────────────────────────────────────────────────────────────┤
│ Status: Staged                                                               │
│ Source: Manual Sync                                                          │
│ Created: 10 September 2026                                                   │
│                                                                              │
│ [Open public preview]                                                        │
│                                                                              │
│ Actions                                                                      │
│ [Draft] [Publish]                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Publish confirmation

```text
┌──────────────────────────────────────────────┐
│ Confirm Publish                              │
├──────────────────────────────────────────────┤
│ Publish academic year 2026/27?               │
│ This will make the selected version public.  │
│                                              │
│ [Cancel]                         [Publish]   │
└──────────────────────────────────────────────┘
```

### Rollback confirmation

```text
┌──────────────────────────────────────────────┐
│ Confirm Rollback                             │
├──────────────────────────────────────────────┤
│ Restore version from 2025/26?                │
│ The selected version will be published.      │
│                                              │
│ [Cancel]                         [Rollback]  │
└──────────────────────────────────────────────┘
```

# Global UI States

## Loading state

```text
Searching programmes and modules…

[████████████░░░░░░░░]
```

## Empty search results

```text
No results found for “example search”.

Try:

- Checking the spelling
- Searching by programme or module code
- Using fewer or broader keywords
```

## Error state

```text
Something went wrong while loading this content.

[Try again]
```

## Access denied

```text
Access denied.

You do not have permission to view this management area.
```

## Not found

```text
Content not found.

The selected programme, module or academic year may no longer be available.

[Return to Search]
```
