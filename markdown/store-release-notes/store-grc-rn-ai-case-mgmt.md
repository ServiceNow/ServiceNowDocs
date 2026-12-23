---
title: AI Case Management release notes
description: Version history for the AI Case Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-grc-rn-ai-case-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Governance, Risk, and Compliance version history release notes, ServiceNow Store version history release notes]
---

# AI Case Management release notes

Version history for the AI Case Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 23.4.0 - December 2026 \(Brazil\)**
    -   New:
        -   Converted the application code to support Fluent migration and facilitate AI-assisted development.
        -   AI Response Assist for Smart Assessment is disabled by default and no longer activates automatically during installation or upgrade. Customers can enable it through Now Assist Admin or AI Admin Hub.
        -   Other AI skills and agents will be inactive by default.
-   **Version 23.1.1 - October 2026 \(Brazil\)**

    Fixed: Handled AI case admin access issues to AI Inquiries on AI Case Management application.

-   **Version 23.0.2 - September 2026 \(Brazil\)**
    -   Changed:
        -   Smart Assessment demo templates to support the Question Bank data model, including Question Bank entity types, question-level states, cross-Question Bank imports, and Question Bank-specific category roles.
        -   This ensures shipped demo templates and data remain compatible with August 2026 initialization and upgrade scenarios.
    -   Fixed: Security fixes
-   **Version 22.5.4 - August 2026 \(Australia\)**
    -   Changed:
        -   As part of MRA Security Enhancements, Strengthened authorization validation within Multiple Record Association \(MRA\) workflows to improve security and ensure access checks are consistently enforced during record association operations
        -   Query Range ACL Enhancements. Improved application security by adding missing query range access controls and strengthening authorization checks across supported data models. This helps ensure users can access only the data they are authorized to view.
-   **Version 22.2.1 - August 2026 \(Zurich\)**
    -   Changed:
        -   As part of MRA Security Enhancements, Strengthened authorization validation within Multiple Record Association \(MRA\) workflows to improve security and ensure access checks are consistently enforced during record association operations
        -   Query Range ACL Enhancements. Improved application security by adding missing query range access controls and strengthening authorization checks across supported data models. This helps ensure users can access only the data they are authorized to view.
-   **Version 22.4.2 - July 2026 \(Australia\)**

    New: Generate responses to assessment questions based on past assessments and reference documentation on AI Case Management.

-   **Version 22.3.1 - June 2026 \(Australia\)**
    -   New: Manage Smart Assessment  templates with versioning support. Create, publish, and delete template versions to support consistent assessment governance.
    -   Changed: Standardized query range security ACLs are now applied across all tables, ensuring consistent query access for authenticated users with appropriate read permissions throughout the platform. These ACL rules are installed automatically during upgrade with no administrator action required — automated upgrade scripts handle the full transition, including detection and processing of previously customized ACLs to ensure existing configurations continue to function without interruption. If your instance includes administrator-modified query range ACLs, a post-upgrade review is recommended to confirm alignment with your intended access policies.
-   **Version 22.0.1 - March 2026**
    -   New:
        -   New anonymous reporting feature for AI cases.
        -   Support for Managed and unmanaged assets on AI cases and Inquiries.
    -   Changed: Implemented smart assessment template category changes
    -   Fixed: Fixed security and demo data issues.
-   **Version 21.1.1 - December 2025 \(Zurich\)**

    New: The new inbound email feature allows users to create AI cases and inquiries directly from email, enabling a simple and streamlined case creation experience for employees.

-   **Version 21.0.1 - August 2025**
    -   New:
        -   Use AI cases tab to monitor and manage AI case activity
            -   Access the AI cases tab in the AI Risk and Compliance workspace to gain a centralized overview of all AI assets cases and inquiries. This tab presents a structured list of records that include case details such as status, priority, owner, and timeline, enabling you to monitor their progression efﬁciently. Use this view to stay informed about ongoing investigations, follow up on pending actions, and ensure timely resolution of AI asset's issues. The tab also supports ﬁltering and sorting options, helping you prioritize cases that require immediate attention and streamline case management processes.
-   **Version 20.2.0 - June 2025**

    Fixed: Added query-range ACLs for AI Case table.

-   **Version 20.1.3 - May 2025**

    AI Case management to oversee AI asset-related inquiries and cases, enabling faster response and improved tracking.


