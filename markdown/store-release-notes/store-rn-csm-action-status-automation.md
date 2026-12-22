---
title: Action Status Automation release notes
description: Version history for the ServiceNow Action Status Automation application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-action-status-automation.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Action Status Automation release notes

Version history for the ServiceNow® Action Status Automation application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 2.2.2 - December 2026**

    In Action Status Automation v1.2.1, when Needs attention flag is already already true and another agent other than the case assignee resolved a Blocked By record, Action status was overwritten to Blocked internally, Blocked by customer, or both. Those cases then dropped out of lists and reports filtered on Needs attention. Needs attention now takes priority again, and the business rule that caused the overwrite is removed, including on upgraded instances.

-   **Version 2.2.1 - August 2026**

    This release includes an internal UI framework migration to Fluent with no functional or user-facing changes.

-   **Version 2.1.0 - June 2026**
    -   Enabled granular viewer and admin roles for Case Type features, improving access control and administrative flexibility.
    -   Security enhancements to query access controls for Action Status Automation.
-   **Version 2.0.0 - March 2026**

    The case action status feature displays the status of cases in the Case list. With this feature, customer service agents can easily identify cases that need attention.


**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

