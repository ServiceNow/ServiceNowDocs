---
title: View your pending approvals in an MCP client
description: See the quote approvals that are waiting for your action by using natural language in an MCP client, so you can decide which approval requests to review first.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/get-pending-approvals-mcp.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 1
keywords: [MCP tools, pending approvals, Get Pending Approvals List, quote approval]
breadcrumb: [ServiceNow Otto for Advanced Approval Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View your pending approvals in an MCP client

See the quote approvals that are waiting for your action by using natural language in an MCP client, so you can decide which approval requests to review first.

## Before you begin

The following applications must be installed and configured on your ServiceNow instance:

-   ServiceNow Otto for Advanced Approval Management
-   Quote Management

Your MCP client must be connected to your instance. For details, see [Connect Sales CRM server to an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/connect-CRM-server-to-AI-assistant.md).

To read the quote, you also need the sn\_quote\_mgmt\_core.quote\_viewer role.

Role required: sn\_adv\_appr\_mgmt.approval\_request\_approver

## About this task

Use the Get Pending Approvals List tool in ServiceNow Otto for Advanced Approval Management to list the approvals that are assigned to you and waiting for your action. You don't need to enter a quote number.

Enter a natural language request in your MCP client to run the tool.

## Procedure

1.  Open your MCP client application, which is connected to your ServiceNow instance using the Sales CRM MCP server.

2.  In your MCP client, enter a natural language request to see your pending approvals.

    The following examples show typical requests for viewing your pending approvals:

    -   `What approvals are waiting for me?`
    -   `Show my pending approvals.`
    The MCP client lists the approvals waiting for you, grouped by approval chain. For each one, it shows the quote number, approval step, approval request number, approval rule, and trigger condition. Ad-hoc approvals show no rule or condition.


**Parent Topic:**[Using ServiceNow Otto for Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-advanced-approval-mgmt-ai.md)

