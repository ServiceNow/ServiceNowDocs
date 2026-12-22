---
title: Activate TPRM issue recommendation skill
description: Activate the TPRM issue recommendation skill from ServiceNow Otto for TPRM to generate recommendations for TPRM issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/third-party-risk-management/tprm-recommend-an-issue.html
release: brazil
product: Third-party Risk Management
classification: third-party-risk-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, generative AI, GenAI, ServiceNow AI Platform]
breadcrumb: [AI configuration, Configure, Third-party Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Activate TPRM issue recommendation skill

Activate the TPRM issue recommendation skill from ServiceNow Otto for TPRM to generate recommendations for TPRM issues.

## Before you begin

Install the ServiceNow Otto for TPRM plugin \(sn\_tprm\_gen\_ai\).

Role required: admin

## About this task

**Important:** After installation, all ServiceNow Otto for TPRM skills are made available but remain inactive. Activate each skill after installation. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md).

The recommendation skill helps third-party risk assessors quickly identify issues by generating AI-driven suggestions based on the content of assessment responses. Recommendations simplify the process of associating issues and creating tasks, and are accessible when an external assessment questionnaire has received responses.

To generate meaningful recommendations, data must be available from completed prior assessments and previously created issues. The recommendation skill uses these historical issues, along with their associated questions and responses, as reference data.

**Note:** The skill can identify a question-and-answer pair as a potential issue only if a similar question-and-answer pair was previously flagged as an issue in the historical data.

After recommendations are generated, you can accept or dismiss them individually. For more information, see [Generate issue recommendations for TPRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/third-party-risk-management/create-recommendation-tprm-issue.md).

**Note:** If you want generated issues to be created using historical data for individual third party, you need to navigate to **All** &gt; **System Properties** &gt; **All** select `sn_tprm_genai.same_vendor_required` and set the property to true.

## Procedure

1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub**.

2.  Navigate to the **AI Skills** tab and select **Technology** &gt; **Risk &amp; Sustainability**.

3.  Select the **TPRM Issue recommendation** skill and then select **Activate skill**.

4.  View the skill in the AI skill context menu by selecting **Select display** and then toggling the **Display** button.

    This skill is now available to be used in the Vendor Management Workspace.

5.  Select **Save and continue**.

6.  Review and confirm that the recommendation skill meets your requirements.

    1.  Select **Define access** to review or update the conditions when the skill is accessible to users.

        |Field|Description|
        |-----|-----------|
        |Decision type|Allow if|
        |Roles|sn\_tprm\_genai.nowassist\_user|

<table id="table_rzt_smq_23c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Roles

</td><td>

sn\_tprm\_genai.nowassist\_user

 sn\_vdr\_risk\_asmt.vendor\_assessment\_reviewer

</td></tr></tbody>
</table>7.  Select **Save and continue**.

8.  Select **Review and activate** to view a setup summary for the skill.

    This includes a description of the skill, accessibility of the skill, and display option of the skill.

9.  Select **Activate**.

    The TPRM issue recommendations skill is activated.

10. Select **Return to Risk &amp; Sustainability** to return to the page listing all risk and sustainability-related skills or close the dialog box to remain on the same page.


## What to do next

You can now use the recommendation for TPRM issues skill. You can generate issue recommendations for questionnaires that are part of an external assessment with responses received. For more information, see [Generate issue recommendations for TPRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/third-party-risk-management/create-recommendation-tprm-issue.md).

