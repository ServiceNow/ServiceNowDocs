---
title: Monitoring AI Gateway
description: The AI Gateway tab on the Monitor page provides a real-time operational view of MCP server activity routed through AI Gateway. Tracked metrics include request volumes, success rates, and error patterns.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/monitoring-ai-gateway.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Monitoring AI Gateway

The AI Gateway tab on the Monitor page provides a real-time operational view of MCP server activity routed through AI Gateway. Tracked metrics include request volumes, success rates, and error patterns.

## AI Gateway- MCP servers

Use the tab to understand traffic patterns, identify servers with low success rates, and detect anomalies in tool invocation behavior across your AI-powered workflows.

Use the AI Gateway tab to:

-   Monitor the volume of tool requests processed by each registered MCP server over a selected time period.
-   Identify MCP servers with low success rates that may require investigation or remediation.
-   Compare traffic distribution across servers to understand which integrations are most active.
-   Verify that AI Gateway is routing requests as expected after configuration changes.
-   Support incident response by narrowing down which server received anomalous traffic volumes or errors.

## Server level request volume and error rate table

The primary element on the AI Gateway tab is the Server level request volume and error rate table. Error rate is the inverse of success rate. It represents the percentage of requests that did not return a successful HTTP response.

It lists all MCP servers connected through the AI Gateway and displays the following columns for each.

<table><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Server name

</td><td>

The display name of the MCP server as registered in the AI Gateway. Names reflect the server’s integration identity and may follow naming conventions set by the server provider.

</td></tr><tr><td>

Request volume

</td><td>

The total number of tool-call transactions routed to this server during the selected time period.

</td></tr><tr><td>

Success rate

</td><td>

Success rate is the percentage of requests to an MCP server that completed successfully. It is calculated as the number of transactions that returned an HTTP status code in the range 200–299 divided by the total number of transactions for that server. A low success rate indicates reliability issues, misconfiguration, connectivity problems, or governance rules that are blocking traffic.

</td></tr><tr><td>

Last updated

</td><td>

The date and time of the most recent metrics refresh for this server

</td></tr></tbody>
</table>