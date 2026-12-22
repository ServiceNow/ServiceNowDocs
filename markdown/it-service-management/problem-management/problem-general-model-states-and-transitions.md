---
title: General problem model states and transitions
description: States, transitions, and transition conditions of the default General problem model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/problem-general-model-states-and-transitions.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Reference section for Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# General problem model states and transitions

States, transitions, and transition conditions of the default General problem model.

## States

The General model \(table `problem`\) is the default model. Value `105` and sequence `5` are unused by default.

|Label|Value|Sequence|Initial|
|-----|-----|--------|-------|
|New|101|1|Yes|
|Assess|102|2| |
|Root Cause Analysis|103|3| |
|Fix in Progress|104|4| |
|Resolved|106|6| |
|Closed|107|7| |

## Transitions

All 12 transitions are manual. The `sttrm_state_transition` table has no model field, so find a model's transitions through `from_state.sttrm_model`.

|From|To|Condition|
|----|---|---------|
|New|Assess|Assigned to is not empty|
|Assess|Root Cause Analysis|None|
|Assess|Closed|Mark Duplicate or Cancel from Assess|
|Root Cause Analysis|Fix in Progress|Cause and Fix notes are not empty|
|Root Cause Analysis|Resolved|Cause and Close notes are not empty|
|Root Cause Analysis|Closed|Cancel/Accept Risk/Mark Duplicate from Root Cause Analysis|
|Fix in Progress|Resolved|None|
|Fix in Progress|Closed|Accept Risk from Fix in Progress|
|Fix in Progress|Root Cause Analysis|None|
|Resolved|Closed|None|
|Resolved|Root Cause Analysis|None|
|Closed|Root Cause Analysis|None|

\[Omitted image "prb-state-03\_transitions\_before.png"\] Alt text: List of the 12 out-of-the-box General model transitions.

**Parent Topic:**[Reference section for Problem Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/reference-section-for-problem-management.md)

