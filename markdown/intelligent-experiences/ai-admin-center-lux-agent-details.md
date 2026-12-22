---
title: AI agent and agentic workflow details page in AI Admin Center \(Lux UI\)
description: Use the details page of an AI agent or agentic workflow to analyze its customer satisfaction, assist consumption, execution volume, and individual executions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-agent-details.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [AI Admin Center, Now Assist Center, AI agents, agentic workflows, performance]
breadcrumb: [Performance dashboard \(Lux UI\), View AI assets usage and performance \(Lux UI\), Monitor, AI Admin Center, Enable AI experiences]
---

# AI agent and agentic workflow details page in AI Admin Center \(Lux UI\)

Use the details page of an AI agent or agentic workflow to analyze its customer satisfaction, assist consumption, execution volume, and individual executions.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Opening the details page

On the **AI Agents &amp; Workflows** sub-tab of the Performance dashboard, select an agent or workflow name. The details page opens with the **Insights**, **Assist consumption**, and **Performance** tabs. AI agents also have an **Executions** tab. Select **Back to all agents** or **Back to all agentic workflows** to return to the list. For more information about the list, see [Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md).

Use the **Date** filter to set the time range for the **Insights**, **Assist consumption**, and **Performance** tabs.

## Insights

The **Customer satisfaction** area shows the following widgets.

-   **Inferred CSAT for AI agents**

    A gauge of the AI-inferred satisfaction score for the agent, on a scale of 1 through 5, and a chart of its weekly trend. A score below 3 is labeled **Needs attention**, and a score of 3 or higher is labeled **Good**.

-   **Inferred Session CSAT**

    A gauge of the AI-inferred satisfaction score per individual session, and a chart of its weekly trend.


The **Which intents most frequently drive usage of agentic solutions?** area shows the following widgets.

-   **Top user intents when using agentic solutions**

    The user intents that most frequently trigger the agent.

-   **Average AI agent CSAT by intent when using agentic solutions**

    The average customer satisfaction score for each intent, broken down by AI agent.


The **What are the factors influencing inferred customer satisfaction score?** area shows two groups of charts.

-   **Helpfulness to users**

    **Transfers and escalations using AI agents**, **User effort required with AI agents**, **AI agent recommended next steps**, and **AI agent resolved the users request**.

-   **Conversational signals**

    **User frustration with AI agents**, **AI agent empathy**, and **User or AI agent confusion**.


## Assist consumption

-   **Sum of AI agent assists per agentic workflow**

    For an agentic workflow, the top agentic workflows by number of assists consumed.

-   **Sum of AI agent assists per AI agent**

    For an AI agent, the top AI agents by number of assists consumed.


## Performance

The **Agentic workflow and AI agent execution metrics** area shows the following charts.

-   **Total agentic workflows executed per hour**

    The average number of agentic workflow runs per hour, across all executions.

-   **Total agentic workflows errors per hour**

    The average number of failed agentic workflow runs per hour, across all executions.

-   **Total AI agents executed per hour**

    The average number of AI agent runs per hour, across all executions.

-   **Total AI agent errors per hour**

    The average number of failed AI agent runs per hour, across all executions.


## Executions

The **Executions** tab lists each execution of the AI agent. The tab has its own **Date** filter. The default is **Last 7 days**, and a custom range can't exceed 7 days.

Use the **State** filter to show executions in the **Queued**, **Ready**, **In progress**, **Completed**, **Wrap up**, **Terminated**, or **Abandoned** state. Use the **E2E latency** filter to show executions with a latency greater than or less than a number of seconds. Select **Reset Filters** to clear the filters.

-   **Agent**

    The AI agent that ran the execution.

-   **Executed on**

    The date and time of the execution.

-   **State**

    The state of the execution.

-   **Tool calls**

    The number of tool calls made during the execution.

-   **LLM calls**

    The number of LLM calls made during the execution.

-   **E2E latency**

    The total end-to-end time taken to complete the execution.

-   **Tool latency**

    The time spent on tool calls during the execution.

-   **LLM latency**

    The time spent on LLM calls during the execution.

-   **Assists consumed**

    The number of assists consumed during the execution.

-   **CSAT**

    The customer satisfaction score reported for the execution.


Select an execution to open it in a side panel. The panel shows the execution status, tool calls, LLM calls, latency, assists, and CSAT, followed by the **Step-by-step execution** of the run. Select **Replay in Agent Studio** to open the execution in AI Agent Studio in a new tab.

**Parent Topic:**[Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md)

