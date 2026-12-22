---
title: Add configurations to a task bundling policy
description: Add configurations to a task bundling policy to control how Dynamic Scheduling and Auto Assign add tasks to bundles and create bundles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/add-configurations-to-a-task-bundling-policy.html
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

# Add configurations to a task bundling policy

Add configurations to a task bundling policy to control how Dynamic Scheduling and Auto Assign add tasks to bundles and create bundles.

## Before you begin

A task bundling policy must exist.

Role required: wm\_admin

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Dynamic Bundling Administration** &gt; **Policies**.

2.  Open the policy.

3.  Select the **Configurations** tab, and then select **New**.

4.  In the **Configuration** field, select the configuration.

    The following configurations are available:

    |Configuration|Description|
    |-------------|-----------|
    |Conflicting tasks shift right|Moves the agent's overlapping tasks later to make room for the new task or bundle.|
    |Force overtime|Lets the agent work past their working hours to fit in the new task or bundle.|
    |Ignore personal events|Lets the new task or bundle overlap the agent's personal events, such as meetings or breaks.|
    |Auto assign creates bundles|Creates a new bundle using tasks from any of the suggested agents. Tasks can move from one agent to another.|
    |Auto assign creates bundles per agent|Creates a new bundle using only the tasks of one agent. Tasks stay with their agent.|
    |Auto assign creates bundles with Work In Progress task|Lets a new bundle include a task the agent is already working on. Requires Auto assign creates bundles or Auto assign creates bundles per agent.|

    **Note:**

    To let Dynamic Scheduling create bundles, add Auto assign creates bundles or Auto assign creates bundles per agent. If you don't add either one, Dynamic Scheduling only adds tasks to existing bundles.

5.  Clear the **Active** check box to turn the configuration off.

6.  In the **Order** field, enter a number.

7.  Select **Submit**.


