---
title: Catalog request states
description: States and resolution codes for incidents and catalog requests that the L1 IT Service Desk AI Specialist drafts or submits.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/catalog-request-states-l1-sd-ai-spec.html
release: brazil
topic_type: reference
last_updated: "2026-09-25"
reading_time_minutes: 1
keywords: [state, resolution code, catalog request, incident]
breadcrumb: [Reference, L1 IT Service Desk AI Specialist, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Catalog request states

States and resolution codes for incidents and catalog requests that the L1 IT Service Desk AI Specialist drafts or submits.

|Scenario|Incident state|Request state|Resolution code|
|--------|--------------|-------------|---------------|
|Auto-submit disabled; request drafted and awaiting review.|On Hold \(Awaiting Caller\)|Open \(draft\)|Not yet set.|
|Requester completes and submits the drafted request.|Resolved|Submitted|Resolved by request. The close notes display the request number. This is applicable only when the incident is still assigned to the AI specialist.|
|Auto-submit enabled; all mandatory variables filled.|On Hold \(Awaiting Caller\)|Open \(submitted automatically\)|Not yet set.|
|Auto-submit enabled, but a mandatory variable could not be filled.|On Hold \(Awaiting Caller\)|Open \(draft\)|No draft is created. The AI specialist asks the requester on the incident. A draft is created only if the questions are abandoned \(for example, the reply limit is reached\).|
|Requester replies negatively and the incident is reassigned.|In Progress|Closed Incomplete \(requested item; the parent request stays open\)|Not yet set.|

**Note:** Incident states shown are for the default state mapping.

