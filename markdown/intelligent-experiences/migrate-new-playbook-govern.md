---
title: Migrate to V2 playbook
description: Switch the AI Asset Onboarding playbook from V1 to V2 to use risk-based task selection and centralized task creation for new AI assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/migrate-new-playbook-govern.html
release: brazil
topic_type: task
last_updated: "2026-10-16"
reading_time_minutes: 9
keywords: [playbook]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Migrate to V2 playbook

Switch the AI Asset Onboarding playbook from V1 to V2 to use risk-based task selection and centralized task creation for new AI assets.

## Before you begin

Required app and plugin versions:

-   AI Asset Management \(sn\_ai\_asset\_mgmt\) 6.4
-   Super Intelligence Control Tower \(sn\_aict\) 7.1
-   AI Risk and Compliance Management \(sn\_grc\_ai\_gov\) 23.0
-   AI Risk and Compliance Integration with Control Tower \(sn\_grc\_ai\_irm\_intg\) 23.0.2
-   AICT UI Application \(sn\_app\_aict\_ui\) 3.0
-   Control Tower Core \(sn\_ai\_governance\) 8.5

Role required: admin

## About this task

The V1 playbook no longer receives updates, so switching to V2 keeps your onboarding process on a maintained playbook.

Use this task if your instance is on V1 and V2 hasn't activated automatically. The automatic switch also doesn't happen when you customized the old playbook or any of the shipped old flows. For what changes in V2 and when V2 activates automatically, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md). When V2 is on, the old playbook is deactivated, new requests use V2, and requests already in progress finish on the playbook they started with.

The switch doesn't migrate customizations that you made to the existing playbook and flows. The migration utility lists the customized playbooks and flows so that you can review them before you switch.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Configurations** &gt; **Settings** &gt; **Playbooks**.

    The **Playbooks** settings page shows all published playbooks and their current status.

2.  Select **Review and switch** on the **Switch to AI Asset Onboarding V2** card.

    **Note:** Activating AI Asset Onboarding V2 requires AI Asset Management 6.46.3 and Control Tower 7.1.

3.  In the **What's changing** step of the migration utility, select **See what it affects**.

    The migration utility scans the instance for the artifacts that back AI Asset Onboarding.

4.  Review the artifacts that the **What it affects** step lists.

    The step lists any of these groups that have items: the artifacts that the migration deactivates, the artifacts that remain active without changes, and the artifacts that it activates. A customized or inactive old playbook doesn't appear under the artifacts that the migration deactivates.

5.  If the **What it affects** step lists customized playbooks or flows, complete the steps in [Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md) before you continue.

    Customized flows that generate tasks can create duplicate tasks when they run alongside the new playbook.

6.  Select **Continue**.

7.  On the **Confirm the switch** step, select the check box labeled **I understand the old setup will be turned off, and that my customized flows stay on and need my review**.

8.  Select **Switch now**.

    After the switch succeeds, a banner reports that AI Asset Onboarding V2 is active. New approval requests run through V2, and requests already in progress continue through the previous playbook.

9.  If the cutover finishes with errors, select **Retry the repoint step**.

    The migration utility reopens. Repeat the steps from [Review and switch](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md) onward to finish.


## Result

After the switch succeeds, AI Asset Onboarding V2 is active. New AI assets use V2, and assets already in a playbook continue through the playbook they started with.

## What to do next

Complete [Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md) if the migration utility lists customized playbooks or flows. Review the tasks that onboarding creates. For more information, see [Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md).

-   **[Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md)**  
Deactivate or update customized playbooks and flows so that they don't create duplicate tasks after you switch to AI Asset Onboarding V2.

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

[Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

