---
title: CRM Outlook Add-in release notes
description: Version history for the ServiceNow CRM Outlook Add-in application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-som-crm-outlook-add-in.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 2
breadcrumb: [ServiceNow Store - Sales Customer Relationship Management version history release notes, ServiceNow Store version history release notes]
---

# CRM Outlook Add-in release notes

Version history for the ServiceNow® CRM Outlook Add-in application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.3.0 - December 2026**
    -   New: Log out of the Outlook add-in. The header user menu now has a Logout option. Selecting it shows a "Logging out..." loader, clears the stored sign-in token, ends the session, and closes the add-in pane. The next time the user opens the add-in, they must sign in again. Before this, the only ways to switch accounts were clearing browser storage or signing out of Outlook. If logout fails, the add-in shows "Unable to log out. Please close the add-in and try again."
    -   Changed:
        -   Success messages close on their own. Success notifications now dismiss automatically after about 5 seconds. This covers associating an email with an Account, Contact, Lead, or Opportunity, and the Verify Email Association flow. It matches the existing auto-association message on the Home screen. Users can still close a notification by hand, and error notifications haven't changed.
        -   Record cards show record type labels. Each record card now shows a highlighted label for its record type, such as Lead or Contact, in place of plain text.
    -   Fixed:
        -   Users with the lead\_viewer or opportunity\_viewer role saw a blank screen instead of the add-in page. Appropriate errors are now shown.
        -   The Create Lead screen had issues that didn't match the design reference: extra left padding on the back button, uneven spacing, and too much scroll area with empty space at the bottom.
        -   Spacing in the Welcome Banner and around tabs and cards didn't match the design reference.
        -   Failed email record updates could be reported as successful. The add-in now checks each update and reports a failure when one occurs.
    -   Removed: Staging email core code and related promotion rules have been removed from the Outlook add-in. The add-in no longer includes staging email functionality or associated support for promotion rules. The CRM touchpoint plugin is now included.
-   **Version 1.2.1 - September 2026**
    -   Changed: The Microsoft Outlook add-in now handles edge cases more gracefully. For example, the add-in provides clearer experience and next steps when no matching records are found or when the user lacks permission to view an associated record.
    -   Fixed: Minor enhancement to the email promotion rules configured.
-   **Version 1.1.1 - June 2026**
    -   Changed:
        -   Expanded email association capabilities, improved usability, and accessibility conformance.
        -   Support for associating sent emails with CRM entities, automatic email thread association, and smarter preset filters.
-   **Version 1.0.1 - May 2026**

    Fixed: Emails were not being promoted from the staging email table to the emails table due to a duplicate UID check failure caused by UID truncation. Emails now promote successfully.

-   **Version 1.0.0 - March 2026**

    The CRM Outlook Add-in enables sales agents to capture emails efficiently into ServiceNow CRM without leaving Microsoft Outlook.


**Parent Topic:**[ServiceNow Store - Sales Customer Relationship Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-sales-order-management-highlights.md)

