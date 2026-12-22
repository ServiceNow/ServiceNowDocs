---
title: Get quote details in an MCP client
description: Retrieve quote header and line-level information using natural language in a Model Context Protocol \(MCP\) client.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/get-quote-details-mcp.html
release: brazil
topic_type: task
last_updated: "2026-11-16"
reading_time_minutes: 2
keywords: [MCP tools, quote details, quote header, quote lines, Advanced Approval Management AI, ServiceNow Otto for Advanced Approval Management]
breadcrumb: [ServiceNow Otto for Advanced Approval Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Get quote details in an MCP client

Retrieve quote header and line-level information using natural language in a Model Context Protocol \(MCP\) client.

## Before you begin

The following applications must be installed and configured on your ServiceNow instance:

-   ServiceNow Otto for Advanced Approval Management
-   Quote Management

Input required: Number of an active quote.

Role required: sn\_quote\_mgmt\_core.quote\_viewer

## About this task

The Get Quote Details tool enables you to retrieve information from a quote header and quote lines in an MCP client. Header-level detail includes the quote state, account, totals, and other key quote attributes. Line-level detail includes the individual products, quantities, and pricing on the quote. You can specify the level of detail in your natural language prompt. Or you can simply enter the quote number to return both header and line details.

## Procedure

1.  Open your MCP client application, which is connected to your ServiceNow instance using the Sales CRM Common Server.

2.  In your MCP client, enter a natural language request to get details for a quote.

    The following examples show typical requests for retrieving quote details and the level of detail:

    -   To request header and line-level details:
        -   `Get the details for quote QT0001006.`
        -   `Show me the header and line details for quote QT0001006.`
    -   For line-level details: `Get the line details for quote QT0001006.`
    -   For other quote details:
        -   `What is the MRR for quote QT0001006?`
        -   `What is the state of quote QT0001006?`
3.  Review the quote details returned.

    For header-level requests, the MCP client returns information such as:

    -   Account and contact.
    -   Quote state, type, channel, and deal type.
    -   Payment terms and term.
    -   Total amount, monthly recurring revenue \(MRR\), annual recurring revenue \(ARR\), discount, and margin.
    -   Quote version.
    For line-level requests, the MCP client returns information such as:

    -   Product offerings, with bundle components nested under the bundle line.
    -   Line type, quantity, and unit of measure.
    -   List price, net price, and adjustment.
    -   Recurring periodicity and contracted monthly and annual prices.

## Get quote details

\[Omitted image "get-quote-details-mcp-chat.png"\] Alt text: Chat that shows the quote header and line details returned and the suggested next action to preview approval routing for the

## What to do next

The MCP client considers the next approval activity in a typical approval workflow that you might want to take, depending on your role and the quote state.

For example:

-   If you're a requester and the quote has not been submitted for approval, the MCP client asks if you want to preview the approval routing for the quote. If the quote is in a rejected state, the MCP client asks if you want to see the approval history. You can see who rejected the quote. The rejection reason appears on the Approvals tab of the quote in CRM Workspace. Update the quote accordingly before you resubmit it for approval.
-   If you're an approver, the MCP client asks if you want to see your pending approvals so that you can take action on your approval requests.

**Parent Topic:**[Using ServiceNow Otto for Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-advanced-approval-mgmt-ai.md)

