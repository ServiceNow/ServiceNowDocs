---
title: Change Management Workflow Studio actions
description: Use Workflow Studio actions as building blocks to handle the change models and types. The flow actions are available under the ITSM spoke in Workflow Studio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/change-flow-actions.html
release: brazil
product: Change Management
classification: change-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Workflow Editor, Workflow, Flow]
breadcrumb: [Change flows, Reference, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Change Management Workflow Studio actions

Use Workflow Studio actions as building blocks to handle the change models and types. The flow actions are available under the ITSM spoke in Workflow Studio.

<table id="table_wtp_v3v_bnb"><thead><tr><th>

Action

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Apply Change Approval Policy

</td><td>

Controls the approval process for a change request by creating user and group approvals according to a change approval policy record. Multiple actions can be used in a flow, where each action references the same or different change approval policies.

</td></tr><tr><td>

Cancel Change Tasks from Flow

</td><td>

Cancels all related pending and open change tasks that are created from a flow.

</td></tr><tr><td>

Check Change for User Approval

</td><td>

Checks if the specified user has already approved the change request.

</td></tr><tr><td>

Disregard change approvals

</td><td>

Sets all related pending approvals to no longer required.

</td></tr><tr><td>

Evaluate Change Model

</td><td>

Evaluates the change model associated with the change request against the current state of the change request.

 The action evaluates all applicable conditions, determines whether the state should change, and changes the state if a condition matches.

</td></tr></tbody>
</table>**Parent Topic:**[Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-flows.md)

