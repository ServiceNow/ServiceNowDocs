---
title: Core Business Suite Foundation for Source to Pay release notes
description: Version history for the ServiceNow Core Business Suite Foundation for Source to Pay application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-core-business-suite-foundation-source-to-pay.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Core Business version history release notes, ServiceNow Store version history release notes]
---

# Core Business Suite Foundation for Source to Pay release notes

Version history for the ServiceNow® Core Business Suite Foundation for Source to Pay application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.4.2 - December 2026**

    New: CBS Foundation for Source-to-Pay now uses Fluent syntax throughout: The repository has been fully converted from XML/Update Set format to Fluent \(@servicenow/sdk TypeScript\) syntax. All tables, business rules, script includes, ACLs, UI policies, and other artifacts retain identical behavior after conversion. The Fluent build completes successfully with no errors or warnings, and baseline validation confirms no unintended functional changes. Existing automated tests continue to pass after conversion.

-   **Version 3.3.2 - August 2026**
    -   Shipped out-of-the-box Procurement and Supplier knowledge bases.
    -   Owners and managers can be defined by the admin for the knowledge base in the Core Business Suite configuration console to ensure proper governance and content tracking.
    -   Shipped Now Assist search sources for Source to Pay for Knowledge article generation from invoice, supplier and procurement case table on the Knowledge center.
    -   Create contextually relevant articles from case tables and drive better AI-assisted content creation by enabling Knowledge Content Recommendation skill from AI skills module.
-   **Version 3.0.7 - July 2026**
    -   Supplier Collaboration Portal form redirection: Changed redirection after invoice case creation to request detail page instead of category page on Supplier Collaboration Portal
    -   Defect fix: Now Assist skills listing correction on product console for Human Resources Foundation to reflect only the skills included in Foundation
-   **Version 3.0.5 - June 2026**

    Shipped out-of-the-box assignment rules for the Core Business Suite Foundation for Source to Pay. The goal is to give S2P admins immediate visibility into existing rule configurations without manual setup, so they can review and understand which rules are active by default.

-   **Version 3.0.0 - April 2026**

    The Core Business Suite Foundation for Source to Pay provides pre-configured workflows for streamlined case and knowledge management, along with foundational AI capabilities for the Source to Pay department.


**Parent Topic:**[ServiceNow Store - Core Business version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-core-business.md)

