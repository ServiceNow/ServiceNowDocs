---
title: Request the generative AI capabilities in ITSM by using the ServiceNow Otto panel
description: Use the ServiceNow Otto panel to request the contextual generative AI capabilities in IT Service Management \(ITSM\) such as a chat summary, incident summary, or incident resolution notes in a conversational manner. You can also add comments and work notes. These capabilities provide you with a quick resolution to issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/request-gen-ai-capabilities-itsm-now-assist-panel.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Now Assist, Agentic AI, generative AI, Gen AI]
breadcrumb: [Use generative AI skills, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Request the generative AI capabilities in ITSM by using the ServiceNow Otto panel

Use the ServiceNow Otto panel to request the contextual generative AI capabilities in IT Service Management \(ITSM\) such as a chat summary, incident summary, or incident resolution notes in a conversational manner. You can also add comments and work notes. These capabilities provide you with a quick resolution to issues.

## Before you begin

Make sure that Next Experience is enabled in the instance. For information about enabling Next Experience, see [Considerations for activating Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/next-experience-adoption-paths.md). For information about Next Experience, see [Next Experience UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/next-experience-landing-page.md).

Role required: itil

## About this task

You can access the ServiceNow Otto panel from the Core UI or Service Operations Workspace for ITSM to request generative AI capabilities for ServiceNow Otto for ITSM skills. For information about these skills, see [Skill inputs and triggers for ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm-skills.md).

Using the ServiceNow Otto panel saves time for an agent, for example, the agent can quickly learn the details of an incident by reading the incident summarization. The summarization gives enough details about the associated interaction so that the requester doesn't have to repeat the same information to the agent. For information about the ServiceNow Otto panel, see [ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-overview.md).

For information about how to activate the ServiceNow Otto panel, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

## Procedure

1.  Log in to an instance where ServiceNow Otto for IT Service Management \(ITSM\) is installed.

2.  Request generative AI capabilities to summarize a chat for an interaction, summarize a chat for an incident that was created from an interaction, summarize an incident, or generate incident resolution notes.

    \[Omitted image "itsm-now-assist-panel.png"\] Alt text: ServiceNow Otto panel for ITSM skills.

<table id="choicetable_tvj_cqn_xyb"><thead><tr><th align="left" id="d287111e211">

Option

</th><th align="left" id="d287111e214">

Description

</th></tr></thead><tbody><tr><td id="d287111e220">

**Summarize the chat for an interaction**

</td><td>

1.  Open the interaction.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Chat Summarization**. A summary of the chat conversation with the live agent is displayed.


</td></tr><tr><td id="d287111e256">

**Summarize the chat for an incident that is created from an interaction**

</td><td>

1.  Open the incident that was created from an interaction.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Chat Summarization**. A summary of the chat conversation with the live agent before the incident was created is displayed.


</td></tr><tr><td id="d287111e292">

**Summarize a Sidebar discussion**

</td><td>

1.  Open the discussion.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Sidebar Discussion Summarization**. A summary of the discussion with the live agent is displayed.


</td></tr><tr><td id="d287111e331">

**Summarize an incident**

</td><td>

1.  Open the incident.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Summarize a record**. An incident summary that helps you quickly understand the incident context is generated.


</td></tr><tr><td id="d287111e368">

**Summarize a change request**

</td><td>

1.  Open the change request.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Summarize a change request**. A change request summary that helps you quickly understand the change request context is generated.


</td></tr><tr><td id="d287111e404">

**Change risk explanation**

</td><td>

1.  Open the change request.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Explain change risk**. An explanation of the change request risk that helps you quickly understand the change request risk rating is generated.


</td></tr><tr><td id="d287111e440">

**Generate incident resolution notes**

</td><td>

1.  Open the incident.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Generate resolution notes**. The incident resolution notes that provide a summary of the steps taken to resolve the issue are generated.


</td></tr><tr><td id="d287111e476">

**Generate a knowledge article**

</td><td>

1.  Open the incident.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Generate Article**. A Knowledge article is drafted for the incident using task data, comments, and work notes from the activity stream.


</td></tr><tr><td id="d287111e515">

**Generate chat reply recommendation**

</td><td>

1.  Open the chat message window.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, select **Generate Chat Reply Recommendation**. The reply that provides a recommendation for the issue in the chat is generated.


</td></tr><tr><td id="d287111e551">

**Ask questions about an incident**

</td><td>

1.  Open the incident.
2.  From the header menu, select the ServiceNow Otto icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: Now assist icon.\).
3.  In the ServiceNow Otto panel, either type in an incident assist topic question, or select **Answer questions about an incident**, and select an incident assist topic. Information requested about the incident is shown.


</td></tr><tr><td id="d287111e588">

**Use AI agents to complete tasks**

</td><td>

1.  Get notified when an AI agent completes work on a use case.
2.  Follow the on-screen instructions to complete the task.


</td></tr><tr><td id="d287111e606">

**Add comments or work notes to a task record**

</td><td>

1.  In the ServiceNow Otto panel, enter a phrase related to a comment or work note.

The conversational flow for adding a comment or work note is triggered.

2.  Follow the on-screen instructions to complete the task.
**Note:** You must have the itil role to add work notes.

For more information, see [Conversational actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/conversational-actions.md).

</td></tr></tbody>
</table>
