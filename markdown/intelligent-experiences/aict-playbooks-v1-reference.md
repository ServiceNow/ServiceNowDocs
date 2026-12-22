---
title: AI Asset Onboarding V1 playbook components
description: Identify the trigger for each V1 flow, the assignee for each task, and which components of the V1 AI Asset Onboarding playbook you can change.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-playbooks-v1-reference.html
release: brazil
topic_type: reference
last_updated: "2026-10-16"
reading_time_minutes: 13
keywords: [AI Asset Onboarding, playbook, flow, customization]
breadcrumb: [Reference, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI Asset Onboarding V1 playbook components

Identify the trigger for each V1 flow, the assignee for each task, and which components of the V1 AI Asset Onboarding playbook you can change.

## V1 playbook component overview

The V1 AI Asset Onboarding playbook tracks the lifecycle stages of an AI asset. Separate flows create the governance tasks. Each flow runs when the status of an AI asset governance details record changes. To view the flows, navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks** and select the **Flows** and **Subflows** tabs. These tabs require the admin or AI steward role.

Most flows end without creating tasks for AI assets that aren't linked to the V1 playbook. The Assign analyst to AI System and Create bulk risk assessment lifecycle task flows don't have this check and also run for V2. For definitions of configuration, extension, and customization, see [Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md). For a comparison with V2, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).

**Important:**

The V1 flows are already marked as deprecated, and they stay active after you switch to V2. A V1 flow stops creating tasks for new AI assets because it checks whether the AI Asset Governance Details record is linked to the V1 playbook. For the deprecation status of the V1 playbook, see [Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md).

In the following tables, the assignee of a task is a field on the AI system record. The business owner is the person in the business owner field, and the analyst is the person in the analyst field. The business owner field accepts users with the sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_business\_user role, and the analyst field accepts users with the sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst role.

## V1 playbook

|Playbook|Purpose|Assignee|Conditions and dependencies|Things to note|
|--------|-------|--------|---------------------------|--------------|
|AI Asset Onboarding|Guides AI systems, AI models, datasets, and MCP servers through three stages: Assess, Build and test, and Deploy. The Build and test stage has two activities, Development plan and Pre-deployment assessments. Each stage lists its tasks in a list activity.|None. The AIRC flows create the tasks and assign them to the business owner or analyst in the Tasks table.|Active for existing customers. Not active for new customers. The switch to V2 deactivates it unless you customized it. Assets that are already in the playbook keep using it after the switch.|Configuration: Activate or deactivate the playbook. Customization: Editing the playbook in place is possible. The switch to V2 doesn't migrate your changes, and it leaves a customized playbook active so that you can review it.|

## V1 flows

The status values in the following table are the statuses of the AI asset governance details record. The flows run on the AI asset governance details table unless the Trigger, conditions, and dependencies column says otherwise.

|Flow|Purpose|Assignee|Trigger, conditions, and dependencies|Things to note|
|----|-------|--------|-------------------------------------|--------------|
|\[Deprecated\] AIRC flow once AI Gov Details is in assess phase|For AI systems, creates or updates the AI system record, and creates the Impact assessment task and its smart assessment.|Business owner. The analyst reviews the task.|Status changes to In review, the lifecycle phase is Assess, and the asset category is AI system. Runs only for assets linked to the V1 playbook.|Editable. The Create AI System assessment action creates the assessment from the Fundamental Rights Impact Assessment for AI Assets \(FRIA\) template by default. To use a different template, see[Assessment templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/airc-assessment-templates.md).|
|\[Deprecated\] AIRC AI Model flow once AI Gov Details is in assess phase|For AI models, creates or updates the AI system record, and creates the Impact assessment task.|Business owner. The analyst reviews the task.|Status changes to In review, the lifecycle phase is Assess, and the asset category is AI model. Runs only for assets linked to the V1 playbook.|Editable.|
|\[Deprecated\] AIRC Dataset flow once AI Gov Details is in assess phase|For datasets, creates or updates the AI system record, and creates the Impact assessment task.|Business owner. The analyst reviews the task.|Status changes to In review, the lifecycle phase is Assess, and the asset category is dataset. Runs only for assets linked to the V1 playbook.|Editable.|
|\[Deprecated\] AIRC flow for MCP Servers once AI Gov Details is in assess phase|For MCP servers, creates or updates the AI system record. Creates no tasks.|None.|Status changes to In review, the lifecycle phase is Assess, and the asset category is MCP server. Runs only for assets linked to the V1 playbook.|Editable.|
|\[Deprecated\] Generate risk assessment|Creates the object-based risk assessments for the AI system, and then creates the Perform risk assessment task.|Analyst. The analyst also reviews the task.|Runs on the AI system table when the analyst field changes, for AI system, AI model, and dataset categories.|Editable.|
|Assign analyst to AI System|Sets the analyst of an AI system that has none.|Not applicable.|Runs on the AI Asset Approval Task table when an Impact assessment task changes to Completed. Acts only if the AI system has no analyst and the user who closed the task has the sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst role. Sets that user as the analyst.|Editable. Not marked deprecated.|
|\[Deprecated\] AIRC flow once AI Gov details is approved for development|For AI systems, sets the AI system state to Build, and creates the Create control attestations and Share deployment details tasks, each with an approval task.|Analyst for control attestations. Business owner for deployment details.|Status changes to Approved for development, and the asset category is AI system. Runs only for assets linked to the V1 playbook.|Editable.|
|\[Deprecated\] AIRC flow for AI model and dataset once AI Gov details is approved for development|Sets the AI system state to Build. Creates no tasks.|None.|Status changes to Approved for development, and the asset category is AI model or dataset.|Editable.|
|\[Deprecated\] AIRC flow for MCP Server once AI Gov details is approved for development|Sets the AI system state to Build. Creates no tasks.|None.|Status changes to Approved for development, and the asset category is MCP server.|Editable.|
|\[Deprecated\] Create control attestation lifecycle task|Creates the Perform control attestation task if the AI system has control attestations.|Business owner.|Runs on the AI Asset Approval Task table when a Create control attestations task is closed.|Editable.|
|\[Deprecated\] AIRC flow once AI Gov details is ready for deployment|For AI systems, sets the AI system state to Review for deployment, and creates the pre-deployment review, conformity assessment, and deployment entity tasks.|Analyst for the review and entity tasks. Business owner for the conformity assessment.|Status changes to Ready for deployment, and the asset category is AI system. Runs only for assets linked to the V1 playbook.|Editable.|
|\[Deprecated\] AIRC AI model &amp; dataset flow once AI Gov details is ready for deployment|Sets the AI system state to Review for deployment. Creates no tasks.|None.|Status changes to Ready for deployment, and the asset category is AI model or dataset.|Editable.|
|\[Deprecated\] AIRC flow for MCP server once AI Gov details is ready for deployment|Sets the AI system state to Review for deployment. Creates no tasks.|None.|Status changes to Ready for deployment, and the asset category is MCP server.|Editable.|
|\[Deprecated\] AIRC flow once AI gov details is approved for deployment|Sets the AI system state to Live and Monitor. Creates no tasks.|None.|Status changes to Approved for deployment, and the asset category is AI system.|Editable.|
|\[Deprecated\] AIRC flow once AI model and dataset is approved for deployment|Sets the AI system state to Live and Monitor. Creates no tasks.|None.|Status changes to Approved for deployment, and the asset category is AI model or dataset.|Editable.|
|\[Deprecated\] AIRC flow for MCP server once AI Gov details is approved for deployment|Sets the AI system state to Live and Monitor. Creates no tasks.|None.|Status changes to Approved for deployment, and the asset category is MCP server.|Editable.|
|\[Deprecated\] Deploy AI Asset Task|Creates the Deploy Asset task.|Person in the Managed by field of the asset.|Runs on the AI Asset Approval Request table when the current task phase changes to Deploy. AI systems only.|Editable.|
|Create bulk risk assessment lifecycle task|Creates a task for a bulk risk assessment on the approval request or change request of the AI asset.|Set by the flow from the request.|Runs on the risk assessment project table when the state is Assessment and the methodology license value is 5. Checks that Super Intelligence Control Tower lifecycle sync actions are allowed.|Editable. Applies to V1 and V2.|
|AI asset lifecycle assessment flow|Subflow that runs the manual activity for a lifecycle phase. Sets the lifecycle phase and status of the asset on entry. Waits for the manual activity to complete, then updates the asset status and the approval request on exit.|The user or group that the playbook activity provides.|Calls the Update AI Asset State subflow.|Protected. Copy it to change its behavior.|

## V1 tasks

|Task|Purpose|Assignee|Phase and dependencies|Things to note|
|----|-------|--------|----------------------|--------------|
|Impact assessment|Records how the AI asset affects people and rights.|Business owner. The analyst reviews the task.|Assess. AI systems, AI models, and datasets.|Every asset of the category receives the task, regardless of risk classification.|
|Perform risk assessment|Records the risk assessment for the AI asset.|Analyst. The analyst also reviews the task.|Assess. Created after an analyst is assigned to the AI system.|Created by the Generate risk assessment flow.|
|Create control attestations|Defines the controls and safeguards that manage the identified risks of the AI system.|Analyst. The analyst also reviews the task.|Build. AI systems.|Creates an AI system task and a linked approval task.|
|Share deployment details of the AI system|Collects the regions for the deployment of the AI system.|Business owner. The analyst reviews the task.|Build. AI systems.|Creates an AI system task and a linked approval task named Collect information on the deployment regions of the AI system.|
|Perform control attestation|Attests that the controls defined for the AI system are in place.|Business owner.|Build. Created when the Create control attestations task is closed and the AI system has control attestations.|Created by the Create control attestation lifecycle task flow.|
|Review issues, policy exception, control attestation and detailed risk|Reviews open issues, policy exceptions, attestations, and detailed risk before deployment.|Analyst.|Pre-deploy. AI systems.|A linked approval task named Review issues and policy exceptions is assigned to the analyst, and the analyst reviews it.|
|Conformity assessment|Verifies that the AI system meets the applicable requirements before deployment.|Business owner. The analyst reviews the task.|Pre-deploy. AI systems.|Every AI system receives the task, regardless of risk classification.|
|Add the deployment related entities|Records the entities that relate to the deployment of the AI system.|Analyst.|Pre-deploy. AI systems.|None.|
|Deploy Asset|Confirms that the AI asset is deployed. The assignee marks the task complete after deployment.|Person in the Managed by field of the asset.|Deploy. AI systems.|Created by the Deploy AI Asset Task flow.|
|Bulk risk assessment|Tracks a bulk risk assessment for the AI asset. The short description is the name of the risk assessment project.|The assessor. The assignment group is the assessor group.|The phase of the approval request or change request that the task relates to.|Created by the Create bulk risk assessment lifecycle task flow. Applies to V1 and V2.|

## Customizing the V1 playbook

|Change|Type|Allowed|Things to note|
|------|----|-------|--------------|
|Activate or deactivate the V1 playbook or a V1 flow|Configuration|Allowed|Deactivating the playbook without activating V2 leaves new assets without lifecycle tasks.|
|Add a flow that creates extra tasks|Extension|Allowed|Add a check so that the flow runs only for assets linked to V1 if you plan to switch to V2.|
|Edit a V1 flow or the V1 playbook in place|Customization|Allowed with limits|The upgrade skips a customized record. The switch to V2 doesn't migrate your changes, and it lists customized V1 playbooks and AIRC flows so that you can review them. To edit a flow, see [Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md).|
|Keep a customized V1 flow active after switching to V2|Customization|Not allowed without a guard|The flow can create duplicate tasks next to V2. Add the check described in [Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md) to every customized flow that creates tasks.|
|Edit the AI asset lifecycle assessment flow subflow in place|Customization|Not allowed|The subflow is protected. Copy it instead. To copy a subflow, see [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md).|

**Related topics**  


[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md)

[Activate a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-activate.md)

