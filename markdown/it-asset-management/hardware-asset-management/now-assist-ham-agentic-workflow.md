---
title: Using agentic workflows in ServiceNow Otto for HAM
description: Use the ServiceNow Otto for HAM AI agent collection to complete hardware asset sourcing tasks autonomously and optimize the asset repair workflow. These AI agents help resolve hardware requests quickly, improve the productivity of asset managers, and speed up repairs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/now-assist-ham-agentic-workflow.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [AI Agents, agentic AI]
breadcrumb: [AI in Hardware Asset Management, Explore, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Using agentic workflows in ServiceNow Otto for HAM

Use the ServiceNow Otto for HAM AI agent collection to complete hardware asset sourcing tasks autonomously and optimize the asset repair workflow. These AI agents help resolve hardware requests quickly, improve the productivity of asset managers, and speed up repairs.

**Important:** Starting with the December 2026 release \(ServiceNow Otto for HAM version 5.3.0, Brazil Patch 4\), these agentic workflows are inactive by default. Administrators with the system administrator or sn\_aia.admin role must activate them, along with their triggers, AI agents, and any dependencies, before use. Activate all related components together. To activate AI agents or agentic workflows, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

<table id="table_gfn_c1l_w2c"><thead><tr><th>

Agentic workflow name

</th><th>

Description

</th><th>

Available AI agents

</th><th>

Introduced inServiceNow Otto for HAM version

</th></tr></thead><tbody><tr><td>

[Help manage hardware asset requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/now-assist-ham-fulfill-req-agent-workflow.md)

</td><td>

Automatically fulfills hardware asset requests by either using the available local stock, or by generating transfer orders to move assets from other stockrooms, or purchase orders to acquire assets from vendors.

</td><td>

-   Hardware asset management sourcing AI agent
-   Transfer order creation AI agent
-   Purchase order creation AI agent

</td><td>

ServiceNow Otto for Hardware Asset Management \(HAM\) v1.0

</td></tr><tr><td>

[Help repair hardware assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/now-assist-ham-repair-agent-workflow.md)

</td><td>

Automates and optimizes the repair workflow for hardware assets by validating repair tasks, guiding inventory users and technicians through troubleshooting steps, suggesting suitable repair actions, and closing relevant tasks with details.

</td><td>

-   Asset next best action AI agent
-   Evaluate asset AI agent
-   Repair asset AI agent

</td><td>

ServiceNow Otto for Hardware Asset Management \(HAM\) v2.0

</td></tr></tbody>
</table>**Important:**

By default, all agentic workflows and AI agent records are read-only. To customize them, you must first [duplicate the agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-aia-usecase.md), and then activate the duplicated workflow.

After you duplicate the agentic workflow, you can test it in the AI Agent Studio to analyze its performance as it executes the instructions that you have defined. For details on testing your agentic workflow, see [Manually test the execution of an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-aia-use-case.md).

You can implement security in AI agents and the agentic workflow using Access Control Lists \(ACLs\) that specify which users can discover and invoke an agentic workflow or an AI agent. For more details on configuring ACLs, see [Implement access control in AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aia-security-implementation.md).

There might be AI agents installed on your instance that are not used in agentic workflows. To learn how to see all agents that are available to you, see [Find AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/find-ai-agents.md).

**Parent Topic:**[AI in Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/ai-in-ham.md)

