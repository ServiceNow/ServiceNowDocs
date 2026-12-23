---
title: Service Exchange - Advanced release notes
description: Version history for the ServiceNow Service Exchange - Advanced application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-industry-service-exchange-advanced.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Public Sector Industry version history release notes, ServiceNow Store version history release notes]
---

# Service Exchange - Advanced release notes

Version history for the ServiceNow® Service Exchange - Advanced application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.1.16 - December 2026**
    -   Service Exchange - Foundation — v1.1.16
        -   Changed
            -   Service Exchange apps are now inactive by default.
    -   Service Exchange - Prime — v1.1.16
        -   This release updates the application to version 1.1.16 with no functional changes.
    -   Service Exchange - Advanced — v1.1.16
        -   Changed
            -   Service Exchange apps are now inactive by default.
    -   ServiceNow Otto for Service Exchange — v1.1.15
        -   This release updates the application to version 1.1.15 with no functional changes.
    -   AI Agents for Service Exchange Provider — v1.1.15
        -   Fixed:
            -   The AI agent ran as a dynamic user with no role masking configured \(PRB2092685\)
            -   AI onboarding did not complete successfully \(PRB2100961\)
            -   The onboarding agent showed an irrelevant message when dependency issues could be resolved \(PRB2105464\)
        -   Changed: Service Exchange apps are now inactive by default.
-   **Version 1.1.14 - November 2026**
    -   Fixed:
        -   Fixed the Service Exchange Knowledge Assistant replying "Service Exchange is not installed on this instance" on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
        -   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
        -   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.
-   **Version 1.1.7 - August 2026**

    Enhancements- Renamed customer-facing "Now Assist" references to "ServiceNow Otto" throughout the app.

-   **Version 1.1.4 - July 2026**
    -   Connections tab in the Service Exchange Center: Create, view, request, and offboard provider and consumer connections from a single location in the Service Exchange Center. Search and filter connections without navigating across multiple screens.
    -   Improved consumer registration and onboarding: Onboard consumers faster with a guided, step-by-step registration experience. Upgraded consumers are automatically redirected to this experience to receive clearer progress indicators during onboarding, and actionable messaging for failure and delay scenarios, minimizing onboarding friction and support dependency.
    -   Improved FDS capabilities:
        -   Improve your connection experience, by syncing Knowledge Base articles between provider and consumer instances.
        -   Reduce data inconsistencies by maintaining sys IDs for CMDB data and dependent relationships through transform maps.
        -   Ensure CI functionality is preserved on the destination instance by choosing to automatically create CI dependency relationships when relationship data is received from the source.
        -   Improved compliance through restricted data sync from non production instances to production instances for CMDB tables.
    -   Journal Field Framework enhancements:
        -   Increase flexibility in journal data synchronization between provider and consumer instances by mapping multiple source fields to a single target journal field.
        -   Configure journal fields such of type journal\_input fields alongside journal type, ensuring all journal entries are preserved during synchronization without requiring custom scripting
    -   Group-based persona assignments for Remote Catalog: Assign Remote Catalog personas to user groups so existing group-based access management practices extend to Remote Catalog, reducing administrative effort by managing access at the group level instead of individual users.
-   **Version 1.0.2 - June 2026**
    -   Connections tab in the Service Exchange Center: Create, view, request, and offboard provider and consumer connections from a single location in the Service Exchange Center. Search and filter connections without navigating across multiple screens.
    -   Improved consumer registration and onboarding: Onboard consumers faster with a guided, step-by-step registration experience. Upgraded consumers are automatically redirected to this experience to receive clearer progress indicators during onboarding, and actionable messaging for failure and delay scenarios, minimizing onboarding friction and support dependency.
    -   Improved FDS capabilities:
        -   Improve your connection experience, by syncing Knowledge Base articles between provider and consumer instances.
        -   Reduce data inconsistencies by maintaining sys IDs for CMDB data and dependent relationships through transform maps.
        -   Ensure CI functionality is preserved on the destination instance by choosing to automatically create CI dependency relationships when relationship data is received from the source.
        -   Improved compliance through restricted data sync from non production instances to production instances for CMDB tables.
    -   Journal Field Framework enhancements:
        -   Increase flexibility in journal data synchronization between provider and consumer instances by mapping multiple source fields to a single target journal field.
        -   Configure journal fields such of type journal\_input fields alongside journal type, ensuring all journal entries are preserved during synchronization without requiring custom scripting
    -   Group-based persona assignments for Remote Catalog: Assign Remote Catalog personas to user groups so existing group-based access management practices extend to Remote Catalog, reducing administrative effort by managing access at the group level instead of individual users.
-   **Version 1.0.1 - April 2026**

    Service Exchange Onboarding introduces AI Agents that streamline the initiation of the registration process by automating the creation of Consumer Registration tasks, monitoring for issues, and guiding administrators through remediation if any are found. This reduces manual effort, improves accuracy, and enhances the onboarding experience.


**Parent Topic:**[ServiceNow Store - Public Sector Industry version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-public-sector-highlight.md)

