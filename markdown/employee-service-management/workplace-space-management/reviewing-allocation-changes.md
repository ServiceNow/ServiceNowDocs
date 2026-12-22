---
title: Reviewing allocation changes
description: Review allocation changes in the Space Allocation Type Change Tracker table to plan changes for your scenarios.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/reviewing-allocation-changes.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Manage, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Reviewing allocation changes

Review allocation changes in the Space Allocation Type Change Tracker table to plan changes for your scenarios.

The Space Allocation Type Change Tracker \[sn\_wsd\_spcmgmt\_space\_allocation\_type\_change\_tracker\] table contains information about allocation changes in your workplace.

You can review the table columns for information about the type of allocation changes.

After you review the allocation changes, you can make changes to your scenario. For example, if the parent of a workplace entity is changed, you can move the existing spaces to the previous parent and allocate spaces from the new parent. If a cost center or department is deleted or made inactive, you can remove the allocations from your scenario.

<table id="table_zfk_2lv_w2c"><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Type of change

</td><td>

Type of allocation change made on the workplace.-   **Inactive**

The allocation was made inactive.

-   **Deleted**

The allocation was deleted.

-   **Reparent**

The parent of the workplace entity was changed.


</td></tr><tr><td>

Cost center

</td><td>

The cost center that is impacted by the change.

</td></tr><tr><td>

Department

</td><td>

The department that is impacted by the change.

</td></tr><tr><td>

Neighborhood

</td><td>

The neighborhood that is impacted by the change.

</td></tr><tr><td>

Workplace Entity

</td><td>

The workplace entity that is impacted by the change.

</td></tr><tr><td>

Deleted record ID

</td><td>

Sys ID of the allocation record that was deleted.This field is filled only if the type of change is **Deleted**.

</td></tr><tr><td>

Domain

</td><td>

Domain in which the allocation was changed.

</td></tr><tr><td>

Parent table

</td><td>

Table in which the type of allocation is stored in.

</td></tr><tr><td>

Previous parent

</td><td>

Previous parent of the workplace entity.This field is applicable for workplace entities and filled only if the type of change is **Reparent**.

</td></tr></tbody>
</table>**Parent Topic:**[Managing workplace locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/Creating-workplace-location-records-using-spce-mgmt.md)

**Related topics**  


[Add a campus]()

[Add a building using Workplace Space Management]()

[Add a floor using Workplace Space Management]()

[Add an area using Workplace Space Management]()

[Add a room using Workplace Space Management]()

[Add a space using Workplace Space Management]()

[Configure a space type as usable with Workplace Space Management]()

[Allocate a cost center, department, or workplace entity]()

[Configure a workspace or desk as flexible or permanent]()

[Update the measurement details of a workplace location]()

[Change the status of a workplace location]()

[Configure a BOMA type]()

[Map a space type with BOMA type]()

[Create a Space Recommender rule]()

[Raise a space assistance request]()

[KPI configuration for Space Planning]()

