---
title: Configure smart assessment templates for impact assessments
description: Create an assessment template configuration to define how a published impact template is classified and presented to responders. Privacy analysts can send impact assessments only after this configuration exists.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/configure-smart-assessment-template-for-impact-assessment.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure smart assessments, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure smart assessment templates for impact assessments

Create an assessment template configuration to define how a published impact template is classified and presented to responders. Privacy analysts can send impact assessments only after this configuration exists.

## Before you begin

A smart assessment template in the Privacy category must be published in the Assessment Workspace, must not be retired, and must not already have an active configuration record. The **Smart assessment template** field lists only templates that meet all of these conditions.

For an impact assessment, the template's assessment targets must be a privacy task and a processing activity.

Role required: sn\_privacy.admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Privacy Workspace**.

2.  Select the List icon \[Omitted image "ListsIcon.jpg"\] Alt text:.

3.  In the **Lists** tab, select **Configure privacy management** &gt; **Assessment template configuration**.

4.  Select **New**.

5.  On the form, fill in the fields.

<table id="table_impact_config_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the configuration. For example, `Privacy Impact Assessment Configuration`.

</td></tr><tr><td>

Smart assessment template

</td><td>

Published smart assessment template that this configuration applies to. You can select only a template that no active configuration already points to.

</td></tr><tr><td>

Classification

</td><td>

Type of assessment that the template is used for. The choices are as follows.-   **Privacy Screening Assessment**
-   **Privacy Impact Assessment**
Select **Privacy Impact Assessment**.

</td></tr><tr><td>

Version

</td><td>

Version of the selected template. This field is read-only and is automatically set to the latest published version of the template.

</td></tr><tr><td>

Description

</td><td>

Description of the assessment. Responders read this description when they open the assessment.

</td></tr><tr><td>

Display all personal information object categories

</td><td>

Option to display all personal information object categories during the assessment.**Note:** This option applies only to the **Data elements** subsection of the **Personal data** section.

</td></tr><tr><td>

State model

</td><td>

Option to select how the assessment task progresses through its states. This field is automatically set to **Privacy assessment task model**.

</td></tr><tr><td>

Information object categories

</td><td>

Information object categories to display during the assessment. This field appears when the **Display all personal information object categories** option is not selected.

</td></tr><tr><td>

Active

</td><td>

Option to indicate that the configuration is in use. Privacy analysts can send an impact assessment only while this option is selected.

</td></tr><tr><td>

Functional domain

</td><td>

Domain of the configuration. When you create the configuration in the Privacy Workspace, this field is automatically set to Privacy.

</td></tr></tbody>
</table>6.  Select **Save**.

    A new tab titled **Sections** appears that contains the questionnaire fetched from the published template created in the Assessment Workspace. The **Privacy Impact Assessment \[V4\]** template ships an additional **Personal data** section along with the questionnaire. Such additional sections can be added to this tab.

7.  In the Sections tab, select **Add**.

    1.  Select **Personal data**.

    2.  Select **Add**.

    The Sections tab now displays two sections: Personal data and Questionnaire. You can modify the label and the description of the personal data section and these will be visible to the responder on the assessment page.

8.  Select **Save**.

9.  To add subsections to a section, open the section for which you want to add subsections.

    1.  Select **Subsections**.

    2.  Select **Add**.

    3.  Select the subsections to add.

    4.  Select **Add**.

    For example, for the Personal data section, you can add Data elements, Data subject types, Hierarchy, and Legal basis as subsections. The details in the **Guidance** field of the subsections appear during the assessment to help the responder understand the questions in the assessment.


## What to do next

Publish a new version of the template to revise a published template without disrupting in-progress assessments.

The Smart Assessment Engine uses one published version of a template at a time. When you publish a new version, the prior version is retired and no new assessments can be sent against it.

**Note:** Assessments already in Draft, Assigned, or Work in progress state continue against the version they were created with.

To create a version of an existing template, see [Update a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-new-smart-asmt-version.md).

**Parent Topic:**[Configuring smart assessments for Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessments-prm.md)

