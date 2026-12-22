---
title: Disable the product offering AI agent
description: Disable the product offering AI agent to prevent unintended executions. The agent is enabled by default. Set the sn\_prd\_pm\_ai.agent\_enabled system property to false to stop all agent tools from running. The updated setting takes effect on the next request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/disable-product-offering-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [ServiceNow Otto for Product Catalog Management, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Disable the product offering AI agent

Disable the product offering AI agent to prevent unintended executions. The agent is enabled by default. Set the sn\_prd\_pm\_ai.agent\_enabled system property to false to stop all agent tools from running. The updated setting takes effect on the next request.

## Before you begin

The application scope must be set to Product Catalog Management AI. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

Every product offering agent tool checks the sn\_prd\_pm\_ai.agent\_enabled property before executing a task.

The sn\_prd\_pm\_ai.agent\_enabled property doesn't control the CPQ advanced field configurator or the CPQ advanced rules configurator AI agents. To stop them, deactivate them in AI Agent Studio.

## Procedure

1.  Navigate to **All**, and in the navigation filter, enter `sys_properties.list`.

2.  Search for `sn_prd_pm_ai.agent_enabled` in the **Name** field.

3.  Disable the agent by setting its **Value** to `false`.

4.  Select **Update**.


## Result

The product offering AI agent is turned off. The updated setting takes effect on the next agent request. When a catalog manager or catalog admin attempts to manage product offerings via ServiceNow Otto, the following message is displayed: "The product offering agent is turned off. Contact your administrator."

