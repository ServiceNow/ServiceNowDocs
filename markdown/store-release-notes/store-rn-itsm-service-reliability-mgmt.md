---
title: Service Reliability Management release notes
description: Version history for the ITSM Service Reliability Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-itsm-service-reliability-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - IT Service Management version history release notes, ServiceNow Store version history release notes]
---

# Service Reliability Management release notes

Version history for the ITSM Service Reliability Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 7.4.2 - December 2026**

    Fixed issues: Alert processing no longer causes memory exhaustion on heavily connected CIs: Updating many alerts at once on a CI with a very large number of relationships could exhaust instance memory and block processing. Service metrics are now marked stale efficiently, so performance stays stable regardless of how many relationships a CI has.

-   **Version 7.3.1 - October 2026**
    -   Changed: Improved alert visibility by including alerts from related configuration items in the alert count for technology management services.
    -   Fixed: Adjusted SRM access controls to maintain access granted outside SRM.
-   **Version 7.2.1 - September 2026**

    Changed: Service Reliability Management now leverages ServiceNow Fluent, enabling faster development and simpler maintenance through code-based application definition.

-   **Version 7.1.1 - August 2026**
    -   Changed:
        -   Access Control List \(ACL\) queries now enforce stricter validation to prevent unauthorized data access.
        -   User interface accessibility has been improved to meet Web Content Accessibility Guidelines \(WCAG\) 2.2 AA standards.
-   **Version 7.0.0 - June 2026**
    -   Fixed:
        -   Hardened Access Control List \(ACL\) query security.
        -   Improved accessibility with Web Content Accessibility Guidelines \(WCAG\) 2.2 AA.
-   **Version 6.6.2 - May 2026**

    Changed: Version Upgrade to match dependent applications

-   **Version 6.6.1 - March 2026**

    New: Supporting changes for autonomous SLO creation for SRM services

-   **Version 6.5.1 - December 2025**
    -   New: Remove unneeded services from the SRM scope and retire the associated SLOs, keeping your monitoring data relevant.
    -   Fixed: Fixed ability to save notification destination fixes on the Teams page.
-   **Version 6.3.2 - June 2025**

    Fixed: State handling in service checklist guide and Dynamic CI Group linkage for application services.

-   **Version 6.1.4 - June 2025 \(Xanadu\)**

    Fixed: Data mapping box incorrectly showing 'Pending' status after completion.

-   **Version 6.3.1 - May 2025**

    Changed: Standardized integrations through the adoption of AIOps Integration Launchpad

-   **Version 6.2.0 - February 2025**
    -   New:
        -   Added support for Technical Service Offerings in SRM.
        -   Introduced SLO-based change approval policies.
    -   Changed:
        -   Replaced the Alerts tab with Express List in SRM.
        -   Implemented unique naming conventions for edited SLOs.
-   **Version 6.1.3 - February 2025**
    -   Fixed: Access Control List \(ACL\) fixes
    -   New: Updates on the Service overview page
-   **Version 6.1.0 - November 2024**
    -   Fixed:
        -   Incident access via Additional Assignee
        -   Service Checklist Guide addressing broken links and status updates
        -   ACLs and localization issues
-   **Version 6.0.1 - September 2024**

    Fixed: Addressed a configuration issue in scheduled jobs to allow more control over SRM jobs execution.

-   **Version 6.0.0 - August 2024**
    -   New: Support for Tag-based Application services \(min requirement WP6\)
    -   Fixed: Incident Access and Worknotes Visibility \(min requirement WP6\)
-   **Version 4.2.0 - February 2024**

    For ServiceNow customers with teams modernizing into, or already practicing Site Reliability Engineering, the SRM app provides a self serve, guided experience for on-call teams to autonomously manage the health of their technical services using SRE. The experience is built using the Service Operations Workspace application and combines ITOM &amp; ITSM capabilities into a single service operations workflow. Key capabilities include team based access, self serve, on-call scheduling and service level objectives.


