---
title: MCP for Strategic Portfolio Management release notes
description: The ServiceNow MCP for Strategic Portfolio Management application connects any MCP-compatible AI assistant to your ServiceNow instance. Strategy and PMO leaders, portfolio managers, and project managers can access live SPM data through natural language. See the following sections for release notes by version.Version 1.8.0 of MCP for Strategic Portfolio Management includes tools to create and update demands, fetch similar demands and fetch demands based on filters.Version 1.5.0 of MCP for Strategic Portfolio Management includes tool annotation hints and role-based access to tools. AI assistants apply the correct permission policies, and only authorized users can run each tool.Version 1.4.0 introduces MCP for Strategic Portfolio Management, enabling users to query live SPM data through natural language from any MCP-compatible AI assistant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/mcp-for-spm-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [MCP tool annotations, readOnlyHint, MCP role-based access control]
breadcrumb: [Strategic Portfolio Management release notes, Product release notes]
---

# MCP for Strategic Portfolio Management release notes

The ServiceNow® MCP for Strategic Portfolio Management application connects any MCP-compatible AI assistant to your ServiceNow instance. Strategy and PMO leaders, portfolio managers, and project managers can access live SPM data through natural language. See the following sections for release notes by version.

## About MCP for Strategic Portfolio Management

-   Query goals, demands, portfolio plans, and projects directly from any MCP-compatible AI assistant using natural language, without opening the ServiceNow instance.
-   Create and manage demands and identify similar demands through an AI assistant using MCP for Strategic Portfolio Management.
-   Generate AI-powered insights — including at-risk goals, portfolio plan bottlenecks, project risks, and RAG status reports — using 13 MCP tools exposed through the SPM MCP Server Console.
-   Identify and save RIDAC risks as AI drafts directly from your AI assistant, enabling project managers to act on risks without switching to ServiceNow.

See [MCP for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/spm-mcp-server-landing-page.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install MCP for Strategic Portfolio Management by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store.


**Parent Topic:**[Strategic Portfolio Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/it-business-management-rn-landing.md)

## Version 1.8.0

Version 1.8.0 of MCP for Strategic Portfolio Management includes tools to create and update demands, fetch similar demands and fetch demands based on filters.

### What's new

-   **[Create demands using an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/conversational-demand-creation-mcp.md)**

    Create a demand from a chat message or a shared document in an AI assistant that supports MCP. The assistant maps your content to demand fields, shows a preview, and saves the demand in the Draft state after you confirm. Before it creates anything, you can ask the assistant to check for similar demands that you have access to, so you can avoid duplicates.

-   **[Manage and track demands using an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/conversational-demand-creation-mcp.md)**

    Update demand fields such as priority, dates, and costs, or add work notes and comments, with a preview before each change is saved. Find demands by number, text, your own demands, or field values such as state, priority, or portfolio, and read the latest comments or work notes on a demand.


## Version 1.5.0

Version 1.5.0 of MCP for Strategic Portfolio Management includes tool annotation hints and role-based access to tools. AI assistants apply the correct permission policies, and only authorized users can run each tool.

### What's changed

-   **[Role-based tool access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/exploring-spm-mcp-server.md)**

    Control which SPM MCP server tools each user can run based on their assigned roles. Each tool is mapped to the SPM roles required to use it, and the MCP Server Console enforces that mapping through role-based access control.

-   **[Tool annotations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/exploring-spm-mcp-server.md)**

    The SPM MCP server tools include annotation hints, such as title, readOnlyHint, and destructiveHint, in the tools/list response as defined by the MCP specification. AI assistants use these hints to apply the correct permission policies, so read-only tools are no longer treated as potentially destructive by default. Administrators can review and configure the annotations for each tool in the MCP Server Console.


## Version 1.4.0

Version 1.4.0 introduces MCP for Strategic Portfolio Management, enabling users to query live SPM data through natural language from any MCP-compatible AI assistant.

### What's new

-   **[SPM MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/spm-mcp-server-landing-page.md)**

    Connect any MCP-compatible AI assistant to your ServiceNow instance to query Strategic Portfolio Management data through natural language, without opening the ServiceNow application. The SPM MCP server ships as a standalone application \(com.sn.spm.mcp\) and is managed through the MCP Server Console.

-   **[Goal tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/exploring-spm-mcp-server.md)**

    Retrieve goals and generate AI-powered insights directly from your AI assistant. The Get Goals tool retrieves goals and objectives filtered by owner, department, or strategy. The Generate Goal Insights tool generates AI-powered insights for goals and targets by cross-referencing historical data and identifying trends.

-   **[Portfolio tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/exploring-spm-mcp-server.md)**

    Retrieve portfolio plans and generate insights to support strategic decision-making. The Get Portfolio Plans tool retrieves portfolio plans including resource allocation and timeline details. The Get Portfolio Insights tool surfaces at-risk projects, delayed starts and ends, and dependencies to highlight potential bottlenecks.

-   **[Project tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/exploring-spm-mcp-server.md)**

    Query project data and generate AI-driven reports and risk assessments from your AI assistant. The Get Projects tool retrieves projects with associated metadata such as ownership, deadlines, and budget constraints. The Generate Project Insights tool detects project risks and analyzes status trajectory using predictive modeling. The Get AI Status Report tool generates a Red, Amber, Green \(RAG\) status report across resources, cost, schedule, and scope. The Identify Project Risks tool detects AI-identified RIDAC risks and saves them to the risk table as AI drafts.


