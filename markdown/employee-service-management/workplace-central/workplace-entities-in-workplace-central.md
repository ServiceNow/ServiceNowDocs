---
title: Workplace entities in Workplace Central
description: Use workplace entities to plan space, model changes in scenarios, and control neighborhood access by business group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-central/workplace-entities-in-workplace-central.html
release: australia
product: Workplace Central
classification: workplace-central
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 6
breadcrumb: [Explore, Workplace Central, Workplace Service Delivery, Employee Service Management]
---

# Workplace entities in Workplace Central

Use workplace entities to plan space, model changes in scenarios, and control neighborhood access by business group.

A workplace entity represents a business group in your organization, such as a business unit or a marketing unit. Workplace entities are organized in a parent-child hierarchy by entity type, so you can allocate and analyze space by the same structure that your business uses. For information about creating entity types and entities, see [Configure Workplace entity and entity types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-core/workplace-entity.md).

In Workplace Central, workplace managers and space planners use workplace entities to analyze space. They can identify which business groups occupy a floor and how much space each group uses. They can also locate unallocated space.

## How workplace entities help you plan space

-   **Visualize allocations**

    On the stack plan, group the spaces of a building by workplace entity. The stack plan shows each group with its own color and legend entry. Use the legend to see how floors are divided between business groups and where capacity is unused. For more information, see [Use Stack Plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/use-stack-plan.md) and [Edit or view a building's spaces based on workplace entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-a-building-s-spaces-based-on-workplace-entities.md).

-   **Model changes in scenarios**

    In a scenario, allocate spaces to workplace entities by resizing a bar, moving it to a different floor, or dragging it between floors. The spaces are allocated from or added to a parent entity or to unallocated spaces. You can then review the scenario before you publish it. For more information, see [Group the stack plan by workplace entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/group-stack-plan-by-workplace-entity.md) and [View space allocations by workplace entity on the stack plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-space-allocations-by-workplace-entity.md).

-   **Control neighborhoods**

    Create neighborhoods for the spaces that a business group uses, and assign users to them with user assignment rules. You can filter the users for a rule by workplace entity or by other user attributes. You can also restrict a neighborhood so that only its assigned users can use its spaces. For more information, see [Manage a single neighborhood](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/manage-single-neighborhood.md) and [Restrict a neighborhood to its assigned users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/restrict-a-neighborhood.md).

-   **Measure utilization**

    On the Space Optimization dashboard, filter data by workplace entity and compare the average capacity and average utilization of each entity. Use the results to decide where to expand, reduce, or reassign space. For more information, see [View Space Optimization metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-space-opt-analytics.md).


## How the hierarchy affects allocations

Because workplace entities are hierarchical, a space allocated to a child entity also counts toward its parent. When you allocate space in a scenario, you choose the parent entity or the unallocated spaces that the allocated spaces are taken from. For more information about how allocations work, see [Allocation types and their impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-space-management/setting-an-allocation-and-its-impact.md).

## Before you start

-   Create the workplace entity types and workplace entities that match your organization. See [Add a workplace entity type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-core/add-a-workplace-entity-type.md) and [Add workplace entities to an entity type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-core/add-workplace-entities-to-an-entity-type.md).
-   Make sure that the Workplace Space Management application is installed to use the stack plan and scenarios.

**Parent Topic:**[Explore Workplace Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/workplace-central.md)

**Related topics**  


[Lists module]()

[Workplace Analytics]()

[Space Planning]()

[Space Optimization]()

[Scenario Planning]()

[Schedule Planning]()

[Space assistance]()

[Event Planner]()

[Move Management]()

[Case management]()

[Kiosk Indoor Mapping]()

[Working with Workplace Entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/working-with-workplace-entities.md)

[View space allocations by workplace entity on the stack plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-space-allocations-by-workplace-entity.md)

[Group the stack plan by workplace entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/group-stack-plan-by-workplace-entity.md)

[Edit or view a building's spaces based on workplace entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-a-building-s-spaces-based-on-workplace-entities.md)

[Analyze space utilization by workplace entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/analyze-space-utilization-by-workplace-entity.md)

[Workplace entity features in Workplace Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/workplace-entity-features-in-workplace-central.md)

