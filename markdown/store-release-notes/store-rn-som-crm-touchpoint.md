---
title: CRM Touchpoint release notes
description: Version history for the ServiceNow CRM Touchpoint application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-som-crm-touchpoint.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Sales Customer Relationship Management version history release notes, ServiceNow Store version history release notes]
---

# CRM Touchpoint release notes

Version history for the ServiceNow® CRM Touchpoint application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.7.0 - December 2026**
    -   New:
        -   Users can now manually enter the 'Completed at' date when closing a CRM touchpoint. The 'Completed at' field accepts user input, retains the entered date when reopening or re-closing a touchpoint, and defaults to the current date if left blank. The field is editable unless the touchpoint is in a completed or cancelled state. Input validation prevents future dates.
        -   Work notes on closed touchpoints. Users with write access can now add work notes to Completed and Cancelled touchpoints. All other fields stay read-only in those states. Admins \(sn\_crm\_touchpoint.admin\) can still edit the locked fields in any state. Users who can only read the touchpoint can't add work notes.
    -   Changed:
        -   Staging email support moved into Touchpoint. The staging email promotion rule and related support moved from the Outlook add-in into the Touchpoint application. Touchpoint now depends on the com.glide.email.user\_mailbox integration plugin. Associating an email still promotes it from staging to the email table, and doesn't create duplicate records.
        -   Simpler side panel. The touchpoint side panel no longer shows the unrelated Template and Email Template icons. Only Attachments appear while you create a touchpoint. Attachments and Activity appear after you save it.
        -   The touchpoint state "Canceled" spelling. The touchpoint state is now spelt "Cancelled", the same as in Lead Task and Opportunity Task. Existing records that used "Cancelled" are updated.
    -   Fixed:
        -   External contacts could be chosen as the Owner of a touchpoint. Owner is now limited to internal ServiceNow users.
        -   A meeting occurrence created from a meeting's Occurrences tab didn't appear in the touchpoint's Meetings related list. Occurrences now inherit the parent meeting's touchpoint, as long as the user can read the parent meeting.
        -   The All Touchpoints list in CRM Workspace showed internal table names in the Associated Entity column. That column is now hidden from the default list view.
        -   The Delete action on the touchpoint related list in Workspace now checks permissions first: the user must be a touchpoint admin and allowed to delete the record. Lookups of the related opportunity or lead in the Account/Contact auto-populate rule now respect the user's access.
-   **Version 1.6.1 - September 2026**
    -   Fixed:
        -   Performance improvements.
        -   When updating the related opportunity on a Tech Win or other sales interaction record, using the search function required users to select the opportunity twice before the change is applied \(PRB2060555\).
-   **Version 1.5.2 - August 2026**

    New: Admins can now assign granular read and write roles for CRM Touchpoints. The new roles provide fine-grained access control to CRM Touchpoint records, enabling separate assignment of read and write permissions through the Responsibility Framework. Access Control Lists \(ACLs\) have been updated to enforce these granular permissions.

-   **Version 1.4.0 - July 2026**

    Changed: Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

-   **Version 1.3.0 - June 2026**

    Fixed: Enhancements to CRM Touchpoint related list interactions along with minor improvements in security and accessibility.

-   **Version 1.2.0 - May 2026**
    -   New: Manage tasks for Leads, Accounts, and Contacts directly from a touchpoint record, in addition to Opportunity.
    -   Changed:
        -   Reduce manual data entry when creating touchpoints by automatically populating the Account and Contact fields when you select an Associated Entity and Associated Record such as Contact, Account, Lead, or Opportunity.
        -   Associated Entity and Associated Record become read-only after the touchpoint record is saved.
-   **Version 1.1.0 - April 2026**

    Changed: Support additional touchpoint types to improve sales activity categorization, tracking, and reporting.

-   **Version 1.0.0 - March 2026**

    CRM Touchpoints provides sales and service teams with a single, consistent system to plan, record, track, and act on customer interactions across the entire customer's association with your business. It helps you to capture activities such as discovery calls, demos, and business reviews across channels, enabling leaders to monitor engagement health and ensure teams are interacting effectively and productively.


**Parent Topic:**[ServiceNow Store - Sales Customer Relationship Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-sales-order-management-highlights.md)

