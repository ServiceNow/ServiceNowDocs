---
title: Recall a quote approval request
description: Cancel a pending quote approval request to change a quote before resubmitting it for advanced approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/recall-a-quote-approval-request.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Recall a quote approval request

Cancel a pending quote approval request to change a quote before resubmitting it for advanced approval.

## Before you begin

Role required: sn\_adv\_appr\_mgmt.approval\_request\_writer, sn\_quote\_mgmt\_core.quote\_viewer

## About this task

Recalling an approval request cancels any pending approval steps and returns the quote to the Draft state. Recall a quote approval request when changes are required after submission. For example, recall the request when quote details must be corrected or updated before the quote can proceed through the approval process.

While the approval request is in the Requested state, any user with the approval request writer role can recall it, not only the person who submitted it.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon.

3.  Navigate to **Quotes** &gt; **All**.

4.  Select the quote with the approval request that you want to recall.

5.  Select the **Approvals** tab.

6.  Select **Recall approval request** in the quote header.


## Result

The approval request is recalled, pending approval steps are canceled, approved steps stay approved, and the quote returns to the Draft state. You can update the quote and resubmit it for advanced approval when ready.

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

