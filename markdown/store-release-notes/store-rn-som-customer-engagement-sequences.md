---
title: Customer Engagement Sequences release notes
description: Version history for the Customer Engagement Sequences application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-som-customer-engagement-sequences.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Sales Customer Relationship Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Engagement Sequences release notes

Version history for the Customer Engagement Sequences application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.3.8 - December 2026**
    -   New: There are no new features in this release.
    -   Changed:
        -   Clearer error messages when creating a sequence. If a sequence process can't be created, users now see a plain, friendly error message instead of raw internal error text.
        -   More reliable Sequence workspace behavior. Several workspace scripts now handle edge cases more consistently. For example, the playbook activity picker now gets an empty result instead of an undefined value when no playbook matches the current context.
    -   Fixed:
        -   Opening a Sequence Task record from Sequence → Details → Sequence Tasks and switching to the Sequence Steps tab showed "Access Denied" in the header instead of the Sequence Task number. The tab now shows the Sequence Task number and the expected steps. Users who don't have access to the page see an error message instead.
        -   Sequence Steps record had no title. The header is now filled in from the record's Sequence field, using the CRM Workspace header configuration.
        -   Minor security, performance fixes.
-   **Version 2.3.1 - September 2026**
    -   New: Demo data for email-based sequences, giving teams a ready-made path to test and demo email engagement without building one from scratch.
    -   Fixed: Minor defects.
-   **Version 2.2.0 - June 2026**

    Fixed: Enhanced security by introducing non-glide Query Range ACLs.

-   **Version 2.1.0 - April 2026**

    Fixed: Enhancements aimed at improving the calling experience from the playbook callback activity during runtime.

-   **Version 2.0.1 - December 2025**
    -   New:
        -   Add multi-trigger sequences with decision branches between stages.
        -   Leverage schedule call activity for structured telesales workflows within sequences.
        -   Enable click-to-call integration with platforms like Amazon Connect on sequences call activity.
        -   Implement granular role framework for sequence admins, writers, executors, and readers.
        -   Enforce runtime permissions for fine-grained access control of sequences.
-   **Version 1.0.0 - August 2025**

    Customer Engagement Sequences application automates personalized outreach and follow-up activities to engage customers throughout their entire lifecycle.


**Parent Topic:**[ServiceNow Store - Sales Customer Relationship Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-sales-order-management-highlights.md)

