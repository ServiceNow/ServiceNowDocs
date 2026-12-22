---
title: AI Analytics Q and A Workflow \(Lux UI\)
description: The AI Analytics Q and A Workflow answers questions about AI analytics metrics, dashboards, and calculations in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-ask-analytics-agent.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [AI Admin Center, Now Assist Center, AI, AI setup]
breadcrumb: [Using the ServiceNow Otto panel conversational experience, AI Admin Center, Enable AI experiences]
---

# AI Analytics Q and A Workflow \(Lux UI\)

The AI Analytics Q and A Workflow answers questions about AI analytics metrics, dashboards, and calculations in the ServiceNow Otto® panel.

**Important:** Lux is the new user experience for AI Admin Center. For more information on the Lux experience, see [AI Admin Center user experience \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-user-experience.md).

The Next Experience AI Admin Center workspace is being prepared for future deprecation and will no longer be supported. For more information on the Next Experience UI, see [AI Admin Center workspace \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-workspace.md).

In AI Admin Center version 6.1, the Next Experience and Lux user interfaces are both available.

## Workflow purpose

The AI Analytics Q and A Workflow answers natural-language questions about AI analytics in AI Admin Center. When you ask an analytics-related question in the ServiceNow Otto panel or in ServiceNow Otto for Virtual Agent, this workflow is triggered first. It is an LLM-controlled agentic workflow with a single step that calls the AI Analytics Q and A agent to generate a response.

**Note:** The AI Analytics Q and A Workflow is inactive by default. The AI Analytics Q and A skill is also inactive by default on new installations and where it was previously deactivated. If the skill was already active, it stays active after an upgrade. To use the workflow, activate the skill and the workflow, and set the **Otto panel** as the workflow channel. The skill consumes one assist.

Responses from the AI Analytics Q and A Workflow are generated using AI and may be inaccurate or incomplete. Review a response before you act on it.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Workflow structure

The workflow contains one AI agent, and the agent uses one skill as a tool. When you open the workflow in AI Agent Studio, a map shows the workflow and its AI agent, and the agent's tool. Each component is described in the following table.

|Component|Name|Description|
|---------|----|-----------|
|Agentic workflow|AI Analytics Q and A Workflow|Receives your analytics question and calls the AI agent.|
|AI agent|AI Analytics Q and A|Passes your question to the skill as written and presents the answer unchanged, including identifiers and links.|
|Skill \(agent tool\)|AI Analytics Q and A|Generates a grounded answer from platform documentation about metrics, dashboards, source tables, data flows, and scripts.|

The AI agent may work with other AI agents to accomplish tasks. For more information on AI agents, see [AI Agent Studio \(legacy\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/na-ai-agents.md).

## Workflow uses

Use the AI Analytics Q and A Workflow to ask about the following topics:

-   KPI definitions in AI analytics dashboards, such as CSAT and deflection rate
-   Calculations for dashboard widgets and metrics
-   Data flows and processing context for AI analytics
-   Deflection log states and common deflection scenarios
-   Changes to AI analytics dashboards between releases, such as updated or removed indicators and new dashboards

## Access requirements

Role required: sn\_na\_analytics.viewer

To open the ServiceNow Otto panel where the workflow runs, users also need the now\_assist\_panel\_user role.

The AI Analytics Q and A Workflow and the AI Analytics Q and A skill must be active.

## Activate the AI Analytics Q and A Workflow

Activate the skill and the workflow, and set the **Otto panel** as the workflow channel. Both must be active for the workflow to run.

1.  Activate the AI Analytics Q and A skill. For more information, see [Activate an AI skill in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-activate-ai-skill.md).
2.  Switch the application scope to **AI Analytics**.
3.  Navigate to **All** &gt; **AI Admin Center** &gt; **Home** or **Admin** &gt; **AI Admin Center**.
4.  Select **Asset library** \(\[Omitted image "icon-aiac-lux-nav-inventory.png"\] Alt text: Asset library icon.\) in the side navigation panel.
5.  Select the **Agentic workflows** tab, and then select **AI Analytics Q and A Workflow**. The workflow opens in AI Agent Studio.
6.  In the **Channels** section, turn on the **Otto panel** toggle switch.
7.  Select **Activate**.

## How it works

1.  A user asks a question about AI analytics dashboards in the panel or in ServiceNow Otto for Virtual Agent, for example, what a metric means or how a KPI is calculated.
2.  The AI Analytics Q and A Workflow is triggered. It evaluates your question and calls the AI Analytics Q and A agent.
3.  The agent passes your question to the AI Analytics Q and A skill without changing it.
4.  The skill returns an answer based on AI analytics content, and the agent displays the answer as returned.
5.  The user reviews the response and can ask follow-up questions to get more detail.

If the skill returns no usable answer, the agent responds that there isn't enough information to answer accurately. It directs you to the documentation or your platform administrator.

