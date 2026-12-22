---
title: Extend ServiceNow Arc
description: Skills, scheduled tasks, Model Context Protocol \(MCP\) servers, and sub-agents extend Arc with instructions, tools, and specialized agents that you control.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/extending-cowork.html
release: australia
topic_type: concept
last_updated: "2026-09-27"
reading_time_minutes: 2
keywords: [Extending ServiceNow Cowork, Extending Cowork]
breadcrumb: [Use, ServiceNow Arc, Enable AI experiences]
---

# Extend ServiceNow Arc

Skills, scheduled tasks, Model Context Protocol \(MCP\) servers, and sub-agents extend Arc with instructions, tools, and specialized agents that you control.

-   **Skills and custom skills**

    Skills give Arc instructions for specific kinds of work, such as creating documents, summarizing data, or planning your time. For more information, see [Skills in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/skills-arc.md).

-   **MCP servers**

    MCP servers add tools and data from other services, such as Sentry, SerpApi, and Postman. You can add servers from the available list or add your own. Each server uses the authentication method that its service requires, such as an API key or OAuth.

-   **Sub-Agents**

    Sub-Agents are specialized agents that the main agent hands work to. Each sub-agent has its own instructions and uses only the skills and MCP servers that you grant it. You can create custom sub-agents for your own specialized tasks. Arc provides built in sub-agents, including:

    -   default: Plans the work and keeps context across tools.
    -   sn-analyst: Analyzes incidents, changes, and operations.
    -   comms-scheduler: Drafts email and schedules meetings using context from memory.
    -   explorer: Gives read only answers from files, ServiceNow data, and documentation.

Skills tell Arc how to do the work, MCP servers and connectors give it access to the services it requires, and sub-agents divide larger work into focused tasks. For example, a custom sub-agent for weekly reporting can use a status summary skill and the tools from an MCP server, while the main agent coordinates the overall task.

Extending Arc doesn't change your safeguards. Arc still asks for approval before sensitive actions, and commands run in the agent sandbox. Local MCP servers are the exception. They run on the device outside the agent sandbox and can act without asking for approval, so administrators can turn them off. For more information, see [Turn off local MCP servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/turn-off-local-mcp-servers.md). To limit access, grant each sub-agent only the skills and MCP servers it needs.

-   **[Create a sub-agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-sub-agent.md)**  
Create a custom sub-agent to hand off a specialized task, such as code review or security analysis, to a reusable agent with focused instructions and limited access. A narrow scope helps produce consistent results, limiting the sub-agent to only the skills and MCP servers it requires.
-   **[View and edit a sub-agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/view-edit-subagent.md)**  
Review a sub-agent's system prompt to understand how it behaves, and edit it when its results don't match what you need or its scope needs to change.
-   **[Connect ServiceNow Arc to MCP servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/connect-mcp-servers.md)**  
Connect Model Context Protocol \(MCP\) servers so that Arc can use tools and data from other services, such as GitHub, Sentry, SerpApi, and Postman. Each server you connect adds capabilities to the agent, and you control which servers each sub-agent can use.
-   **[Zoom in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/zoom-arc.md)**  
Connect ServiceNow Arc to your Zoom account, so that you can ask Arc about your meetings, recordings, and notes, and have it manage meetings, documents, files, and workflows for you.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-cowork-using.md)

