---
title: Automatic case reopening properties and fields
description: The system properties that control automatic reopening of invoice inquiry cases, and the read-only fields that record each reopening on the case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/automatic-case-reopen-properties-and-fields.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Automatic reopening of invoice inquiry cases, Invoice inquiry cases, Using Invoice Case Management, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Automatic case reopening properties and fields

The system properties that control automatic reopening of invoice inquiry cases, and the read-only fields that record each reopening on the case.

## Properties

For instructions, see [Configure automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/configure-automatic-case-reopening.md).

|Property|System property name|Default|Description|
|--------|--------------------|-------|-----------|
|**Reopen closed cases from email replies**|`sn_ap_cm.reopen_from_email_enabled`|No|Turns automatic reopening on or off. When it is on, a reply that arrives inside the reopen window reopens the closed case. A later reply creates a new case that is linked to the original.|
|**Reopen window \(hours\)**|`sn_ap_cm.reopen_window_hours`|72|The number of hours after a case closes during which a reply reopens the case. A reply that arrives later creates a linked case. If the value is blank, not a number, or less than 1, the application uses 72.|
|**Maximum re-openings**|`sn_ap_cm.reopen_max_count`|5|The maximum number of times that a case can reopen. After a case reaches this number, replies create a linked case. If the value is blank, not a number, or less than 1, the application uses 5.|

## Case fields

The application maintains the following read-only fields on invoice inquiry cases. You cannot edit them.

|Field|Description|
|-----|-----------|
|**Reopen count**|The number of times that the case has reopened. The value starts at 0 and increases by 1 each time the case reopens.|
|**Last reopened at**|The date and time of the most recent reopening.|
|**Last reopened by**|The email address of the sender whose reply reopened the case, or the email address of the user who reopened the case manually. The value is text, not a reference to a user record, because a sender might not have a user record.|

**Parent Topic:**[Automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/automatic-reopen-of-invoice-inquiry-cases.md)

