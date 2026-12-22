---
title: Approve or reject an approval request in an MCP client
description: Approve or reject a quote approval that's assigned to you by using natural language in an MCP client, without opening the quote.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/approve-reject-approval-mcp.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 1
keywords: [MCP tools, approve quote, reject quote, Approver Actions, quote approval]
breadcrumb: [ServiceNow Otto for Advanced Approval Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approve or reject an approval request in an MCP client

Approve or reject a quote approval that's assigned to you by using natural language in an MCP client, without opening the quote.

## Before you begin

The following applications must be installed and configured on your ServiceNow instance:

-   ServiceNow Otto for Advanced Approval Management
-   Quote Management

Your MCP client must be connected to your instance. For details, see [Connect Sales CRM server to an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/connect-CRM-server-to-AI-assistant.md).

Input required: Quote number, approval request number, or approval step number.

To read the quote, you also need the sn\_quote\_mgmt\_core.quote\_viewer role.

Role required: sn\_adv\_appr\_mgmt.approval\_request\_approver

## About this task

Use the Approver Actions tool in ServiceNow Otto for Advanced Approval Management to approve or reject a quote approval. You must be an assigned approver, and your approval must be in the Requested state.

Enter a natural language request in your MCP client to run the tool.

## Procedure

1.  Open your MCP client application, which is connected to your ServiceNow instance using the Sales CRM MCP server.

2.  In your MCP client, enter a natural language request to approve or reject the approval.

    The following examples show typical requests for approving or rejecting a quote approval:

    -   `Approve QT0001076 with the comment Pricing checked.`
    -   `Reject the approval for QT0001076 because the discount is too high.`
    **Note:** A comment is required when you reject an approval request. If you don't enter one, the client returns the message `Comment is required when rejecting an approval request.`

    When you approve, your approval is recorded. If more approval steps remain, the approvers for the next step receive the approval request. If no steps remain, the quote state changes to Approved.

    When you reject, the approval request and the quote change to the Rejected state. The rejection reason appears on the Approvals tab of the quote in CRM Workspace.


**Parent Topic:**[Using ServiceNow Otto for Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-advanced-approval-mgmt-ai.md)

