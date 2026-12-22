---
title: Discovering AI assets through indirect discovery
description: Keep your AI asset inventory complete and current by discovering AI systems, with their models, tools, prompts, and sub-agents, from trace data that Super Intelligence Control Tower collects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-discovering-trace-connectors.html
release: australia
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, indirect discovery, trace discovery, sub-agents, NeMo Relay]
breadcrumb: [Discovering AI assets, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Discovering AI assets through indirect discovery

Keep your AI asset inventory complete and current by discovering AI systems, with their models, tools, prompts, and sub-agents, from trace data that Super Intelligence Control Tower collects.

Indirect discovery finds AI systems in the trace data that Control Tower collects for observability, whether a trace connection pulls the data from a cloud platform or the AI system sends it through the Traceloop SDK or NVIDIA NeMo Relay. It covers AI systems that connectors and cloud platform APIs can't reach, and runs automatically with no separate setup.

## Trace sources

Indirect discovery works the same way for each source of trace data.

-   **Trace connections**: Collect traces from supported cloud platforms and monitoring services through a MID Server. See [Configuring trace connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring-trace-connections.md).
-   **Traceloop SDK**: Sends traces from AI agent code that you instrument with the SDK. See [Activate evaluation scoring for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-monitor-external-ai-system.md).
-   **NVIDIA NeMo Relay**: Sends traces directly from NeMo Relay, without a trace connection. You set up the connection in your NeMo Relay environment. For details, see the [\[KB3241333\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB3241333) article in the Now Support Knowledge Base.

Traces from NeMo Relay are used for indirect discovery only and aren't scored for evaluation.

## How AI systems are added to your inventory

The first trace from an AI system that isn't in your inventory creates an unmanaged asset with basic details: the system ID, name, vendor, and version. At this stage, only the top-level AI system is added, without the sub-agents that it calls.

Control Tower then requests a full discovery of the new asset right away. When the next trace from the AI system arrives, the models, tools, prompts, and sub-agents found in that trace are added to your inventory. For an unmanaged AI system, the trace used for full discovery is trimmed to the attributes needed for discovery.

Full discovery also populates the asset relationship map of the AI system. Each sub-agent that the system calls appears as a related AI system, and the models, tools, and prompts that an agent uses appear in the map of that agent. To see the relationships that discovery created, see [Trace the relationships between AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-trace-relationships.md).

Indirect discovery identifies each AI system by the system ID in its traces. Traces with the same ID update the same asset. IDs are matched exactly as sent, so an ID that differs in any way, including letter case, creates a separate asset. Sub-agents, models, and tools are matched the same way, by the agent ID, model name, and tool name in the trace.

Prompts are added when the traces of an AI system include its system instructions. For an unmanaged AI system, the trimmed trace used for full discovery doesn't include message content, so a prompt appears only when the trace carries the system instructions separately.

## Keeping discovered assets current

By default, indirect discovery checks each AI system for changes once a day. A change to an AI system, such as a new tool or a different model, appears in your inventory after its next check. The check uses a sample trace, so the change appears only after the AI system sends a trace that reflects it. A very large AI system can take more than one update to appear in full. About every 30 days, a complete check of each AI system confirms that nothing was missed between daily checks.

These checks apply to both managed and unmanaged assets. To change how often they run or how many AI systems are processed at a time, see [Adjust how indirect discovery updates AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-indirect-discovery.md). For a description of each setting, see [Indirect discovery system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-reference-indirect-discovery-properties.md).

