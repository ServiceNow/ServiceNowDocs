---
title: Field descriptions for an assessment template mapping
description: An assessment template mapping determines which Smart Assessment template applies to a demand, based on conditions evaluated against the Demand table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/assessment-template-mapping-form.html
release: brazil
topic_type: reference
last_updated: "2026-12-12"
reading_time_minutes: 1
keywords: [assessment template mapping, Smart Assessment template]
breadcrumb: [Reference, Enterprise Change Governance, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Field descriptions for an assessment template mapping

An assessment template mapping determines which Smart Assessment template applies to a demand, based on conditions evaluated against the Demand table.

## How mappings are evaluated

A demand is evaluated against the active mappings in **Order**. The mapping that matches the demand determines which Smart Assessment template is used.

A mapping with an empty condition is used only when no conditional mapping matches the demand.

If an assessment is required but no active mapping matches the demand, no Smart Assessment and no legacy assessment is created.

**Note:** You cannot save two active mappings that have the same **Order** value.

## Assessment template mapping fields

<table id="table-assessment-template-mapping-fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name that identifies the mapping.Enter a custom recognizable name.

</td></tr><tr><td>

Demand Condition

</td><td>

Conditions that a demand must meet for the mapping to apply. Select **Set conditions** to build the condition.Leave this field empty to create a mapping that is used when no conditional mapping matches.

</td></tr><tr><td>

Smart Assessment Template

</td><td>

Smart Assessment template that is used when the mapping applies.Select the required assessment template from the list.

</td></tr><tr><td>

Active

</td><td>

Check box that keeps the template mapping active.The check box is selected by default.

</td></tr><tr><td>

Order

</td><td>

Sequence in which the mapping is evaluated. The default value is 100.

</td></tr></tbody>
</table>