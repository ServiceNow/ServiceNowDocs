---
title: Service Exchange - Foundation release notes
description: Version history for the ServiceNow Service Exchange - Foundation application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-manufacturing-service-exchange-foundation.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Manufacturing version history release notes, ServiceNow Store version history release notes]
---

# Service Exchange - Foundation release notes

Version history for the ServiceNow® Service Exchange - Foundation application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.1.16 - December 2026**
    -   Service Exchange - Foundation — v1.1.16
        -   Changed: Service Exchange apps are now inactive by default.
    -   Service Exchange - Prime — v1.1.16
        -   This release updates the application to version 1.1.16 with no functional changes.
    -   Service Exchange - Advanced — v1.1.16
        -   Changed
            -   Service Exchange apps are now inactive by default.
    -   ServiceNow Otto for Service Exchange — v1.1.15
        -   This release updates the application to version 1.1.15 with no functional changes.
    -   AI Agents for Service Exchange Provider — v1.1.15
        -   Fixed
            -   The AI agent ran as a dynamic user with no role masking configured \(PRB2092685\)
            -   AI onboarding did not complete successfully \(PRB2100961\)
            -   The onboarding agent showed an irrelevant message when dependency issues could be resolved \(PRB2105464\)
        -   Changed
            -   Service Exchange apps are now inactive by default.
-   **Version 1.1.14 - November 2026**
    -   Fixed:
        -   Fixed the Service Exchange Knowledge Assistant replying "Service Exchange is not installed on this instance" on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
        -   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
        -   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.
-   **Version 1.1.7 - August 2026**

    Renamed customer-facing "Now Assist" references to "ServiceNow Otto" throughout the app.

-   **Version 1.1.4 - July 2026**
    -   New:
        -   Added a new Knowledge Assist experience: admins and agents can now ask questions about Service Exchange directly from the Now Assist panel and get answers grounded in official documentation and support content, with source links included.
        -   Answers are scoped to your currently installed app version and limited to information you're permitted to access in your instance, the assistant never fabricates information outside of what's documented.
-   **Version 1.0.2 - June 2026**

    Transform Mapping Assist drastically reduces the time and effort required to define and maintain transform mapping rules. By leveraging AI, it automatically generates transform line records and aligns provider and consumer values, accelerating onboarding and reducing errors.


**Parent Topic:**[ServiceNow Store - Manufacturing version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-manufacturing-highlights.md)

