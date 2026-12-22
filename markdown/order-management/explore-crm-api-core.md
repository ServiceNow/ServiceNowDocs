---
title: Exploring CRM API Core
description: CRM API Core is the integration foundation for Sales CRM and service applications. Explore how it stages, tracks, and processes requests so that users can keep working while long-running actions finish in the background.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/explore-crm-api-core.html
release: brazil
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 4
keywords: [explore]
breadcrumb: [Lead-to-cash foundation, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring CRM API Core

CRM API Core is the integration foundation for Sales CRM and service applications. Explore how it stages, tracks, and processes requests so that users can keep working while long-running actions finish in the background.

## CRM API Core overview

CRM API Core stages, tracks, and processes inbound requests, such as creating an order from a quote, and tracks outbound requests to external systems. Complex actions on product offers can take several seconds, which blocks the user interface and leaves agents without a way to see the status of their work. With CRM API Core, requests run in the background, agents get an immediate acknowledgment, and the status and response of every request stay on a record that they can review. Requests that depend on one another run in order, so your data stays consistent.

## CRM API Core users

<table id="table_apicore_users"><thead><tr><th>

User

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Administrator

 Role: sn\_tmt\_core.admin

</td><td>

Configures how requests run by managing the Inbound Request Configuration \[sn\_tmt\_core\_inbound\_queue\_config\] table. Sets the run mode and notification type for each flow, and has full access to all CRM API Core tables.

</td></tr><tr><td>

Developer

 For example, integration developers

</td><td>

Plugs new flows into the Request Tracker by extending the IBQConfigBase script include and calling processFlow in InboundQueueUtil. The existing flow and business rules stay unchanged.

</td></tr><tr><td>

Sales and service agents

 Role: sn\_tmt\_core.inbound\_queue\_read

</td><td>

Track the status of their requests in the Request Tracker, filter requests by flow, and receive notifications when asynchronous requests complete.

</td></tr><tr><td>

Viewer

 Role: sn\_tmt\_core.viewer

</td><td>

Reviews requests and request configurations for reporting purposes, with read-only access to all CRM API Core tables.

</td></tr></tbody>
</table>## CRM API Core workflow

1.  As an administrator, create an Inbound Request Configuration \[sn\_tmt\_core\_inbound\_queue\_config\] record for each flow. Set the handler script include, the run mode \(synchronous, asynchronous, or advanced\), and the notification type \(default, custom, or none\).
2.  As a sales or service agent, start an action, such as creating an order from a quote. CRM API Core creates a record in the Inbound Request \[sn\_tmt\_core\_inbound\_queue\] table, which you view as the Request Tracker.
3.  If the request is synchronous, it finishes immediately and you see a confirmation message, for example, "ORD0001239 created successfully". If the request is asynchronous, you see a message that it is in progress, and you can continue working while a Workflow Studio flow runs the request in the background.
4.  If the request depends on another request, it waits in the Pending state and runs after the earlier request completes. Requests with a dependency run asynchronously.
5.  Track the request in the Request Tracker as its state changes from New to In Progress to Completed or Error. When the request completes, the status is Success, Partial success, or Failure, and any error details stay on the record.
6.  When an asynchronous request completes with Success or Partial success and the notification type is default, you receive a notification in CSM Agent Workspace.

## CRM API Core benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Keep working while long-running actions finish in the background, instead of waiting for the user interface to respond.|[Inbound Request Configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/inbound-request-configuration-table.md)|Sales and service agents, administrator|
|See the status of every request in one place, and review error details without redoing the configuration.|[Inbound Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som_request_tracker.md)|Sales and service agents|
|Choose how each flow runs and how users are notified, so that quick actions finish immediately and slower ones run in the background.|[Inbound Request Configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/inbound-request-configuration-table.md)|Administrator|
|Track requests sent to external systems, such as an external service order management system, to support bi-directional REST integration.|[Outbound Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/outbound-request-configuration-table.md)|Administrator, developer|
|Keep data consistent by running dependent requests in order after the earlier request completes.|[Inbound Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som_request_tracker.md)|Sales and service agents, administrator|

## What to explore next

To learn more about configuring and using CRM API Core, see [CRM API Core](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sales-and-services-api-core.md).

