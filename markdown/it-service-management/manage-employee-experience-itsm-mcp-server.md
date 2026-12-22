---
title: Manage request items using the ITSM MCP Server
description: Use the ITSM MCP Server to create incidents, check the status of your own incidents and requested items, and escalate incidents. Add comments through an MCP client application such as Moveworks or Claude.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/manage-employee-experience-itsm-mcp-server.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ITSM MCP Server, employee experience, requester, create incident, ticket status, escalate incident, add comments, knowledge base deflection, natural language prompts, AI workflow, service catalog, catalog items, lookup\_catalog\_items]
breadcrumb: [Activate the ITSM MCP Server, ITSM MCP Server, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Manage request items using the ITSM MCP Server

Use the ITSM MCP Server to create incidents, check the status of your own incidents and requested items, and escalate incidents. Add comments through an MCP client application such as Moveworks or Claude.

## Before you begin

Role required: authenticated user

**Note:** An authenticated user is either a caller on an incident record or a requested for user on the requested item record. You can access only tickets where you're the caller or requester.

## About this task

For information on tools, see [ITSM MCP Server tools reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/itsm-mcp-server-tools-reference.md).

## Procedure

1.  Open your MCP client application such as Moveworks or Claude, that is connected to your ServiceNow instance using the ITSM MCP Server.

    Your system administrator configures this integration during setup.

2.  To create or manage your own tickets, use the corresponding tools.

    The ITSM MCP Server uses five tools to handle the employee experience.

    The MCP client application automatically selects the right tool. The following examples show prompts for each tool.

    **Note:** The tools enforce ownership. You can access only tickets where you are the caller or requester.

    -   **1. requester.check\_status: Check the status and details of your own incidents and requested items.**

        Example prompts:

        -   "What is the status of INC0123456?"
        -   "Show me details for RITM0123456."
        -   "What is the status of my VPN ticket?"
        -   "Show me all my open requests."
    -   **2. request.modify: Add a customer-visible comment to your requested item.**

        Example prompts: "Add a comment to RITM0123456: The issue persists after the fix."

        **Important:**

        -   Incident numbers are rejected. To add a comment to an incident, use incident.modify instead -- see [Manage incidents using the ITSM MCP Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/manage-incidents-itsm-mcp-server.md).
        -   Comments are customer-visible only. Work notes aren't accessible to requesters. You can't add comments to closed or canceled tickets.
3.  Review the MCP client application response.

    The MCP client application retrieves data from your ServiceNow instance and presents it in the chat. The response includes only data from tickets you own.


## What to do next

After using the ITSM MCP Server to create or manage a ticket, you can confirm the changes in the Employee Center.

