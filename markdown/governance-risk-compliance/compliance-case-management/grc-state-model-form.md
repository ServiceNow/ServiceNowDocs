---
title: GRC State Model form
description: Use the GRC State Model form to define the workflow states and transition conditions for compliance cases and compliance requests in the Compliance Case Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/grc-state-model-form.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create compliance state model, Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# GRC State Model form

Use the GRC State Model form to define the workflow states and transition conditions for compliance cases and compliance requests in the Compliance Case Management application.

See the following table for a description of the field values.

<table id="table_lrv_yw4_brb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the state model. For example, Compliance case lifecycle or Compliance request flow.

</td></tr><tr><td>

Application

</td><td>

Name of the application that this state model applies to. This field is automatically set to **GRC: Compliance Case Management**.

</td></tr><tr><td>

Active

</td><td>

Option to select the state model as active or inactive. After you activate a state model, select it on the record type. For steps, see [Define model state transitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-a-model-state-transition-for-compliance-case.md).

</td></tr><tr><td>

Table name

</td><td>

Table that the state model applies to. To configure state models for compliance cases, select `sn_comp_case_compliance_case`.

To configure state models for compliance requests, select `sn_comp_case_compliance_request`.

This table also determines the states that you can add to the state model. To make a custom state available for either table, see [Add a custom state for compliance cases or requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/add-a-state-for-compliance-cases-choice-list.md).

</td></tr><tr><td>

State model

</td><td>

Field in the selected table that stores the state model of each record. In the tree picker, select State model.

</td></tr><tr><td>

State field

</td><td>

Field in the selected table that stores the state value of each record. The default is **State \[state\]**.

</td></tr></tbody>
</table>**Parent Topic:**[Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md)

