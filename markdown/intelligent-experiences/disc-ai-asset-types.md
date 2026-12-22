---
title: AI asset types
description: Understand the AI systems, AI models, datasets, MCP servers, and prompts that Super Intelligence Control Tower tracks in your inventory so that you can decide which assets to govern and how.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-ai-asset-types.html
release: australia
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# AI asset types

Understand the AI systems, AI models, datasets, MCP servers, and prompts that Super Intelligence Control Tower tracks in your inventory so that you can decide which assets to govern and how.

Each asset type appears as a tab on the Inventory page. To work with the inventory list, see [Managing your AI asset inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-asset-inventory.md).

## AI systems

An AI system is a deployed AI application or capability that your organization uses to perform work. Examples include Now Assist skills, AI agents built in AI Agent Studio, and AI-powered applications running on external platforms. AI systems are the primary unit of governance in Control Tower, and the assets you classify for risk, assign stewards to, monitor for performance, and measure for value.

In the Inventory, AI systems are identified by asset type: Agentic AI, Generative AI, or Classic AI. Select the **AI systems** tab to filter to these three types together.

-   Filter to AI systems only to focus on the assets central to your governance program, regardless of provider.
-   Select an AI system record to review lifecycle details, risk classification, monitoring data, and value metrics in one place.
-   Bring AI systems into governance workflows by moving them to managed. For more information, see [Managed and unmanaged AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-managed-unmanaged.md).

## AI models

An AI model is a machine learning model or large language model \(LLM\) that powers one or more AI systems. Tracking models in the inventory gives you visibility into which models are in use across your organization, which vendors supply them, and whether they are approved for their current deployment context.

-   Identify which models are active across your organization, including models imported from external providers such as OpenAI, Mistral AI, and Google.
-   Review provider, vendor, and lifecycle state for each model to confirm models are from approved sources and are current.
-   Spot models that may need review as vendors release new versions or as vendor relationships change.

## Datasets

A dataset is a collection of data used for training, fine-tuning, or evaluating an AI model. Tracking datasets in the inventory supports data lineage, compliance documentation, and risk assessment for AI systems that depend on specific training data.

-   Track training, fine-tuning, and evaluation datasets alongside the models they support to maintain data lineage across your AI portfolio.
-   Review provider, asset state, and management status for each dataset to identify datasets that may affect risk classification for dependent AI systems.
-   Support compliance documentation by keeping a complete record of the data your AI models were built on.

## MCP servers

An MCP server implements the Model Context Protocol \(MCP\) to expose data, tools, or actions to AI clients. In Control Tower, MCP servers represent the integration points where external AI tools connect to your ServiceNow environment. Tracking MCP servers in the inventory gives your governance team visibility into active tool integrations and the data and actions those integrations can access.

-   See all active MCP server connections in one place to understand which external AI tools can access your ServiceNow environment.
-   Review each MCP server through the approval playbook on the Lifecycle tab of its record before agents can use it. For more information, see [MCP server approval playbook workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-mcp-server-approval-playbook-workflow.md).
-   Keep the inventory current as new integrations are established by adding MCP servers with **Add AI asset** or by registering them in AI Agent Studio, which syncs them to the inventory automatically. For more information, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-mcp-server-assets-new-experience.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-mcp-server-assets-new-experience.md) and [Register via AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-register-mcp-servers-via-ai-agent-studio.md).

## Prompts

A prompt is a system prompt or prompt template that shapes the behavior of an AI system. Prompts define the instructions, context, and constraints an AI model operates under, making them a key governance asset for organizations that require AI behavior aligns with policy and acceptable use standards.

-   See all system prompts and templates in use across your organization's AI systems in one place.
-   Identify prompts that may need policy review or update as acceptable use standards evolve.
-   Understand the reach of any prompt change before making it by tracking which AI systems and models each prompt supports.

