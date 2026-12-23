---
title: Retail In-Store Operations release notes
description: Version history for the Retail In-Store Operations application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-retail-in-store-ops.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Retail version history release notes, ServiceNow Store version history release notes]
---

# Retail In-Store Operations release notes

Version history for the Retail In-Store Operations application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 5.1.2 - December 2026 \(Brazil\)**
    -   Improved store plan execution performance -- task creation no longer blocks on synchronous work-order creation \(up to ~8x faster per case\).
    -   Fixed a padding/alignment issue on the Save and Continue buttons in the HQ communications playbook.
    -   Fixed inconsistent asterisk sizing and an incorrect store auto-population issue on the ad-hoc case creation form in Retail Mobile.
    -   Questionnaire templates are now filtered by type when creating a store plan.
-   **Version 4.12.2 - December 2026 \(Australia\)**
    -   Changed:
        -   On the Report an Issue form \(for example from RSM Mobile\), the Store field is now pre-filled when the user has exactly one store. Users with several stores still choose one.
        -   Qualifying the work order for an in-store task now runs asynchronously, so saving the task is no longer held up by it. It also no longer fails when the task's parent is missing or isn't a work order.
-   **Version 5.1.0 - October 2026 \(Brazil\)**
    -   Changed
        -   Changes have been made to replace usage of the “Origin” field with the new “Template item” field.
        -   Moved the "My Work" screen segment to Retail Mobile. Original sysid retained to preserve any customer changes.
        -   Added support for  Ad-hoc case and task creation via RSM Mobile \(Report an Issue\)
        -   Fulfilment via RSM Mobile and Retail Service Portal for both plan-based with embedded questionnaires \(in-store plan\) and ad-hoc cases/tasks
-   **Version 5.0.6 - September 2026 \(Brazil\)**

    New: Java 21 compatibility

-   **Version 4.12.0 - September 2026 \(Australia\)**
    -   Changed:
        -   Changes have been made to replace usage of the “Origin” field with the new “Template item” field.
        -   Moved the "My Work" screen segment to Retail Mobile. Original sysid retained to preserve any customer changes.
-   **Version 4.10.1 - August 2026**
    -   Changes:
        -   Added support for  Ad-hoc case and task creation via RSM Mobile \(Report an Issue\)
        -   Fulfilment via RSM Mobile and Retail Service Portal for both plan-based with embedded questionnaires \(in-store plan\) and ad-hoc cases/tasks
-   **Version 4.9.1 - July 2026**

    Changed: Support for now-sdk APIs is enabled.

-   **Version 4.8.0 - June 2026**
    -   New:
        -   Case type standardizes the reporting, tracking, and resolution of in-store issues with structured task assignments, reducing time to resolution.
        -   View Store Case page with tabbed layout and task view.
        -   Store case state management, details, and field updates.
        -   HQ task state management from the store view.
-   **Version 4.7.0 - June 2026 \(Zurich\)**
    -   Fixed:
        -   Case type standardizes the reporting, tracking, and resolution of in-store issues with structured task assignments, reducing time to resolution.
        -   Updated the View Store Case page with a tabbed layout and task view.
        -   Improved store case state management, details, and field updates.
        -   Enabled HQ task state management from the store view.
-   **Version 4.2.0 - May 2026**

    New: Added capability to track the status of individual store tasks within each store case on the workspace

-   **Version 3.4.0 - May 2026 \(Zurich\)**

    New: Added capability to track the status of individual store tasks within each store case on the workspace

-   **Version 3.1.0 - March 2026 \(Australia\)**

    New: Store associates and managers will have the ability to fulfil the store cases and tasks generated from store plans.

-   **Version 3.0.0 - March 2026 \(Zurich\)**

    New: Store associates and managers will have the ability to fulfil the store cases and tasks generated from store plans.

-   **Version 2.1.0 - August 2025**

    The Retail In-store Operations application allows store team members to report and track in-store operational issues, whether for routine or cyclical demands. This ensures that issues are documented and monitored for consistent execution and support.


**Parent Topic:**[ServiceNow Store - Retail version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-retail.md)

