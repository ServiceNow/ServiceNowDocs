---
title: Settings in the Test action pop-up window
description: You can select Test on the Trigger Smart Assessment action form to test the design of an Smart Assessment Engine assessment. You then specify the settings for the test in the Test action pop-up window.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/smart-assessment-engine/sae-test-action-popup.html
release: brazil
product: Smart Assessment Engine
classification: smart-assessment-engine
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Smart Assessment Engine, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Settings in the Test action pop-up window

You can select **Test** on the Trigger Smart Assessment action form to test the design of an Smart Assessment Engine assessment. You then specify the settings for the test in the Test action pop-up window.

## Test action pop-up window

<table id="table_krg_p53_2yb"><thead><tr><th>

Setting

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Assessment template

</td><td>

Assessment template that is the basis for the generated assessments.

</td></tr><tr><td>

Assessors

</td><td>

Persons who are notified of the assessment and typically respond to the assessment or assign it to another user. One assessment instance is assigned to each assessor.

 Assessors have the Assessment actor \[sn\_smart\_asmt.actor\] role. See [Roles installed in Smart Assessment Engine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-roles-defined.md).

</td></tr><tr><td>

Requester

</td><td>

Contact for questions from the assessor. Each generated assessment includes the contact information.

</td></tr><tr><td>

Description

</td><td>

Text that helps others to understand the intent of the generated assessments.

</td></tr><tr><td>

Template category

</td><td>

Category that the assessment template should be a member of. For example, Risk, Performance, Security, Personal data, and so on.

Template purposes enforce data segregation for templates. A purpose controls which users can view a template. Each assessment template is associated with a purpose. To view a template within a specific purpose, you must have a category role associated with that purpose.

For more information, see [Create an assessment template category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-asmnt-template-category-create.md).**Note:** You can create an assessment only from a published assessment template.

</td></tr><tr><td>

Assessment target

</td><td>

Table records that are selected to be assessed — the assessment's scope items. For an explanation of scope items, including how they are set and where responders see them, see [Scope items in an assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-scope-items.md).

</td></tr></tbody>
</table>