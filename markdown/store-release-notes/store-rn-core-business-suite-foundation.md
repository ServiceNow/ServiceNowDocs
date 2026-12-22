---
title: Core Business Suite Foundation release notes
description: Version history for the ServiceNow Core Business Suite Foundation application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-core-business-suite-foundation.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Core Business version history release notes, ServiceNow Store version history release notes]
---

# Core Business Suite Foundation release notes

Version history for the ServiceNow® Core Business Suite Foundation application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.4.1 - December 2026**

    New: CBS Foundation is now fully converted to Fluent syntax: The CBS Foundation app has been migrated from XML/Update Set format to Fluent \(@servicenow/sdk TypeScript\), preserving all existing tables, business rules, script includes, ACLs, UI policies, and artifacts with identical behavior. The Fluent build completes successfully with no errors or warnings, and baseline validation confirms no unintended functional changes. All automated tests continue to pass after conversion.

-   **Version 3.3.2 - August 2026**
    -   Knowledge management
        -   Shipped out-of-the-box knowledge bases defined at two levels: individual business unit knowledge bases \(Human Resources, Legal, Source to Pay, Workplace Services, and Health &amp; Safety\) and a CBS aggregate knowledge base.
        -   Owners and managers can be defined by the admin in the Knowledge module for each knowledge base to ensure proper governance and content tracking.
        -   Added new AI skills module under the Platform module on Configuration console enables admins to activate knowledge-specific skills from simplified setup.
        -   Improve article optimization in terms of content quality, identification, and merging of duplicate articles to eliminate redundant content.
        -   Shipped Now Assist search sources for all the business unit for Knowledge article generation from case tables on Knowledge center.
        -   Create contextually relevant articles from case tables and drive better AI-assisted content creation by enabling Knowledge Content Recommendation skill from AI skills module.
    -   Goups for Core Business Suite: Admins can now manage access to the Core Business Suite analytics dashboard through the new Groups module under Core Business Suite module. Define which users have view and edit access by adding them to groups, providing fine-grained control over who can access reporting and metrics across your Core Business Suite implementation.
-   **Version 3.0.7 - July 2026**
    -   Defect fixes:
        -   Admin set-up​
        -   Assignment rules filter issue​: Fixed filters which were getting replicated to other assignment rules or getting completely disappeared​
        -   Now Assist skill mismatch: Now Assist skills mismatch correction on product console configuration for Human Resources, Workplace Services and Source-to-Pay​
        -   Supplier Management module issue​: Fixed supplier management breadcrumbs and cancel button for Add Suppliers, Upload supplier page​
        -   Supplier Collaboration Portal form redirection: Changed redirection after invoice case creation to request detail page instead of category page on Supplier
        -   Collaboration Portal​
            -   Health &amp; Safety form submission on Employee Center​
            -   Removed the 'Assigned to Health &amp; Safety team' message appearing after Health and Safety request creation on Employee center portal​​
-   **Version 3.0.5 - June 2026**
    -   Employee Slate is now the default experience - Core Business Suite now uses Employee Slate as the requester experience out-of -the-box, giving employees a single, consistent place to get help. Install and configure it from the CBS admin setup, with support for both Moveworks and Now Assist.
    -   Assignment rules for all business units - Route cases to the right team automatically with configurable assignment rules across HR, Legal, Finance, Source-to-Pay, Workplace Services, and Health &amp; Safety. Out-of-the-box rules are included for each business unit and can be created or edited from the CBS console.
    -   CBS Analytics Dashboard - A new dashboard gives a consolidated, cross-business-unit view of service performance, including open and unassigned cases, mean time to resolve, and self-service resolution.
-   **Version 3.0.0 - April 2026**

    The Core Business Suite Foundation provides pre-configured workflows for streamlined case and knowledge management, along with foundational AI capabilities across departments such as Human Resources, Legal, Workplace Service Delivery, Finance, Procurement, Health and Safety, Supplier Lifecycle Operations, and Accounts Payable Operations.


**Parent Topic:**[ServiceNow Store - Core Business version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-core-business.md)

