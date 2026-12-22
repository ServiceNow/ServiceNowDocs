---
title: Add qualifiers to a task bundling policy
description: Add qualifiers to task bundling policies to define whether policies apply for either assignment groups or territories with Field Service Task Bundling.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/add-qualifier-bundling-policy.html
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

# Add qualifiers to a task bundling policy

Add qualifiers to task bundling policies to define whether policies apply for either assignment groups or territories with Field Service Task Bundling.

## Before you begin

Qualifiers are subcomponents of policies. For more information on how to create a policy, see [Create a task bundling policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/create-a-task-bundling-policy.md).

Role required: wm\_admin

## About this task

Qualifiers dictate which work order tasks are targeted for bundling. Qualifiers are required for policies to run.

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Dynamic Bundling Administration** &gt; **Policies**.

2.  Open an existing policy.

3.  In the **Qualifiers** related list, select **New**.

4.  Select one of the following:

    -   Enter an **Assignment Group** to assign the policy to an assignment group.
    -   Enter a **Territory** to assign the policy to a territory.

        **Note:** **Assignment Group** appears by default. To replace with **Territory**, see [Enable the Field Service territory model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/workforce-optimization-for-field-service/enable-territory-model.md).

5.  Select **Submit**.


