---
title: Assign a workplace entity to a neighborhood
description: Add the spaces allocated to a workplace entity, cost-center, or department to a neighborhood.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/assign-workplace-entity-neighborhood.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [neighborhood, assign workplace entity, assign spaces, allocation, cost center, department]
breadcrumb: [Managing neighborhoods, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Assign a workplace entity to a neighborhood

Add the spaces allocated to a workplace entity, cost-center, or department to a neighborhood.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Workplace Core** &gt; **Neighborhood** &gt; **All**.

2.  Select the neighborhood where you're adding a workplace entity, cost-center, or department.

3.  Select the **Assign Spaces** tab.

    \[Omitted image "neighborhood-assign-spaces-tab.png"\] Alt text: Selected neighborhood shows Assign Spaces.

4.  The Workplace Tasks form opens.

    \[Omitted image "neighborhood-assign-cost-center-dept-entity.png"\] Alt text: Filter and assign workplace entity, allocation percentage, department, cost center for a neighborhood.

5.  On the form, fill in the fields.

<table id="table_ssh_qkj_hlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Neighborhood

</td><td>

Neighborhood to which you assign a workplace entity, cost-center, or department.

</td></tr><tr><td>

Table

</td><td>

Allocation \[sn\_wsd\_spcmgmt\_location\_cc\_dept\_map\], room \[sn\_wsd\_core\_room\], or space \[sn\_wsd\_core\_space\] table.

</td></tr><tr><td>

Filter

</td><td>

Criteria-based option for selecting spaces, instead of selecting individual spaces manually. In the selection field, select by **Allocation percentage**,**Workplace entity**, **Cost-center**, or **Department**.Set the filter condition as required. Build a condition where **\[Allocation &gt; Workplace Entity\]** is set to your custom entity \(for example, **\[Workplace Entity\] \[is\] \[Business Development\]**\).

</td></tr><tr><td>

Workplace task sub type

</td><td>

Choice of **Append** or **Remove all and replace**.

</td></tr></tbody>
</table>6.  Select **Submit**.

    Newly allocated spaces matching the workplace entity are automatically added to the neighborhood. If an entity allocation is removed from a space, the space is automatically removed from the neighborhood.

7.  After new spaces sync into the neighborhood, select **Execute user assignments** on the neighborhood page \(or wait for the daily scheduled job to run\).

    The user assignment rules recalculate capacity and update employee access.


