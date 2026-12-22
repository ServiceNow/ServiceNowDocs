---
title: Track order tasks and associated projects
description: With the SPM integration, project managers and fulfillment agents or managers can track projects in Strategic Portfolio Management that have associated order tasks in Order Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/using-spm-integration.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Order Management integration with Strategic Portfolio Management, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Track order tasks and associated projects

With the SPM integration, project managers and fulfillment agents or managers can track projects in Strategic Portfolio Management that have associated order tasks in Order Management.

## Before you begin

Role required: it\_project\_manager, to track and update projects as a project manager

## About this task

When fulfillment managers and agents update or complete order tasks, Order Management automatically synchronizes project states between SPM and order line items, task and domain order states, and project task and order task states.

## Procedure

1.  As a project manager, track projects for planned order tasks in SPM.

    You can review and update projects that have been created for tracking planned order tasks using the Project Portfolio Management application in SPM.

    1.  Navigate to **All** &gt; **Projects** &gt; **Project Workspace**.

    2.  Select the project for the order item.

        **Note:** The **Project Name** is the name assigned when Order Management created the project using the specified project template.

    3.  To review an order fulfillment project and its state, select the **Details** tab, then scroll down to the **Project Tasks** tab.

        Review project tasks, State, and Percent complete.

        \[Omitted image "ppm-project-list-view-states.png"\] Alt text: List view that shows project tasks, state, and percent complete

    4.  To assess the project status from the project state and project task state, select the **Planning** tab.

        The Gantt chart view displays.

        \[Omitted image "ppm-planning-console-gantt.png"\] Alt text: Gantt chart view of project task state for planned order tasks and status colors indicating if the task is within the planned end date

    5.  To review notes and comments on order tasks from fulfillment agents and managers, select the **Notes** tab.

        The tab shows the comments and status updates from Order Management.

2.  As a fulfillment agent or manager, track fulfillment tasks that have associated projects in Order Management.

    In the Configurable Workspace, you can view the relationship between a project and order line item, project tasks, and order task. Notes and additional comments that you post on order lines and order tasks help you communicate with the project manager responsible for project oversight of the order management tasks.

    1.  View the order line-to-project relationship in the order line item form.

        \[Omitted image "order-line-relationship.png"\] Alt text: Order Line form view that shows Order Line Task Relationship

    2.  View the project task-to-domain order relationship in the domain form.

        \[Omitted image "domain-order-proj-relationship.png"\] Alt text: Domain order form that shows Project Task Oversight tab with parent child task details

    3.  View the order task-to-project task relationship in the order task form.

        \[Omitted image "order-task-proj-relationship.png"\] Alt text: Order task form that shows Project Task Oversight tab with parent child task details

    4.  To see the task number, project number, and order line item number relationship, view the **Details** tab in the order task relationship.

        \[Omitted image "ol-relationship-details-tab.png"\] Alt text: Order line task view that shows Details tab of order line task relationship


