---
title: Agentic Knowledge Graph run time
description: Agentic Knowledge Graph is a reasoning-based run time that retrieves data and context from the ServiceNow Knowledge Graph. It plans retrieval, splits complex questions into multiple queries, and retries failed queries, which improves accuracy over classic Knowledge Graph retrieval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/knowledge-graph/agentic-knowledge-graph-runtime.html
release: australia
product: Knowledge Graph
classification: knowledge-graph
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [agentic KG, agentic knowledge graph, run time]
breadcrumb: [Exploring Knowledge Graph, Knowledge Graph, Enable AI experiences]
---

# Agentic Knowledge Graph run time

Agentic Knowledge Graph is a reasoning-based run time that retrieves data and context from the ServiceNow Knowledge Graph. It plans retrieval, splits complex questions into multiple queries, and retries failed queries, which improves accuracy over classic Knowledge Graph retrieval.

## Comparison with classic Knowledge Graph

The two run times differ in how they process a question.

-   Classic Knowledge Graph answers in a single pass. It converts the question into one graph query and returns the result.

-   Agentic Knowledge Graph reasons about the question and plans the retrieval. If needed, it splits a complex question into one or more queries. When a query returns an error or no data, it analyzes the problem and retries once with an alternate query.


Agentic Knowledge Graph trades speed for accuracy. Depending on the complexity of the question, it makes more Knowledge Graph tool calls within the AI agent than classic Knowledge Graph does.

## Query examples

Because the agentic run time can answer complex context-retrieval questions, and not only simple data-fetch queries, it supports a wider range of questions. The following table shows the kinds of questions each run time can answer.

<table><thead><tr><th>

Domain

</th><th>

Query example

</th><th>

Query type

</th><th>

Agentic Knowledge Graph

</th><th>

Classic Knowledge Graph

</th></tr></thead><tbody><tr><td>

ITSM

</td><td>

Find all context for INC1046010 to help resolve this, including related records, caller context, similar past incidents, and what has been done so far.

</td><td>

Complex

</td><td>

Supported

</td><td>

Not supported

</td></tr><tr><td>

ITSM

</td><td>

Show me the health of this ServiceNow instance: total incidents, how many are P1 critical, how many are unassigned, and how many have been open for more than 30 days. Give me the full analysis.

</td><td>

Complex

</td><td>

Supported

</td><td>

Not supported

</td></tr><tr><td>

CRM

</td><td>

-   Help me prepare for my next meeting with the Boxeo account.

-   For this account, do a win/loss analysis.

-   For this account, find whitespaces where I can sell.


</td><td>

Complex

</td><td>

Supported

</td><td>

Not supported

</td></tr><tr><td>

AICT

</td><td>

Show me daily productivity for every asset for the last 5 years.

</td><td>

Complex

</td><td>

Supported

</td><td>

Not supported

</td></tr><tr><td>

ITSM

</td><td>

How many open P1 incidents are assigned to the Network group?

</td><td>

Simple

</td><td>

Supported

</td><td>

Supported

</td></tr><tr><td>

HR

</td><td>

What is the cost center of my department?

</td><td>

Simple

</td><td>

Supported

</td><td>

Supported

</td></tr><tr><td>

CMDB

</td><td>

Find configuration items where manufacturer = Lenovo.

</td><td>

Simple

</td><td>

Supported

</td><td>

Supported

</td></tr></tbody>
</table>## Configurations

Agentic Knowledge Graph works only with AI agents and Otto assistants that run on Premium chat and the Nextwave orchestrator V2. All other assistants and AI agents continue to use classic Knowledge Graph.

The setup for Agentic Knowledge Graph is the same as for classic Knowledge Graph. It works on the same knowledge graphs and Enterprise Graph tags as classic Knowledge Graph.

