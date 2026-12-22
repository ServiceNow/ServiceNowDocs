---
title: Generate child tasks for CWM tasks
description: Use AI to create child tasks for a large and complex CWM task in the List view. Child tasks are generated from the task's details, reducing manual work breakdown effort.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/generate-subtasks-for-cwm-tasks.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [subtasks, child tasks, ServiceNow Otto, AI generation, CWM, task, hierarchy, generate]
breadcrumb: [Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate child tasks for CWM tasks

Use AI to create child tasks for a large and complex CWM task in the List view. Child tasks are generated from the task's details, reducing manual work breakdown effort.

## Before you begin

-   Verify that ServiceNow Otto for Collaborative Work Management \(CWM\), including its prerequisites, is configured on your instance. See [Configure ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/configure-now-assist-for-collaborative-work-management.md).
-   A task must exist in the CWM board.
-   You must have write access to the space that contains the Board.

Role required: sn\_cwm\_ai.cwm\_ai\_user

## About this task

AI generates child tasks from any CWM task type by analyzing these task details:

-   Short description and description
-   Priority, start date, and end date
-   Values in the Board's custom columns. Empty columns and formula columns aren't included.

Generated child tasks can also get values in those custom columns when AI can infer them from the task details. People and reference columns aren't set. For choice columns, only the column's existing choices are used.

Each generated child task gets a priority based on the parent task's priority. Start and end dates are optional. They're set only when AI can infer them from the task details, and they fall within the parent task's start and end dates. If the parent task has no dates, the child tasks don't get dates either.

If the task description doesn't provide enough context, child tasks can't be generated. Generated child tasks appear as a hierarchy under the parent task in the List view.

If a task has child tasks, the existing child tasks are analyzed and aren't duplicated when the skill runs.

**Note:** It isn't supported for connected work items, such as incident, change, problem, or demand tasks.

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From a space, select a Board.

3.  Select the **List** view.

4.  Move the cursor over the short description of the task.

    \[Omitted image "generate-subtasks-cwm.png"\] Alt text: The Generate Subtasks option on a task row in the List view.

    The Generate Subtasks icon appears on the row.

5.  Select the Generate Subtasks icon.

    The icon changes to a loading indicator while AI generates the child tasks, then returns to the original icon when the generation is complete.


## Result

The generated child tasks are inserted as a hierarchy under the parent task in the List view.

A message shows how many child tasks were created. If no valid child tasks are generated, a message asks you to try again.

**Parent Topic:**[Managing work using Boards in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-boards.md)

