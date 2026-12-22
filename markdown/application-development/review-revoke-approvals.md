---
title: Review and revoke standing approvals
description: Review the actions you have allowed Arc to take without asking, and revoke any you no longer require.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/review-revoke-approvals.html
release: brazil
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 1
keywords: [approvals, standing approvals, Always Allow, revoke approval]
breadcrumb: [Approvals in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Review and revoke standing approvals

Review the actions you have allowed Arc to take without asking, and revoke any you no longer require.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

A standing approval exists only after you select **Always Allow** on an approval card when Arc asks for approval for an action.

## Procedure

1.  Navigate to **Settings** &gt; **Approvals**.

2.  Review the list of standing approvals.

    Each approval's label describes the whole group of actions it covers, such as **Create any ServiceNow incident**, not only the action you approved.

    Approvals for accessing folders outside your workspace appear with a label such as **Allow read access to this path outside workspace**.

3.  To remove an approval, select **Revoke** next to it.

    After you revoke an approval, Arc asks for approval again before it runs the action.


**Parent Topic:**[Approvals in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/approvals-arc.md)

