---
title: Data Product release notes
description: Version history for the ServiceNow Data Product application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-wdf-rn-data-product.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Workflow Data Fabric version history release notes, ServiceNow Store version history release notes]
---

# Data Product release notes

Version history for the ServiceNow® Data Product application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.3.0 - December 2026**
    -   Fixed join queries in global scope returning empty results.
    -   Fixed issue where data interface access requests were assigned to wrong groups
    -   Locked downstream steps until join/union selection is made for multi-source flows.
    -   Removed invalid and inactive connections from the connection picker.
    -   Added loading state to Review page Save button to prevent duplicate submissions.
    -   Improved preview error messaging when refreshing on Connect &amp; Verify and Review pages.
-   **Version 1.2.9 - September 2026**
    -   Fixed join queries in global scope returning empty results.
    -   Fixed issue where data interface access requests were assigned to wrong groups
    -   Locked downstream steps until join/union selection is made for multi-source flows.
    -   Removed invalid and inactive connections from the connection picker.
    -   Added loading state to Review page Save button to prevent duplicate submissions.
    -   Improved preview error messaging when refreshing on Connect &amp; Verify and Review pages.
-   **Version 1.1.7 - August 2026**
    -   Enhanced the Data Interface form with improved usability and stability:
        -   Fixed generic UI issues on the Data Interface form for better user experience.
        -   Resolved scope validation during interface editing to ensure drafts are created in the correct session context.
        -   Improved source table catalog filtering to exclude internal tables from selection.
        -   Enhanced the Edit Data Interface workflow for seamless updates.
        -   Fixed rendering issues on the Define Target Table and column selection pages.
        -   Addressed table name overflow issues that could cause display errors.
        -   Improved dropdown population on subsequent edits to ensure selectors load correctly.
        -   Refined the Interface Details page to accurately reflect interface metadata.
-   **Version 1.1.3 - July 2026**
    -   Data Interface Creation &amp; Editing:
        -   Fixed an issue that prevented users from creating a Data Interface in the global scope.
        -   Resolved a broken edit flow that occurred when a user landed directly on the Define Target Table tab instead of stepping through the edit sequence in order.
        -   Addressed multiple issues on the Define Target Table step.
        -   Fixed interface corruption when adding a translated field, which previously caused the interface to show 0 fields with no error surfaced to the user.
    -   Permissions &amp; Data Product Connectivity
        -   Resolved scope, permissions, and role-related issues.
        -   Fixed a Data Product connect-and-verify issue.
    -   Error Handling: Replaced a generic HTTP 500 response with a proper, user-facing error message.
    -   UI/Styling: Corrected CSS styling issues on the review and source tables.
-   **Version 1.1.1 - June 2026**
    -   Data Interface editing is now available: Added full edit capabilities for published Data Interfaces, enabling modifications without recreating the interface.
    -   Supported changes include:
        -   -   Updating interface labels
-   Adding or removing source tables
-   Changing combination methods \(single table, JOIN, or UNION\)
-   Updating target field types and labels for existing columns
-   Adding new target columnsInterface names and existing target field names remain immutable to preserve stable contracts for downstream consumers. The Review Changes modal displays pending edits before save, with transactional application ensuring the interface returns to its last published state if any step fails.
-   **Version 1.0.9 - May 2026**
    -   This release introduces the first GA version of Workflow Data Fabric Data Products and Data Interfaces, enabling the following core capabilities:
        -   Dependencies, Installation, and Licensing
        -   Dependencies: Requires Zero Copy Connector Hub, Zero Copy Connectors, and ServiceNow Data Catalog store applications. These apps will automatically get installed as a result of installing Data Product app.
        -   Installation: Supported on instances running Australia Patch 1 or higher
        -   Licensing: Free to use in sub-production and development instances. Requires Workflow Data Fabric \(WDF\) Foundation or Advanced SKUs for production use
        -   Pre-requisite: For subproduction environments, please ensure AI Search is activated by following the instructions
        -   Features:
            -   Catalog-First Authoring Experience
                -   Discover and onboard data assets through Data Catalog
                -   Create Data Interfaces and Data Products directly from catalog assets
                -   Improve reuse and reduce duplication of data efforts
                -   Schema mappings and transformations during authoring\(coming soon\)
            -   Data Interfaces \(Stable Data Contracts\)
                -   Define durable, schema-based interfaces for consistent data access
                -   Support multi-source composition \(e.g., unions, joins via DBViews\)
                -   Provide a consistent access layer for analytics, workflows, and AI
                -   Late binding to underlying sources with backward-compatible schema evolution\(coming soon\)
            -   Data Products \(Governed Data Assets\)
                -   Create reusable, business-aligned data entities built on Data Interfaces
                -   Package, govern, and manage data with ownership, lifecycle, and metadata
                -   Enable discovery and consumption via Data Catalog
            -   Governance and Access Control
                -   Integrate with ServiceNow ACL and role-based access control
                -   Enable controlled, request-based access via catalog workflows
                -   Ensure governed exposure of underlying data assets
            -   Zero-Copy Data Access
                -   Access external data in place without replication using federated queries
                -   Support sources such as Snowflake, Databricks, and native ServiceNow data
                -   Optimize performance through pushdown query execution
                -   Enable near-real-time data access
-   **Version 1.0.8 - May 2026**
    -   Create governed, reusable data products with stable data interfaces that unify data across systems—so teams can discover, access, and act on trusted data without moving it.
    -   Business-entity–centric packaging \(Customer360, Billing, etc.\)
        -   Reusable, discoverable assets in the data catalog
        -   Clear ownership &amp; lifecycle management
        -   Multi-source composition \(external + ServiceNow + derived\)
        -   Interface-driven access \(no direct table coupling\)

**Parent Topic:**[ServiceNow Store - Workflow Data Fabric version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-workflow-data-fabric-highlights.md)

