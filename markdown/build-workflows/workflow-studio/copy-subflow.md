---
title: Copy a subflow
description: Copy a subflow to give it a new name and move it to another application scope.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/copy-subflow.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Build subflows, Flows, subflows, and actions, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Copy a subflow

Copy a subflow to give it a new name and move it to another application scope.

## Before you begin

Role required: admin or flow\_designer

## About this task

You can copy a subflow to give it a new name or move it to another application scope. The new subflow has the same subflow properties, inputs, actions, flow logic, and outputs as the source subflow.

You can't copy subflows that have a protection policy. You must have write access to a subflow to copy it.

## Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Workflow Studio**.

2.  On the homepage, select **Subflows**.

3.  Select the subflow that you want to copy.

4.  Click the more actions icon \(\[Omitted image "more-actions-menu-icon.png"\] Alt text: More actions menu\) and select **Copy subflow**.

    **Note:** If the **Copy subflow** option is not visible, then you don't have permission to copy the subflow. This could be because the subflow has a protection policy or because you lack the necessary user role or developer permissions.

5.  In **New subflow name**, enter a unique name you want the copied subflow to have.

    \[Omitted image "example-copy-subflow-modal.png"\] Alt text: Copying an item review subflow.

6.  From **Application**, select the application scope where you want to copy the subflow.

7.  Select **Copy**.


## Result

\[Omitted image "example-copy-subflow-result.png"\] Alt text: New copied subflow.

Workflow Studio opens the new subflow.

**Parent Topic:**[Building subflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/subflows.md)

