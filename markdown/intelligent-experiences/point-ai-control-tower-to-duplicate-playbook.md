---
title: Point the playbook configuration to a duplicate playbook
description: Set the playbook configuration record so that Super Intelligence Control Tower runs your duplicate of the AI Asset Onboarding playbook.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 5
keywords: [playbook configuration, duplicate playbook, AI Asset Onboarding V2]
breadcrumb: [Define onboarding tasks, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Point the playbook configuration to a duplicate playbook

Set the playbook configuration record so that Super Intelligence Control Tower runs your duplicate of the AI Asset Onboarding playbook.

## Before you begin

A duplicate of the AI Asset Onboarding V2 playbook to run in Control Tower must exist. For a full description of the add playbook activity task, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md). For the add playbook workstream task, see [Add a workstream to the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-playbook-workstream.md).

Role required: admin

## About this task

New AI assets keep running the default playbook until the playbook configuration record points to your duplicate.

The playbook configuration record sets the playbook that Control Tower runs for new AI assets.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**, and then select your duplicate playbook to open it in Workflow Studio.

2.  Add a trigger of type **Record Create** to your duplicate playbook.

    Set the table to **AI Asset Approval Request**, set the condition to **Type** is **Onboarding**, and run the trigger on insert only. These settings start your playbook for the same requests that start AI Asset Onboarding V2. Map the **Parent record** input of the playbook to the record that triggers it, the AI asset approval request. Add the trigger before you change the **Playbook record** field, because the default playbook stops starting new requests as soon as the field points to your duplicate. For the trigger settings, see [Defining triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/process-automation-designer-triggers.md).

3.  In the navigation filter, enter `sys_playbook_experience_configuration.list`.

4.  Open the playbook configuration record whose **Active** value is **true** and whose **Playbook record** is AI Asset Onboarding V2.

    The **Playbook Experience** column shows the name of the experience.

5.  In the **Playbook record** field, select your duplicate playbook, and then save the record.

    **Note:** The playbook configuration record belongs to the AI Asset Management application. Verify that the current application scope is AI Asset Management before you change the field. If the scope is a different application, the record opens as read-only.

6.  Deactivate the AI Asset Onboarding V2 playbook.

7.  Activate your duplicate playbook.

    For the activation steps, see [Activate a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-activate.md).


## What to do next

Add an AI asset, and then confirm that it runs in your duplicate playbook.

Review the assignment group and assignee for the manual activities in your duplicate. For more information, see [Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md).

**Parent Topic:**[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

**Related topics**  


[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

