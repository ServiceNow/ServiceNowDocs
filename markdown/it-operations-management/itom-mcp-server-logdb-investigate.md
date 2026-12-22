---
title: Retrieve HLA logs for an alert using an MCP Client
description: Use an MCP Client to retrieve Health Log Analytics logs that relate to an alert, so that you can identify the cause of the alert.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-mcp-server-logdb-investigate.html
release: brazil
topic_type: task
last_updated: "2026-10-06"
reading_time_minutes: 1
keywords: [LogDB, MCP tools, alert investigation, log retrieval]
breadcrumb: [HLA log retrieval from LogDB, Use the ITOM MCP Server Console, AI in ITOM, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Retrieve HLA logs for an alert using an MCP Client

Use an MCP Client to retrieve Health Log Analytics logs that relate to an alert, so that you can identify the cause of the alert.

## Before you begin

-   Your MCP Client application must be connected to the MCP server that provides the LogDB tools on your ServiceNow instance. For more information, see [Activate the ITOM MCP Server Console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/activate-itom-mcp-server.md).
-   Health Log Analytics must be installed, and the logs for the application that raised the alert must be ingested.

Role required: evt\_mgmt\_admin, evt\_mgmt\_operator

## Procedure

1.  Open your MCP Client application.

2.  Ask the MCP Client for the HLA logs that relate to an alert.

    Use natural language. For example:

    -   "Show me the logs for alert 00100032."
    -   "Were there any errors in the logs of the application that raised alert 00100032 in the hour before it was created?"
3.  Review the logs that the MCP Client returns.

    The MCP Client retrieves the matching log lines from LogDB. If the results exceed 64 KB, LogDB truncates them and adds a notice to the response.

4.  To narrow the results, ask the MCP Client to use a different time window or index pattern.


## Result

You have the logs that relate to the alert, and you can ask follow-up questions in the MCP Client to analyze them.

**Related topics**  


[Health Log Analytics log retrieval from LogDB with an MCP Client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-mcp-server-logdb-logs.md)

[Investigate alerts using an MCP Client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/review-alerts-using-itom-mcp-server.md)

[Use the ITOM MCP Server Console to perform ITOM tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/use-itom-mcp-server.md)

