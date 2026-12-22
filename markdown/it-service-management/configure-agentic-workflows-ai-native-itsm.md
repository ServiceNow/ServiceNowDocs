---
title: Configure agentic workflows for ITSM
description: Review the preconfigured agentic workflows, remove agents, and manage the triggers that start each workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-agentic-workflows-ai-native-itsm.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [agentic workflows, AI agents, triggers, Otto]
breadcrumb: [Configuring agentic workflows for ITSM, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure agentic workflows for ITSM

Review the preconfigured agentic workflows, remove agents, and manage the triggers that start each workflow.

## Before you begin

Role required: admin

## About this task

An agentic workflow is a multi-step process in which AI agents plan, act, and collaborate to reach a business goal. Agentic workflows are preconfigured with prebuilt AI agents. You can remove an agent from a workflow or manage the triggers that start it.

**Note:** Users must have the Service Desk Agent \[sn\_service\_desk\_agent\] role to access the AI-Assisted Incident Triage and Resolution and AI Recommendations agentic workflows.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

4.  On the Configuration Console, from the navigation panel, select **ITSM fulfiller experience &gt; Otto for ITSM &gt; Agentic workflows**.

    The Agentic workflows page shows the preconfigured workflows as cards. Each card shows the workflow description and the number of AI agents and triggers it uses.

5.  Review the default agentic workflows.

    The default agentic workflows include:

    -   Wrap-up and resolve incident
    -   Skill Management
    -   Investigate problems
    -   Incident assist
    -   Investigate and resolve ITSM incidents
    -   Identify escalation signals
    -   Generate change request plans
6.  Select the card of the agentic workflow to configure.

7.  Remove an AI agent that you don't need from the workflow.

8.  Manage the triggers for the workflow.

    You can edit, deactivate, activate, or create triggers.

9.  Save your changes.

    To modify an agentic workflow in more detail, see [Modify an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/modify-aia-use-case.md).

10. Select **Mark as configured** to confirm that the agentic workflow setup is complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

Agentic workflows are now configured with the agents and triggers that fit your business requirements.

## What to do next

Next, configure AI skills to automate tasks such as summarization, KB generation, and email drafting.

**Parent Topic:**[Configuring agentic workflows for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-agentic-workflows.md)

