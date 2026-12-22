---
title: Retail Playbook for Store Plan release notes
description: Version history for the ServiceNow Retail Playbook for Store Plan application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-industry-retail-playbook-store-plan.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Retail version history release notes, ServiceNow Store version history release notes]
---

# Retail Playbook for Store Plan release notes

Version history for the ServiceNow® Retail Playbook for Store Plan application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 4.1.2 - December 2026 \(Brazil\)**
    -   Fixed an issue where an already-added store remained selectable \(and showed an incorrect message when re-added\).
    -   Questionnaire templates are now filtered by type when creating a store plan.
-   **Version 4.0.5 - December 2026 \(Brazil\)**

    Fixed: Dependency structure

-   **Version 3.6.3 - December 2026 \(Australia\)**
    -   Changed:
        -   When adding stores from the Review step of the HQ Communications playbook, the store picker now shows only stores within the user's hierarchy and of the store subtype, and no longer offers stores already linked to the template item.
        -   The questionnaire option on template items is now shown whenever the case type is a task-based record, regardless of whether the user has read access to questionnaire templates. Creating a questionnaire still requires create access.
-   **Version 4.1.0 - October 2026 \(Brazil\)**
    -   New
        -   New cases and HQ task created from the Store Plan will populate Template item and Template execution columns.
        -   Changes done for populating the Schedule\_Occurrence column on Cases
        -   Retail organization pickers in the store plan playbook are now filtered by the user's hierarchy and organization subtype, so users only see stores within their own branch.
        -   Activity definitions within the app now support HTML-type fields.
        -   Activity definitions within the app now support form section labels.
    -   Changed: New cases created from the Store Plan will no longer populate the Origin field.
    -   Fixed: Store Plan Playbook now correctly creates the Work Plan record on the PWM Activity Definition when "Save and Continue" is selected.
-   **Version 3.6.1 - October 2026 \(Australia\)**
    -   New
        -   Retail organization pickers in the store plan playbook are now filtered by the user's hierarchy and organization subtype, so users only see stores within their own branch.
        -   Activity definitions within the app now support HTML-type fields.
        -   Activity definitions within the app now support form section labels.
-   **Version 4.0.3 - September 2026 \(Brazil\)**

    New: Java 21 compatibility

-   **Version 3.6.0 - September 2026 \(Australia\)**
    -   New:
        -   New cases and HQ task created from the Store Plan will populate Template Item and Template Execution columns.
        -   Changes done for populating the schedule\_occurrence column on Cases
    -   Changed: New cases created from the Store Plan will no longer populate the Origin field.
-   **Version 3.5.2 - August 2026**

    Fixed: Store Plan Playbook now correctly creates the Work Plan record on the PWM Activity Definition when "Save and Continue" is selected.

-   **Version 3.3.1 - August 2026 \(Zurich\)**

    Fixed: Store Plan Playbook now correctly creates the Work Plan record on the PWM Activity Definition when "Save and Continue" is selected.

-   **Version 3.4.0 - June 2026**
    -   New:
        -   Integrating questionnaire results UIB page opened via related list query.
        -   Demo data for Store Plan Authoring and Tracking workflows included.
-   **Version 3.3.0 - June 2026 \(Zurich\)**
    -   New:
        -   Integrating questionnaire results UI Builder \(UIB\) page opened via related list query.
        -   Demo data for Store Plan Authoring and Tracking workflows included.
-   **Version 3.0.0 - May 2026**

    New: Added demo data for published HQ Communications store plan

-   **Version 2.2.0 - May 2026 \(Zurich\)**

    New: Added demo data for the published HQ Communication store plan

-   **Version 2.1.1 - April 2026**

    Fixed: Resolved issue with the cancel button in the Plan Summary schedule during HQ Communications playbook configuration.

-   **Version 2.0.1 - April 2026 \(Zurich\)**

    Fixed: Resolved issue with the cancel button in the Plan Summary schedule during HQ communications playbook configuration.

-   **Version 2.1.0 - March 2026**

    The retail playbook for store plan enables HQ and regional managers to easily create structured operational plans with tasks and cases, linked to store locations and schedules.


**Parent Topic:**[ServiceNow Store - Retail version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-retail.md)

