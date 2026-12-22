---
title: Impact Rating record form
description: Use the Impact Rating record form to assess an impact category such as low, moderate, high, or critical by using BCM UIB Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/impact-rating-new-record-form.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure impact ratings, General administration setup for BCM, Configure, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Impact Rating record form

Use the Impact Rating record form to assess an impact category such as low, moderate, high, or critical by using BCM UIB Workspace.

## Impact Rating record form

For description of the field values, see the table.

<table id="table_tnn_1b4_nnb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the impact rating.

</td></tr><tr><td>

Value

</td><td>

Numerical value for the impact rating. You can associate a unique numerical value to each impact rating. You cannot use the same value for any other impact rating in the BCM application.

 For example, you can assign value **1** to the **01-Low** impact category as shown below. After you do so, you cannot assign value **1** to any other impact rating in your BCM application instance.

 \[Omitted image "question-text.png"\] Alt text: Impact Rating form showing the name, value description, and question text

</td></tr><tr><td>

Impact Category

</td><td>

Category of the impact. For example, Workforce impact, Regulatory impact, Revenue impact, and so on.

</td></tr><tr><td>

Impact analysis question

</td><td>

List of available impact analysis questions. This field is displayed if the impact category of the business disruption contributes to RPO.

</td></tr><tr><td>

Tolerable

</td><td>

Option for enabling the RTO impact as tolerable. This check box is displayed only if the impact category contributes to RTO.

</td></tr><tr><td>

Description

</td><td>

Short description about the impact rating.

</td></tr><tr><td>

Question text

</td><td>

Field to revise the question text. For the recovery time objective of an impact category, you can revise the question that is displayed in the RTO assessment questionnaire. You can navigate to the Impact Rating record as shown in the example:\[Omitted image "updating-question-text-field.png"\] Alt text: Navigating to the Impact Rating record for an impact category.Update the question text for the RTO assessment as shown in the example:

\[Omitted image "question-text.png"\] Alt text: Revising the question text.The revised question is then displayed in the RTO assessment of the business impact analysis record.

</td></tr></tbody>
</table>**Parent Topic:**[Configure impact ratings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configure-impact-rating-uib-ws.md)

