---
title: Edit the AI risk management decision table
description: Edit the AI risk management decision table to change when a task is created, who receives it, and how it is set up, or to add a task by adding a row.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/update-playbook-task-type.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 10
keywords: [task type, decision table, AI Asset Onboarding V2]
breadcrumb: [Define onboarding tasks, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Edit the AI risk management decision table

Edit the AI risk management decision table to change when a task is created, who receives it, and how it is set up, or to add a task by adding a row.

## Before you begin

The AI risk management decision table isn't protected, so you edit it in place. You don't need to copy a subflow or duplicate the playbook. The playbook, the orchestrator, and the risk management subflows are still protected. For the full chain, see [Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md).

Role required: admin

## About this task

Edit the table when a task is created at the wrong time for your governance process, or when you want to change the title, description, priority, due date, assignee, reviewer, or assessment template of a task that the playbook already creates.

Add a task when your governance process needs one that the default playbook doesn't create. Each row that matches the asset creates its own task, so you can add a second task of a type that an activity already has by adding a row with a different title. The table applies to AI systems. The risk management subflow for AI models and datasets creates tasks only in the Assess phase, and the MCP server subflow creates no tasks.

Changing the conditions of a row changes when the task is created. Changing the result columns of a row changes the task that the row creates. For what each column controls, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

2.  Select the **Decision tables** tab, and then select **AI risk management decision table**.

3.  Create a draft of the table.

    The table opens in Workflow Studio in a new browser tab. For a full description of the edit decision tables using draft authoring task, see [Edit decision tables using draft authoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/edit-decision-tables-using-draft-authoring.md).

4.  Select the row to change, or add a decision row to add a task.

    To add a task, set the **Phase** and **Risk classification** conditions, and then set the **Task type** and **Duplicate check** results in the next step.

5.  Change the conditions or the results of the row.

    1.  To change when the task is created, change the **Phase** or **Risk classification** condition.

        Leave the **Risk classification** condition empty to create the task for every risk classification. The table also has a default row that returns only **Duplicate check** set to false. Leave the default row unchanged.

    2.  If you added a row, set the **Task type** result, and set **Duplicate check** to `true` to help prevent a second task of the same type, phase, and title for the same asset.

        The **Task type** list offers only these values: Impact assessment, Risk assessment, Perform control attestation, Conformity assessment, Create control attestations, and Information collection. For all task type values, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md).

        **Note:** The playbook copies a change of task state to the linked AI system task only for task types 3 through 10.

    3.  To change the task, change the result columns, such as **Title**, **Description**, **Due in \(days\)**, **Priority**, **Task assignee**, **Task reviewer**, or **Assessment template**.

        To include the name of the AI asset in a title, enter `{asset_name}`.

        **Note:** For a Risk assessment row, the task assignee and task reviewer are always the AI asset analyst. The **Task assignee**, **Task reviewer**, and dynamic assignee and reviewer columns have no effect on that row.

        **Note:** **Due in \(days\)** counts calendar days, not business days. Workflow Studio also heads a column that points to another record with the table that it points to, not with the column name: **Responsible team** is headed **Group \[sys\_user\_group\]**, and **Task assignee** and **Task reviewer** are both headed **User \[sys\_user\]**. Identify these columns by their position in the row.

6.  Publish the table.

    For a full description of the publish step, see [Edit decision tables using draft authoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/edit-decision-tables-using-draft-authoring.md).


## What to do next

Add an AI asset that matches the updated row, and move it into the playbook phase that the row applies to. Open the **Lifecycle** tab of the AI asset, open the phase, and confirm that the task is created. Then, in the navigation filter, enter `sn_ai_asset_mgmt_playbook_stat.list` to open the **Playbook Lifecycle Execution Status** list. Find the record for the task type and confirm that its **Status** is **Completed**, not **Failed**. If the row has **Duplicate check** set to true, confirm that the task is created only once.

**Parent Topic:**[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

**Related topics**  


[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[AI risk management decision table reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md)

[Use decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/use-decision-tables.md)

[Edit decision tables using draft authoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/edit-decision-tables-using-draft-authoring.md)

