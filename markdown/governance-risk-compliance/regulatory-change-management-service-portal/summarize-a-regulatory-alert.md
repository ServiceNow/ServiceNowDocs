---
title: Activate the Regulatory alert summarization skill
description: Activate and configure the ServiceNow Otto summarization skill to generate a regulatory alert summary by selecting the specific fields you would like included in the summary.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/regulatory-change-management-service-portal/summarize-a-regulatory-alert.html
release: brazil
product: Regulatory Change Management Service Portal
classification: regulatory-change-management-service-portal
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 3
keywords: [Now Assist, generative AI, GenAI, ServiceNow AI Platform]
breadcrumb: [Regulatory alert summarization skill, AI in Regulatory Change Management, Regulatory Change Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Activate the Regulatory alert summarization skill

Activate and configure the ServiceNow Otto summarization skill to generate a regulatory alert summary by selecting the specific fields you would like included in the summary.

## Before you begin

Install the ServiceNow Otto for IRM plugin \(sn\_irm\_gen\_ai\).

Role required: sn\_nowassist\_admin.nsa\_admin

## About this task

**Important:** After installing ServiceNow Otto for IRM, all ServiceNow Otto for IRM skills and agentic workflows are activated by default.

**Important:** Starting with IRM Compliance GenAI application version 12.0.0, the regulatory change management skills are inactive by default on new installations of ServiceNow Otto for IRM. An administrator must activate each skill before users can use it. On instances upgraded from an earlier release, the skills keep their existing activation state.

To summarize a regulatory alert, you must specify the fields from which the summary must obtain information. For example, while choosing the input data for the summary, you can specify the following fields from which data must be obtained:

-   Description
-   Regulatory authority
-   Effective date
-   Compliance date

Also, define when the skill must be available: should it be available at all times or should it be available only when a particular condition is met? By default, a regulatory alert in the Regulatory Change Management application shows the option to create a summary in any state. However, you can restrict summarization to a specific state or condition. You can achieve this when you modify the **Define availability** section. After a summary is generated, you can save it to the regulatory alert. Doing this helps the regulatory analyst to get a quick glance at the summary. At every stage of the procedure ensure that you save the form.

## Procedure

1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub**.

2.  Navigate to the **AI Skills** tab and select **Technology** &gt; **Risk &amp; Sustainability**.

3.  Select **Activate skill** under the **Regulatory alert summarization** skill.

4.  Select the General details section to review the following fields and confirm that the recommendation skill meets your requirements.

    **Note:**

    You can perform the following actions on ServiceNow Otto skills if you have the sn\_generative\_ai.nsa\_admin role:

    -   [Edit an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/edit-a-now-assist-skill.md)
    -   [Make a copy of an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/make-a-copy-of-a-now-assist-skill.md)
    -   [Troubleshoot an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/troubleshoot-a-now-assist-skill.md)
<table id="id_o2v_k4c_cfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name of the skill

</td><td>

Name of the skill.

</td></tr><tr><td>

Add a brief description

</td><td>

Description of the Regulatory alert summarization skill.

</td></tr><tr><td class="sub-head" colspan="2">

**More details on the skills**

</td></tr><tr><td>

Product workflow

</td><td>

Name of the workflow.The Regulatory alert summarization skill is part of the Technology workflow.

</td></tr><tr><td>

Product name

</td><td>

Product name that these skills are associated with.The Regulatory alert summarization skill is part of Integrated Risk Management \(IRM\) products, otherwise known as Risk &amp; Sustainability.

</td></tr><tr><td>

LLM service

</td><td>

LLM service used for this skill.

</td></tr><tr><td>

Skill template

</td><td>

Template used for this skill.

</td></tr></tbody>
</table>5.  Review the data that the large language model considers while creating the summary, select **Choose Input** and to view the Base table and Input templates used to collect data.

    The Base table and Input templates define how data is structured and transmitted to a large language model \(LLM\) for generating responses as part of the Regulatory Alert Summarization skill. These fields are read-only.

    These fields provide essential context to the LLM. A single input template applies regardless of the record's state. To enrich the context further, related tables are included, linking regulatory alerts to taxonomy data, impacted areas, and regulatory change tasks. This setup helps ensure that the LLM receives structured, relevant, and contextual information.

    For more information, see [Choose input data form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/regulatory-change-management-service-portal/input-data-rcm-skill.md).

6.  To specify the conditions when the skill becomes available, select **Define availability**.

    1.  To ensure that the skill isn’t dependent on any condition and is always available, select **Skill is always available**.

        **Note:** This option is selected by default.

    2.  To make the skill available only when certain conditions are met, such as the regulatory alert being in the New state, select **Customize skill availability** and build the conditions using the condition builder.

7.  To define the user roles that can access the skill, select **Define access** and add the required user roles.

8.  To view the skill in the application, select **Select display** and then toggle the **Display** button.

9.  Select **Save and continue**.

10. To view the details of the skill, select **Review and activate**.

11. Select **Return to Risk &amp; Sustainability** to return to the page listing all risk and sustainability-related skills or close the dialog box to remain on the same page.


