---
title: Configure ServiceNow Otto for Field Service Management \(FSM\)
description: Configure ServiceNow Otto for Field Service Management \(FSM\) to turn on the generative AI skills, AI agents, and agentic workflows. Enable work order summaries, knowledge articles, Sidebar summaries, parts validation, and work order creation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/work-order-management/configure-now-assist-fsm.html
release: australia
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Set up work orders and tasks, Configure, Field Service Management]
---

# Configure ServiceNow Otto for Field Service Management \(FSM\)

Configure ServiceNow Otto for Field Service Management \(FSM\) to turn on the generative AI skills, AI agents, and agentic workflows. Enable work order summaries, knowledge articles, Sidebar summaries, parts validation, and work order creation.

## Before you begin

The ServiceNow Otto® panel must be turned on for the instance. The ServiceNow Otto Virtual Agent for FSM assistant must be active for mobile access. For more information, see [Create an Assistant for Field Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/mobile-experience-for-field-service-management-glide-family/activate-virtual-agent-for-field-service-management.md).

Role required: wm\_adminand sn\_aia.admin

## About this task

Use AI Admin Hub to configure ServiceNow Otto for FSM. AI Admin Hub contains everything that you must install the plugins and configure the generative AI skills. For more information, see [Overview tab in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-now-assist.md).

Starting with the December 2026 release, the FSM skills, AI agents, and agentic workflows are inactive after a first install. Turn them on in this order: skills, then the AI agent in AI Agent Studio, then the agentic workflow in AI Agent Studio. Turning on one does not turn on the others. Upgrading an instance keeps the current settings.

The following table lists the features and skills that you can access from AI Admin Hub.

|FSM feature|Skills|
|-----------|------|
|Work Order Task|Work Order Task Summarization|
|Knowledge|KB generation|
|Chat|Sidebar summarization|
|Parts validation|Usable asset matching, Removable asset matching|

The ServiceNow large language model \(Now LLM Service\) is currently the only provider for ServiceNow Otto skills.

## Procedure

1.  If necessary, install the ServiceNow Otto for FSM plugin \(sn\_fsm\_gen\_ai\).

    For information about the installation process, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).

2.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

3.  In the product panel, select **FSM** under **Customer**.

    All the skills available for FSM are displayed.

4.  On the feature card that is associated with the skill that you would like to activate, select **View details**.

5.  After reviewing the skill details, select **Activate skill** on the skill card.

6.  Select the inputs or triggers for the selected skill.

    For more information about the inputs and triggers for each skill, see [Skill inputs for ServiceNow Otto for Field Service Management \(FSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/now-assist-fsm-skill-inputs.md).

7.  After configuring the required fields under the **General details** and **Choose input** tabs, select **Save and continue**.

8.  Select the **Define availability** tab.

    -   Select **Skill is always available** to enable the skill everywhere it is available.
    -   Select **Customize skill availability** to manually set the conditions for when the skill is available.
9.  After configuring skill availability, select **Save and continue**.

10. Select the **Select display** tab.

    -   Select **In-product** to display the skill on the Mobile Agent app.
    -   Select **ServiceNow Otto panel** to display the skill in the ServiceNow Otto panel.
11. After configuring the display for the selected skill, select **Save and continue**.

12. In the **Review and activate** tab, review your choices and select **Done** to complete the configuration.

    Your skill is configured.

13. Configure the Generate closure notes UI actions.

    To complete activation for the work order task summarization skill, you must enable the Generate closure notes UI actions for the Close complete and Close incomplete states. For more information, see [Configure the Generate closure notes UI action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-close-ui-actions.md).


**Related topics**  


[Overview tab in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-now-assist.md)

[Configuring plugins and skills in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-na-landing.md)

[Configure the Create Work Order AI Agent for the ServiceNow Otto Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-create-work-order-ai-agent.md)

[Configure the Create work order AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-the-create-work-order-agentic-workflow.md)

[Parts audit AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/fsm-parts-audit-agent-ai-agent.md)

