---
title: Define onboarding tasks and trigger conditions
description: Configure the AI Asset Onboarding V2 playbook to control which governance tasks are created when an AI asset is onboarded in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/configure-onboarding-lifecycle-task.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 10
keywords: [onboarding lifecycle task, onboarding configuration]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Define onboarding tasks and trigger conditions

Configure the AI Asset Onboarding V2 playbook to control which governance tasks are created when an AI asset is onboarded in Super Intelligence Control Tower.

## Before you begin

AI Asset Onboarding V2 requires AI Asset Management 6.4 and Control Tower 7.1 to both be installed. The decision table columns and the skipped closure of later tasks also need AI Risk and Compliance Integration with Control Tower 23.4.1.

A duplicate of AI Asset Onboarding V2 must exist before you change the playbook, its flows, or its subflows. You don't need a duplicate to edit the AI risk management decision table, which you edit in place. For more information, see [Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md).

The impact assessment templates are published. If a template isn't published, the playbook doesn't create the Assess tasks.

Role required: admin

## About this task

Configuring the tasks helps each AI asset get governance work that fits its phase and risk classification, and that the right people receive it.

The AI Asset Onboarding V2 playbook creates the onboarding tasks. Each playbook phase runs an automation that creates the tasks for that phase, and a list activity shows them. A change of playbook applies to new AI assets only. An AI asset that is already in a playbook keeps the playbook it started in.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

2.  If the page shows the **Switch to AI Asset Onboarding V2** card, select **Review and switch**.

    The switch starts the migration utility. For a full description of the migration task, see [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).

3.  Confirm that the **Playbook record** field on the playbook configuration record points to the playbook you want to run.

    The field isn't on the Playbooks page. To open the playbook configuration record, see [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md). After the switch, the field points to AI Asset Onboarding V2. If you customize the playbook, point the field to your duplicate.

4.  Select the **Decision tables** tab, and then review the rows of the decision table that the playbook uses to see if any changes are required.

    To change the conditions or results of the row, see [Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md).To add a task, add a row to the table.

5.  Review the assignment group and assignee for manual activities.

    1.  If you customized the playbook, select the **Playbooks** tab, and then select your duplicate playbook to open it in Workflow Studio.

        The default playbook is protected, so make assignee changes on your duplicate. If you customized the subflows, see [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md). To add an activity or workstream, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md) and [Add a workstream to the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-playbook-workstream.md).

    2.  Select the activity card for a manual activity.

    3.  Select the **Automation** tab and update the **Assignment group** or **Assigned to** to the group or user that receives the manual activity.

        For full descriptions of the process, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md).

    4.  Repeat the previous two substeps for each manual activity.

6.  Activate the playbook.

    For a full description of the activation task, see [Activate a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-activate.md).


## Result

When an AI asset is onboarded, the playbook creates the onboarding tasks for each phase, based on the configuration that you set.

-   If the tasks are wrong or missing, review steps 3 through 5. Confirm that the **Playbook record** field points to your duplicate, that a decision table row matches the asset's playbook phase and risk classification, and that the duplicate playbook is active.
-   If the tasks appear as expected, no further configuration is needed. New AI assets use the playbook.

## What to do next

Test your configuration with a new AI asset.

1.  Add an AI asset whose risk classification matches a row in your decision table. For more information, see [Create AI system assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-system-assets-newexperience.md).
2.  Move the asset to managed and start the onboarding review. For the steps, see [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md).
3.  On the **Lifecycle** tab, open the **Onboard** phase and confirm that the expected tasks appear.

The playbook assigns each task according to the assignment configured for that task. For who receives each task, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md). For the notifications that the assignees receive, see [Email notifications in Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-email-notifications.md).

-   **[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)**  
Edit the AI risk management decision table to change when a task is created, who receives it, and how it is set up, or to add a task by adding a row.
-   **[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)**  
Workstreams are separate contributions that the onboarding orchestrator runs in parallel for each stage of the playbook.
-   **[Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md)**  
Set the playbook configuration record so that Super Intelligence Control Tower runs your duplicate of the AI Asset Onboarding playbook.

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md)

[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[Email notifications in Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-email-notifications.md)

[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)

