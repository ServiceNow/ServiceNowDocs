---
title: Target Source form
description: Use the Target Source form to create and configure a source for your targets so that the actual value of the target is auto-updated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/scenario-planning-in-spw/target-source-form-apw.html
release: brazil
product: Scenario Planning in SPW
classification: scenario-planning-in-spw
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Form field information for Strategic Planning, Reference, Portfolio Planning in Strategic Planning Workspace, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Target Source form

Use the Target Source form to create and configure a source for your targets so that the actual value of the target is auto-updated.

<table id="table_demand_benefit_plan_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the target source.

</td></tr><tr><td>

Active

</td><td>

Option to activate this target source for use.

</td></tr><tr><td>

Type

</td><td>

Type of target source. Available options:-   **Assessment/Survey**
-   **PA Indicator**
-   **Custom script**

</td></tr><tr><td>

Advanced

</td><td>

Enables the **Custom script** option for the target source type **Assessment/Survey** with the pre-defined script.This field is available when the **Type** field is set to **Assessment/Survey**.

</td></tr><tr><td>

Assessment metric type

</td><td>

Assessment metric type for the target source.**Tip:** A context variable is automatically created for the target source if the field is populated with a metric type of Evaluation method = Assessment.

 This field is available when the **Type** field is set to **Assessment/Survey**.

</td></tr><tr><td>

Assessment metric category

</td><td>

Assessment metric category for the assessment metric type.This field is available when the **Type** field is set to **Assessment/Survey**.

</td></tr><tr><td>

Description

</td><td>

Brief description of the target source.

</td></tr><tr><td>

PA Indicator

</td><td>

PA Indicator for the target source.This field is available when the **Type** field is set to **PA Indicator**.

</td></tr><tr><td>

Breakdown

</td><td>

Breakdown for the PA Indicator.This field is available when the **Type** field is set to **PA Indicator**.

</td></tr><tr><td>

Custom script

</td><td>

Custom script to fetch the required data from any ServiceNow AI Platform table for the target source.This field is available when the **Type** field is set to **Custom**. Or, when the **Type** field is set to **Assessment/Survey** and the **Advanced** field is set to **true**.

</td></tr></tbody>
</table>**Parent Topic:**[Form field information for Strategic Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/form-field-information-for-strategic-planning.md)

