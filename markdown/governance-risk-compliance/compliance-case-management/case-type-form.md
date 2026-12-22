---
title: Case type and request type forms
description: Use the Case type or Request type form in the Compliance Case Management application to categorize the compliance cases and requests by their type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/case-type-form.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Create a case type, Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Case type and request type forms

Use the Case type or Request type form in the Compliance Case Management application to categorize the compliance cases and requests by their type.

The following tables describe the tabs on the case and request types forms.

|Field|Description|
|-----|-----------|
|**State Model**|
|State model|Workflow states and their transition conditions for the case or request type. For more information, see [Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md). You can't change the state model while open cases use it.|
|Action task state model|Workflow states for the action tasks of the case or request type. This field is pre-filled with **Action task model**. You can't change the action task state model while active action tasks use it.|
|**Assessment Configuration**|
|Assessment templates|Assessment templates for the case or request type. This field appears only when the sn\_grc\_case\_mgmt.enable\_smart\_assessments system property is set to **false**. For more information, see [Create an assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/ccm-create-assessment-template.md).|
|Smart assessment templates|Smart assessment templates that you want to use for performing smart assessment on action tasks of the case or request type. This field appears only when the sn\_grc\_case\_mgmt.enable\_smart\_assessments system property is set to **true**.|
|**Template Configuration**|
|Document templates|Template to generate Portable Document Format \(PDF\) reports for compliance cases or requests associated with this case or request type.|
|**Inbound Email Configuration**|
|Group email|Group email for the case or request type. Use a group email that no other active case type or request type uses.|

<table id="table_tabs_after_save"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

**Subtypes**

</td></tr><tr><td>

Label

</td><td>

Label to be displayed for the case or request subtype. For example, Conflict of interest.

</td></tr><tr><td>

Name

</td><td>

Name of the case or request subtype. Use only lowercase letters, numbers, and underscores. For example, conflict\_of\_interest.

</td></tr><tr><td>

Parent

</td><td>

Case or request type that the subtype belongs to. This field is pre-filled with the case or request type when you create the subtype from the **Subtypes** related list.

</td></tr><tr><td>

Category

</td><td>

Category of the case or request subtype. This field is automatically set to the category of the parent case or request type.

</td></tr><tr><td>

Active

</td><td>

Option that shows whether the case or request subtype is active. This option is read-only. To activate the subtype, open it and select **Activate**. To deactivate an active case subtype, select **Deactivate**.

</td></tr><tr><td>

Description

</td><td>

Description of the purpose of the case or request subtype.

</td></tr><tr><td class="sub-head" colspan="2">

**View Rules**: [View Rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/view-rule-form.md)

</td></tr><tr><td class="sub-head" colspan="2">

**Assignment Rules**: [Assignment Rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/assignment-rule-form.md)

</td></tr><tr><td class="sub-head" colspan="2">

**Area Mappings**

</td></tr><tr><td>

Area type

</td><td>

Type of area that the configuration applies to: -   **Impacted area**: Records that the compliance case or request affects, such as User, Entity,Location, and Department.
-   **Related area**: Policy, control, citation, and risk records that are connected to the compliance case or request.
-   **Cause area**: Records that identify where the cause of the compliance case or request originates, such as Entity, Department, and User.

</td></tr><tr><td>

Record type

</td><td>

Case or request type that the configuration applies to. This field is automatically set to the case or request type.

</td></tr><tr><td>

Area type table

</td><td>

Table that users select records from when they add an area of the selected area type. For example, to let analysts select impacted entities, set **Area type** to Impacted area and **Area type table** to Entity \[sn\_grc\_profile\].To add more tables, create a separate record for that table and area type in the **Area Mappings** tab.

</td></tr><tr><td>

Active

</td><td>

Option to enable the configuration. Only active configurations appear as options on the case or request.

</td></tr><tr><td>

Order

</td><td>

Order in which the tables are listed for the area type.

</td></tr></tbody>
</table>**Parent Topic:**[Create a case type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-case-type.md)

