---
title: AI Asset Onboarding V2 playbook components
description: The V2 playbook consists of a playbook record, subflows, tasks, and a decision table. Shows which components you can change.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-playbooks-v2-reference.html
release: brazil
topic_type: reference
last_updated: "2026-10-16"
reading_time_minutes: 41
keywords: [AI Asset Onboarding V2, playbook, subflow, decision table, customization]
breadcrumb: [Reference, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI Asset Onboarding V2 playbook components

The V2 playbook consists of a playbook record, subflows, tasks, and a decision table. Shows which components you can change.

## V2 playbook component overview

The AI Asset Onboarding V2 playbook creates governance tasks through an orchestrator subflow and an AI risk management decision table. To view these components, navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks** and use the **Flows**, **Subflows**, and **Decision tables** tabs. These tabs require the admin role or the AI steward \[sn\_ai\_governance.ai\_steward\] role.

The playbook assigns lifecycle tasks according to the assignment configured for each task. For definitions of configuration, extension, and customization, see [Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md). For a comparison with V1, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).

## V2 playbook

|Playbook|Purpose|Assignee|Conditions and dependencies|Things to note|
|--------|-------|--------|---------------------------|--------------|
|AI Asset Onboarding V2|Guides AI systems, AI models, and datasets through the Assess, Build and Test, and Deploy phases. For the MCP server approval steps, see [MCP server approval playbook workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-mcp-server-approval-playbook-workflow.md). Each automation activity that creates tasks is followed by a list activity that tracks them. The Build and Test phase has two of each.|None. The playbook creates tasks and assigns them to the people in the Tasks table.|V2 activates automatically for new customers. On upgrade, it also activates automatically for existing customers whose V1 playbook is active, isn't customized, has no customized V1 flows, and has no run in progress. Other existing customers can switch to V2. See [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md). The Playbook Configuration record must point to this playbook. Applies to new AI assets only. For when the playbook restarts and what Mark as complete does, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).|Configuration: Activate or deactivate the playbook, or switch from V1. To change what happens to open tasks when an AI steward marks an activity as complete, modify or deactivate the Close tasks on playbook phase completion business rule. Extension: Duplicate the playbook and add activities to the duplicate. Customization: Duplicate the playbook instead of editing it. An in-place edit is recorded as a customer update, and the upgrade skips a customized playbook and doesn't reactivate it. Not allowed: Running V1 and V2 together without the duplicate-task check described in [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).|

|Playbook phase|Automation activities|List activities|
|--------------|---------------------|---------------|
|Assess|Assess task creation automation|Assess|
|Build and Test|Development plan task creation, AI asset onboarding orchestrator|Development plan, Pre-deployment assessments|
|Deploy|AI asset onboarding orchestrator|Deploy|

The Build and Test playbook phase includes the Build and Pre-deploy task phases. The first automation activity of the playbook phase creates the Build tasks, and the second creates the Pre-deploy tasks.

## V2 workflows

All V2 workflows are subflows in the AI Asset Management and AI Risk and Compliance Integration with Control Tower applications. The orchestrator, the risk management subflows, and the task subflow are protected and can't be edited in place.

|Subflow|Purpose|Assignee|Conditions and dependencies|Things to note|
|-------|-------|--------|---------------------------|--------------|
|AI asset onboarding orchestrator|Runs two parallel workstreams for the current phase. The AI risk management workstream calls the risk management subflow for the asset class. The asset management workstream calls the AI asset management task subflow.|None. The subflows it calls assign the tasks.|Input: the AI asset approval request. Calls the risk management subflow for each asset class: AI asset risk management for AI systems, AI model and dataset risk management for models and datasets, and MCP server risk management for MCP servers. Calls the task subflow for AI systems only. Records a failure if a workstream fails.|Protected. To change behavior, copy it and point a duplicated playbook at the copy. Not allowed: Editing it in place.|
|AI asset risk management subflow|Creates the AI system tasks that the decision table selects: impact assessment, risk assessment, create control attestations, and conformity assessment. It also creates the perform control attestation task, which the Create perform control attestation lifecycle task subflow creates after the control attestations.|Business owner or analyst of the AI system, depending on the task. See the Tasks table.|Reads the AI risk management decision table and runs all rows that match the phase and risk classification. Calls the Check and update existing AI system, Create risk assessment for onboarding, and Create perform control attestation lifecycle task subflows. Checks for a duplicate task before each task is created.|Protected. To change the tasks, assignees, or descriptions that it creates, edit the decision table. To add a task type, copy this subflow.|
|AI model and dataset risk management subflow|Creates the impact assessment and risk assessment tasks for AI models and datasets.|Business owner for the impact assessment. Analyst for the risk assessment.|Runs only when the current phase is Assess or empty. Checks for a duplicate task before each task is created.|Protected. Models and datasets receive no tasks in later phases.|
|MCP server risk management subflow|Checks for an existing AI system record for the MCP server and updates it.|None.|Calls the Check and update existing AI system subflow. The default subflow creates no assessment tasks.|Protected. Extension: Copy it to add tasks for MCP servers.|
|AI asset management task subflow|Creates the Deploy Asset task when the asset reaches the Deploy phase.|Person in the Managed by field of the asset.|Runs only for AI systems when the current phase is Deploy.|Protected.|
|Create risk assessment for onboarding|Creates the object-based risk assessments for the AI system, and then creates the Perform risk assessment task.|Analyst of the AI system.|Waits until the AI system record has an analyst assigned. The calling subflow runs it only when a risk assessment task doesn't already exist.|Protected.|
|Create perform control attestation lifecycle task|Creates the Perform control attestation task after the Create control attestations task is complete.|Business owner of the AI system.|Waits for the Create control attestations task to close. Creates the task only if the AI system has control attestations.|Protected.|
|Check and update existing AI system|Checks for an existing AI system record for the asset, creates one if none exists, reactivates an inactive one, and updates it before tasks are created.|None.|Called by each risk management subflow.|Protected.|
|AI asset lifecycle assessment flow for dynamic onboarding playbook|Runs the manual activity for a lifecycle phase. Sets the lifecycle phase and status of the asset on entry. Waits for the manual activity to complete, then updates the asset status and the approval request on exit.|The user or group that the playbook activity provides.|Calls the Update AI Asset State subflow to set the install status of the AI digital asset.|Protected. The V1 playbook uses a separate subflow with a similar purpose.|

## V2 tasks

|Task|Purpose|Assignee|Conditions and dependencies|Things to note|
|----|-------|--------|---------------------------|--------------|
|Impact assessment|Records how the AI asset affects people and rights. The task links to a Fundamental Rights Impact Assessment for AI Assets \(FRIA\) smart assessment record.|Business owner. The analyst reviews the task. When the asset owner selects the task in Super Intelligence Control Tower, the assessment opens in a new browser tab. The owner takes the assessment while the task is open or in progress, and views it after that. A steward who isn't an analyst views the assessment from the time the task is in progress.|Assess phase, all risk classifications. Created for AI systems, AI models, and datasets.|The decision table controls whether the task is created, and sets the title, description, due date, priority, assignee, and reviewer. A column that the row leaves empty uses the default.|
|Risk assessment|Records the risk assessment for the AI asset. The task is named Perform risk assessment.|Analyst. The analyst also reviews the task.When the assigned asset owner or a steward selects the task in Control Tower, the Risk Assessment page opens in a new browser tab. A steward can open it in any state, and it is read-only unless the task is theirs. Other users open the read-only approval task.|Assess phase. For AI systems, created only for the risk classifications that the decision table lists. Waits until an analyst is assigned to the AI system. The Assign analyst to AI System flow sets the analyst when the Impact assessment task closes. The flow acts only if the AI system has no analyst and the user has the sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst role.|For AI models and datasets, the subflow creates the task in the Assess phase.|
|Create control attestations|Defines the controls and safeguards that manage the identified risks of the AI system.|Analyst. An analyst also reviews the task.Users who have the analyst role open the related task in AI Risk and Compliance, where they attest the controls and close the task. Asset owners and stewards who aren't analysts stay on the Control Tower task page.|Build phase, all risk classifications. AI systems only.|Creates an AI system task and a linked approval task.|
|Perform control attestation|Attests that the controls defined for the AI system are in place.|Business owner.The asset owner or the user who is assigned the task opens the related approval task in a new browser tab. They accept the work, complete the attestation, and move the task to review. A user who has the analyst role opens the AI Risk and Compliance task instead, where they review and close the task. An analyst who is also the asset owner or the assignee opens the approval task until the task is in review. A steward who isn't the asset owner, the assignee, or an analyst opens the approval task when the task is in review, completed, or closed complete. In other states, the task stays on the Control Tower task page. To respond to the attestation, you need the AI Risk and Compliance business user role. Open the AI system, select the **Risk &amp; compliance** tab, and then, under **Tasks**, select **Classic attestations**. If your organization uses smart assessments, select **Attestations** instead. For how to answer and submit the attestation, see [Attest a control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/attest-a-control.md) or, for smart assessments, [Respond to attestations from Tasks page of Compliance Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-task-page-ws.md).|Build phase, all risk classifications. AI systems only. Created after the Create control attestations task closes, and only if the AI system has control attestations.|Created by the Create perform control attestation lifecycle task subflow after the Create control attestations task closes. The decision table has no row for this task.|
|Conformity assessment|Verifies that the AI system meets the applicable regulatory, legal, and organizational requirements before deployment.|Business owner. The analyst reviews the task. When the asset owner selects the task in Control Tower, the assessment opens in a new browser tab. The owner takes the assessment while the task is open or in progress, and views it after that. A steward who isn't an analyst views the assessment from the time the task is in progress.|Pre-deploy phase. Created only for the risk classifications that the decision table lists. AI systems only. V1 also creates the issues and policy exceptions review task and the deployment related entities task in this phase. V2 doesn't.|The task links to a smart assessment record that the subflow creates from a published template.|
|Deploy Asset|Confirms that the AI asset is deployed.The asset owner sees the task with no actions. No action on the task completes it. An AI steward completes the Deploy activity instead, which closes this task. See [Completing a lifecycle activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).|Person in the Managed by field of the asset.|Deploy phase. AI systems only.|Created by the AI asset management task subflow.|

## V2 decision table

The table runs all rows that match, so an AI system can match more than one row in a phase. Each row returns a task type, a Duplicate check flag, and optional settings for the task. For all result columns, see [AI risk management decision table reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md). The default row returns only a Duplicate check value of false, so it creates no task.

|Rank|Phase|Risk classification condition|Task type returned|
|----|-----|-----------------------------|------------------|
|1|Assess|Any.|Impact assessment|
|2|Assess|Critical, Unacceptable, High, Medium, or To be determined. Low is excluded.|Risk assessment|
|3|Build|Any.|Create control attestations|
|4|Pre-deploy|Unacceptable, High, Critical, or To be determined. Medium and Low are excluded.|Conformity assessment|

**Note:** Each out-of-box row description has three parts: the purpose of the task, the steps to complete it, and what happens next.

A row for an assessment task can also return a smart assessment template in the **Assessment template** result column. The column applies only to the Impact assessment and Conformity assessment task types. When the task is created, the playbook creates an assessment from the template and links it to the task. The asset owner opens the assessment from the task, and the task is complete when the assessment is complete. For the Impact assessment task, the analyst reviews the assessment first, and the task is complete when the analyst closes the review. If the template isn't published and active, the playbook doesn't create the task or the assessment for that row, and it records a failure in the playbook status for the asset. Publish the template, and then restart the playbook for the asset. For all result columns, see [AI risk management decision table reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md).

The decision table doesn't select the Deploy Asset task. The AI asset management task subflow creates the Deploy Asset task when an AI system reaches the Deploy phase, whatever its risk classification. You can't add, remove, or filter the Deploy Asset task with a decision table row. To change it, copy the AI asset management task subflow. See [Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md).

The risk classification conditions in the decision table use the following stored values of the risk score on the AI asset governance details record.

|Stored value|Risk classification|
|------------|-------------------|
|1|High|
|2|Medium|
|3|Low|
|4|Unacceptable|
|5|To be determined \(the default for a new AI asset\)|
|6|Critical|

## Customizing the V2 playbook

|Change|Type|Allowed|Things to note|
|------|----|-------|--------------|
|Activate or deactivate the V2 playbook, or switch from V1 in Settings|Configuration|Allowed|The switch sets the opt-in property, deactivates V1 unless you customized it, activates V2, and points the Playbook Configuration record to V2.|
|Duplicate the playbook and add or change activities in the duplicate|Extension|Allowed|Point the playbook configuration at the duplicate. For the steps, see [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md). For the migration steps, see [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md). To duplicate the playbook, see [Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md). To add an activity, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md).|
|Add a task type for AI systems: add a decision table row|Extension|Allowed|A new task type for AI systems needs only a row in the AI risk management decision table. The risk management subflow runs every matching row. To add tasks for AI models, datasets, or MCP servers, or to add logic that a row can't express, copy the risk management subflow for that asset class, duplicate the playbook, and copy the orchestrator. The orchestrator calls the subflows, and the playbook activities run the orchestrator. For the order of the chain, see [Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md). For the procedure, see [Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md). To copy a subflow, see [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md). To work with decision tables, see [Use decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/use-decision-tables.md).|
|Add a flow that creates extra tasks for a new task type|Extension|Allowed|Use the Check for duplicate asset approval task action to avoid duplicate tasks, and the Update AI asset playbook status action to record the status. To create a flow, see [Create a subflow in Workflow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/create-subflow.md).|
|Edit the AI risk management decision table in place|Configuration|Allowed|Change the conditions and results of the existing rows, such as the assignee, title, description, due date, priority, and assessment template. For the steps, see [Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md).|
|Edit the V2 orchestrator or subflows in place|Customization|Not allowed|These records are protected. Copy or duplicate them instead.|
|Edit the V2 playbook record in place|Customization|Not allowed|Duplicate the playbook instead of editing it. The system records an in-place edit as a customer update, the upgrade skips a customized playbook so you don't receive later fixes, and the upgrade doesn't reactivate it.|
|Run customized V1 flows alongside V2|Customization|Not allowed without a guard|The flows can create duplicate tasks. Add the check described in [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).|

## List activity inputs

The AI asset lifecycle list activity has the following inputs. Set them on the **Automation** tab of the list activity.

|Input|Description|
|-----|-----------|
|Assessment request|The AI asset approval request that the playbook runs for. The default playbook sets it to the parent record of the playbook, which the picker labels **Parent Record - AI Asset Approval Request**.|
|Current task phase|The phase that the activity handles. The system sets this value on the approval request when the activity starts.|
|Exit current task phase|The phase that the approval request moves to when the activity completes. In the default playbook, this value is the Current task phase of the next list activity: Assess, Build, Pre-deploy, and then Deploy. The Deploy list activity has no exit phase.|
|Lifecycle phase, Entry lifecycle status|The phase and status that the system sets on the AI asset governance details record when the activity starts.|
|Exit lifecycle status|The status that the system sets on the AI asset governance details record when the activity completes.|
|Entry asset state, Exit asset state|The install status that the system sets on the AI digital asset when the activity starts and when it completes.|
|AI inventory entry asset state, AI inventory exit asset state|The inventory state that the system maps to the lifecycle phase and phase status of the AI digital asset when the activity starts and when it completes.|
|AI inventory entry asset status, AI inventory exit asset status|The asset status that the system sets on the AI asset governance details record when the activity starts and when it completes.|
|Exit assessment request state|The state that the system sets on the approval request when the activity completes.|
|Assignment group, Assigned to|The group or user that the manual activity for this phase is assigned to.|
|Wait for user input|Option to hold the playbook at this activity until the assignee completes the manual activity. The default list activities select this option.|

## AI Asset Approval Task fields

When a Create Record action creates a task in the AI Asset Approval Task table, map the fields in the following table.

|Field|Value to map|
|-----|------------|
|Assessment request|The AI asset approval request that the subflow receives.|
|Lifecycle phase|The phase in which the task appears, such as Assess, Build, or Pre-deploy.|
|Short description, Description|The title and instructions that the assignee sees.|
|Type|The task type that the decision table returns.|
|Assigned to|The assignee, for example the business owner or the analyst of the AI system.|
|Reviewer|The reviewer, for example the analyst of the AI system.|
|Due date, Priority|The due date and priority. For AI system tasks, the decision table row sets them.|
|Related record table, Related record|The AI system task or smart assessment record that the task links to, if the task has one.|

## Task type values

The task type values are the choices of the Type field on the AI Asset Approval Task record. The **Task type** list in the AI risk management decision table offers only these values: 3 \(Impact assessment\), 4 \(Risk assessment\), 5 \(Perform control attestation\), 6 \(Conformity assessment\), 8 \(Create control attestations\), and 9 \(Information collection\).

|Value|Label|
|-----|-----|
|1|Approval task|
|2|Onboarding task|
|3|Impact assessment|
|4|Risk assessment|
|5|Perform control attestation|
|6|Conformity assessment|
|7|Others|
|8|Create control attestations|
|9|Information collection|
|10|Bulk risk assessment|
|100|MCP onboarding task|

**Related topics**  


[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md)

[Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md)

[Use decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/use-decision-tables.md)

[Understanding the playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/playbook-building-blocks.md)

[Activity definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/activity-definitions.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md)

[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)

