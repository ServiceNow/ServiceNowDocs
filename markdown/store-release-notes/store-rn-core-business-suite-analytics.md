---
title: Core Business Suite Analytics release notes
description: Version history for the ServiceNow Core Business Suite Analytics application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-core-business-suite-analytics.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Core Business version history release notes, ServiceNow Store version history release notes]
---

# Core Business Suite Analytics release notes

Version history for the ServiceNow® Core Business Suite Analytics application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.4.1 - December 2026**
    -   New: CBS Analytics is now fully converted to Fluent syntax: The CBS Analytics application has been migrated from XML/Update Set format to Fluent TypeScript definitions, preserving all existing tables, business rules, script includes, ACLs, UI policies, and other artifacts with identical behavior. The Fluent build completes successfully, and baseline validation confirms no unintended functional changes.
    -   Changed: Conversion pipeline improvements ensure complete data fidelity: The Fluent conversion process has been updated to address previously unconverted XML records and restore data that was silently deleted, ensuring all supported records are accurately represented and build verification passes.
-   **Version 3.3.1 - August 2026**
    -   Introduced Goups under the Core Business Suite module in the Configuration Console.
    -   Admins can now manage access to the Core Business Suite analytics dashboard through the new Groups module under Core Business Suite module.
    -   Define which users have view and edit access by adding them to the groups, providing granular control over who can access reporting and metrics across your Core Business Suite implementation.
-   **Version 3.1.0 - June 2026**

    Core Business Suite Analytics gives a consolidated dashboard, cross-business-unit view of service performance- including open and unassigned cases, mean time to resolve, and self-service resolution.


**Parent Topic:**[ServiceNow Store - Core Business version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-core-business.md)

