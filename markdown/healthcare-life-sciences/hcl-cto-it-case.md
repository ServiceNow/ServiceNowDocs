---
title: Healthcare IT case overview
description: Use the Healthcare IT case to create case types for IT-related healthcare operational requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/hcl-cto-it-case.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Explore, Care Team Operations for Healthcare IT, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Healthcare IT case overview

Use the Healthcare IT case to create case types for IT-related healthcare operational requests.

By associating these cases with specific healthcare organizations, care team members can easily view all cases created for their team, unit, or organization.

Healthcare IT cases automatically generate related incidents for ITIL fulfillers to handle. These incidents are assigned to supporting agents with the fulfiller role.

Any updates, comments, or status changes made to the incident are reflected in the case, and vice versa. When an incident is linked to a case, the fulfiller needs only manage the incident and the case will automatically update to reflect these changes.

## Incident auto-creation

\[Omitted image "cto-it-incident-auto-create.png"\] Alt text: Incident auto creation.

Incidents are created automatically in synchronization with Healthcare IT cases. All information from the Healthcare case is carried over into the incident.

## Comment synchronization

\[Omitted image "cto-it-comment-sync.png"\] Alt text: Comment sync example in Care Team Operations for Healthcare IT.

Comments left on the Healthcare IT case are viewable on the incident, and comments left in the **Compose** panel of the Incident are viewable on the Healthcare IT case.

## State synchronization

\[Omitted image "cto-it-state-sync.png"\] Alt text: State sync for Care Team Operations for Healthcare IT.

The state of both the incident and the healthcare case remains in synchronization throughout the entire fulfillment process. Use the Care Team Portal to track your case state in real time through viewing case details.

## Accepting or rejecting a solution

If a requesting party selects Accept Solution, the case and incident both enter a closed state.

If a requesting party selects Reject Solution, the state returns to Work in progress on both the incident and the case.

## On hold cases

In cases where an incident is set to **On hold** by the support agent with a reason state set to **Awaiting Caller**, additional information is required from the requester for the agent to proceed.

\[Omitted image "cto-it-on-hold.png"\] Alt text: On hold message occurring when a case needs more information in Care Team Operations for Healthcare IT.

This triggers an alert on the case in the Care Team Portal, where the state is changed to **Awaiting info**.

**Note:** Care team members can also create these cases conversationally, by chat in Care Team Portal or Care Team Mobile, or by phone, using ServiceNow Otto. For more information, see [AI in Care Team Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-landing.md).

