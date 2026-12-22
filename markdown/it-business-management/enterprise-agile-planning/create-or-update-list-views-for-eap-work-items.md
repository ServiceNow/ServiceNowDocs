---
title: Create or update list view for EAP work items
description: Create or update EAP List View for work item types so that the columns displayed in the Backlog page of Enterprise Agile Planning suit your team requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/create-or-update-list-views-for-eap-work-items.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create or update list view for EAP work items

Create or update EAP List View for work item types so that the columns displayed in the Backlog page of Enterprise Agile Planning suit your team requirements.

## Before you begin

Set the application scope in your instance to Portfolio Planning Core.

Role required: sn\_apw\_advanced.eap\_admin

## About this task

Configuration for EAP List View determines the columns that are displayed for a work item on the Backlog page of the workspace.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Tables**.

2.  Filter the list of tables by using **EAP planning item** in the Extends table column.

3.  Select a work item type that you created.

4.  Select the **Layout List** related link.

5.  Create the EAP List View or update its configuration.

<table id="choicetable_ap3_sy1_f1c"><thead><tr><th align="left" id="d296385e122">

Option

</th><th align="left" id="d296385e125">

Steps

</th></tr></thead><tbody><tr><td id="d296385e131">

**Create EAP List View**

</td><td>

1.  From the **View name** field in the List view section, select **New**.
2.  In the **View name** field, enter **EAP List View**.
3.  Select **OK**.
4.  Using the Available and Selected lists of fields, select the fields to be visible in the EAP Backlog for this work item type.

You can also rearrange them in the order of your choice.

</td></tr><tr><td id="d296385e175">

**Edit EAP List View**

</td><td>

1.  In the **View name** field, select **EAP List View**.
2.  Using the Available and Selected lists of fields, select the fields to be visible in the EAP Backlog for this work item type.

You can also rearrange them in the order of your choice.

</td></tr></tbody>
</table>6.  Select **Save**.


