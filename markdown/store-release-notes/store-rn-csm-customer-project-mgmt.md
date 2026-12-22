---
title: Customer Project Management release notes
description: Version history for the ServiceNow Customer Project Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-customer-project-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Project Management release notes

Version history for the ServiceNow® Customer Project Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 2.3.1 - December 2026**

    Addressed issues in Customer Project Management related to unauthorized project access and case creation, Guided Setup documentation links and flow configurations, and localization.

-   **Version 2.3.0 - September 2026**
    -   Changed:
        -   Field-Level Access for Store Users
            -   Store stakeholders and managers can now view and edit Assigned To, Assignment Group, and Priority fields on customer-visible project tasks
    -   Fixed:
        -   Security Fix
            -   Fixed unauthorized access vulnerability in Customer Project utilities by enforcing execute ACLs on GlideAjax calls
-   **Version 2.2.0 - July 2026**

    Changed: Added sn\_csm\_ppm.project\_task\_writer​ role that gives read/write access to customer project tasks.

-   **Version 2.1.0 - June 2026**

    Non-Glide Cobalt Raven ACLs for Customer Project Management - Security enhancements to query access controls for Case lines and workflows.

-   **Version 2.0.0 - March 2026**
    -   No new features have been delivered; migrated the application from family to store. Integrate Customer Service Management with the Project Portfolio Management application. This integration enables customers to manage complex projects with multiple tasks and provide end users with visibility into these projects.
    -   Customer Service Management provides an integration with the ServiceNow PPM Standard application, earlier known as Project Portfolio Suite with Financials.
    -   Customers can use this integration to create projects and project tasks for their customer accounts. Customers can also provide end users with visibility into their projects and tasks from the Customer Service Portal and enable them to request additional actions.

**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

