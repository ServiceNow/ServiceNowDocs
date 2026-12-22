---
title: Using Troubleshooting steps identification AI agent
description: The Troubleshooting steps identification AI agent fetches the context from a case, identifies the missing context by comparing it with knowledge articles, similar cases, and standard operating documents, and then proposes additional troubleshooting steps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/troubleshooting-steps-identification-ai-agent.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [AI Agents, Agentic AI]
breadcrumb: [Use generative AI, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using Troubleshooting steps identification AI agent

The Troubleshooting steps identification AI agent fetches the context from a case, identifies the missing context by comparing it with knowledge articles, similar cases, and standard operating documents, and then proposes additional troubleshooting steps.

## Troubleshooting steps identification AI agent overview

\[Omitted image "nowassist-troubleshooting-agent.png"\] Alt text: Troubleshooting steps identification AI agent providing suggested resolution steps for a case.

This agent is typically used in standalone mode. Any agentic workflow that interacts with Customer Service Management \(CSM\) cases can use it.

This AI agent does the following actions:

-   Gathers the context from the case, including the attempted steps.
-   Identifies the missing context by analyzing the similar cases, knowledge base articles, and Standard Operating Procedure \(SOP\) documents that are attached to knowledge base articles.
-   Proposes additional troubleshooting steps.

Agentic workflows can access this AI agent in Core UI or CSM/FSM workspace.

## Required roles

To use this AI agent, the user needs one of the sn\_customerservice\_agent or sn\_customerservice.consumer\_agent roles, and the platform\_ml\_di.creation\_agent role. The platform\_ml\_di.creation\_agent role is required in addition to one of the other two roles.

## Activate the AI agent

The AI agent is inactive by default. Activate it before you use it.

1.  In AI Agent Studio, search for **Troubleshooting steps identification AI agent** and open it.
2.  Select **Activate**.

## Configure AI Search for the Troubleshooting steps identification AI agent

You must configure AI Search so that this AI agent can fetch similar cases and relevant knowledge articles For more information, see [Configure AI Search to use with the Troubleshooting steps identification AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/configure-ai-search-troubleshooting-ai-agent.md) and [Configure the Troubleshooting steps identification AI agent to use the Search retrieval tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/enhance-search-retrieval-tool-troubleshooting-steps-ai-agent.md).

## Limitations

The document types supported for AI Search and document processing are:

-   Microsoft Word \(.docx\)

-   Plain Text \(.txt\)

-   Portable Document Format \(.pdf\)


When fetching text from knowledge articles, this AI agent can fetch only the **article\_body** field from the kb\_knowledge table.

**Parent Topic:**[Using ServiceNow Otto for Customer Service Management \(CSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/now-assist-csm-using.md)

**Related topics**  


[AI Agent Studio overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-studio.md)

[Find AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/find-ai-agents.md)

[AI Agent Studio \(legacy\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/na-ai-agents.md)

[Install ServiceNow Otto AI Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-ai-agents-plugins.md)

