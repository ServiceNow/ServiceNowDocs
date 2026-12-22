---
title: Guidelines for AI agents configuration
description: Follow these general guidelines when you configure AI agents, tools, and agentic workflows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aia-best-practices.html
release: australia
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 1
keywords: [ai agents]
breadcrumb: [Explore, AI Agent Studio, Enable AI experiences]
---

# Guidelines for AI agents configuration

Follow these general guidelines when you configure AI agents, tools, and agentic workflows.

AI agents can dynamically adjust actions based on the progress and changing conditions of incidents or cases to help ensure that they stay focused on achieving their objectives.

-   You can create, duplicate, and modify AI agents and agentic workflows. Default AI agents and agentic workflows installed with applications are read-only. To use them, duplicate them first. For more information about duplicating an agentic AI asset, see [Duplicate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md).
-   You can also modify the duplicated AI agent and agentic workflow to meet your requirements.
    -   For more information about modifying an AI agent, see [Modify an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/modify-ai-agent-new.md).
    -   For more information about modifying an agentic workflow, see [Modify an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/modify-aw-new.md).

## General guidelines

Follow these guidelines when you configure AI agents and agentic workflows.

-   Use one AI agent for each task. A focused AI agent has a narrow set of instructions and tools, which makes its behavior easier to predict, test, and troubleshoot. An AI agent that handles several unrelated tasks has more opportunities to choose the wrong action or tool.

-   Give each tool a clear name and a single purpose. An AI agent uses the name and description of a tool to decide which tool to call. Vague names, or tools that overlap or do several things, make it harder for the AI agent to choose the right tool.

-   Use agentic workflows to coordinate complex tasks. Instead of configuring one AI agent to handle every step of a complex task, assign each step to a focused AI agent and use an agentic workflow to coordinate them. This keeps each AI agent limited to one task.


