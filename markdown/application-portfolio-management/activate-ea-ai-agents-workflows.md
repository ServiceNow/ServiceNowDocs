---
title: Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows
description: Activate the ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows in AI Agent Studio so that users can query enterprise architecture data and generate diagrams.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/activate-ea-ai-agents-workflows.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 3
keywords: [activate AI agent, activate agentic workflow, AI Agent Studio, Enterprise Architecture query agent]
breadcrumb: [Configure ServiceNow Otto for Enterprise Architecture \(EA\), Configure, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows

Activate the ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows in AI Agent Studio so that users can query enterprise architecture data and generate diagrams.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

Role required: sn\_aia.admin

## About this task

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Each ServiceNow Otto for EA agentic workflow uses one AI agent. Activating an agentic workflow doesn't activate its AI agent, so both the agentic workflow and its AI agent must be active before users can use the feature.

|Agentic workflow|AI agent|Feature|
|----------------|--------|-------|
|Enterprise Architecture Explorer Query Agent|Enterprise Architecture Explorer for Analysis and Queries|[Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/ea-qna-overview.md)|
|Generate enterprise architecture diagram|Enterprise architecture diagrams AI agent|[Generate enterprise architecture diagram agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/now-assist-aiagents-ea-diagramming-usecase.md)|

If the Enterprise Architecture Explorer for Analysis and Queries AI agent is inactive, the **Ask Otto** button doesn't appear on the Enterprise Architecture Workspace home page.

The Create diagram from image feature is a generative AI skill, not an AI agent. To activate it, see [Configure ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/configure-now-assist-ea.md).

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the **AI agents** tab.

3.  Filter the list to show the Enterprise Architecture AI agents.

    1.  Select the filter icon.

    2.  On the **Conditions** tab, set **Field** to **Display name**, **Operator** to **contains**, and **Value** to `Enterprise`.

    3.  Select **Apply**.

    The Enterprise architecture diagrams AI agent and the Enterprise Architecture Explorer for Analysis and Queries AI agent are displayed with their status.

4.  Select the AI agent to activate.

5.  Select **Activate**.

    A read-only message about the current application scope may appear on the page.

    **Note:** Repeat steps 4 and 5 for the other AI agent.

    A message confirms that the AI agent is activated, and the **Activate** button changes to **Deactivate**.

6.  Select **Agentic solutions** in the navigation pane, and then select the **Agentic workflows** tab.

7.  Filter the list by setting **Field** to **Name**, **Operator** to **contains**, and **Value** to `Enterprise`, and then select **Apply**.

    The Enterprise Architecture Explorer Query Agent agentic workflow and the Generate enterprise architecture diagram agentic workflow are displayed.

8.  Select the agentic workflow to activate.

    The agentic workflow cards don't show whether a workflow is active. If the agentic workflow is inactive, the **Activate** button appears on its page.

9.  Select **Activate**.

    **Note:** Repeat steps 8 and 9 for the other agentic workflow.

    A message confirms that the agentic workflow is activated, and the **Activate** button changes to **Deactivate**.


## Result

Users with the required roles can use the Enterprise Architecture query agent and the Generate enterprise architecture diagram agentic workflow. The **Ask Otto** button appears on the Enterprise Architecture Workspace home page the next time the page loads.

## What to do next

To turn off an AI agent or agentic workflow, open it and select **Deactivate**.

**Related topics**  


[Configure ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/configure-now-assist-ea.md)

[Exploring Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/ea-qna-overview.md)

[Enterprise Architecture AI agent diagramming agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/now-assist-aiagents-ea-diagramming-usecase.md)

[Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/using-na-ea-ai-agents.md)

[ServiceNow Otto for Enterprise Architecture \(EA\) access roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/sn-otto-access-roles.md)

[Activate an agentic workflow template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-aia-use-case.md)

