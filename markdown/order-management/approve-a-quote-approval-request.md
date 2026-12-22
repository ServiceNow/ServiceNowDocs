---
title: Approve an approval request for a quote
description: Review and approve or reject a quote advanced approval request that is routed to you as part of an advanced approval workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/approve-a-quote-approval-request.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approve an approval request for a quote

Review and approve or reject a quote advanced approval request that is routed to you as part of an advanced approval workflow.

## Before you begin

Advanced Approval Management must be installed to approve a quote advanced approval request.

Role required: sn\_adv\_appr\_mgmt.approval\_request\_approver and sn\_quote\_mgmt\_core.quote\_viewer or another quote role to open the quote

## About this task

You can approve a quote advanced approval request from several locations:

-   A quote.
-   Your approval entry on the quote.
-   My Approvals.
-   Approval notification email.
-   My Tasks in Now Mobile.

This task describes how to approve a request directly from a quote.

You can also approve or reject a request from the approval record, for example from My Approvals. A comment is required to reject a request from the approval record too.

If your administrator has configured reminder schedules, you receive automated notifications when your approval steps are pending. If an approval step has been escalated, the step card displays the escalated approver in the **Remaining by** section and removes all other remaining approvers, so you know who is responsible for the next action. Your administrator configures reminder and escalation settings.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**

2.  Select the \[Omitted image "list-outline-24.svg"\] Alt text:List icon.

3.  Navigate to **Quotes** &gt; **All**.

4.  Select the quote that contains the advanced approval request.

5.  Select the **Approvals** tab.

6.  Locate the approval step assigned to you.

7.  From your approval box, select the **More options** menu, then select **Approve** or **Reject**.

    The **More options** menu is available only on approval steps where you're a named approver, as a user or as a member of an approval group, and your approval is still in the Requested state.

    1.  If you select **Approve**, then enter comments \(if needed\) and select **Approve** to confirm.

    2.  If you select **Reject**, then enter a comment explaining the reason for rejection and select **Reject** to confirm.

        You can't reject the request without entering a comment.


## Result

If approved, your decision is recorded for the quote approval step, and the approval workflow continues based on the configured sequencing.

If rejected, the approval request and the quote move to the Rejected state, and the other pending approval steps are canceled, based on the approval process

On the Approvals tab, a Quote has been rejected banner displays who rejected the request and the rejection reason.

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

