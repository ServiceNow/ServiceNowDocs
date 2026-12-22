---
title: Legal operations AI specialist
description: The legal operations AI specialist agent resolves General Legal Requests using knowledge articles and historical legal request data, with minimal human intervention.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-service-delivery/ztsd-lsd.html
release: australia
product: Legal Service Delivery
classification: legal-service-delivery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Now Assist, ServiceNow Otto, generative AI, AI Specialist, LSD AI Specialist, Legal AI Specialist]
breadcrumb: [Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Legal operations AI specialist

The legal operations AI specialist agent resolves General Legal Requests using knowledge articles and historical legal request data, with minimal human intervention.

The legal operations AI specialist agent searches knowledge articles and historical legal request data to identify matching resolutions and close eligible General Legal Requests autonomously. When a matching resolution is not found, the agent returns the request to the **New** state for human follow-up. If the triage legal request agentic workflow is enabled, the triage legal request agentic workflow triggers when the legal request returns to the **New** state.

Legal departments receive a high volume of repetitive General Legal Request cases that include questions about policies, legal procedures, and legal services that can be resolved from existing knowledge without human involvement. The legal operations AI specialist agent reduces this volume of requests by processing requests when they are submitted, applying AI-generated resolutions from configured sources, and resolving the requests.

**Note:** AI-generated resolutions may be inaccurate — review resolved requests to confirm accuracy.

## Plugins

To access the legal operations AI specialist agent, the following plugins must be activated:

-   Legal Service Delivery - Prime \(sn\_lg\_ai\_prime\)
-   Zero Touch Service Desk plugin \(com.snc.sn\_ztsd\)

After activating the plugins, publish the legal operations AI specialist agent from AI Agent Studio to enable it. The agent is unpublished by default and does not process General Legal Requests until it is published. For more information, see [Publish Legal operations AI specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/publish-ztsd-lsd.md).

## Knowledge sources

The legal operations AI specialist agent uses the Legal Counsel Center AI Search Profile \(sn\_lg\_cf\_workspace\_legal\_counsel\_center\_ai\_search\_profile\) to search the following sources:

-   Legal knowledge base articles: Knowledge base articles published and accessible in the instance.
-   Previously resolved legal requests: Historical General Legal Request records from the Legal Requests \[sn\_lg\_ops\_request\] that contain resolution information.

**Note:** Knowledge base articles must be indexed for AI search before the legal operations AI specialist agent can search and retrieve resolutions. For more information, see [Index the content from an indexed source for searchability](https://www.servicenow.com/docs/r/platform-administration/ai-search/ais-admin-console-start-content-indexing.html).

## General Legal Request resolution workflow

The following sequence explains how the legal operations AI specialist agent processes a General Legal Request.

1.  A user submits a General Legal Request through the Employee Portal.
2.  The system checks whether the legal operations AI specialist agent is active.

    **Note:** If the agent is not active, the request proceeds with the standard triage process and the following steps are skipped.

3.  The request is assigned to the legal operations AI specialist agent.
4.  The legal operations AI specialist agent triggers and searches the configured knowledge base articles and previously resolved legal requests for a resolution.
5.  The agent processes the request based on the search results:
    1.  Resolution found: The agent posts the resolution to the activity stream and changes the request state to **Closed Complete**.
    2.  Resolution not found: The agent posts notes to the activity stream, changes the request state to **New** and clears the **Assigned to** field.

        If the triage legal request agentic workflow is enabled, it is triggered when the legal request returns to the **New** state. It predicts the appropriate legal category and initiates a transfer after confirmation from the legal fulfiller or group manager. For more information, see [Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/trans-legal-request-agent.md).


**Related topics**  


[Publish Legal operations AI specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/publish-ztsd-lsd.md)

[View the legal operations AI specialist workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/view-ztsd-agent.md)

[View AI Specialist activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/view-ztsd-activity.md)

