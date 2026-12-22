---
title: Configure the Request, Approve, and Cancel Approval events
description: Configure the access and stage transitions for the Request Approval, Approve Approval, and Cancel Approval events, which the embedded approval component fires.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-request-approve-cancel-events.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 3
keywords: [request approval, approve approval, cancel approval, stage transition, rule grouping]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Request, Approve, and Cancel Approval events

Configure the access and stage transitions for the Request Approval, Approve Approval, and Cancel Approval events, which the embedded approval component fires.

## Before you begin

The approval events must be seeded in your instance. For more information, see [Set up approvals prerequisites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-approvals-prerequisites.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The embedded approval component fires these events when a seller or approver takes an action. Request Approval runs when a seller submits a request. Approve Approval runs when all required approvers approve the request, either inside the embedded component or by email. Cancel Approval runs when an approver rejects the request.

These events don't need layout buttons. Each event runs the **txn.approval.getState** integration, which fetches the current approval state and updates *txn.approvalState*.

## Procedure

1.  Request Approval event \(**txn.approval.request**\)
2.  Set the event access for the Request Approval event to Active.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the Request Approval event \(**txn.approval.request**\).

    3.  Select **Edit Event Access**.

    4.  Set **Default Access** to **Active**.

    5.  Select **Done**.

    6.  Select **Save**.

3.  Configure the stage transition for the Request Approval event.

    1.  Scroll to the **Stage Transition** section.

    2.  Turn on **Transition after actions**.

    3.  Set **After all actions run, transition** to **forward**.

    4.  Select **Add New Action**.

    5.  Select **Rule Grouping**, and then select the **txn.approval.submission** rule grouping.

    6.  Select **Save**.

    **Tip:** If your stage sequence differs from the default, verify that the forward transition moves the transaction to the correct next stage.

4.  Approve Approval event \(**txn.approval.approve**\)
5.  Set the event access for the Approve Approval event to Active.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the Approve Approval event \(**txn.approval.approve**\).

    3.  Select **Edit Event Access**.

    4.  Set **Default Access** to **Active**.

    5.  Select **Done**.

    6.  Select **Save**.

6.  Configure the stage transition for the Approve Approval event.

    1.  Scroll to the **Stage Transition** section.

    2.  Turn on **Transition after actions**.

    3.  Set **After all actions run, transition** to **forward**.

    4.  Select **Add New Action**.

    5.  Select **Rule Grouping**, and then select the **txn.approval.completion** rule grouping.

    6.  Select **Save**.

    **Tip:** If you have stages between Pending Approval and Approved, verify that the forward transition moves the transaction to the correct stage. The Approved stage's entry criteria then validate the approval state.

7.  Cancel Approval event \(**txn.approval.cancel**\)
8.  Set the event access for the Cancel Approval event to Active.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the Cancel Approval event \(**txn.approval.cancel**\).

    3.  Select **Edit Event Access**.

    4.  Set **Default Access** to **Active**.

    5.  Select **Done**.

    6.  Select **Save**.

9.  Configure the stage transition for the Cancel Approval event.

    1.  Scroll to the **Stage Transition** section.

    2.  Turn on **Transition after actions**.

    3.  Set **After all actions run, transition** to **backward**.

    4.  Set **If available from current stage, go back to** to **Draft**.

    5.  Select **Add New Action**.

    6.  Select **Rule Grouping**, and then select the **txn.approval.revision** rule grouping.

    7.  Select **Save**.

    **Tip:** To return the transaction to a different stage after a rejection, for example to a dedicated Rejected stage, select that stage in **If available from current stage, go back to**. Verify that the stage exists and has the entry criteria that you need.


