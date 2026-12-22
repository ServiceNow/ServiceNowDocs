---
title: Schedule Optimization
description: Schedule Optimization enables you to optimize task scheduling, auto-assign tasks, and adapt to changing conditions. You can create the best possible schedule that maximizes task assignment and minimizes travel time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/schedule-optimization.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Optimize Scheduling and Dispatching, Explore, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Schedule Optimization

Schedule Optimization enables you to optimize task scheduling, auto-assign tasks, and adapt to changing conditions. You can create the best possible schedule that maximizes task assignment and minimizes travel time.

## Example: Emergency Scheduling

A customer reports a high-priority outage that requires immediate response. The system flags the outage as high priority, reprioritizes existing schedules, identifies an available technician, and reassigns jobs while updating all impacted appointments.

|Step|Actor|Action|
|----|-----|------|
|1|System|Flags outage as P1|
|2|System|Evaluates existing schedule|
|3|System|Reorders jobs by priority|
|4|System|Identifies available technician|
|5|System|Assigns emergency job|
|6|System|Updates impacted appointments|

## Key Benefits

-   **Boost customer satisfaction**

    Create more predictable schedules, give preference to high-priority work, and help ensure SLAs are met. Focus on solving exceptional cases while Schedule Optimization handles the majority of tasks.

-   **Decrease costs**

    Coordinate and direct a large number of agents efficiently. Schedule the best resource to help ensure a first-time fix. Reduce travel time and overtime.

-   **Increase revenue**

    Fit more jobs into working hours to boost customer satisfaction and loyalty.

-   **Agent productivity**

    Increase agent productivity by enabling quick transitions between assignments. Minimize travel time to reduce fuel consumption and lower emissions.


## Schedule Optimization based on territories

Use Schedule Optimization with Field Service Territory Planning to schedule complex multi-territory assignments. Assign tasks to agents whether they're primary or secondary members of a single or multiple territories. For more information, see [Territory-Based Optimization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/territory-based-optimization.md).

## Intra-day Schedule Optimization

Intra-day Optimization reorganizes schedules for groups or territories in real-time based on changing conditions. This is useful when tasks are canceled, delayed, or new tasks come in. For example:

-   A cable service provider deals with last-minute cancellations.
-   A weather event results in new, high-priority repair tasks.
-   A technician calls out sick for the day.

## Schedule Optimization for Planned Crews

Use schedule optimization to optimize task assignments to planned crews.

## Schedule Optimization with Workforce Optimization for Field Service

Use Schedule Optimization to consider agents' schedule and events from the Workforce Optimization for Field Service application to auto-assign tasks.

Schedule optimization uses technician schedules and event attributes from Workforce Optimization for Field Service to automatically assign tasks and improve scheduling accuracy.

## Schedule Optimization based on Field Service Agent Efficiency

Use Field Service Agent Efficiency with Schedule Optimization to identify, schedule, and assign tasks to the most appropriate agent based on the agent efficiency and an accurate estimated duration.

For example, the optimization engine can decide on scheduling an agent who might be closer but with a higher penalty value versus someone distant with a lower penalty value.

**Related topics**  


[Configuring Schedule Optimization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/schedule-optimization-engine.md)

