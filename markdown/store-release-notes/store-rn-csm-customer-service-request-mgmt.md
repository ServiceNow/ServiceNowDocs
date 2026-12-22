---
title: Customer Service with Request Management release notes
description: Version history for the ServiceNow Customer Service with Request Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-customer-service-request-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Customer Service with Request Management release notes

Version history for the ServiceNow® Customer Service with Request Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 2.2.2 - December 2026**

    Customer Service with IT Request Management v1.2.1 includes the following fixes. When a request linked to a case changes state automatically, for example through catalog auto-approval, the work note on the case is now written in the case opener's preferred language. Before, it was always in English, regardless of the user's language: the journal entry fields could exist in two languages. If a note has no translation, it falls back to the session language. State changes that agents make in the UI aren't affected. The ATF test "Manager creating request OBO customer from CSM portal" also failed because it entered a "When do you need it by?" date past the field's supported range. It now uses a date within that range and passes.

-   **Version 2.2.1 - September 2026**

    Changed: Internal framework update with no customer-facing changes.

-   **Version 2.1.0 - April 2026**

    Fixed: Demo data fix.

-   **Version 2.0.0 - March 2026**

    Customer Service with Request Management provides an integration between Customer Service Management and the Request Management application. Enables users to create request records from a Customer Service case.


**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

