---
title: Use the Enterprise Architecture query agent
description: Ask the Enterprise Architecture query agent natural language questions about your enterprise architecture portfolio using the ServiceNow Otto panel in Enterprise Architecture Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/ea-qna-use.html
release: australia
topic_type: task
last_updated: "2026-05-26"
reading_time_minutes: 4
breadcrumb: [Manage, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Use the Enterprise Architecture query agent

Ask the Enterprise Architecture query agent natural language questions about your enterprise architecture portfolio using the ServiceNow Otto® panel in Enterprise Architecture Workspace.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

Before using the Enterprise Architecture query agent with CMDB relationship data, confirm that an administrator has activated the required Knowledge Graph system properties. For information, see [Enable Knowledge Graph system properties for the Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/set-kg-system-properties-ea-qna.md). The ServiceNow Otto® panel must also be active. For information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).

The Enterprise Architecture Explorer Query Agent agentic workflow and the Enterprise Architecture Explorer for Analysis and Queries AI agent must be active. For information, see [Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md).

Role required:

-   sn\_apm.apm\_user or sn\_apm.apm\_read
-   now\_assist\_panel\_user

## About this task

The Enterprise Architecture query agent returns structured answers based on your enterprise architecture data. Depending on the question, the response may include a list of records, field values, trend comparisons, or an impact summary. The agent retains context within a session, so the agent interprets follow-up questions without requiring you to restate the original question.

Example questions:

-   List business apps with CSAT score greater than 6 and technical risk score greater than 8
-   List all capabilities of a business application along with all their scores
-   Get the owner of a business application
-   List business apps supported by multiple capabilities
-   Get business applications without owners
-   List top-level capabilities
-   List business applications not assigned to capabilities
-   List applications that are candidates for retirement
-   Which business capabilities are impacted if a specific database fails?
-   Which entities are affected by a failure of a specific server or storage device?
-   Which servers and databases support a business application?

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Architecture Workspace**.

2.  Open the ServiceNow Otto® panel.

    Use one of the following methods:

    -   Select the ServiceNow Otto® icon \(\[Omitted image "now-assist-panel-icon.png"\] Alt text:\) in the navigation bar.
    -   Select the **Ask Otto** button on the Enterprise Architecture Workspace homepage. The button appears only when the Enterprise Architecture Explorer for Analysis and Queries AI agent is active. If an administrator deactivates the AI agent in AI Agent Studio, the button doesn't appear the next time the homepage loads.
    \[Omitted image "ea-qna-icons.png"\] Alt text: Enterprise Architecture Workspace home page with the ServiceNow Otto icon and Ask Otto icons highlighted.

3.  In the **Ask or search for anything** field, enter your question in natural language.

4.  Press Enter or select the send icon.

    The agent searches for relevant data and actions. A **Processing** indicator appears while the agent works.

5.  Review the response.

    After returning a response, the agent may display related questions. Select a suggestion or type a follow-up question to continue exploring your enterprise architecture data.

    If the response references a specific record, such as a business application or a capability, the record name appears as linked text. Select the linked text to open that record directly in Enterprise Architecture Workspace.

    If you ask about an infrastructure CI and more than one CI matches the name that you entered, the response lists the matching CIs with their class. Specify the CI to use in your next message to continue.


## Result

The Enterprise Architecture query agent returns a structured answer based on your enterprise architecture data. The agent retains context within a session, so the agent interprets follow-up questions such as `Now show me their owners` without requiring you to restate the original question.

**Related topics**  


[Exploring Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/ea-qna-overview.md)

[Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/using-na-ea-ai-agents.md)

[Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md)

[Enable Knowledge Graph system properties for the Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/set-kg-system-properties-ea-qna.md)

[Exploring ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/exploring-now-assist-for-ea.md)

[Configure ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/configure-now-assist-ea.md)

[ServiceNow Otto for Enterprise Architecture \(EA\) access roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/sn-otto-access-roles.md)

[Access Enterprise Architecture data using MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/access-ea-data-using-mcp-tools.md)

