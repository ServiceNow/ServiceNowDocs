---
title: Add a workstream to the AI Asset Onboarding V2 playbook
description: Add a parallel workstream that creates its own governance tasks from a decision table and records its status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/add-playbook-workstream.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 6
keywords: [workstream, playbook, AI Asset Onboarding V2]
breadcrumb: [Workstreams in the AI Asset Onboarding V2 playbook, Define onboarding tasks, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Add a workstream to the AI Asset Onboarding V2 playbook

Add a parallel workstream that creates its own governance tasks from a decision table and records its status.

## Before you begin

The topics in [Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md), [Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md), and [Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md) before you start.

Role required: admin

## About this task

Add a workstream when a team outside the default workstreams needs its own governance tasks during onboarding, without holding up the others.

A workstream is a separate subflow that the onboarding orchestrator runs in parallel with the default workstreams. Build the workstream in its own subflow. Don't add its logic directly to the orchestrator.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

2.  Create a decision table for your workstream, with the same inputs and results as the default AI risk management decision table.

    The inputs are **AI asset governance details** and **Phase**. The results include **Task type** and **Duplicate check**. For the columns, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md).

3.  Add a row for each task type that the workstream creates.

    Set the conditions, the task type, and the Duplicate check flag for each row. Set the decision table to return all matching rows. For a full description of the edit decision tables using draft authoring task, see [Edit decision tables using draft authoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/edit-decision-tables-using-draft-authoring.md).

4.  Copy the risk management subflow for the asset class that your workstream is based on.

    The orchestrator calls three protected risk management subflows: AI asset risk management for AI systems, AI model and dataset risk management, and MCP server risk management. Use the copy as the starting point for your workstream logic. For the steps, see [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md).

5.  Open your copy for editing, and select your decision table in the decision flow logic.

    For a full description of the edit flow task, see [Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md).

6.  Choose a creation pattern, and build the task creation logic in your subflow.

    See [Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md) for the three patterns. Use your own error codes. Don't reuse the default error codes of the playbook.

7.  Wrap each task creation branch in a Try block and a Catch block.

8.  Add the **Update AI asset playbook status** action with the start status before each task is created.

    Set the **Level** to the level that you record, which is the orchestrator, the workstream, or the task. For the task level, set the task type. Map the **Phase** and **AI asset approval request** inputs, which are required. The status records show each attempt.

9.  Add the **Update AI asset playbook status** action with the complete status after each task is created.

10. Add the **Update AI asset playbook status** action with the fail status in each Catch block.

11. Copy the AI asset onboarding orchestrator.

    For a full description of the copy subflow task, see [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md).

12. Open your copy of the orchestrator for editing, and add a branch that calls your workstream subflow.

    Place the new branch beside the existing branches. Don't place it after them, because that serializes the workstreams. For a full description of the edit flow task, see [Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md).

13. Publish each copied subflow.

    Subflows are published, not activated. For a full description of the publish subflow task, see [Publish a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/publish-subflow.md).

14. Duplicate the AI Asset Onboarding V2 playbook.

    For a full description of the duplicate process task, see [Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md).

15. Replace each orchestrator activity in the duplicate playbook with your copy of the orchestrator.

    The playbook has four automation activities that call the orchestrator: Assess, Development plan, and one each in the Build and Test and Deploy stages. Replace every one, or the phases that you skip keep running the default orchestrator. For a full description of the add playbook activity task, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md).

16. Complete the steps in [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md).

    The last steps of that task activate your duplicate playbook. For a full description of the activate flow task, see [Activate a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-activate.md).


## What to do next

Add an AI asset that matches a row in your decision table, and then move it into the stage that the row applies to. Confirm that the records for your workstream in the **Playbook Lifecycle Execution Status** list \(open `sn_ai_asset_mgmt_playbook_stat.list` from the navigation filter\) show **Completed** for each task type, and that the tasks appear in the expected activity.

To update the conditions or results of a task type that your workstream creates, see [Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md).

**Parent Topic:**[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

**Related topics**  


[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md)

[Publish a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/publish-subflow.md)

