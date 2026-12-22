---
title: Assistant Designer
description: Create, configure, manage, and test LLM-based chat and voice assistants within Assistant Designer, a centralized assistant administrator experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/now-assist-in-virtual-agent/assistant-designer.html
release: australia
product: Now Assist in Virtual Agent
classification: now-assist-in-virtual-agent
topic_type: concept
last_updated: "2025-09-10"
reading_time_minutes: 2
keywords: [Exploring, Now Assist, Virtual Agent, LLM, NLU, Natural Language Understanding, Large language model]
breadcrumb: [Exploring ServiceNow Otto for Virtual Agent, ServiceNow Otto for Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Assistant Designer

Create, configure, manage, and test LLM-based chat and voice assistants within Assistant Designer, a centralized assistant administrator experience.

To access Assistant Designer navigate to **All** &gt; **Assistant Designer**.

Assistant Designer is comprised of four main areas:

1.  Assistants: From the **Assistants** tab, an admin creates, manages, and tests assistants. Voice assistants can't be tested within Assistant Designer at this time. Assistant Designer is only available if you have installed a ServiceNow Otto product. Customers who are only using Natural Language Understanding \(NLU\) can't access Assistant Designer. For more information about configuring chat or voice assistants, see [Configure assistants overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/configure-now-assist-va.md).
2.  Asset library: The **Asset library** tab opens the Virtual Agent Designer home page where you can create NLU/Keyword topics and LLM assets. For more information, see [Getting started with the Asset library in Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/conversation-designer-virtual-agent.md).
3.  Testing: The **Testing** tab helps you assess the quality and performance of your conversational assistant. For more information, see [Testing assistant conversations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/evaluations-ad.md).
4.  Analytics: Monitor, evaluate, and optimize the performance of your chat and voice assistants from the **Analytics** tab. For more information, see [Analyzing assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/ai-engagement-analytics.md).
5.  Conversations: Review a log of completed voice interactions and investigate individual call details from the **Conversations** tab. For more information, see [Reviewing voice conversations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/assistant-designer-activity-tab.md).

\[Omitted image "NAinVA-assistant-designer-home-122025.png"\] Alt text: Assistant Designer home page showing the Assistants, Asset library, and Analytics tabs.

<table id="table_f55_ytn_pgc"><thead><tr><th>

Term

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Virtual Agent

</td><td>

Virtual Agent provides user assistance through conversations within an intelligent messaging interface. It helps solve ordinary issues and delivers results for common requests, increasing the productivity of agents and technicians. Virtual Agent supports both large language model \(LLM\) and Natural Language Understanding \(NLU\) topic discovery.

 Assistant Designer only supports LLM conversations in ServiceNow Otto for Virtual Agent.

</td></tr><tr><td>

Assistant

</td><td>

An assistant is the container for the end-to-end administrative configuration for ServiceNow Otto for Virtual Agent. It's a ServiceNow Otto for Virtual Agent chat or voice conversation. An administrator can create multiple ServiceNow Otto for Virtual Agent assistants.

 By placing assistants in various channels such as a portal, mobile app, Microsoft Teams, and Sidebar discussions, any user benefits from the assistants.

</td></tr><tr><td>

Conversational assets

</td><td>

Conversational assets are components that an admin can use to build an LLM conversation. Asset types that are offered are:

-   Topics
-   Subflows
-   Actions
-   AI agents
-   Custom skills

</td></tr><tr><td>

Information sources

</td><td>

Information sources designate what content areas should be included in the assistant for AI Search queries. Currently, the following information source categories are offered:

-   Knowledge base \(KB\) articles
-   External content
-   Conversational catalog

</td></tr></tbody>
</table>