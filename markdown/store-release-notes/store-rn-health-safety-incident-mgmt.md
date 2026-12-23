---
title: Health and Safety Incident Management release notes
description: Version history for the Health and Safety Incident Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-health-safety-incident-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 7
breadcrumb: [ServiceNow Store - Health and Safety version history release notes, ServiceNow Store - Employee Service Management version history release notes, ServiceNow Store version history release notes]
---

# Health and Safety Incident Management release notes

Version history for the Health and Safety Incident Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 13.3.6 - December 2026**
    -   Fixed
        -   Injury picker \(Health and Safety Workspace and Employee Center\)
            -   Removing an injury with the trash icon now stays removed and is no longer saved when you submit.
            -   You can now add the same employee more than once, or multiple members of the public with the same name, without anyone being left out.
            -   The injured-people table now displays correctly, with no repeated columns and no removed people still listed.
            -   When the picker is disabled or read-only, it now tells you why.
        -   Incident forms and playbook \(Health and Safety Workspace and Employee Center\)
            -   The Location dropdown now shows clearly distinct options, and Area and location display correctly on the form in Employee Center.
            -   The "New" button no longer appears on the Injury and illness list of a closed incident.
            -   The Injured body parts column now shows the body part names.
        -   Playbook
            -   Fixed an issue that interrupted playbook processing.
            -   You can now create actions on cases, inspections, and findings without being blocked.
        -   Security and ACLs
            -   Cleaned up conflicting access rules.
            -   Incident managers can now add injuries to open incidents, and can no longer add them to closed ones.
        -   Dashboard and metrics
            -   The "Actions by state" widget and dashboards no longer show restricted access to users who should have access.
            -   Tab counts now match the records you can see in each list.
            -   TRIR and TRIFR now calculate correctly and match the OSHA rate.
            -   Incident and observation counts in Now Mobile now reflect what you have access to.
-   **Version 13.3.5 - November 2026**
    -   Fixed:
        -   Resolved the issue where the Establishment Year field was missing after selecting New.
        -   Corrected Injury picker cards in the Health and Safety Workspace that displayed left-side body parts for right-side injuries.
        -   Resolved an issue where the People Involved related list was not populated on Health and Safety Observation records submitted through the record producer by users wit the reporter role.
-   **Version 13.3.3 - October 2026**
    -   New: Employees can view their Health and Safety incidents in EmployeeWorks. The My Requests page displays all incident records, enabling users to access details and updates for each incident directly within EmployeeWorks.
    -   Fixed:
        -   The injured person body-part labels correctly include Left/Right prefixes for symmetric body parts. Individual injury selections and data-driven side-specific values are preserved, and the body picker component no longer collapses multiple injuries to a single selection.
        -   The Employee Center bundle reliably injects a framework de-duplication guard, preventing crashes in the body picker on customer Employee Center pages.
-   **Version 13.3.2 - September 2026**

    Changed: Added support for Brazil and Australia, and removed support for Zurich.

-   **Version 13.3.1 - August 2026**
    -   New: Role-based access to Safety Knowledge Base articles. Health and Safety managers and agents can now contribute to knowledge articles in the Safety Knowledge Base, while case requestors have read-only access.
    -   Fixed: The active status of Health and Safety incident records now updates correctly when the state changes from Closed to Work in Progress.
-   **Version 13.2.2 - July 2026**
    -   Fixed:
        -   Resolved a scrolling issue in the Injury Details section that prevented the delete option for the last added injury from being reachable.
        -   Restricted work notes on Health and Safety incidents from being visible to end users.
        -   Prevented Risk Management ACLs from overriding involved party access.
        -   Corrected the body part picker so that clicking the back of the hand now selects the correct body part instead of the palm of the hand.
        -   Corrected Date of birth and Date of hire fields to populate correctly on exported OSHA 301 PDF form.
        -   Resolved a cross-scope access violation in the Attach Health and Safety Case primary record to universal request business rule that prevented the Transfer and Create Associated Ticket buttons from appearing.
        -   Enforced ACL checks on Health and Safety incident records for all applicable extension points.
-   **Version 13.2.0 - June 2026**
    -   Changed:
        -   Applied timezone-safe date and time handling to the incident Occurred\_onfield to prevent timezone conversion errors
        -   Added the ability to hide the map location search field via a system property configuration
        -   Automated candidate test cases for Incident Management
        -   Expanded domain separation test coverage for Incident Management tables
    -   Fixed:
        -   Role access issue blocking the sn\_ohs\_im.executiverole from workspace access due to unapplied conditional sys\_user\_role\_containsrecords
        -   Data update issue where the email field did not refersh when changing employee selection in the safety incident's People Involved section
        -   Injury body part picker issue incorrectly displaying injuries on the opposite side when selecting upper leg, knee, or lower leg
        -   Issues affecting the leading indicator dashboard
        -   Internationalization issue causing map-selected addresses not getting populated in correct fields under a Japanese language session
        -   Incorrect Japanese language translations
-   **Version 13.1.0 - May 2026**
    -   Changed: Replaced service\_viewerrole with cmdb\_readin sn\_ohs\_im.incident\_reader ACL.
    -   Fixed:
        -   Fixed missing H&amp;S catalog items under Safety Incident &amp; Observation in the Now Mobile app.
        -   Improved Workspace Homepage first-view performance.
        -   Fixed issue related to injury records saving under Advanced Incident on Now Mobile.
        -   Fixed saving issue with “People involved”, “Type”, and “What was observed” fields captured via Conversational AI for safety observation.
        -   Internationalization: Corrected overlapping front and back body switch arrows in Health and Safety Workspace for RTL \(Right-to-Left\) languages like Arabic.
        -   Fixed WSD dashboard location filters \(Site, Campus, Building, Floor\).
        -   Improved multiple-injuries entry flow on incidents.
-   **Version 13.0.1 - March 2026**
    -   New:
        -   Added a Conversational catalog item for reporting Health and Safety observations via a guided conversational interface.
        -   Added support for related lists in PDF mapping within the Workspace, enabling richer PDF document generation.
        -   Dashboard filters in the Workspace now apply consistently across supported metrics on each dashboard tab.
    -   Fixed:
        -   Fixes to ensure employee names are consistently carried over from the People Involved section when creating Observation cases.
        -   Resolved an issue preventing the Observation record from loading in the Health &amp; Safety Workspace.
        -   Fixed Playbook issues such as the refresh list button, unintended overwrites of the first record in a list, and an infinite loading state.
-   **Version 12.1.0 - January 2026**

    Changed: Updates to support the CSV export updates to the Health and Safety OSHA Content pack application.

-   **Version 12.0.0 - December 2025**
    -   New:
        -   Configurable fields in the injury picker.
        -   Tracking of multiple injuries per body part.
        -   Default map location setting for incidents and location search for incident maps.
        -   Enhanced PDF mapping with security, attachment controls, and choice for fillable exported PDFs.
    -   Fixed:
        -   Improved speed of meeting host search.
        -   Fixed impersonation issues for demo users.
        -   Improved accessibility for playbook steps and resizable panes.
        -   Fixed empty address fields in observations.
        -   Corrected display of tasks in People involved and Action tabs.
        -   Fixed security issues with encoded queries.
        -   Fixed missing search bars and improved heading levels for accessibility.
        -   Fixed visitor fields display on forms.
        -   Restored demo data for Health and Safety Incident Management.
        -   Updated visitor hints and geo property access.
        -   Improved translations for interface elements.
        -   Fixed comparison functions for Knowledge Base articles.
-   **Version 11.0.0 - August 2025**
    -   New:
        -   Conversational incident reporting using Now Assist AI on the Employee Center
        -   Additional incident management capabilities to Agent Mobile application
    -   Fixed:
        -   Minor i18n issues
        -   a11y issue with injured people widget
        -   Issue where injury / illness page was blank
        -   Issue with incorrect mandatory fields on injury picker on mobile
        -   Error messages shown when editing an injury/illness record
        -   Issue on Now Mobile that prevented body parts from being added on Advanced incidents
        -   Issues with incident playbook not working
        -   Issues where records would not show when clicking on dashboard metrics
        -   Issue where playbook didn't trigger for Advanced incidents coming from the Employee Center
        -   Issues with visitor lists and fields being blank in certain scenarios
        -   Issue where anonymous safety concern reports did not show up in the search
        -   Incorrect user sometimes able to delete injury/illness records
-   **Version 10.0.0 - May 2025**

    ServiceNow Health and Safety Incident Management includes Employee Center and Now Mobile based incident and observation submission tools. Employees can easily submit incident and observation reports to safety teams.Featuring a Health and Safety Workspace, safety teams can conduct investigations into safety incidents using tools like the incident playbook, injury and illness logs, root cause analysis, and corrective and preventive actions. If Critical Event Management is also installed, safety incidents can be linked to any of the emergencies that your company is managing.


**Parent Topic:**[ServiceNow Store - Health and Safety version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-health-safety.md)

