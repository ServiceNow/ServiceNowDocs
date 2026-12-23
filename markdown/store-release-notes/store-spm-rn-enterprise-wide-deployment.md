---
title: SPM Enterprise-Wide Deployment release notes
description: Version history for the ServiceNow SPM Enterprise-Wide Deployment application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-spm-rn-enterprise-wide-deployment.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Strategic Portfolio Management version history release notes, ServiceNow Store version history release notes]
---

# SPM Enterprise-Wide Deployment release notes

Version history for the ServiceNow® SPM Enterprise-Wide Deployment application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.1.8 - December 2026**
    -   Changed:
        -   Only users with the ewd\_adminrole can create, update, or delete partitions. Users with the adminrole cannot manage partitions unless they also have the ewd\_adminrole.
        -   The Sync partition details action is now available on both partition records and the partition list, and is shown only to users with the ewd\_adminrole.
    -   Fixed:
        -   Resolved an issue where demand requesters and collaborators could not view their demands when the demands were partitioned.
        -   Resolved an issue where generative AI summarization did not work for partitioned demands.
        -   Resolved an issue where investment budget baseline records were not updated when the partition changed on a project.
        -   Resolved an issue where administrators could view all partitions in Demand Workspace when the sn\_spm\_ewd.allow\_admin\_access\_to\_all\_partitionsproperty was set to false.
-   **Version 1.1.1 - November 2026**
    -   New:
        -   Map dashboards to partitions in Demand Management to provide tailored layouts and settings for each partition. Administrators and users can view and manage dashboard-partition associations within the application.
        -   Added partition support for portfolio and project mappings in the Portfolio Project \(pm\_m2m\_portfolio\_project\) table.
        -   Users now see only the partitions they have access to when selecting from the Partition drop-down list in Demand Workspace, ensuring accurate visibility based on permissions.
-   **Version 1.1.0 - October 2026**
    -   New:
        -   Map dashboards to partitions in Demand Management to provide tailored layouts and settings for each partition. Administrators and users can view and manage dashboard-partition associations within the application.
        -   Added partition support for portfolio and project mappings in the Portfolio Project \(pm\_m2m\_portfolio\_project\) table.
        -   Users now see only the partitions they have access to when selecting from the Partition drop-down list in Demand Workspace, ensuring accurate visibility based on permissions.
-   **Version 1.0.5 - September 2026**
    -   New: Control system administrator access to data across all partitions using a system property. By default, system administrators no longer have access to all partitions.
    -   Fixed: Resolved a field visibility issue for non-admin users in the Details section of theProject Type tab.
-   **Version 1.0.3 - August 2026**

    Fixed: Resolved security vulnerabilities and minor defects.

-   **Version 1.0.1 - July 2026**

    Fixed: Resolved a dependency issue affecting system stability.

-   **Version 1.0.0 - June 2026**

    Enterprise-Wide Deployment \(EWD\) provides data partitioning capabilities for Strategic Portfolio Management \(SPM\) tables that enable organizations to separate and control record visibility across functions such as departments and business units, without requiring custom access control lists \(ACL\).


**Parent Topic:**[ServiceNow Store - Strategic Portfolio Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-itbm-highlight.md)

