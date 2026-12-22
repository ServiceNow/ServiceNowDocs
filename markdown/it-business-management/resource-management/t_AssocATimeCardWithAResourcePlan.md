---
title: Associate a time card with a resource plan
description: If one resource is allocated to identically named tasks in two resource plans. Use the following procedure to specify the resource plan the time card should be allocated to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/resource-management/t\_AssocATimeCardWithAResourcePlan.html
release: brazil
product: Resource Management
classification: resource-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Resource plans, Resource Management classic, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Associate a time card with a resource plan

If one resource is allocated to identically named tasks in two resource plans. Use the following procedure to specify the resource plan the time card should be allocated to.

## Before you begin

Role required: resource\_manager

## About this task

-   A resource plan can be associated with a time card only if the resource plan contains [hard allocations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/r_AllocatingResources.md) for the user.
-   If a resource plan isn’t associated manually to a time card, then a resource plan is auto-associated. The auto-association is done based on the selected **Task** in the time card.

## Procedure

1.  Navigate to the **All** &gt; **Time Cards** &gt; **All**.

2.  Select a time card.

3.  Configure the form to add the **Resource plan** field.

4.  In the **Resource plan** field, select the plan to which the time card should be allocated.

    Only resource plans that contain the selected task are listed.

    \[Omitted image "ResourceCostsTimeCard.png"\] Alt text: Screenshot for a time card configured with Resource Plan

5.  Select **Update**.


**Parent Topic:**[Resource plans](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/c_ResourcePlans.md)

**Related topics**  


[Create a resource plan]()

[Use Resource Finder to analyze resource availability]()

[Create an operational resource plan]()

[Request resources]()

[Confirm a resource plan]()

[Confirm and allocate a resource plan]()

[Request a change to a resource plan]()

[Recalculate costs of a resource plan of a project or demand]()

[Update cost plan related to a resource plan]()

[Complete a resource plan]()

[Cancel a resource plan]()

[Delete a resource plan]()

[Extend a resource plan]()

[Request extension of an allocated resource plan]()

[Allocate resources for the extended period]()

[Reduce the duration of a resource plan]()

[Time zones in resource plans]()

