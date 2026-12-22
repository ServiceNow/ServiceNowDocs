---
title: Approve a risk event
description: A user with the sn\_risk.manager role must approve a valid risk event. If any risk approver rejects the event, the state of the risk event changes to rejected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/approve-a-risk-event.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use Risk Events, Use, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Approve a risk event

A user with the sn\_risk.manager role must approve a valid risk event. If any risk approver rejects the event, the state of the risk event changes to rejected.

## Before you begin

Role required: sn\_risk.manager

## About this task

Whether a risk event needs approval depends on the approval thresholds on its applicable risk event response template. If a threshold requires approval and names an approval group, the request goes to the members of that group. If a threshold requires approval but names no approver, approval type, or approval group, the event is approved automatically without an approval request. For more information, see [Create a risk event response template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/create-risk-event-response-template.md).

## Procedure

1.  Navigate to **All** &gt; **My Approvals**.

2.  Click the record in the list with your name as the approver.

3.  Click **Approve**.


**Parent Topic:**[Use Risk Events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/use-risk-events.md)

