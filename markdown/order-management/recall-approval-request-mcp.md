---
title: Recall an approval request in an MCP client
description: Recall an approval request that you submitted by using natural language in an MCP client, so you can edit the quote and resubmit it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/recall-approval-request-mcp.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 1
keywords: [MCP tools, recall approval, Requestor Actions, quote approval]
breadcrumb: [ServiceNow Otto for Advanced Approval Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Recall an approval request in an MCP client

Recall an approval request that you submitted by using natural language in an MCP client, so you can edit the quote and resubmit it.

## Before you begin

The following applications must be installed and configured on your ServiceNow instance:

-   ServiceNow Otto for Advanced Approval Management
-   Quote Management

Your MCP client must be connected to your instance. For details, see [Connect Sales CRM server to an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/connect-CRM-server-to-AI-assistant.md).

Input required: Quote number or approval request number.

To read the quote, you also need the sn\_quote\_mgmt\_core.quote\_viewer role.

Role required: sn\_adv\_appr\_mgmt.approval\_request\_writer

## About this task

Use the Requestor Actions tool in ServiceNow Otto for Advanced Approval Management to recall an approval request. You can recall only an approval request that you submitted and that's in the Requested state.

Enter a natural language request in your MCP client to run the tool.

**Note:** In the quote record, any user with the sn\_adv\_appr\_mgmt.approval\_request\_writer role can recall the request. In an MCP client, only the user who submitted it can.

## Procedure

1.  Open your MCP client application, which is connected to your ServiceNow instance using the Sales CRM MCP server.

2.  In your MCP client, enter a natural language request to recall the approval request.

    The following examples show typical requests for recalling an approval request:

    -   `Recall the approval request for QT0001076.`
    -   `Cancel approval for ARQ0001023.`
    The approval request is recalled. Pending approvals are canceled, and the quote returns to the Draft state so that you can edit and resubmit it.


**Parent Topic:**[Using ServiceNow Otto for Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-advanced-approval-mgmt-ai.md)

