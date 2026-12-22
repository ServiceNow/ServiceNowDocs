---
title: Set up a form action in CRM Workspace
description: Create a form action that links to a UI action so that you can use the UI action in CRM Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/config-csm-config-ws-form-action.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Set up CRM Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a form action in CRM Workspace

Create a form action that links to a UI action so that you can use the UI action in CRM Workspace.

## Before you begin

Role required: workspace\_admin, ui\_builder\_admin, admin

## About this task

To use UI actions in CRM Workspace, each UI action must have a corresponding form action.

**Note:** The **Create Knowledge** action requires the following additional setup:

-   Activate the Knowledge Management Advanced Installer plugin \(com.snc.knowledge\_advanced.installer\).
-   Set the **sn\_customerservice.enable\_knowledge\_kcs** property to true.
-   Set the KCS Article template to true \(navigate to **Knowledge** &gt; **Administration** &gt; **Article Templates**\).

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Declarative Actions** &gt; **Form Actions**.

2.  Select **New**.

3.  Fill in the following fields on the Action Assignment form.

<table id="choicetable_zhx_pfj_q3c"><thead><tr><th align="left" id="d202155e136">

Field

</th><th align="left" id="d202155e139">

Description

</th></tr></thead><tbody><tr><td id="d202155e145">

**Action label**

</td><td>

The name of the action. For example, Create or Save.

</td></tr><tr><td id="d202155e154">

**Action name**

</td><td>

This field populates automatically with the action label in all lowercase and with spaces replaced with underscores.

</td></tr><tr><td id="d202155e163">

**Implemented as**

</td><td>

Select one of the following:-   Server Script: Applies the action to the server or database as JavaScript.
-   UXF Client Action: Applies the action as a UI Builder page event.
-   Client Script: Applies the action to the web browser as JavaScript.


</td></tr><tr><td id="d202155e183">

**Table**

</td><td>

Select a table for the action button to appear on.

</td></tr><tr><td id="d202155e193">

**View**

</td><td>

Select a UI view for the action button to appear on.

</td></tr></tbody>
</table>4.  Select the Additional Actions icon and select **Save**.

5.  From the Layout Items related list, select your action to display the UX Form Actions Layout Item record.

6.  Complete the following fields to update the look and feel of the action.

    |Field|Description|
    |-----|-----------|
    |**Icon**|Select an icon for the action.|
    |**Color**|Select a color for the action. You have access to choose any color the button component supports.|

7.  Select **Update**.


