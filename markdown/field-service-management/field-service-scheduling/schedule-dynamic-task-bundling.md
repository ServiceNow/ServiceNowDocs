---
title: Schedule dynamic task bundling
description: Schedule dynamic bundling to run at a specified time with Field Service Task Bundling.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/schedule-dynamic-task-bundling.html
release: brazil
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Dynamic Task Bundling, Task Bundling, Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Schedule dynamic task bundling

Schedule dynamic bundling to run at a specified time with Field Service Task Bundling.

## Before you begin

Role required: wm\_admin

## About this task

Schedule and define the conditions used to bundle work order tasks dynamically. The schedule script only considers tasks in the **Draft** state when bundling.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  Open **Schedule Dynamic Bundling Execution**.

3.  Select **Active**.

4.  Select **Conditional** to define the conditions used to run dynamic bundling.

    Toggling **Conditional** opens an empty **Condition** script field.

5.  Select a Run type.

    **Note:** For more information on Run types, see [Automatically run a script of your choosing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ScheduleAScriptExecution.md).

6.  Select **Update**.


