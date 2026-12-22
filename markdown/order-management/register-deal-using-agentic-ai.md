---
title: Register a deal using conversationally using AI
description: Use the Deal Registration Agent to create, update, and submit deal registrations through natural language in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/register-deal-using-agentic-ai.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 3
keywords: [deal registration, AI agent, PRM, partner, Otto]
breadcrumb: [Deal registration, Use Partner Relationship Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Register a deal using conversationally using AI

Use the Deal Registration Agent to create, update, and submit deal registrations through natural language in the ServiceNow Otto panel.

## Before you begin

-   Confirm that the ServiceNow Otto panel is turned on. For more information, see [AI capabilities in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/ai-capabilities-sales-crm.md).
-   An administrator has enabled the Deal Registration Agent and its required skills. The agent and its skills are inactive by default after you install or upgrade the plugin.
-   The AI agent is duplicated and its triggers are activated. For more information, see [duplicate the agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-aia-usecase.md).

**Warning:** All agent workflow and AI agent records are read-only by default. To run AI agents autonomously, duplicate the agentic workflow, then activate the workflow, all agents within it, and the trigger. Triggers for each agentic workflow must be unique. If you prefer to invoke the workflow manually, activating the trigger is not required. The Deal Registration Agent and its required skills are inactive by default, and no install or upgrade script activates them. You can't use the agent until you explicitly enable it and its required skills.

For information on installing AI plugins, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).

Role required: sn\_deal\_reg.enterprise\_deal\_reg\_rel\_mgr, sn\_deal\_reg.enterprise\_deal\_reg\_rel\_contributor, sn\_deal\_reg.enterprise\_b2b\_deal\_reg\_agent, sn\_deal\_reg.enterprise\_b2c\_deal\_reg\_agent, sn\_deal\_reg.enterprise\_deal\_reg\_agent, sn\_deal\_reg.partner\_b2b\_deal\_reg\_initiator, sn\_deal\_reg.partner\_b2c\_deal\_reg\_initiator, sn\_deal\_reg.partner\_b2b\_sales\_rep, or sn\_deal\_reg.partner\_b2c\_sales\_rep.

## About this task

The Deal Registration Agent is available with ServiceNow Otto for Sales Automation \(sn\_som\_gen\_ai\).

The Deal Registration Agent enables you to manage deal registrations and their product line items using natural language. It resolves user-named products against the product catalog and adds them as deal registration line items. The agent gathers deal information, validates records, and automates submission through an integrated approval process. You can use the Deal Registration Agent to:

-   Create, draft, or submit a new deal registration for a business account or an individual consumer
-   Add or remove products on a deal registration
-   Verify whether a specific product is already on a deal registration
-   Update a field on a deal registration
-   Retrieve deal registration details

**Note:** To modify the Deal Registration Agent, duplicate it and adjust the settings for your requirements. Verify that you update all instructions after modifying an AI agent or tool. For information about how to create and register a deal, see [Exploring Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-deal-registration.md).

## Procedure

1.  Set up the Deal Registration workflow in AI Agent Studio.

    1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage** &gt; **Workflows**.

    2.  Select **Deal Registration**.

    3.  In the **Define the specialty** screen, review the information, make any necessary updates, and select **Save and Continue**.

    4.  In the **Add trigger** screen, activate the triggers for your requirements or create your own triggers, and select **Save and Continue**.

    The AI agent is available for testing in AI Agent Studio.

2.  Navigate to **Workspaces** &gt; **CRM Workspace**.

3.  Open the ServiceNow Otto panel by selecting the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] Alt text:.

4.  Type your request in natural language, for example, `Create a deal`.

    The Deal Registration workflow invokes the Deal Registration Agent.\[Omitted image "deal-reg-workflow.png"\] Alt text: Deal Registration workflow

5.  When prompted, provide the required details, such as the channel partner name and account.

    The agent validates the information.

6.  Review the confirmed details.

    If any information is incorrect, update it when the agent prompts you.

    The deal is created and the deal registration number is displayed.\[Omitted image "deal-reg-workflow2.png"\] Alt text: Deal registration workflow — deal created


**Parent Topic:**[Use Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-deal-registration.md)

**Related topics**  


[Using ServiceNow Otto for Customer Service Management \(CSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-csm-using.md)

