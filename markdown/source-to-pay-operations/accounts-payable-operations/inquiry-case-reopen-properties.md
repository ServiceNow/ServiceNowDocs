---
title: Invoice inquiry case reopen properties
description: System properties that control whether and when a reply to a closed invoice inquiry case reopens the case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/inquiry-case-reopen-properties.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [reopen case, system properties, sn\_ap\_cm.reopen\_window\_hours]
breadcrumb: [Configure the invoice inquiry case reopen rule, Components installed with Accounts Payable Invoice Processing, Install Accounts Payable Invoice Processing, Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Invoice inquiry case reopen properties

System properties that control whether and when a reply to a closed invoice inquiry case reopens the case.

|Property|Type|Default|Description|
|--------|----|-------|-----------|
|**sn\_ap\_cm.reopen\_from\_email\_enabled**|True or false|false|Master toggle for the reopen rule. When the value is false, inbound email replies never reopen a case.|
|**sn\_ap\_cm.reopen\_window\_hours**|Integer|72|Number of hours after a case closes during which an email reply reopens the case instead of creating a linked case. If the value is missing, isn't a number, or is less than 1, the application uses 72.|
|**sn\_ap\_cm.reopen\_max\_count**|Integer|5|Maximum number of times a case can be reopened before the application creates a linked case instead. If the value is missing, isn't a number, or is less than 1, the application uses 5.|

**Related topics**  


[Automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/reopen-inquiry-cases-from-email.md)

[Configure the invoice inquiry case reopen rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/configure-inquiry-case-reopen-rule.md)

