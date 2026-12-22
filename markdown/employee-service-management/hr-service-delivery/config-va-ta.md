---
title: Configure Virtual Agent notifications in Microsoft Teams
description: Configure the Virtual Agent notifications to provide prompt updates for the hiring managers and recruiters in Microsoft Teams.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/config-va-ta.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integrate, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure Virtual Agent notifications in Microsoft Teams

Configure the Virtual Agent notifications to provide prompt updates for the hiring managers and recruiters in Microsoft Teams.

## Before you begin

Role required: admin

You must activate the following plugins for the Virtual Agent notification functionality.

-   Employee Center Pro plugin \(sn\_ex\_sp\_pro\)
-   Glide Virtual Agent plugin \(com.glide.cs.chatbot\)

**Note:** The Glide Virtual Agent Lite plugin \(com.glide.cs.chatbot.lite\), if enabled, only provides read-only notification. It doesn't support actionable notification.

For more information on activating the Glide Virtual Agent plugin \(com.glide.cs.chatbot\), see [\(Legacy\) Activate Virtual Agent for NLU](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/activate-virtual-agent.md).

## About this task

The Virtual Agent notification is available in the Microsoft Teams messaging app. Activate the Glide Virtual Agent plugin \(com.glide.cs.chatbot\) within Talent Acquisition environment.

After you have set up the Glide Virtual Agent plugin \(com.glide.cs.chatbot\), it prompts you to set up Microsoft Teams.

## Procedure

1.  Integrate ServiceNow Virtual Agent with Microsoft Teams.

    For more information, see [Integrate Virtual Agent with Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/va-integ-msteams.md).

2.  Set up the conversational integration of the Glide Virtual Agent plugin \(com.glide.cs.chatbot\) with Microsoft Teams.

    For more information on setting up the Glide Virtual Agent plugin \(com.glide.cs.chatbot\) with Microsoft Teams, see [Conversational Integration with Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/teams-conv-integration.md).


**Parent Topic:**[Integrations for Hiring Experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/integrate-with-talent-acquisition.md)

