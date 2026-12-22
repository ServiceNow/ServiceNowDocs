---
title: ITSM MCP Server
description: Resolve incidents and manage change requests faster by asking questions in plain language through an AI client such as Claude, OpenAI, Gemini, and Moveworks without switching windows or opening forms.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-overview.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [ITSM MCP Server, Model Context Protocol, AI integration, incident management, change management, change requests, knowledge graph, Now Assist, service desk agents, IT managers, natural language, AI clients, Claude, Microsoft Copilot, role-based access control]
audience: [administrator, user]
breadcrumb: [IT Service Management]
solution_area: IT
solution_area_id: SOLU055
category: AI integration
---

# ITSM MCP Server

Resolve incidents and manage change requests faster by asking questions in plain language through an AI client such as Claude, OpenAI, Gemini, and Moveworks without switching windows or opening forms.

## What the ITSM MCP Server does

The ITSM MCP Server connects your ServiceNow ITSM environment to AI-enabled client applications. It uses the Model Context Protocol \(MCP\), an open standard that lets AI client applications securely retrieve data from, and perform actions in, other systems.

You interact with it in natural language, which means you type or say what you need the same way you would ask a colleague. You do not need to know menu paths, filters, or query syntax. For example:

-   “Show me all high-priority incidents assigned to my team.”
-   “Are there any similar incidents to INC0010045?”
-   “Which changes scheduled for this week are high risk?”
-   “What is the status of my laptop request?”

The ITSM MCP Server retrieves the data from your ServiceNow instance, performs any action you request, and returns the result in the same conversation.

## Who uses the ITSM MCP Server

|Users|Challenge|How the ITSM MCP Server helps|
|-----|---------|-----------------------------|
|IT administrators|Need to give teams AI-assisted access to ITSM data without weakening security.|Activate the ITSM MCP Server. Existing user roles continue to control what each person can see and do.|
|Service desk agents, change managers, and fulfillers|Switching between windows, forms, and lists slows down incident investigation and change management.|Investigate and triage incidents, manage change requests, and perform updates in a single chat conversation in the MCP client application.|
|Employees and requesters|Need to log in to the instance just to report a problem or check a ticket.|Create incidents, check status, escalate, add comments, request catalog items, or raise a change request through chat without opening the ServiceNow instance.|

## Incident management capabilities

Service desk agents and fulfillers can use the ITSM MCP Server to work with incidents.

**Retrieve and update incidents**

-   Retrieve incident details based on the incident number.
-   Modify incident details based on the incident number.
-   Retrieve incident assignees and assignment groups.

**Search and analyze**

-   Search and retrieve similar records.
-   Query the ServiceNow Knowledge Graph to answer natural language questions about incident or change-related data.

**Use knowledge base articles**

-   Search similar Knowledge Base \(KB\) articles based on the input query or incident details.
-   Retrieve details for a single published KB article.
-   Link a KB article to an incident as a related reference.

## Change management capabilities

Change managers and fulfillers can use the ITSM MCP Server to work with change requests.

**Search and analyze**

-   Answer natural-language questions about changes and related data across multiple tables.
-   Search and retrieve change request data and similar changes.
-   Aggregate changes by criteria such as state, risk, or assignment group.
-   Evaluate change data quality based on defined policies or similar changes to maintain quality standards across change operations.

**Manage the end-to-end change lifecycle**

-   Create, update, and close change requests.
-   Suggest the appropriate change model or template.
-   Fill out change details such as assignment group, CIs, and planning fields.
-   Step through state transitions and evaluate risk.
-   Manage approvals and create or update change tasks.
-   Document closure code and notes.

## Employee experience capabilities

Employees and requesters can use the ITSM MCP Server to manage their own tickets.

-   Create an incident. Before creating the ticket, the server searches the knowledge base for self-service solutions \(knowledge base deflection\).
-   Check the status and details of their own incidents and requested items.
-   Escalate an incident to raise its urgency.
-   Add customer-visible comments on an incident or requested item.

## On-call scheduling capabilities

**Important:** On-call scheduling capabilities are inactive by default. An administrator must activate them before anyone can use them.

After activation, users can use the ITSM MCP Server to:

-   Retrieve the current on-call roster and identify who is on call during a specified time period.
-   Check personal on-call schedules and view upcoming shifts across rotation cycles.
-   Request time off or shift coverage through the MCP client application.
-   Search and retrieve on-call rotation details by team, location, or escalation group.
-   Manage on-call handoff and override requests with approval workflows.
-   Query the ServiceNow Knowledge Graph to answer natural language questions about on-call schedules, coverage, and availability.

## Security and access control

The ITSM MCP Server uses the same role-based access control \(RBAC\) as the rest of your ServiceNow instance. In RBAC, the roles assigned to a user determine which records the user can see and which actions the user can perform.

This means the MCP client application can only show or change what you are already allowed to see or change in the instance. For example, a requester can only view their own tickets, and only users with the required role can update an incident.

## How the ITSM MCP Server works

The ITSM MCP Server operates as a secure intermediary between any MCP client application and the ServiceNow instance.

\[Omitted image "itsm-mcp-server-flow.svg"\] Alt text: ITSM MCP Server

The following steps describe the same flow:

1.  A user asks a question in plain language in an MCP client application such as Moveworks or Claude. For example, an agent asks about an incident or a change request, or a requester asks about their own ticket.
2.  The MCP client application interprets the question and identifies the right MCP tool.
3.  The MCP client application calls one or more tools on the ITSM MCP Server using the Model Context Protocol.
4.  The ITSM MCP Server checks the user's roles using the ServiceNow role-based access control \(RBAC\).
5.  The ITSM MCP Server retrieves the requested data or performs the requested action in the ServiceNow instance.
6.  The ServiceNow instance returns the result to the ITSM MCP Server.
7.  The ITSM MCP Server passes the result back to the MCP client application.
8.  The MCP client application interprets the response.
9.  The user sees the answer in the MCP client application.

## Next steps

To make the ITSM MCP Server available to your users, an administrator must activate it.

