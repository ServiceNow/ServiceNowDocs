---
title: Configure AIOps AI Specialist
description: Configure the AIOps AI Specialist to automate alert correlation, triage, and alert resolution. This involves enabling the necessary plugins and system properties so the AI Specialist can operate effectively within your AIOps environment, reducing manual effort and improving response times.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/conf-console-ai-specialist.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure Event Management using ITOM Configuration Console, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure AIOps AI Specialist

Configure the AIOps AI Specialist to automate alert correlation, triage, and alert resolution. This involves enabling the necessary plugins and system properties so the AI Specialist can operate effectively within your AIOps environment, reducing manual effort and improving response times.

## Before you begin

Install the AIOps AI Specialist \[sn\_ai\_aiops\_force\] plugin.

Verify you have installed the ITOM AIOps and ServiceNow Otto for IT Operations Management \(ITOM\) plugins.

Ensure you're in the Configure IT Operations Management page.

Role required: evt\_mgmt\_admin to open this page. Only a system admin can enable the agents and skills.

## About this task

The AI specialist is an AI-powered team member \(not human\) that works alongside your operators, handling routine alert triage. For more information, see [AIOps AI specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/ai-specialist-aiops-overview.md)

## Procedure

1.  Navigate to **Configuration Summary** &gt; **Event Management** &gt; **Platform foundations**.

2.  Expand **Platform foundations**.

3.  Select **Configure AIOps AI Specialist**.

4.  Review the AI agents and skills that the specialist uses.

    For in-depth review of agents, go to AI Agent Studio. For skills, go to AI Agent Hub.

5.  Enable the AI agents and skills.

    -   If you're a system admin, select **Enable all**.
    -   If you're not a system admin, select **Create task** to ask a system admin to enable the agents and skills in the Configuration Console.
    The specialist works only when all of its agents and skills are enabled. You can't enable only some of them. Enabling them doesn't add the specialist to your team. Agents and skills that are still disabled show an inactive status.

6.  Select **Mark as configured** after the agents and skills are enabled.

    The Configuration Console moves you to the next step.

7.  Select **Onboard AI Specialist**.

    The AIOps AI Specialist page opens, where you can review the specialist’s assignment groups and roles. For more information about creating an AI Specialist, see [Onboard the AIOps specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/onboard-ai-specialist.md).

8.  To complete the setup, select **Mark as configured**.


