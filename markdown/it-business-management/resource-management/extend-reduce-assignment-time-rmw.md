---
title: Extend or reduce duration of an assignment
description: Extend or reduce the duration of an assignment from the grid view in the Resource Management Workspace when the work duration shifts. The system updates the assignment dates and recalculates the allocated effort across the new date range based on the effort redistribution property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/resource-management/extend-reduce-assignment-time-rmw.html
release: brazil
product: Resource Management
classification: resource-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [extend assignment, reduce assignment, resource assignment dates, resource management workspace]
breadcrumb: [Using Resource Management Workspace, Use, Resource Management Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Extend or reduce duration of an assignment

Extend or reduce the duration of an assignment from the grid view in the Resource Management Workspace when the work duration shifts. The system updates the assignment dates and recalculates the allocated effort across the new date range based on the effort redistribution property.

## Before you begin

-   Enable the com.snc.resource\_management.redistribute\_effort\_on\_extend\_reduce property from system properties. For more information, see [Resource Management properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/r_ResourceProperties.md).
-   Captured actual efforts aren't affected.
-   Role required: it\_project\_manager or resource\_manager

## About this task

When you extend a resource assignment, the system checks the new end date against the employment dates of the resource.

-   User-based resource assignment: If the new end date is after the employment end date, the system extends the assignment. It informs you that the resource is not allocated for the complete duration.
-   Group resource assignment: The system checks each member of the group. It informs you separately about each member whose employment start or end date falls within the assignment dates.

## Procedure

1.  Navigate to **Workspaces** &gt; **Resource Management Workspace**.

2.  Select the Resource cards icon \(\[Omitted image "rmw-resource-cards-L1-icon.png"\] Alt text: Resource cards icon.\) from the main menu and open a resource card.

3.  Select the chevron icon \(\[Omitted image "rmw-chevron-image.png"\] Alt text: Chevron icon.\) to expand the resource view.

4.  Locate the row for the resource assignment you want to update from either assigned work or unassigned work.

5.  Update one or both of the following date fields to extend or reduce the assignment:

    -   Start date: Move earlier to extend the assignment or later to reduce it.
    -   End date: Move later to extend the assignment or earlier to reduce it.
6.  Save the change.


## Result

Once the dates are updated, the initial effort is recalculated for the entire assignment duration including the new date range.

**Parent Topic:**[Using Resource Management Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/using-rmw.md)

