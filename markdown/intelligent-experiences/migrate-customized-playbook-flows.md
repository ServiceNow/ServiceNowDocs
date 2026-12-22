---
title: Migrate customized playbooks and flows
description: Deactivate or update customized playbooks and flows so that they don't create duplicate tasks after you switch to AI Asset Onboarding V2.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/migrate-customized-playbook-flows.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 4
keywords: [playbook, customized flow, AI Asset Onboarding V2]
breadcrumb: [Migrate to V2 playbook, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Migrate customized playbooks and flows

Deactivate or update customized playbooks and flows so that they don't create duplicate tasks after you switch to AI Asset Onboarding V2.

## Before you begin

Role required: admin

## About this task

Complete this task when the migration utility lists customized playbooks or flows. For the switch, see [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).

The switch doesn't deactivate a customized playbook. AI Asset Onboarding V2 runs alongside the customized playbook, and the customized playbook can create duplicate approval tasks.

The migration utility also lists flows that are copies of shipped flows. The list of artifacts that stay active also includes any other active playbook in the AI asset management application, except the offboarding playbook and the V1 and V2 onboarding playbooks, such as a duplicate of V2. These flows and playbooks stay active after the switch. In Workflow Studio, review them and deactivate any that overlap with the new playbook.

Customized flows that generate tasks keep running after the switch. Each flow that generates tasks requires a check that ends the flow for assets that are linked to the new playbook.

A flow counts as customized when your instance has a customer update to it, even if you saved the flow without making changes. The upgrade skips a customized flow, so the shipped guard is not applied to it.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

2.  If you customized the default playbook, select **Deactivate** for the customized playbook.

3.  Return to the migration utility, and complete the switch.

    For a full description of the migration task, see [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).

4.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

5.  If you customized the default flows, select the **Flows** tab, and then select the customized flow that generates tasks to open it in Workflow Studio.

6.  Add the **Check if AI Asset Governance Details record is linked to the old playbook** action to the flow.

    For a full description of adding an action and adding an If condition, see [Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md).

7.  Add an If condition after the check, and add an End Flow step to the branch for assets that aren't linked to the old playbook.

    The flow ends early for assets that are linked to the new playbook, and it continues only for existing assets on the old playbook.

8.  Repeat the previous steps for each customized flow that generates tasks.

9.  If you duplicated and customized AI Asset Onboarding V2, complete the steps in [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md).


## What to do next

Add an AI asset that matches a row in the decision table. Then confirm that no duplicate task appears in the activity.

Review the tasks that onboarding creates. For more information, see [Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md).

**Parent Topic:**[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

**Related topics**  


[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

[Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md)

