---
title: Agentic mode in AI Data Explorer
description: Agentic mode improves how AI Data Explorer handles complex questions. It can analyze text fields, flag data quality issues, and explain its reasoning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/now-intelligence/agentic-mode-overview.html
release: zurich
topic_type: concept
last_updated: "2026-09-14"
reading_time_minutes: 2
keywords: [agentic mode, agentic AI Data Explorer, AI Data Explorer, DARE]
breadcrumb: [Configure, AI Data Explorer, ServiceNow Otto for Platform Analytics, Platform Analytics]
---

# Agentic mode in AI Data Explorer

Agentic mode improves how AI Data Explorer handles complex questions. It can analyze text fields, flag data quality issues, and explain its reasoning.

AI Data Explorer can answer questions using two different approaches. The default, non-agentic approach answers each question with a single query. Agentic mode adds a reasoning engine. This engine can break a complex question into multiple steps, run several queries in sequence, and ask you a clarifying question before it answers. Use this topic to decide whether to turn agentic mode on for your instance.

## Availability and default state

Agentic mode is off by default. When it's off, AI Data Explorer continues to work normally. Turning agentic mode off after enabling it, or never turning it on, leaves the non-agentic experience fully intact.

Turn agentic mode on or off in the configuration settings for the analytics exploration skill. For more information, see [Activate AI Data Explorer skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/activate-aide-explorer.md).

## Advantages of agentic mode

Agentic mode provides the following new and improved capabilities:

-   **Reasoning for complex questions**

    The LLM understands intent behind a question, breaks it down into sub-questions, executes each via the relevant queries, and returns a combined, relevant result to the user.

-   **Record-level unstructured text analysis**

    Analyzes free-text fields on records. Suitable only for small record sets \(under ~200 records\).

-   **Clarifying questions with data quality checks**

    AI Data Explorer can ask for clarification when a request is ambiguous. It can also flag potential data quality issues upfront, reducing the chance of a wrong query or answer going unnoticed.

-   **Explainable logic**

    AI Data Explorer can explain its reasoning and steps behind an answer.

-   **Conversational exploration editing**

    Users can ask AI to edit, rewrite, or reorganize the exploration or document directly via chat instructions.

-   **File upload to chat**

    Users can upload files as part of the conversation.


Additionally, agentic mode removes the need for your users to decide whether they want their responses to use Standard or Extended Analysis. In agentic mode, this is determined from the context. Also, agentic mode responses can go deeper even than extended analysis. You still have to activate the hidden insights skill.

Agentic mode also replaces the fallback system property for determining whether to use table or indicator data. In agentic mode, the data source type is determined from the context of the query, using less explicit clues than in non-agentic mode.

**Parent Topic:**[Configure AI Data Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/configure-aide-explorer.md)

**Related topics**  


[Activate AI Data Explorer skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/activate-aide-explorer.md)

[AI Data Explorer implementation checklist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/ai-data-explorer-implementation-checklist.md)

[Indicator vs Table data source selection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/indicator-vs-table-data-source-selection.md)

[Extended analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/now-intelligence/hidden-insights.md)

