---
title: Configure the Preview Approval event
description: Configure the Preview Approval event and its layout button so that sellers can see the approvals a quote triggers before they submit it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-preview-approval-event.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [preview approval, event access, layout button, approval events, conditionally hide]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Preview Approval event

Configure the Preview Approval event and its layout button so that sellers can see the approvals a quote triggers before they submit it.

## Before you begin

The approval events must be seeded in your instance.

The approval interface must exist. For more information, see [Create a web embeddable module for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-web-embeddable-module-for-approvals.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The Preview Approval button opens the embedded approval component in Preview mode. The component shows which approvals the quote triggers and who the approvers are before the seller submits.

The **Request Approval** button inside this component triggers the Request Approval event.

## Procedure

1.  Configure the event access that controls when the Preview Approval button is visible.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

    2.  Open the Preview Approval event \(**txn.approval.preview**\).

    3.  Select **Edit Event Access**.

    4.  Turn on **Conditionally Hide** in the Event Access dialog box.

    5.  Set **Take Action When** to **All Conditions Are Met**.

    6.  Add the condition **\[Approval State \(txn.approvalState\)\] \[Equals\] \["Requested"\]**.

    7.  Add a second condition: **\[Approval State \(txn.approvalState\)\] \[Equals\] \["Approved"\]**.

    8.  Select **Done**.

    9.  Select **Save**.

    **Tip:** The button appears only when the approval state is empty or draft. Adjust the conditions to match your stage structure. For example, if additional stages should show or hide the Preview button, add or change conditions.

2.  Add the Preview Approval button to the layout.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Layouts**, and open your layout.

    2.  Add a new button in the **Header Buttons** section, and label it **Preview Approval** or a label of your choice.

    3.  Turn on the **Event Button** toggle in **Button Properties**, and then select **Preview Approval** in the **Event** field.

        This links the button visibility to the event access rules that you configured.

    4.  Turn on the **UI Effect Button** toggle, and then set the UI effect properties:

        -   Set **UI Effect Type** to **Approvals**.
        -   Set **UI Effect Target** to **Modal** or **Slideout**, depending on your preferred display.
        -   Set **Mode** to **Preview**.
    5.  Select **Save**.


