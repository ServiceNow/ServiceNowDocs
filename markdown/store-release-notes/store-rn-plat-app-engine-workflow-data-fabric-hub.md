---
title: Workflow Data Fabric Hub release notes
description: Version history for the Workflow Data Fabric Hub application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-plat-app-engine-workflow-data-fabric-hub.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Workflow Data Fabric version history release notes, ServiceNow Store version history release notes]
---

# Workflow Data Fabric Hub release notes

Version history for the Workflow Data Fabric Hub application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 4.0.5 - December 2026 \(Australia, Brazil\)**
    -   Fixed problems
        -   Admins no longer get an intermittent "To create a data fabric table in the global scope, you need admin permissions" error in Data assets.
        -   Fixed the issue that caused "Transaction cancelled: maximum execution time exceeded" errors.
        -   Improved input validation on the Zero Copy Connector connection form.
        -   When a refresh fails, the generated error message provides specific information on what went wrong.
        -   Connector cards provide explanation on what the REST tag means.
    -   Security
        -   Strengthened access controls for connector operations and connector configuration records.
-   **Version 4.0.3 - September 2026 \(Australia, Brazil\)**
    -   Add support for Rest based Connector Zero copy connectors \[Family release changes available in AP6, Brazil\]
    -   Add support for personal auth for Zero copy connectors \[Family release changes available in AP6, Brazil\]
-   **Version 3.3.2 - September 2026 \(Australia\)**
    -   A new Preview status label on connectors that indicates these connectors are approved but not yet fully compliant, enabling phased launches and future-proof connector management.
    -   The Zero Copy Connectors application introduces an AI-Native SKU and splits into Foundation and Advanced tiers for clearer, modular packaging.
-   **Version 3.2.2 - August 2026**

    Removed Now Assist dependency so the ZCC Hub UI App doesn't need a license.

-   **Version 3.2.0 - July 2026**

    Fixed: A performance issue that occurred when a large number of schemas and tables were retrieved and rendered in the UI.

-   **Version 2.2.2 - July 2026**

    Fixed: A performance issue that occurred when a large number of schemas and tables were retrieved and rendered in the UI.

-   **Version 3.1.0 - April 2026**

    Australia - Patch1 Compatible release.

-   **Version 3.0.1 - March 2026**

    Australia Compatible Release

-   **Version 2.2.1 - January 2026**

    Zurich Patch 4 and higher.

-   **Version 2.1.0 - October 2025**

    This patch release includes the following key fixes:

    -   Fixed an issue where references for cdata-end="216" data-start="211"&gt;INT and data-end="229" data-start="221"&gt;BIGINT column types were lost when editing a data fabric table.
    -   Addressed missing translations on the Access Control tab to ensure consistent localization.
-   **Version 2.0.1 - August 2025**
    -   Workflow Data Fabric Hub unifies business and technology data from multiple sources, enabling centralized, real-time access to your enterprise data without copying it to your instance.
        -   Create data fabric tables for flexible data sources from zero copy connections and local data.
        -   Retrieve data from external sources in real-time without copying any data to your instance using zero copy connections.
        -   Fuel AI agents and workflows on the ServiceNow AI Platform with external data using data fabric tables.
        -   Provide data to AI-powered features on the ServiceNow AI Platform, expand workflow automation, and enrich metrics and analytics with enterprise data.
-   **Version 1.1.0 - October 2025**

    This patch release includes the following key fix:

    -   Fixed an issue where references for code data-end=""216"" data-start=""211""&gt;INT and data-end=""229"" data-start=""221""&gt;BIGINT column types were lost when editing a data fabric table.

**Parent Topic:**[ServiceNow Store - Workflow Data Fabric version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-workflow-data-fabric-highlights.md)

