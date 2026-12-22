---
title: Deactivate closure buttons on work order tasks
description: Turn off the Close Complete and Close Incomplete buttons so that they no longer appear on work order task forms in the platform view.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/deactivate-close-buttons-wots.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Configure the Generate closure notes UI action, Configure ServiceNow Otto for Field Service Management \(FSM\), Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Deactivate closure buttons on work order tasks

Turn off the **Close Complete** and **Close Incomplete** buttons so that they no longer appear on work order task forms in the platform view.

## Before you begin

Deactivating closure buttons is optional. You can skip this procedure to keep the buttons visible on work order tasks.

**Warning:** UI actions are base system records. When you change them, the system treats them as customized. Future upgrades might skip changes to these records.

Role required: ui\_action\_admin

## About this task

If you activate UI actions to generate closure notes using ServiceNow Otto for Field Service Management \(FSM\), the work order task form might display duplicate buttons. You can deactivate the base UI buttons to only display the ServiceNow Otto for Field Service Management \(FSM\) buttons.

The Close Complete and Close Incomplete buttons are UI actions on the Work Order Task \[wm\_task\] table. The buttons appear only to the agent who is assigned to the task. When you deactivate a UI action, its button is removed from the form for all users.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **UI Actions**.

2.  Deactivate the **Close Complete** button.

    1.  In the UI Actions list search for `Close Complete`.

    2.  Select the **Close Complete** record that has the **Table** value of **Work Order Task \[wm\_task\]** and the **Active** value of **true**.

        **Note:** Two records match this name and table. Make sure the record is named **Close Complete** in the Global application scope, and that the **Form button** check box is selected on the record. If the **Form link** check box is selected or the name is **Close Complete with Follow-On Task**, go back and open the other record.

    3.  Clear the **Active** check box.

    4.  Select **Update**.

        If the File Customizations dialog box appears, select **Proceed**.

3.  Deactivate the **Close Incomplete** button.

    1.  In the UI Actions list search for `Close Incomplete`.

    2.  Select the **Close Incomplete** record that has the **Table** value of **Work Order Task \[wm\_task\]** and the **Active** value of **true**.

        **Note:** Two records match this name and table. Make sure the record is named **Close Incomplete** in the Global application scope, and that the **Form button** check box is selected on the record. If the **Form link** check box is selected or the name is **Close Incomplete with Follow-On Task**, go back and open the other record.

    3.  Clear the **Active** check box.

    4.  Select **Update**.

        If the File Customizations dialog box appears, select **Proceed**.


