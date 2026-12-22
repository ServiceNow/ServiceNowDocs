---
title: Analyze space utilization by workplace entity
description: Use the Space Optimization dashboard in Workplace Central to measure the capacity and utilization of a workplace entity without building custom reports.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-central/analyze-space-utilization-by-workplace-entity.html
release: australia
product: Workplace Central
classification: workplace-central
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 2
breadcrumb: [Working with Workplace Analytics, Use, Workplace Central, Workplace Service Delivery, Employee Service Management]
---

# Analyze space utilization by workplace entity

Use the Space Optimization dashboard in Workplace Central to measure the capacity and utilization of a workplace entity without building custom reports.

## Before you begin

The Workplace Central and Workplace Space Management applications must be installed.

The scheduled job **Workplace Analytics Space Management report data generation** must run before you open the dashboard for the first time. For more information, see [Run the scheduled job for the Space Optimization dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/run-job-space-opt-dashboard.md).

Role required: sn\_wsd\_spcmgmt.space\_planner, sn\_wsd\_spcmgmt.manager, sn\_wsd\_rsv.manager, or sn\_wsd\_core.workplace\_manager

## Procedure

1.  Navigate to **All** &gt; **Workplace Central** &gt; **Workplace Central**.

2.  On the side navigation, select the **Workplace Analytics** module.

3.  Open the **Space Optimization** dashboard.

4.  Use the dashboard filters to select the **Entity type**, such as **Division** or **Business Unit**, and then select a workplace entity.

    You can also filter the data by date, region, site, campus, and allocation.

    \[Omitted image "space-optimization-workplace-entity-analytics.png"\] Alt text: View Space utilization by workplace entity.

5.  Review the metrics for the selected workplace entity.

    For example, the **Space utilization by workplace entity** report compares the average capacity and the average utilization of the entity. Use the metrics to:

    -   Compare the seats allocated to an entity with the seats assigned to employees.
    -   Track occupancy and reservation trends by entity.
    -   Identify unassigned or underutilized capacity, such as empty desks or excess square footage in a building.

## Result

You can see how much of the space allocated to a workplace entity is used, and which entities hold more space than they need.

## What to do next

To see the same entity-based allocations visually, group the stack plan by workplace entity. For more information, see [View space allocations by workplace entity on the stack plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/view-space-allocations-by-workplace-entity.md) and [Group the stack plan by workplace entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/group-stack-plan-by-workplace-entity.md).

**Parent Topic:**[Working with Workplace Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/working-with-workplace-analytics.md)

**Related topics**  


[View Space Optimization metrics]()

[View Occupancy Dashboard]()

[View Lease Administration metrics]()

[View Maintenance Management metrics]()

[Manage Workplace Dashboards]()

[Working with Workplace Entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/working-with-workplace-entities.md)

[Workplace entities in Workplace Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/workplace-entities-in-workplace-central.md)

