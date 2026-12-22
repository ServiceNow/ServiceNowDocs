---
title: AI risk management decision table reference
description: Describes how the AI risk management decision table creates tasks in the AI Asset Onboarding V2 playbook, its conditions and result columns, the predefined rows, and the limits that apply when you edit the table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-playbooks-decision-table-reference.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 16
keywords: [AI Asset Onboarding V2, decision table, AI risk management decision table, playbook, lifecycle tasks]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI risk management decision table reference

Describes how the AI risk management decision table creates tasks in the AI Asset Onboarding V2 playbook, its conditions and result columns, the predefined rows, and the limits that apply when you edit the table.

## Decision table overview

The AI risk management decision table is the one place where you configure the AI risk and compliance tasks of the AI Asset Onboarding V2 playbook. Each row creates one task, and the row sets the task title, description, due date, priority, responsible team, assignee, reviewer, and assessment template. To change an predefined task, edit its row. To add a task, add a row. You don't copy or edit a flow.

To open the table, navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks** and select the **Decision tables** tab. The table opens in Workflow Studio. Users with the Control Tower admin \[sn\_ai\_governance.workspace\_admin\] role can edit and publish it.

The **Decision tables** tab also lists the Onboarding risk decision table template. The template is a reference copy for teams that build their own table. It has the same columns, rows, and descriptions as the AI risk management decision table, and the playbook doesn't run it.

For the other components of the playbook, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md). For the steps to change a task, see [Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md).

## How a row becomes a task

When an onboarding request enters the Assess, Build, or Pre-deploy phase, the playbook runs every row whose conditions match, not only the first match. Two rows that match the same phase create two tasks, so a phase can have several tasks of the same type.

For each matching row, the playbook first applies the **Duplicate check** value. When the check is on, the playbook skips the row if the request already has a task with the same task type and title. Then the **Assessment template** and **Task type** columns decide what the row creates.

|Row setting|What the playbook creates|Assignment|
|-----------|-------------------------|----------|
|The row names an assessment template.|An AI assessment created from the template, and an approval task linked to the assessment.|The assessment goes to the row's task assignee. If the row sets no assignee, it goes to the business owner of the AI system.|
|The task type is Risk assessment.|A risk assessment and its task. The title, description, priority, responsible team, and due date come from the row.|The AI asset analyst is the assignee and the reviewer.|
|Any other row.|A manual AI asset task and the approval task linked to it. Both use the values from the row. Use this kind of row to add a task of your own.|The assignee and reviewer that the row sets.|
|The task type is Create control attestations.|A manual AI asset task and its approval task, as for any other row. After the analyst selects controls and selects **Attest**, the playbook also creates a Perform control attestation task, which has its own description.|The Perform control attestation task goes to the asset owner.|

The AI assessment or AI asset task that is linked to an approval task is assigned to the assignee of the approval task. It also gets the title, description, priority, and due date of the row.

## What the decision table controls

The table controls the risk and compliance tasks for AI assets in the AI Asset Onboarding V2 playbook: the impact assessment, risk assessment, control attestation creation, and conformity assessment tasks, and any task that you add as a row. The conditions limit a row to the Assess, Build, or Pre-deploy phase and, optionally, to a risk classification.

The table doesn't control the following items:

-   The Deploy asset task. The AI asset management task subflow creates it. You can't add, remove, or filter it with a row. To change it, see [Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md).
-   Tasks for AI models and datasets. Their risk subflow creates the impact assessment and risk assessment tasks.
-   Tasks for MCP servers. The playbook creates no tasks for them.
-   The V1 playbook and its flows.

## Columns of the decision table

The table has two condition columns and twelve result columns. The playbook reads the condition columns to decide which rows match, and the result columns to build the task.

|Column|Description|
|------|-----------|
|Phase|Lifecycle phase that the row applies to: Assess, Build, or Pre-deploy.|
|Risk classification|Risk classifications that the row applies to, from the AI asset governance details record: To be determined, Low, Medium, High, Unacceptable, or Critical. Leave the condition empty to apply the row to every risk classification.|

|Column|Description|Behavior|
|------|-----------|--------|
|Task type|Kind of governance task that the row creates.|Decides how the row is handled. The Risk assessment and Create control attestations types have their own handling. Every other type becomes a manual AI asset task unless the row names an assessment template. For the choices, see [Task types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md).|
|Duplicate check|Whether to check for an existing task before the playbook creates one.|Matches on the same request, task type, and title. This column was named Check duplicate in earlier releases.|
|Title|Short description of the task.|Up to 100 characters. Enter `{asset_name}` to include the name of the AI asset. Any other token stays as you wrote it. If the title is longer than 160 characters after the asset name is added, the playbook truncates it to 160 characters.|
|Description|Description, instructions, or context for the task.|Up to 4,000 characters. The playbook also copies the description to the linked AI asset task.|
|Due in \(days\)|Number of days after the task is created by which the task must be completed.|Calendar days, not business days. The predefined rows use 7 days.|
|Priority|Priority of the task.|Choices run from 1 - Critical to 5 - Planning.|
|Assessment template|Smart assessment template that the task links to.|When the row names a template, the playbook creates an AI assessment from it. The template must be published and active.|
|Responsible team|Team that is responsible for the task.|Sets the assignment group on the task and on its linked AI asset task.|
|Task assignee|Specific user that the task is assigned to.|Takes precedence over Task assignee \(dynamic\). The user must be active. Has no effect on a Risk assessment row.|
|Task reviewer|Specific user who reviews the task.|Takes precedence over Task reviewer \(dynamic\). Has no effect on a Risk assessment row.|
|Task assignee \(dynamic\)|Role-based assignee of the task.|Choices are AI asset business owner, AI asset analyst, and AI asset approval request assignee. Ignored on a Risk assessment row.|
|Task reviewer \(dynamic\)|Role-based reviewer of the task.|Choices are the same as for Task assignee \(dynamic\). Ignored on a Risk assessment row.|

A result column that a row leaves empty uses the playbook default for that task. The AI asset analyst is the assignee and the reviewer of a Risk assessment task.

## Task types

The **Task type** column has the following choices:

-   Impact assessment
-   Risk assessment
-   Create control attestations
-   Perform control attestation
-   Conformity assessment
-   Information collection

The Information collection choice is kept for existing customer rows. No predefined row uses it.

## Predefined rows

The predefined rows reproduce the tasks that the playbook created before the table described each task, so an upgraded instance creates the same tasks.

|Phase|Risk classification|Title|Task type|Assessment template|Assignee and reviewer|Priority|Due in|
|-----|-------------------|-----|---------|-------------------|---------------------|--------|------|
|Assess|Any|Impact Assessment|Impact assessment|Fundamental Rights Impact Assessment for AI Assets \(FRIA\)|Assignee: business owner. Reviewer: analyst.|2 - High|7 days|
|Assess|Critical, Unacceptable, High, Medium, or To be determined. Low is excluded.|Perform risk assessment|Risk assessment|None|Analyst is the assignee and the reviewer.|2 - High|7 days|
|Build|Any|Create control attestation|Create control attestations|None|Assignee: analyst. Reviewer: analyst.|2 - High|7 days|
|Pre-deploy|Critical, Unacceptable, High, or To be determined. Low and Medium are excluded.|Conformity assessment|Conformity assessment|AI impact assessment for EU AI Act conformity assessment|Assignee: business owner. Reviewer: analyst.|Not set|7 days|

**Note:** Each predefined row description has three parts: the purpose of the task, the steps to complete it, and what happens next.

The table has a fifth row, the default row. It has no conditions and sets only **Duplicate check** to false, so it creates no task. Earlier releases also had an Information collection row in the Build phase. The December release removes it. It did not create a task, because a broader row above it matched first.

## Editing the decision table

In earlier releases, the table was read-only, and you could choose only the task type. Now the AICT admin role, which contains the `decision_table_admin` role, can create a draft, edit rows, and publish the table. Changes apply to onboarding requests that enter a phase after you publish.

The following table compares the table before and after the December release.

|Area|Earlier releases|December release \(AI Asset Management 6.4\)|
|----|----------------|--------------------------------------------|
|Columns|Task type and Check duplicate.|Twelve result columns. Check duplicate is renamed Duplicate check.|
|Title, description, priority, due date, and assignee|Fixed in the flow. For example, tasks were due in 7 days.|Read from the row. An empty column uses the earlier behavior.|
|Editing|Read-only. You copied the flow and edited the copy, which then missed later fixes.|Editable. Edit or add a row, and then publish the table.|
|More than one task in a phase|The branches of each phase were fixed in the flow.|Every matching row creates its own task.|
|Assessment assignee|The business owner of the AI system.|The assignee of the row. The business owner when the row sets none.|

## Upgrade considerations

After you edit the table, an upgrade treats your changes as customizations. Publish or discard any open draft before you upgrade.

-   The upgrade still adds new predefined rows and columns, and fixes rows that you haven't edited.
-   The upgrade skips rows that you edited. The platform keeps your version of an edited row.
-   The upgrade skips changes to the table header and to choice lists. A new Task type choice might not arrive.
-   A draft that stays open across an upgrade and is published afterward deletes the columns that the upgrade added.

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

