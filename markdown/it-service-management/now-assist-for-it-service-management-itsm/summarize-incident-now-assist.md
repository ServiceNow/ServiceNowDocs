---
title: Summarize an incident by using ServiceNow Otto for IT Service Management \(ITSM\)
description: Understand the incident context and respond to requester inquiries by using the incident summarization skill in the ServiceNow Otto for IT Service Management \(ITSM\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/now-assist-for-it-service-management-itsm/summarize-incident-now-assist.html
release: australia
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Now Assist, Agentic AI, generative AI, Gen AI]
breadcrumb: [Use generative AI skills, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
---

# Summarize an incident by using ServiceNow Otto for IT Service Management \(ITSM\)

Understand the incident context and respond to requester inquiries by using the incident summarization skill in the ServiceNow Otto for IT Service Management \(ITSM\) application.

## Before you begin

Ensure the following skill and configuration are activated:

-   Incident summarization skill - This skill enables you to generate the custom incident summary for Incident record in Core UI16. For more information, see [Customize a ServiceNow Otto for IT Service Management \(ITSM\) Incident Summarization skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/now-assist-for-it-service-management-itsm/cust-now-assist-itsm-record-summ-skill.md).
-   Summarize and generate plan in NACM configuration - Used with the Incident summarization skill. This configuration enables you to generate an incident summary, and resolution plan with suggested steps for an incident record in Service Operations Workspace \(SOW\) for ITSM. For more information, see [Customize the summarize and generate plan in NACM configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/now-assist-for-it-service-management-itsm/cus-now-assist-itsm-summ-gen-plan-nacm.md).

Role required: itil, sn\_service\_desk\_agent

## About this task

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

An incident summary provides you with a concise summary of an incident. The summary is based on the incident state and is generated from the information that you enter in the following fields:

-   Short description
-   Description
-   State
-   Priority
-   Work notes
-   Additional comments
-   Resolution notes \(for a resolved incident\)

For information about the incident states, see [Life cycle of an Incident](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/incident-management/c_IncidentManagementStateModel.md).

You can summarize an incident for both Core UI and SOW for ITSM. However, additionally for SOW, the **Generate** option, along with the incident summary, it also generates the resolution plan and suggested resolution steps.

If incident summarization fails with the `Summarization could not be completed because access to the base table Incident was unsuccessful` error message, check the role masking and agent access role configuration. For more information on role masking, see the Role masking for ServiceNow Otto for ITSM agentic workflows, AI agents, and skills section in [Supporting information for ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/now-assist-for-it-service-management-itsm/supporting-information-now-assist-itsm.md).

**Important:** For agent access role configuration, verify that you are using the default sys\_id of the itil role available in the base system. If the sys\_id of that role is different, contact ServiceNow® Customer Support to get it resolved.

## Procedure

1.  In Core UI or Service Operations Workspace for ITSM, open an incident that is assigned to you.

2.  Select any of the following options.

    -   **Summarize**: Displayed for incident record in Core UI. This option appears in the banner of the incident record. Selecting this option summarizes the incident record information such as short description, description, Work notes and so on.\[Omitted image "now-assist-itsm-incident-summarize-option-core-ui.png"\] Alt text: Summarize option in the incident record for Core UI16
    -   **Generate**: Displayed for incident record in SOW. This option appears in the AI summary and suggestions card of the **Overview** tab. Selecting this option summarizes the incident record information and also generates the resolution plan and suggested steps for quick incident resolution.\[Omitted image "now-assist-itsm-incident-generate-sow.png"\] Alt text: Generate option in the incident record in SOW
    -   In Core UI, the summary appears in a banner of the incident record.

        \[Omitted image "incident-summary-core-ui.png"\] Alt text: Incident summary in Core UI that specifies the issue and actions taken.

    -   In Service Operations Workspace for ITSM, selecting the **Generate** generates incident summary, resolution plan and suggested resolution steps in the AI summary and suggestion card in the **Overview** tab.

        \[Omitted image "now-assist-itsm-incident-generate-result-sow.png"\] Alt text: Incident summary in SOW that specifies the issue and actions taken.

        **Note:**

        You can also generate the summary in the **Details** tab.

        If you'd like to hide the incident summarization in the Details tab so that you can restrict this option only to the Overview tab, see [Hide incident summarization on the incident Details tab](https://www.servicenow.com/community/developer-articles/hide-incident-summarization-on-the-incident-details-tab/ta-p/3480381) community article.

        You can provide feedback by selecting the thumbs up or thumbs down icon. You can also share the summary using the **Share** button.

3.  When you're finished summarizing an incident, you can add it to the work notes, expand or collapse it, provide feedback, copy it, or view information about it.

<table id="choicetable_md1_nyf_xyb"><thead><tr><th align="left" id="d122366e319">

Option

</th><th align="left" id="d122366e322">

Procedure

</th></tr></thead><tbody><tr><td id="d122366e328">

**Save the summary information by adding it to the incident work notes**

</td><td>

1.  Select **Share as Work notes**.
2.  In the Share Incident summary as Work notes dialog box, edit the summary.
3.  Select **Save to Work notes**.


</td></tr><tr><td id="d122366e355">

**Expand or collapse the summary**

</td><td>

Select the expand card icon \(\[Omitted image "icon-expand.png"\] Alt text: expand card icon.\) to view the complete summary or the collapse card icon \(\[Omitted image "icon-collapse.png"\] Alt text: collapse card icon.\) to view a collapsed summary.

</td></tr><tr><td id="d122366e376">

**Provide feedback for the summary**

</td><td>

If you think that the summary was helpful, select the helpful icon \(\[Omitted image "icon-helpful.png"\] Alt text: Helpful icon.\). If you think that the summary wasn't helpful, select the not helpful icon \(\[Omitted image "icon-not-helpful.png"\] Alt text: Not helpful icon.\).**Note:** This feedback improves the generative AI model and can help to improve future versions of this skill.

</td></tr><tr><td id="d122366e399">

**Copy the incident summary**

</td><td>

If you want to reuse the summary, select the copy to clipboard icon \(\[Omitted image "icon-copy.png"\] Alt text: Copy to clipboard icon.\).

</td></tr><tr><td id="d122366e415">

**View the information about the incident summary**

</td><td>

If you want to check some details about the summary, select the more info icon \(\[Omitted image "icon-more-info.png"\] Alt text: More info icon.\).

</td></tr></tbody>
</table>
