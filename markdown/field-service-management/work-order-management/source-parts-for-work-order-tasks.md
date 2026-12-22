---
title: Source parts for work order tasks
description: Source parts from your preferred stockrooms or assignment groups to ensure work order tasks are completed promptly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/source-parts-for-work-order-tasks.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Part requirements, Manage inventory in FSM, Manage work order tasks, Prepare work orders, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Source parts for work order tasks

Source parts from your preferred stockrooms or assignment groups to ensure work order tasks are completed promptly.

## Before you begin

Role required: wm\_agent, wm\_qualifier, wm\_dispatcher, wm\_admin, or [qualifier combination role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/r_UserRoleInstallWFieldSrvMgmnt.md)

## About this task

You can source parts for the work order task either manually or automatically.

-   Automatic process: If the task is assigned to an agent who has the required parts in their preferred stockroom, the part requests are automatically sourced without any manual intervention.
-   Manual process: In case any required part isn’t available in the preferred stockroom, as an agent, you can manually source it from assignment groups or other stockrooms.

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Work Order** &gt; **All Work Orders Tasks**.

2.  Open a work order task.

    **Note:** Open a work order task that is in **Assigned** state. When a task is assigned to an agent the part requests are automatically sourced from their preferred stockroom if it has the parts. If any part isn’t available in the preferred stockroom, then agents can manually source from the assignment groups or stockrooms.

3.  In the **Part Requirements** tab, you can view a list of required parts for the task.

4.  To source parts manually, do the following:

    1.  Select the part requirement and select the parts that you want to source manually.

        The part requirement page displays all the relevant details.

    2.  Select **Source Part**.

    3.  Select the appropriate option based on the desired sourcing criteria.

    4.  Select **Submit**.

5.  Select **Source Part** and complete the transfer order.

    The transfer order line is created.


## What to do next

Complete the transfer orders: If the agent sources parts from other stockrooms or assignment groups, a transfer order line is created automatically. You can then complete the transfer order, ensuring the parts are moved to the designated location.

**Note:** If a work order task is closed before all parts are delivered, parts that are received or delivered afterward are released automatically. Their status changes from **Reserved** to **Available**, so you can use them for other tasks.

