---
title: Submit a quote for advanced approval
description: Submit a quote for advanced approval to route it to required approvers before sharing it with a customer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/submit-a-quote-for-approval.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Submit a quote for advanced approval

Submit a quote for advanced approval to route it to required approvers before sharing it with a customer.

## Before you begin

Advanced Approval Management must be installed to submit a quote for advanced approval.

Role required: sn\_adv\_appr\_mgmt.approval\_request\_writer, sn\_quote\_mgmt\_core.quote\_viewer

## About this task

When you submit a quote for advanced approval, the system routes it to the required approvers based on configured approval rules and sequencing. You can also add ad-hoc approvers to the approval request when additional review is needed outside of the configured workflow.

If your administrator has configured reminder schedules, approvers receive automated notifications when their approval steps are pending. If an approval step is escalated, the step card displays the escalated approver so that all parties know who is responsible for the next action. Your administrator configures reminder and escalation settings.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List Icon.

3.  Navigate to **Quotes** &gt; **All**.

4.  Select the quote that you want to submit for approval.

5.  Select **Preview &amp; Submit for Approval**.

    The button appears only when the quote has at least one line item and you can edit the State field. The button is hidden when the quote State is Completed, Closed, Canceled, Approved, or Requested for review.

    If you don't have the sn\_adv\_appr\_mgmt.approval\_request\_writer role, the button is labeled **Submit for Approval**, and submitting approves the quote without an approval workflow.

6.  In the Preview and request dialog, review the required approvals and their sequence.

    The preview can take longer for quotes with many line items, and when the approval configuration has many trigger conditions or scripted conditions.

7.  In **Message to approvers** field, enter comments for the approvers.

    Your message is saved as the request reason on the approval request.

8.  Select **Request Approval**.


## Result

The quote is submitted for approval and enters the Requested for review state. Approval requests are generated based on configured approval rules and sequencing.

If the quote doesn't meet any active approval trigger condition, no approval request is created and the quote moves to the Approved state. A message says "No approval conditions are satisfied for this record. The record may not meet the criteria for any configured approval conditions."

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

