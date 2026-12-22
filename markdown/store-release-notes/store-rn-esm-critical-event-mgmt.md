---
title: Critical Event Management release notes
description: Version history for the Critical Event Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-esm-critical-event-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Health and Safety version history release notes, ServiceNow Store - Employee Service Management version history release notes, ServiceNow Store version history release notes]
---

# Critical Event Management release notes

Version history for the Critical Event Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.2.7 - December 2026**
    -   Fixed:
        -   Opening an emergency on the Critical Event Management portal before selecting an impacted person no longer causes an error. The User Profile panel now appears once you select a person.
        -   On the Impacted people tab of an active critical event, the Accounted, Need help, and Unknown scores now update as soon as you mark a person, with no need to reload the form.
-   **Version 1.2.6 - November 2026**
    -   Fixed:
        -   The Total Impacted list and loading bar no longer stop responding during impact calculations.
        -   Child critical events can no longer be added to closed Critical Event Management \(CEM\) records. The workflow enforces proper event closure.
        -   TheCompose button on the CEM Playbook tab now shows its label instead of “undefined.”
        -   TheView all button now opens the correct tab.
        -   Resolved accessibility issues.
-   **Version 1.2.5 - July 2026**
    -   Fixed:
        -   Hardcoded strings in the Critical Event Management dashboard within the Health and Safety Workspace were not displaying correctly in non-English locales.
        -   A "Do not show again" checkbox was missing from the "Need Help" popup.
        -   A duplicate Properties option appeared in the application properties configuration.
        -   The Total Impacted list and loading bar intermittently became stuck.
        -   Child critical events could be added to closed Critical Event Management records.
-   **Version 1.2.3 - June 2026**
    -   Fixed:
        -   Fixed an issue where the Health and Safety workspace failed to load impacted people when adding new impacted people to a critical event
        -   Fixed non-standard search popups in forms that had accessibility issues
        -   Fixed missing dialog titles for the Manage Recipients and New Communications popup dialogs
        -   Improved accessibility for the Notification Center component
        -   Fixed an issue where the critical event record number was being skipped due to duplicate form controllers on the Critical Event record
-   **Version 1.2.0 - December 2025**
    -   Fixed:
        -   Issues with loading impacted people
        -   Issue with read only fields
-   **Version 1.1.0 - October 2025**
    -   New: System property to disable the CEM playbook.
    -   Fixed: Various performance improvements.
-   **Version 1.0.3 - August 2025**

    Fixed: ACL mismatch between application and documentation

-   **Version 1.0.1 - May 2025**
    -   Fixed:
        -   CEM Knowledge base update related to Workflow migration to Zurich
        -   Two playbook steps refactored to correct minor issue
        -   Accessibility issue fixed related to single score widget
        -   UI adjustment for dark theme
-   **Version 1.0.0 - November 2024**
    -   ServiceNow Critical Event Management will be integrated into the Health and Safety Workspace, enabling teams to capture, triage, and manage emergencies that could affect employee well-being at the workplace. With Critical Event Management, companies are equipped with the essential tools to communicate effectively with employees during emergencies and provide timely assistance to those in need.
    -   Employees can quickly report potential emergencies to safety teams using Employee Center and Now Mobile, offering intuitive submission tools. Additionally, employees have access to a rich library of self-service capabilities designed to enhance workplace safety and provide peace of mind.
    -   On-ground responders are empowered with a streamlined digital experience to help them manage emergencies efficiently. They can conduct roll calls at muster points to ensure the safety and accountability of employees impacted by an emergency.

