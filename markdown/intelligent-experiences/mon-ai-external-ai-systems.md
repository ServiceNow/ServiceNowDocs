---
title: Configure evaluation scoring for external AI systems
description: Monitor and configure evaluation scoring in Super Intelligence Control Tower for AI systems that run outside the ServiceNow AI Platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/mon-ai-external-ai-systems.html
release: australia
topic_type: concept
last_updated: "2026-08-17"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Configure evaluation scoring for external AI systems

Monitor and configure evaluation scoring in Super Intelligence Control Tower for AI systems that run outside the ServiceNow AI Platform.

External AI systems must be connected to send trace data to Control Tower before you can activate evaluation scoring for them.

## Trace data that metrics need

Each metric examines a different part of an interaction, so your trace data must contain what the metric reads. The Evaluates column in [Evaluation metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-evaluation-metrics-reference.md) shows which row of the following table applies to each external AI metric.

|Evaluates|Trace data required|
|---------|-------------------|
|Prompt|An LLM call span with a provider name and input message content.|
|Response|An LLM call span with a provider name and output message content.|
|Prompt and response|An LLM call span with a provider name, input message content, and output message content.|
|Response and question|The user's message in the input messages and the response in the output messages.|
|Response and tool results|The user's message, the response, and the tool results that the model received in its input messages.|
|Tool results|The user's message and the tool results that the model received in its input messages.|
|Tool call|A span for the tool call that has both an input and an output.|
|Whole trace|The conversation: the prompts and responses of the LLM calls in the trace.|

Evaluation runs every minute. A trace is scored after no new spans have arrived for 5 minutes.

-   **[Activate evaluation scoring for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-monitor-external-ai-system.md)**  
Assess the quality and safety of your external AI systems by connecting them to Super Intelligence Control Tower and activating evaluation scoring.
-   **[Configure global metrics for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configure-global-metrics-external.md)**  
Choose which metrics evaluate all your external AI systems by default, exclude an individual system from a specific metric, and adjust how often each metric runs.
-   **[Configure asset-specific metrics for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configure-asset-metrics-external.md)**  
Add or remove metrics for one or more external AI systems without changing the global metric configuration, and adjust metric sample rates.
-   **[Exclude external AI systems from a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-exclude-ai-systems-external.md)**  
Exclude one or more external AI systems from a specific metric, without changing that metric's configuration for every other system.

**Parent Topic:**[Configuring monitoring and evaluations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configuring-aict-evaluations.md)

