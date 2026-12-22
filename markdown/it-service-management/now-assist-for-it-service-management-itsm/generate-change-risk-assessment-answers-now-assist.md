---
title: Generate change risk assessment answers by using ServiceNow Otto for IT Service Management \(ITSM\)
description: Use ServiceNow Otto for IT Service Management \(ITSM\) to automatically generate answers and reasoning for change risk assessment questions directly from a change request in Core UI or Service Operations Workspace for ITSM.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/generate-change-risk-assessment-answers-now-assist.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: task
last_updated: "2026-07-10"
reading_time_minutes: 4
keywords: [AI, generative AI, change risk assessment]
breadcrumb: [Use generative AI skills, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate change risk assessment answers by using ServiceNow Otto for IT Service Management \(ITSM\)

Use ServiceNow Otto for IT Service Management \(ITSM\) to automatically generate answers and reasoning for change risk assessment questions directly from a change request in Core UI or Service Operations Workspace for ITSM.

## Before you begin

Roles required: `sn_change_write`, `change_manager`

## About this task

This skill is active by default and available to users with the appropriate roles. The skill is automatically available to users with the appropriate roles. For more information, see [Skill inputs and triggers for ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm-skills.md).

This skill inherits only the roles configured for it in Skill Data Access — in the base system, sn\_change\_write andchange\_manager. The skill uses only these roles, even if the user who triggers it has additional roles.

**Important:** Confirm that the ACLs provide read access to the roles assigned to the skill, which are sn\_change\_write and change\_manager in the base system.

When you trigger the skill, AI reviews the change request, related records, and additional knowledge—such as compliance details, policies, or other relevant information. AI then suggests an answer and provides reasoning for each supported question in the risk assessment. The **Reasoning** field explains why AI selected each answer. You can review and adjust the suggested answers before submitting, or complete the assessment manually.

**Note:** The skill also reads all dynamic schema store type fields on the change request form. These fields are retrieved automatically, so they don't require an **AI Risk Data Sources** record or an entry in the change request fields property. The skill uses the retrieved values when it suggests answers. For information about dynamic attributes, see [Dynamic Schema](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/dynamic-schema.md).

The skill supports Likert-scale questions only. Each option in a Likert-scale question has a numerical value, which the system uses to calculate the risk score. Questions that are not Likert-scale type open without a **Reasoning** field, and you select the answer manually.

To configure the data that the answer generator skill reads to suggest answers for change risk assessment questions, see [Customize the change risk assessment answer generator skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/now-assist-for-it-service-management-itsm/cust-now-assist-itsm-change-risk-assessment-skill.md).

This AI capability for generating change risk assessment answers and reasoning requires a platform version of Zurich patch 11 or Australia patch 4.

**Note:** In Service Operations Workspace for ITSM, this skill is available in version 9.2 or later.

## Procedure

1.  Open the change request in Core UI or in Service Operations Workspace for ITSM.

2.  Select the risk assessment.

    |Interface|Procedure|
    |---------|---------|
    |**Core UI**|Under **Related Links**, select **Risk Assessment**. In the **Change Request Risk Assessment Answer Generator Skill** dialog, select **Generate Answers**. For more information on risk assessment, see [Risk assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/c_RskAsmtCalc.md).|
    |**Service Operations Workspace for ITSM**|Under the **Risk Evaluation** section, select **Assess Risk**. In the **Generate Risk Assessment Using AI** dialog, select **Generate Answers**.|

    A loading indicator appears while the answers generate. When generation is complete, the pre-filled assessment page opens with a suggested answer and a **Reasoning** field for each supported question. The **Reasoning** field explains why AI selected the answer, based on the change request context.

    \[Omitted image "image.Image\_change\_risk\_answer\_generator"\] Alt text: Change risk assessment page pre-filled with Now Assist suggested answers and a Reasoning field for each supported Likert-scale question.

    **Note:** To complete the assessment manually instead, select **Skip generation**. The empty assessment page opens so you can fill in the answers manually.

3.  Review the suggested answers and **Reasoning**, and update answers as needed.

    **Note:** The on-screen message reminds you to check answers generated by AI for accuracy.

4.  Submit the risk assessment.

    The risk assessment moves to the complete state. The completed assessment shows the same answers and reasoning.

5.  To edit the answers in Core UI, open the risk assessment and do any of the following:

    -   Select **Edit** to update the saved answers.
    -   Select **Generate** to create a new risk assessment.
6.  After you submit the risk assessment in Service Operations Workspace for ITSM, view, edit, or regenerate the saved answers.

<table id="choicetable_sow_options"><thead><tr><th align="left" id="d462170e346">

Option

</th><th align="left" id="d462170e349">

Procedure

</th></tr></thead><tbody><tr><td id="d462170e355">

**View the saved answers**

</td><td>

In the **Record information** panel, select **View risk assessment**. The **Change Risk Assessment** dialog opens in read-only mode and shows the saved answers and reasoning for each question.

</td></tr><tr><td id="d462170e373">

**Edit the saved answers**

</td><td>

Select **Assess Risk** again. The **Change Risk Assessment** dialog opens with the answers from the previous assessment copied in. Update any answers as needed, then submit the assessment.When you edit an assessment, the plain assessment page opens with the existing answers and no **Reasoning** field.

</td></tr><tr><td id="d462170e393">

**Regenerate the answers with the current change request context**

</td><td>

Select **Generate Answers**. The skill is triggered again, and the previous answers are replaced by the answers returned by the new skill invocation.

</td></tr></tbody>
</table>
