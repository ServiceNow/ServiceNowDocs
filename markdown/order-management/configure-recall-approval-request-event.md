---
title: Configure the Recall Approval Request event
description: Configure the Recall Approval Request event and its layout button so that sellers can recall an approval request while it is in progress.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-recall-approval-request-event.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [recall approval, recall approval request, event access, stage transition, approval events]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Recall Approval Request event

Configure the Recall Approval Request event and its layout button so that sellers can recall an approval request while it is in progress.

## Before you begin

The approval events must be seeded in your instance. For more information, see [Set up approvals prerequisites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-approvals-prerequisites.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The Recall Approval Request event \(**txn.approval.recall**\) runs the recall integration. When a seller recalls a request, the transaction returns to the Draft stage so that the seller can make changes and resubmit.

The event is available only while *txn.approvalState* equals requested.

## Procedure

1.  Configure the event access that controls when the Recall Approval button is visible and available.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the Recall Approval Request event \(**txn.approval.recall**\).

    3.  Select **Edit Event Access**.

    4.  Confirm that **Default Access** is set to **Active**.

    5.  Turn on **Conditionally Disable**.

    6.  Set **Take Action When** to **Any Condition Is Met**.

    7.  Add the condition **\[Approval State \(txn.approvalState\)\] \[Does Not Equal\] \[requested\]**.

    8.  Enter a message in **Tooltip Message When Disabled**, for example: `Recall is only available while an approval request is in progress.`

    9.  Turn on **Conditionally Hide**.

    10. Set **Take Action When** to **Any Condition Is Met**.

    11. Add the condition **\[Approval State \(txn.approvalState\)\] \[Does Not Equal\] \[requested\]**.

    12. Select **Done**.

    13. Select **Save**.

    Conditionally Disable keeps the button visible but unavailable, and Conditionally Hide removes the button, whenever the approval state isn't requested.

2.  Configure the stage transition for the Recall Approval Request event.

    1.  Scroll to the **Stage Transition** section.

    2.  Turn on **Transition after actions**.

    3.  Set **After all actions run, transition** to **backward**.

    4.  Set **If available from current stage, go back to** to **Draft**.

    5.  Select **Save**.

    The **Actions** section already contains the Run integration action for **txn.approval.recall**. Confirm that it's listed.

    **Tip:** To hide this event when the transition direction or destination isn't valid from the current stage, turn on **Hide Event if transition direction or destination is not valid from the current stage**.

3.  Add the Recall Approval button to the layout.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Layouts**, and open your layout.

    2.  Add a new button in the **Header Buttons** section, and label it **Recall Approval** or a label of your choice.

    3.  Turn on the **Event Button** toggle in **Button Properties**, and then select **Recall Approval Request** in the **Event** field.

    4.  Select **Save**.

    The Recall Approval button appears in the header during pending approval, beside the View Approval button.


