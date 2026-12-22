---
title: State model attributes for the Issue table
description: Each state in a GRC state model applied to the Issue table can carry attributes that determine how an issue behaves when it reaches that state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/state-model-attributes-for-the-issue-table.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: reference
last_updated: "2026-09-16"
reading_time_minutes: 1
breadcrumb: [Add a state to a GRC state model, Issue workflows, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# State model attributes for the Issue table

Each state in a GRC state model applied to the Issue table can carry attributes that determine how an issue behaves when it reaches that state.

## Available attributes

|Attribute|Description|
|---------|-----------|
|**Initial state**|The state assigned when the issue is created.|
|**Terminal state**|The issue is set to inactive when it reaches this state.|
|**Default closed state**|The default state for a closed issue.|
|**Default cancelled state**|The default state for a cancelled issue.|

**Note:**

Within a state model, the **Default closed state** and **Default cancelled state** attributes can each be applied to only one state.

**Parent Topic:**[Add a state to a GRC state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/add-a-state-to-a-grc-state-model.md)

