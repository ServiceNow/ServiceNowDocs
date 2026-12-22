---
title: AI capabilities for ServiceNow Otto for Legal Service Delivery \(LSD\)
description: Generative AI skills and agentic workflows in ServiceNow Otto for Legal Service Delivery \(LSD\) for legal users working in Legal Counsel Center, Core UI, and Employee Center.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-request-management/now-assist-lsd-configuring.html
release: australia
product: Legal Request Management
classification: legal-request-management
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [Now Assist, ServiceNow Otto, generative AI]
breadcrumb: [Configure, Legal Request Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# AI capabilities for ServiceNow Otto for Legal Service Delivery \(LSD\)

Generative AI skills and agentic workflows in ServiceNow Otto for Legal Service Delivery \(LSD\) for legal users working in Legal Counsel Center, Core UI, and Employee Center.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

To use the AI capabilities in ServiceNow Otto for Legal Service Delivery \(LSD\), install the required plugin, the skills, agents, and agentic workflows listed in the following table are active. For installation instructions, see [Install Legal Service Delivery - Prime](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/install-lsd-ai-prime.md). To activate skills, see [Activate ServiceNow Otto for Legal Service Delivery \(LSD\) skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/activate-lsd-ai-skills.md). To configure the Triage legal requests agentic workflow, see [Configure Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/conf-transfer-legal-request-agent.md).

<table id="table_ipf_bbd_wyb"><thead><tr><th>

Capability

</th><th>

AI assets

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Summarization skill

</td><td>

-   Legal request summarization
-   Legal matter summarization

</td><td>

Summarizes legal requests and matters to help fulfillers understand the context of a request.

</td></tr><tr><td>

Triage legal requests agentic workflow

</td><td>

Agents

 -   Transfer legal request
-   Record field value prediction

 Skills

 -   Triage Legal Request Prediction
-   Get category of the legal request

</td><td>

Analyzes general legal requests, predicts the appropriate legal category, and initiates a transfer when a legal fulfiller or group manager confirms the request.

</td></tr><tr><td>

L1 LSD Service Desk Specialist

</td><td>

—

</td><td>

Resolves General Legal Requests using knowledge articles and historical legal request data, with reduced human intervention.

</td></tr></tbody>
</table>You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform®](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/exploring-large-language-models.md).

-   **[Install Legal Service Delivery - Prime](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/install-lsd-ai-prime.md)**  
Install the Legal Service Delivery - Prime plugin \(sn\_lg\_ai\_prime\) to enable AI capabilities in ServiceNow Otto for Legal Service Delivery \(LSD\).
-   **[Activate ServiceNow Otto for Legal Service Delivery \(LSD\) skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/activate-lsd-ai-skills.md)**  
Activate generative AI skills in ServiceNow Otto for Legal Service Delivery \(LSD\) to make them available to legal users.
-   **[Configuring Q&amp;A Genius Results in ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/now-assist-lsd-cofig-gen-results.md)**  
By using Q&amp;A Genius Results in the ServiceNow Otto for Legal Service Delivery \(LSD\) application, you can quickly find the most optimal information in Employee Center, Legal Counsel Center, and global search.
-   **[Configure Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/conf-transfer-legal-request-agent.md)**  
You can configure the Triage legal requests agentic workflow in the ServiceNow Otto for Legal Service Delivery \(LSD\) application to analyze the general legal requests, predict the appropriate legal category, and initiate a transfer when a legal fulfiller or group manager confirms the request.

**Parent Topic:**[Configuring Legal Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/legal-ops-administration.md)

