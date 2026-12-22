---
title: Validate parts using the Parts Manager AI agent
description: Use the Parts Manager AI agent to validate parts usage when closing work order tasks in ServiceNow Otto for Field Service Management \(FSM\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/validate-parts-now-assist-fsm.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
keywords: [Parts Manager, AI agent, validate parts]
breadcrumb: [View asset usage, Execute work order tasks, Updating task status, Completing work orders on the web interface, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Validate parts using the Parts Manager AI agent

Use the Parts Manager AI agent to validate parts usage when closing work order tasks in ServiceNow Otto for Field Service Management \(FSM\).

## Before you begin

Make sure that an admin has turned on the following:

-   Usable asset matching and Removable asset matching skills in AI Admin Hub
-   Parts Audit AI agent and the Validate parts agentic workflow in AI Agent Studio
-   Otto panel channel for the workflow

For more information, see [Configure ServiceNow Otto for Field Service Management \(FSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/configure-now-assist-fsm.md).

Add comments or work notes describing the parts used during the task to the work order task activity stream before validating parts. The Parts Manager AI agent references these notes to identify and validate parts.

Role required: wm\_agent

## About this task

The Parts Manager AI agent analyzes your work notes to identify which parts were used during a service task. After validation, the agent automatically updates inventory and parts statuses.

**Note:** This feature uses AI to generate results. AI-generated content may not be accurate or complete. Review the validated parts summary before confirming the results.

## Procedure

1.  Open a work order task and select the ServiceNow Otto® panel icon \[Omitted image "now-assist-panel-icon.png"\] Alt text:.

2.  Ask ServiceNow Otto® to validate parts for the work order task.

    If the Parts Manager AI agent can't determine the work order task, provide the work order task number when prompted.

    The Parts Manager AI agent analyzes the work notes and work order task details, then presents a summary of parts used, parts removed, and parts not used.

3.  Review the validated parts summary and confirm the results.

    The parts statuses and inventory are updated based on the validated results.


