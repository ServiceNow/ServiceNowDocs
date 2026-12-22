---
title: Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\)
description: The Enterprise Architecture AI agents and agentic workflows complete tasks autonomously, such as generating diagrams and answering questions about your enterprise architecture portfolio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/using-na-ea-ai-agents.html
release: australia
topic_type: concept
last_updated: "2026-07-22"
reading_time_minutes: 2
breadcrumb: [Manage, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\)

The Enterprise Architecture AI agents and agentic workflows complete tasks autonomously, such as generating diagrams and answering questions about your enterprise architecture portfolio.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

**Note:** Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.

|Agentic workflow name|Description|Available AI agents|
|---------------------|-----------|-------------------|
|Generate enterprise architecture diagram|Generates diagrams for business application hierarchies in Enterprise Modeling and Visualization and summarizes them.|Enterprise architecture diagrams AI agent|
|Enterprise Architecture Explorer Query Agent|Routes natural language questions about your enterprise architecture portfolio to the AI agent, which answers them from your instance data.|Enterprise Architecture Explorer for Analysis and Queries|

These agentic workflows and AI agents are inactive by default. Activate each agentic workflow and its AI agent separately. For more information, see [Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md).

**Important:**

By default, all agentic workflow and AI agent records are read-only.

To change any configuration of an AI agent, you must first duplicate the agentic workflow. For information, see [duplicate the use case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-aia-usecase.md). Then proceed with the following steps:

-   Activate the agentic workflow.
-   Activate all AI agents in the agentic workflow. To invoke the Generate enterprise architecture diagram agentic workflow, you can ask for a business hierarchy diagram for a specific entity through the ServiceNow Otto panel.

For more information about AI agents and how to install them, see [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-agent-studio.md).

**Related topics**  


[Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md)

[Enterprise Architecture AI agent diagramming agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/now-assist-aiagents-ea-diagramming-usecase.md)

[Exploring Enterprise Architecture query agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/ea-qna-overview.md)

[Exploring ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/exploring-now-assist-for-ea.md)

[Configure ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/configure-now-assist-ea.md)

