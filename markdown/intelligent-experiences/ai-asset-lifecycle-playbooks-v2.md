---
title: AI Asset Onboarding V2 playbook behavior
description: AI Asset Onboarding V2 creates governance tasks from automation in each playbook phase, selects them with a decision table, and records their status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.html
release: brazil
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 13
keywords: [AI Asset Onboarding V2, playbook V2, AI governance, lifecycle management, approval workflows, governance automation]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI Asset Onboarding V2 playbook behavior

AI Asset Onboarding V2 creates governance tasks from automation in each playbook phase, selects them with a decision table, and records their status.

## Starting and restarting playbooks

An AI steward \[sn\_ai\_governance.ai\_steward\] starts the onboarding review of an AI asset by moving it to managed. For the steps, see [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md) and [Start an onboarding review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/start-lifecycle-review.md).

Before you start the review, make sure that the **Managed by** field is filled in on the AI asset. You can't start the review without it. The playbook assigns lifecycle tasks according to the assignment configured for each task. If the AI system has no analyst when the Impact assessment task closes, the user who closes the task becomes the analyst, if that user has the AI Risk and Compliance analyst \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst\] role.

An AI steward can also restart the playbook manually for an AI asset that uses V2. For the steps, see [Restart the playbook for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/restart-ai-asset-playbook.md).

The playbook restarts when the risk classification of the AI asset rises to a higher risk tier. The restart begins at the Assess phase, whichever playbook phase the asset is in. The risk tiers are:

-   Low is the lowest tier.
-   Medium is the next tier.
-   High, Critical, and Unacceptable share the highest tier. A change between these three doesn't restart the playbook.

A drop in risk tier, or a change that stays in the same tier, doesn't restart the playbook. The playbook treats To be determined as High. A first classification from To be determined doesn't restart the playbook, and a change from Low or Medium back to To be determined does. The restart applies only to an AI asset that has an onboarding request. The restart applies to V2 only. AI Asset Management manages restart behavior, so don't create your own restart trigger for a duplicated playbook. The duplicate-task check helps prevent tasks that already exist from being created again.

For the playbook phases and how they work, see [Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md).

## Completing a lifecycle activity

An AI steward \[sn\_ai\_governance.ai\_steward\] selects **Mark as complete** to finish the current lifecycle activity and move the AI asset to the next one. When you mark an activity as complete:

-   The playbook moves to the next activity and creates the lifecycle tasks for it.
-   Open governance tasks for the phase, such as impact assessments, risk assessments, control attestations, and issues, are moved to a closed state.From December, they are set to **Closed skipped**.
-   Open operational tasks for the phase, such as information collection tasks, are also moved to a closed state.From December, they are set to **Closed skipped**.

The action is on the activity, not on its tasks. On the AI asset, select the **Lifecycle** tab, select the lifecycle phase, and then, in the playbook's list of phases, select an activity. **Mark as complete** and **Reject request** are at the bottom of the activity. The tasks of the activity are listed in the activity, but no task has an action that completes it. An activity that the playbook hasn't reached yet shows only a message that it becomes available after the previous activities are completed.

If the activity still has open tasks, a confirmation asks you to confirm that those tasks change to **Closed skipped**. Select **Mark complete** to continue, or **Cancel** to keep the activity open.

**Note:** You can't move an AI asset back to an earlier activity.

The **Close tasks on playbook phase completion** business rule closes the tasks. It closes only the open tasks of the phase that the asset leaves, and sets them to **Closed skipped**. Tasks for later phases stay open. It runs when the phase changes, except when the playbook restarts at Assess, and when the request reaches the Completed state. To change this behavior, modify or deactivate the rule.

## Changes from V1 to V2

|Area|V1|V2|
|----|---|---|
|Activation|No longer receives updates and isn't active for new customers. Existing customers use it until V2 replaces it.|V2 activates automatically for new customers. On upgrade, it also activates automatically for existing customers whose V1 playbook is active, isn't customized, has no customized V1 flows, and has no run in progress. Other existing customers can switch to V2. See [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).|
|How tasks are created|Separate flows run when the status of an AI asset governance details record changes.|Automation in each playbook phase creates the tasks for that phase.|
|Which tasks are created|Defined inside each flow. The risk classification doesn't change which tasks are created.|Selected by a decision table, based on the playbook phase and the risk classification of the asset. V2 doesn't create the issues and policy exceptions review task or the deployment-related entities task that V1 creates in the Pre-deploy phase. See [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md) and [AI Asset Onboarding V1 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v1-reference.md).|
|Assets already in a playbook|Continue to use V1.|Not affected by the switch. V2 applies to new AI assets only.|

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[AI Asset Onboarding V1 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v1-reference.md)

[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)

