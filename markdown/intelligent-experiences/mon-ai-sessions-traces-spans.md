---
title: Sessions, traces, and spans
description: Understand the three levels of AI interaction data that Super Intelligence Control Tower uses to structure, score, and display runtime behavior.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mon-ai-sessions-traces-spans.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Explore, Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Sessions, traces, and spans

Understand the three levels of AI interaction data that Super Intelligence Control Tower uses to structure, score, and display runtime behavior.

To investigate a low quality or safety score, you can dig deeper into a session to narrow the problem to a specific step in the AI system's reasoning. Control Tower structures interaction data into three hierarchical levels following open telemetry standards.

|Level|What it represents|Ends when|Example|
|-----|------------------|---------|-------|
|Session|One complete interaction with an AI system.|User closes the conversation, or 10 minutes of inactivity.|An employee asks an ITSM agent to create an incident for a VPN failure.|
|Trace|One turn in the interaction: one input, one output.|The AI system finishes processing and responds.|The agent asks "Which VPN client are you using?" and the user answers.|
|Span|A single step the AI system takes within a trace, such as a tool call, LLM call, database query, or workflow step.|The individual operation completes.|The agent calls the CMDB API to look up the user's VPN configuration.|

## Why levels matter for scoring

Different metrics are evaluated at different levels because each level captures different aspects of behavior.

-   Trace-level metrics \(such as Overall task completeness for ServiceNow AI systems and Answer relevancy for external AI systems\) assess whether a single turn achieved its intended outcome.
-   Span-level metrics \(such as Tool calling correctness for ServiceNow AI systems and Tool error for external AI systems\) assess an individual step, such as whether a tool call used valid parameters or ended in an error. Tool metrics are scored only on tool calls.

Metrics that check a prompt or response, such as Secrets detection and Profanity, run on the LLM call that produced it. Metrics that evaluate the whole trace use the conversation across all the LLM calls in the trace. For what each metric evaluates, see [Evaluation metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluation-metrics-reference.md).

## Telemetry data on traces

Each trace displays telemetry data alongside evaluation scores: total latency, span count, input tokens, output tokens, and total runtime tokens. These values reflect the tokens consumed by the AI system's actual execution, not the tokens consumed by evaluation scoring.

## Sensitive data in trace content

When trace redaction is on, the inputs and outputs of traces and spans from external AI systems are checked against the enabled data patterns. Matching values, such as email addresses or card numbers, are replaced with synthetic values before the data is stored. Trace details show the synthetic values in place of the originals. For details, see [Configuring data privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-data-privacy.md).

## Navigating the hierarchy

Evaluation data is structured so you can move from a broad signal to a specific cause. A low quality score tells you something is wrong. Session-level scores tell you which interaction went wrong. Trace-level scores and reasoning tell you which step in that interaction produced the problem. Span-level input and output data tells you exactly why: the wrong tool was called, a parameter was malformed, or a data source returned an error.

