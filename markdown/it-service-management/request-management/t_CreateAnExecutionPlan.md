---
title: Create an execution plan
description: Create and manage execution plans and the associated variable tasks as an administrator or catalog administrator.Add catalog item variables to a task so the fulfillment group has the information required for the requested item.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/request-management/t\_CreateAnExecutionPlan.html
release: brazil
product: Request Management
classification: request-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Execution plans, Service Catalog request fulfillment, Configure, Request Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Create an execution plan

Create and manage execution plans and the associated variable tasks as an administrator or catalog administrator.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Catalog Administration** &gt; **Execution Plans**.

2.  Select **New**.

    \[Omitted image "image.CreateAnExecutionPlan"\] Alt text:

3.  Enter a **Name** and **Short description** for the execution plan.

4.  Specify [delivery information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/c_ExecutionPlanTasks.md) in the **Total delivery time** and **On Calendar** fields.

5.  Select **Submit**.


**Parent Topic:**[Execution plans](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/c_ExecutionPlans.md)

## Add catalog item variables to a task

Add catalog item variables to a task so the fulfillment group has the information required for the requested item.

### Before you begin

Role required: admin

### About this task

For example, when a user requests a laptop, the fulfillment group might need to know what screen size and how much memory to order.

Each catalog item can contain one or more variables for gathering information from the user who requests the item. Assuming that the relevant catalog items have been associated with the execution plan, you can associate these variables to the specific created tasks that need the information.

### Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Catalog Administration** &gt; **Execution Plans**.

2.  Open an execution plan.

3.  In the Execution Plan Tasks related list, open a task.

    Ensure that the form shows the Plan view. If not, select and hold \(or right-click\) the header bar and select **View** &gt; **Plan**.

4.  Go to the Available Variables related list and select **Edit**.

5.  Select the variables that are appropriate for the task.

    Consider all the types of catalog items that could use this execution plan, and select all the variables that can be assigned to them.

6.  Select **Save** to associate these variables to the execution plan task, making them accessible.


