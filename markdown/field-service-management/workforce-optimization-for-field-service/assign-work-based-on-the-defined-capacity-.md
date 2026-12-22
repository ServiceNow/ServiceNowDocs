---
title: Create a capacity assignment
description: Create the capacity assignment of work based on the selected source, such as agent schedules, tasks, or hours.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/workforce-optimization-for-field-service/assign-work-based-on-the-defined-capacity-.html
release: australia
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Capacity and Reservations Management, Set up workforce, Configure, Field Service Management]
---

# Create a capacity assignment

Create the capacity assignment of work based on the selected source, such as agent schedules, tasks, or hours.

## Before you begin

Role required: sn\_fsm\_tp.fsm\_territory\_manager, wm\_manager, sn\_fsm\_capacity\_mg.wm\_capacity\_write, sn\_fsm\_tp.fsm\_territory\_planner, wm\_admin, wm\_contractor\_manager\_int

## About this task

Work assignment rule:

If capacity is based on the aggregated agent schedule, number of tasks or hours, tasks can be assigned to agents in both internal and external work groups.

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Capacity Management** &gt; **Capacity Assignments**.

2.  Select **New**.

3.  On the form, fill the fields.

4.  <table id="table_cvk_srq_jnb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Capacity Definition

</td><td>

Name of the capacity definition based on which the capacity will be assigned. For more information, see [Create a capacity definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/create-capacity-definitions.md).

</td></tr><tr><td>

Type

</td><td>

Select the capacity type. -   Territory Internal Agents: Choose to assign work specifically to internal agents within a designated territory.
-   Territory Contractor Group: Choose to assign work to contractor groups within a territory. Ideal for managing external contractor teams within specified territories.
-   None: Allows you to select either an assignment group or a contractor group. When the Territory Planning plugin \(com.snc.fsm\_territory\_planning\) is installed, selecting **None** requires you to select a contractor group. Without this plugin, you select an assignment group based on your requirement.
**Note:** If the Field Service Territory Planning plugin \(com.snc.fsm\_territory\_planning\) is activated, the **Territory Internal Agents** option appears in the **Type** field and is the default. The **Territory Contractor Group** option also requires the Field Service Contractor Management plugin \(com.snc.fsm\_contractor\_management\).

</td></tr><tr><td>

Group

</td><td>

Internal, external, or both types of work groups based on the source of the capacity definition. **Note:** The capacity definitions created for Agent Schedule can be assigned to internal groups only.

</td></tr><tr><td>

Territory

</td><td>

Select territory for the capacity assignment.**Note:** The **Territory** field appears when the **Territory Planning** plugin is activated. For more details, see [Activate Field Service Territory Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/Activate-fsm-territory-planning.md) and [Create a Field Service territory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/create-territories-territory-planning-console.md).

</td></tr><tr><td>

Recurrence

</td><td>

Select any existing recurrence plan. Recurrence plans can be customized for specific territories or groups. This plan defines how often a capacity assignment repeats. It helps create a regular schedule for task allocation. For example:-   Assign tasks every weekday \(Monday to Friday\)
-   Allocate installation type tasks every weekend \(Saturday and Sunday\)
-   Set up capacity for the first Monday of every month


</td></tr><tr><td>

Active

</td><td>

Option for applying the assignment while calculating the capacity.

</td></tr><tr><td>

Effective from

</td><td>

Define the start date for the capacity assignment.

</td></tr><tr><td>

Effective to

</td><td>

Define the end date for the capacity assignment.This field is automatically set to the **Effective to** date if you enter a value in the **Repeat for** field.

</td></tr><tr><td>

Repeat for

</td><td>

Specify the duration \(e.g., 2 weeks, 3 months\) for which the recurrence is applied. You must consider the capacity definitions while assigning tasks.

</td></tr><tr><td>

Time zone

</td><td>

Select the appropriate time zone for agents to ensure consistency across regions.

</td></tr></tbody>
</table>5.  Click **Submit**.


## Result

Capacity assignment record is created and used to allocate capacity.

**Related topics**  


[Configuring Field Service Capacity and Reservations Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/configuring-capacity-management.md)

