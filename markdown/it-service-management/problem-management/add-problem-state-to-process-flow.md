---
title: Add a state to the problem process flow
description: Add the new state to the process flow bar on the problem form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/add-problem-state-to-process-flow.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Problem state model customization, Configuring Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add a state to the problem process flow

Add the new state to the process flow bar on the problem form.

## Before you begin

Role required: admin

## About this task

This topic uses a worked example that adds the **Pending Approval** state \(value `105`\) between **Root Cause Analysis** \(`103`\) and **Fix in Progress** \(`104`\).

The process flow renders from the `sys_process_flow` table. Before the change, the form shows six stages with orders 100 to 700: New 100, Assess 200, Root Cause Analysis 300, Fix in Progress 400, Resolved 600, and Closed 700.

\[Omitted image "prb-state-06\_processflow\_before.png"\] Alt text: Problem form process flow bar with six stages.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Process Flow**.

2.  Select **New**.

3.  Fill in the form.

    -   **Name**: Problem Management - Pending Approval
    -   **Label**: Pending Approval
    -   **Table**: `problem`
    -   **Condition**: `state=105^EQ`
    -   **Order**: `350`
    -   **Active**: selected
4.  Select **Submit**.


## Result

The process flow bar shows seven stages, with Pending Approval between Root Cause Analysis and Fix in Progress.

\[Omitted image "prb-state-06\_processflow\_after.png"\] Alt text: Problem form process flow bar with seven stages.

The **Make Problem State read only** UI policy has no condition, so it already covers the new state. The **Hide Resolution Code when state is not resolved or closed** UI policy also needs no change.

**Parent Topic:**[Problem state model customization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/problem-state-model-customization.md)

