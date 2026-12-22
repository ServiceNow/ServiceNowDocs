---
title: Create a privacy assessment template
description: Create a smart assessment template to hold the questionnaire that responders complete. Publish the template so that you can use it for privacy screening or impact assessments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/create-a-smart-assessment-template.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-11-22"
reading_time_minutes: 3
keywords: [smart assessment template, assessment targets, publish template, Privacy category]
breadcrumb: [Configure smart assessments, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a privacy assessment template

Create a smart assessment template to hold the questionnaire that responders complete. Publish the template so that you can use it for privacy screening or impact assessments.

## Before you begin

Role required: sn\_privacy.manager or sn\_privacy.admin

## About this task

Before you start, decide whether the template is for a screening assessment or an impact assessment. The assessment targets determine where the assessment can be sent from. A template that targets an entity is sent from an entity, and a template that targets a processing activity is sent from a processing activity. For information on the different types of privacy assessments, see [Smart assessments in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/smart-assessments-in-privacy-management.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Assessment Workspace**.

    The list of assessment templates appears.

2.  Select **New template**.

3.  In the Create assessment template form, fill in the fields.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Template name

</td><td>

Unique name for the template.

</td></tr><tr><td>

Assessment name

</td><td>

Add separate assessment name \[Omitted image "separate-assessment-name.png"\] Alt text:icon that includes an optional alternative name for generated assessments. The respondent sees this name rather than the template name.

</td></tr><tr><td>

Description

</td><td>

Text that helps others to understand what the template is being used for.

</td></tr><tr><td>

Purpose

</td><td>

Purpose that the new assessment template should be used for. For privacy screening and impact assessments, select **Privacy Category**.

</td></tr><tr><td>

Assessment target

</td><td>

Table records from where the assessment can be sent. For privacy assessments, use one of these pairs: -   Entity and Privacy assessment tables for screening assessments. This enables analysts to send screening assessments from an entity or an entity type.
-   Processing activity and Privacy assessment tables for impact assessments. This enables analysts to send impact assessments from a processing activity.


</td></tr></tbody>
</table>4.  Select **Create**.

    The template opens on the **General** tab in Draft state. The Details page displays the information that you provided to create the template.

5.  Select the Settings page and fill in the values.

<table id="table_krg_p53_2yb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Duration

</td><td>

Default number of days that responders have to complete an assessment after it's sent.This setting is used to calculate the **Due date** value for assessments that are generated from this template.

</td></tr><tr><td>

Assessment reader role

</td><td>

Role that is required to view an assessment that is generated from this template. Select sn\_privacy.business\_user to enable privacy users to respond to the assessments.

</td></tr></tbody>
</table>    **Note:** Changes on the **Details** and **Settings** pages aren't retained until you save them. Save your changes before you move between the these pages, or to another tab.

6.  Perform the following actions on the **Questions** tab.

    1.  Select **Create section**.

    2.  Select **Add instructions**, and enter the information that a responder might find useful in the Instructions text box.

    3.  Select **Save**.

    4.  Create sections to organize the questions into manageable groups by selecting **Add section**.

    5.  Add questions within a section by selecting **Add question**.

        For information on creating questions and response options, see [Add instructions and questions to an assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-asmnt-template-populate.md).

    6.  Select **Save**.

7.  When the template is ready, select **Publish**.

8.  In the Publish template dialog, select **Publish**.

    The template has the Published state.


## Result

Publishing a template enables you to add automations to it. Based on the assessment responses from business users, automations can automatically create the processing activity and map information objects, controls, and risks to it. For steps, see [Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md)

## What to do next

Create an active assessment template configuration for the new published template. Until a configuration exists for the template, privacy analysts cannot send an assessment that uses that template. For more information, see [Configure smart assessment templates for screening assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-a-smart-assessment-template.md).

**Parent Topic:**[Configuring smart assessments for Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessments-prm.md)

