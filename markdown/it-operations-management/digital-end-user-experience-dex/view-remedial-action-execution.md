---
title: View remedial action execution
description: Monitor in-progress and completed remedial actions across all devices from the Remedial action executions page in DEX Administration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/view-remedial-action-execution.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Incident diagnostics, suggested resolutions, and remedial actions, Manage employee experience, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# View remedial action execution

Monitor in-progress and completed remedial actions across all devices from the **Remedial action executions** page in DEX Administration.

## About this task

The **Remedial action executions** page provides a consolidated view of all remedial actions triggered across all devices. You can initiate these actions from an individual device page, alert page, incidents page, insights page, Proactive Engagement, or DEX Self-service. Use this page to track execution status and identify actions that require attention.

## Before you begin

Role required: sn\_dex.admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Operations Workspace**.

2.  In the primary navigation pane, select **DEX Administration**.

3.  Select **Remedial action executions** &gt; **View Remedial action executions**.

    The **Remedial action executions** page displays a list of all remedial action executions, including their status and the associated device details.

    **Note:**

    To view details about failed remedial action executions, check the `sys_error`or `sn_agent_acc_error_msg` table.


