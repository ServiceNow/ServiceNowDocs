---
title: Configure the View Approval event
description: Configure the View Approval event and its layout button so that sellers can check the status and history of an approval request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-view-approval-event.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [view approval, approval status, event access, layout button, approval history]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the View Approval event

Configure the View Approval event and its layout button so that sellers can check the status and history of an approval request.

## Before you begin

The approval events must be seeded in your instance.

The approval interface must exist. For more information, see [Create a web embeddable module for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-web-embeddable-module-for-approvals.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The View Approval button opens the embedded approval component in Status mode. The component shows the current approval status, approver details, and history.

## Procedure

1.  Configure the event access that controls when the View Approval button is visible.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the View Approval event \(**txn.approval.view**\).

    3.  Select **Edit Event Access**.

    4.  Confirm that **Default Access** is set to **Active**.

    5.  Turn on **Conditionally Hide**.

    6.  Set **Take Action When** to **Any Condition Is Met**.

    7.  Add the condition **\[Approval State \(txn.approvalState\)\] \[Equals\] \[""\]**.

        An empty value means that no approval has been requested.

    8.  Select **Done**.

    9.  Select **Save**.

    **Tip:** To keep the View Approval button hidden after an approval is complete, add a second condition: **\[Approval State \(txn.approvalState\)\] \[Equals\] \[approved\]**. Any Condition Is Met hides the button when either condition is true.

2.  Add the View Approval button to the layout.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Layouts**, and open your layout.

    2.  Add a new button in the **Header Buttons** section, and label it **View Approval** or a label of your choice.

    3.  Turn on the **Event Button** toggle in **Button Properties**, and then select **View Approval** in the **Event** field.

    4.  Turn on the **UI Effect Button** toggle, and then set the UI effect properties:

        -   Set **UI Effect Type** to **Approvals**.
        -   Set **UI Effect Target** to **Modal** or **Slideout**.
        -   Set **Mode** to **Status**.
    5.  Select **Save**.


