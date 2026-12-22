---
title: Health Log Analytics log retrieval from LogDB with an MCP Client
description: Retrieve Health Log Analytics logs from LogDB with an AI-enabled MCP Client to help find the cause of an alert, without leaving your investigation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-mcp-server-logdb-logs.html
release: brazil
topic_type: concept
last_updated: "2026-10-06"
reading_time_minutes: 2
keywords: [LogDB, MCP tools, log retrieval, alert investigation, Health Log Analytics]
breadcrumb: [Use the ITOM MCP Server Console, AI in ITOM, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Health Log Analytics log retrieval from LogDB with an MCP Client

Retrieve Health Log Analytics logs from LogDB with an AI-enabled MCP Client to help find the cause of an alert, without leaving your investigation.

## Retrieving logs for an alert investigation

The LogDB MCP tools let an MCP Client retrieve HLA logs from LogDB while you investigate an alert. LogDB is the native log storage layer of Health Log Analytics \(HLA\). You can review the logs that relate to an alert in the client, instead of searching for them outside your investigation.

The tools return raw log lines. The AI agent or the MCP Client analyzes, summarizes, or acts on the results.

AI agents that connect through an MCP Client, including Now Assist, can call the same tools.

## How log retrieval works

1.  You or an AI agent ask the MCP Client for the logs related to an alert.
2.  The MCP Client uses the application and component from the alert to identify the LogDB index that holds the relevant logs.
3.  The MCP Client calls a LogDB MCP tool with the time window to search and, optionally, an index pattern.
4.  LogDB returns the matching log lines to the MCP Client.

## Data access and security

The LogDB MCP tools include guard rails so that an MCP Client can't access the data of another tenant or delete an index.

The MCP Client authenticates with your ServiceNow instance by using standard platform authentication.

## LogDB MCP tools

The following tools are available to retrieve logs.

|Tool|Description|Inputs|
|----|-----------|------|
|`list_indices`|Lists the available LogDB indices and the number of documents in each.|None.|
|`search_logs`|Searches logs by hostname, query string, or both, within a time range.|Hostname, query string, time range.|
|`search_alert_logs`|Searches the logs within the time window of an alert.|Alert time window. Optional index pattern. The default index pattern is usually appropriate.|
|`tail_logs`|Returns the most recent log documents from an index.|Index, number of documents.|

**Note:** When the results exceed 64 KB, LogDB truncates them and adds a notice to the response.

**Related topics**  


[Retrieve HLA logs for an alert using an MCP Client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-mcp-server-logdb-investigate.md)

[Use the ITOM MCP Server Console to perform ITOM tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/use-itom-mcp-server.md)

[Activate the ITOM MCP Server Console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/activate-itom-mcp-server.md)

