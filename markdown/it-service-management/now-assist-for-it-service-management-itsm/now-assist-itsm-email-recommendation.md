---
title: Generate an email response by using ServiceNow Otto for IT Service Management \(ITSM\)
description: Generate an email as a recommendation based on the context of the incident using the ServiceNow Otto icon. Email responses can help agents save time and learn efficient ways to respond to requesters.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm-email-recommendation.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Now Assist, Agentic AI, generative AI, Gen AI]
breadcrumb: [Use generative AI skills, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate an email response by using ServiceNow Otto for IT Service Management \(ITSM\)

Generate an email as a recommendation based on the context of the incident using the ServiceNow Otto icon. Email responses can help agents save time and learn efficient ways to respond to requesters.

## Before you begin

An admin must activate the email response skill. For more information, see [Configure email reply recommendation in the AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-email-recommendation.md).

Role required: itil, sn\_service\_desk\_agent

## About this task

As an agent, you can do these actions using the ServiceNow Otto icon:

-   Generate an email response as a recommendation based on the context of the incident and the email.
-   Generate an email response as a recommendation for replies to new, forwarded, and draft emails.
-   Refine the recommendation by elaborating or shortening the response.
-   Get email template recommendations while composing an email.

## Procedure

1.  In Core UI or Service Operations Workspace for ITSM, open an incident that is assigned to you.

2.  Start composing an email using the More actions icon or from the activity stream.

<table id="choicetable_gdb_tkm_pdc"><thead><tr><th align="left" id="d359178e129">

Method

</th><th align="left" id="d359178e132">

Instructions

</th></tr></thead><tbody><tr><td id="d359178e138">

**Compose email using More actions icon\[Omitted image "now-assist-itsm-more-actions-icon.png"\] Alt text: More actions icon**

</td><td>

1.  Select **Email**.
2.  Write six or more words and then select the words.

The ServiceNow Otto icon appears.

3.  Select the ServiceNow Otto icon\[Omitted image "now-assist-sn-otto-dark-icon.png"\] Alt text:

ServiceNow Otto creates an email response as a recommendation.

4.  Select **Refine** and then select **Shorten** or **Elaborate** depending on whether you want a more concise or a lengthy response.

Get an email response as a recommendation for the agent to ask more questions or sent notes to an end user.

</td></tr><tr><td id="d359178e199">

**Compose an email from Activity stream**

</td><td>

1.  In the activity stream, select an existing email that you want to reply to.
2.  Position your cursor within the email message window to see the ServiceNow Otto icon \[Omitted image "now-assist-sn-otto-dark-icon.png"\] Alt text: ServiceNow Otto icon.
3.  Select the ServiceNow Otto icon \[Omitted image "now-assist-sn-otto-dark-icon.png"\] Alt text: ServiceNow Otto icon to get an email response as a recommendation. This is for the agent to ask more questions or sent notes to an end user.


</td></tr></tbody>
</table>3.  In the email message window, either type a response or leave it empty, and then select the ServiceNow Otto \[Omitted image "now-assist-sn-otto-dark-icon.png"\] Alt text: ServiceNow Otto icon icon.

<table id="choicetable_e5x_3yv_bcc"><thead><tr><th align="left" id="d359178e256">

Email message window

</th><th align="left" id="d359178e259">

ServiceNow Otto icon

</th></tr></thead><tbody><tr><td id="d359178e268">

**Typed response**

</td><td>

Provides the option to refine your response:-   Elaborate
-   Shorten


</td></tr><tr><td id="d359178e285">

**Left blank**

</td><td>

Generates an email response as a recommendation that is based on the context of the email up to this point.

</td></tr></tbody>
</table>4.  Update the selected text with refined text by selecting **Replace**.

5.  Review the generated email response and select **Refine** to modify the response, or select **Insert** to paste the response into the chat message window.

6.  Select **Send email** or discard the draft if you don’t like the recommendation.


