---
title: AI asset lifecycle playbooks
description: The onboarding playbook creates the governance tasks for an AI asset as it moves through the Onboard phase of its lifecycle, and it restarts when the risk of the asset rises.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-asset-lifecycle-playbooks.html
release: brazil
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 6
keywords: [lifecycle playbook, AI Asset Onboarding V2, lifecycle tasks, restart playbook]
breadcrumb: [Managing your AI asset lifecycle, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI asset lifecycle playbooks

The onboarding playbook creates the governance tasks for an AI asset as it moves through the Onboard phase of its lifecycle, and it restarts when the risk of the asset rises.

A playbook is the set of playbook phases, automation, and tasks that guide an AI asset through a lifecycle phase. When an AI steward starts the onboarding review, the AI Asset Onboarding V2 playbook starts. You see the playbook, its phases, and its tasks on the **Onboard** lifecycle phase of the **Lifecycle** tab. For the tab, see [Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md).

## How the playbook starts

An AI steward \[sn\_ai\_governance.ai\_steward\] starts the onboarding review by moving the AI asset to managed with **Start onboarding review** selected, which is the default, or by starting the review on a managed asset that has none. For the steps, see [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-asset-to-managed-from-record.md), [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md), and [Start an onboarding review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/start-lifecycle-review.md). The **Managed by** field must be filled in on the AI asset.

When the playbook starts, it creates the tasks for its first phase, **Assess**. The playbook has three phases: **Assess**, **Build and Test**, and **Deploy**. When a playbook phase is complete, the playbook creates the tasks for the next one. Which tasks the playbook creates depends on the type of the asset and on its risk classification. See [Lifecycle tasks by risk classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/lifecycle-tasks-by-risk-classification.md).

The playbook records the status of each task. To work on the tasks, see [Complete a lifecycle task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ac-complete-lifecycle-task.md).

## When the playbook restarts

The playbook restarts from the **Assess** phase when the risk classification of the AI asset rises to a higher risk tier, whichever playbook phase the asset is in. The risk tiers are:

-   Low is the lowest tier.
-   Medium is the next tier.
-   High, Critical, and Unacceptable share the highest tier. A change between these three doesn't restart the playbook.

A drop in risk tier, or a change that stays in the same tier, doesn't restart the playbook. The playbook treats To be determined as High. A first classification from To be determined doesn't restart the playbook, and a change from Low or Medium back to To be determined does. A restart applies only to an AI asset that has an onboarding request and uses the V2 playbook. Open tasks stay open, and the playbook doesn't create tasks that already exist again.

An AI steward can also restart the playbook manually, with a reason, while the onboarding request is open. See [Restart the playbook for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/restart-ai-asset-playbook.md).

## What Mark as complete does

An AI steward \[sn\_ai\_governance.ai\_steward\] selects **Mark as complete** on the active activity to finish it and move the playbook on. If the activity has open tasks, a message tells you how many open tasks close. When you confirm:

-   The playbook moves to the next activity or playbook phase and creates the tasks for it.
-   Open tasks that belong to the playbook phase move to a closed state.

**Note:** You can't move an AI asset back to an earlier playbook phase. To start again from **Assess**, restart the playbook.

**Parent Topic:**[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

**Related topics**  


[Lifecycle tasks by risk classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/lifecycle-tasks-by-risk-classification.md)

[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

