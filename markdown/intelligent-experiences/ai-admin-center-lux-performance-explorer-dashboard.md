---
title: Performance dashboard in AI Admin Center \(Lux UI\)
description: Use the Performance dashboard on the Analytics page to review and analyze the execution details of skills, assistants, and AI agents across your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 8
keywords: [AI Admin Center, Now Assist Center, AI, AI setup, performance]
breadcrumb: [View AI assets usage and performance \(Lux UI\), Monitor, AI Admin Center, Enable AI experiences]
---

# Performance dashboard in AI Admin Center \(Lux UI\)

Use the Performance dashboard on the Analytics page to review and analyze the execution details of skills,assistants, and AI agents across your organization.

**Important:** Lux is the new user experience for AI Admin Center. For more information on the Lux experience, see [AI Admin Center user experience \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-user-experience.md).

The Next Experience AI Admin Center workspace is being prepared for future deprecation and will no longer be supported. For more information on the Next Experience UI, see [AI Admin Center workspace \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-workspace.md).

In AI Admin Center version 6.1, the Next Experience and Lux user interfaces are both available.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## AI Admin Center Performance dashboard

The Performance dashboard displays execution-level details for AI agents, skills, and assistants. Use the dashboard to investigate individual executions, analyze performance metrics, and identify patterns across your AI asset deployments.

The dashboard opens from the **Performance** tab on the Analytics page. This tab was previously named **Performance Explorer**. The new name appears after you install the latest version of the AI Admin Center application.

The Performance dashboard includes the following sub-tabs: **Skills**, **Assistants**, and **AI Agents &amp; Workflows**. Each sub-tab displays a table of individual executions for the selected asset type.

Each sub-tab shows data for the **Last 7 days** by default. A custom date range can't exceed 7 days. The tables list only the assets that have activity in the selected date range.

## Skills

The **Skills** tab displays a list of individual generative AI skill executions. Use the **Date**, **Type**, and **Product** filters, or the **Skill name** field, to narrow results. Select **Reset Filters** to clear all applied filters.

The **Type** filter includes the options **All**, **Custom**, and **Out of the box**.

\[Omitted image "ai-admin-center-lux-analytics-performance-explorer-skills.png"\] Alt text: Skills tab on the AI Admin Center Analytics page.

-   **Skill Name**

    The name of the AI skill that was executed.Select the skill name to open the skill details page. For more information, see [Skill details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-skill-details.md).

-   **Invocation Count**

    The number of invocations made to the skill.

-   **Assist Count**

    The number of assists consumed by the skill during the execution.

-   **Positive Feedback**

    The total number of positive feedback records received for the skill execution.

-   **Negative Feedback**

    The total number of negative feedback records received for the skill execution.

-   **Unique User Count**

    The number of unique users during the execution.


The **Overview** area below the list summarizes AI actions across all skills for the selected date range.

-   **Total AI Actions**

    The total number of AI actions in the selected period.

-   **Average daily unique users engaging with AI**

    The average number of distinct users engaging with AI actions each day in the selected period.

-   **Daily AI actions**

    A trend chart of the daily count of AI actions.

-   **Daily unique users engaging with AI**

    A trend chart of the daily count of distinct users engaging with AI actions.

-   **AI actions comparison by user department**

    A table that breaks down AI actions for each skill by user department, such as IT or Finance. The table shows the five departments with the most AI actions as separate columns.

    -   The **Other departments** column shows the combined count for all remaining departments. This column appears only when more than five departments have AI actions.
    -   The **Others** column counts AI actions by users who don't have a department.
    -   The **Total** column shows the total for each skill, and the **Total** row shows the total for each department.

## Assistants

The **Assistants** tab displays a list of individual assistant executions. Use the **Date** filter to narrow results.

\[Omitted image "ai-admin-center-lux-analytics-performance-explorer-assistants.png"\] Alt text: Assistants tab on the AI Admin Center Analytics page.

-   **Assistant Name**

    The name of the assistant that was executed. Select the assistant name to open the assistant details page. For more information, see [Assistant details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-assistant-details.md).

-   **Total conversations**

    The total number of conversations where the assistant was executed.

-   **Cumulative AI-Assisted Actions**

    The number of all AI-assisted actions performed by the assistant during the execution. The count includes AI actions from agentic executions, at both the execution plan and execution task levels.

-   **Distinct Users**

    The number of unique users who had conversations with the assistant in the selected date range.

-   **Deflection Rate**

    The percentage of conversations resolved without escalating to a live agent.

-   **Overall Average Conversation CSAT**

    The average customer satisfaction score inferred from transcript analysis of all the assistant's conversations, including conversations escalated to a live agent.

-   **Total Assist Usage**

    The number of assists consumed by the assistant during the execution. The total includes assists charged to agentic executions, at both the execution plan and execution task levels.


## AI Agents &amp; Workflows

The **AI Agents &amp; Workflows** tab displays a list of individual AI agentor agentic workflow executions. Use the **Date**, **Type**, **Source**, and **Agent Type** filters, or the **Agent Name** field, to narrow results. Select **Reset Filters** to clear all applied filters.

-   The **Type** filter switches the list between **Agent** and **Agentic workflow**. The list heading changes to **Agents** or **Agentic workflows**, and the search field changes to **Agent Name** or **Workflow Name**.
-   The **Source** filter includes the options **All**, **Out of the box**, and **Custom**.
-   The **Agent Type** filter appears when **Type** is **Agent**. It includes the options **All**, **Chat**, **Voice**, **External**, **Omni**, and **Not specified**. Select **Not specified** to list agents that have no agent type.

\[Omitted image "ai-admin-center-lux-analytics-performance-explorer.png"\] Alt text: AI Agents &amp; Workflows tab on the AI Admin Center Analytics page.

-   **Agent Name or Workflow Name**

    The name of the AI agentor agentic workflow that was executed.Select the name to open the details page. For more information, see [AI agent and agentic workflow details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-agent-details.md).

-   **Executions**

    The total number of executions made by the agentic AI asset.

-   **Assist consumption**

    The number of assists consumed by the agentic AI asset during the execution.The value matches the assist consumption shown on the asset's details page.

-   **Tasks closed**

    The number of tasks closed resulting from the execution.

-   **Avg CSAT**

    The average customer satisfaction score for the execution, calculated based on interaction signals.


The widgets below the list summarize agentic activity on the instance. Most widgets follow the selected date range. Widgets whose names include a fixed period, such as \(90d\) or \(7d\), use that period.

-   **Overview**

    Counts for **Number of Agentic Workflows**, **Number of AI Agents**, and **Number of Tools** configured on the instance. Counts for **AI Agent Executions**, **Execution Plans**, and **Execution Tasks** in the selected period. **AI Agent Errors \(90d\)** shows the AI agent errors recorded in the last 90 days. **% Conversations Using AI Agents** shows the percentage of conversations that involved an AI agent execution.

-   **Execution State Breakdown**

    Cards for **Execution Plans** by state \(Ready, In Progress, Completed, Terminated\), and for **AI Agent Executions** and **Tool Executions** by state \(Success, Errors/Cancelled, Completed, In Progress\).

-   **CSAT &amp; Quality**

    **Avg Inferred CSAT \(7d\)**, the average AI-inferred customer satisfaction score over the last 7 days. **Tasks Closed Using AI Agents**, **Task Closure Efficiency Gain**, and **Avg Close Time \(AI-Assisted\)**. A list of the top five agentic workflows with the highest inferred CSAT.

-   **Assists Consumption**

    **Assists per Tier** and **Executions per Assist Tier**, which break down assists and executions by assist-tier complexity band. **Top Workflows Consuming Assists**, which ranks agentic workflows by the number of assists consumed.

-   **Latency**

    Latency groups for agentic workflows, AI agents, and tool and LLM calls. Each group shows 90th, 95th, and 99th percentile latency, a latency trend, and an average daily latency or hourly volume chart. The tool and LLM group also shows **LLM Errors / Hour**.

-   **Security &amp; Governance**

    **Total Blocked Executions**, **Top Blocked Agentic Workflows**, and **Top Blocked AI Agents**. **ACL Coverage**, **Role Masking**, and **Dynamic User Execution**, which count workflows and agents by access control, role masking, and run-as user settings.

-   **Execution State Breakdown table**

    A table that lists each AI agent and tool with its execution count for each state and in total. Filter the **Type** column by **AI Agent** or **Tool**.


-   **[Skill details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-skill-details.md)**  
Use the skill details page to analyze the usage, departmental adoption, and AI Guardian results of a single generative AI skill.
-   **[Assistant details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-assistant-details.md)**  
Use the assistant details page to analyze the conversations, adoption, self-service performance, sentiment, assist usage, and detected intents of a single assistant.
-   **[AI agent and agentic workflow details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-agent-details.md)**  
Use the details page of an AI agent or agentic workflow to analyze its customer satisfaction, assist consumption, execution volume, and individual executions.

**Parent Topic:**[View AI assets usage and performance in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-ai-usage.md)

