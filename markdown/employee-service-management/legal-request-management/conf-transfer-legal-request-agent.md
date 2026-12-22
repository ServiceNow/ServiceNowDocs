---
title: Configure Triage legal requests agentic workflow
description: You can configure the Triage legal requests agentic workflow in the ServiceNow Otto for Legal Service Delivery \(LSD\) application to analyze the general legal requests, predict the appropriate legal category, and initiate a transfer when a legal fulfiller or group manager confirms the request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-request-management/conf-transfer-legal-request-agent.html
release: australia
product: Legal Request Management
classification: legal-request-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Now Assist, ServiceNow Otto, generative AI, Configure AI Agents]
breadcrumb: [Configure AI capabilities, Configure, Legal Request Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure Triage legal requests agentic workflow

You can configure the Triage legal requests agentic workflow in the ServiceNow Otto for Legal Service Delivery \(LSD\) application to analyze the general legal requests, predict the appropriate legal category, and initiate a transfer when a legal fulfiller or group manager confirms the request.

## Before you begin

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

To use the Triage legal requests agentic workflow, activate it from AI agent studio.

-   Confirm the ServiceNow Otto panel is turned on. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).
-   Confirm the **ServiceNow Otto Panel - Platform \(default\)** assistant in the CI Admin Experience is turned on. For more information, see [Configure assistants overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/configure-now-assist-va.md).
-   Configure AI Search. For more information, see [Configuring AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/configuring-ais.md).

Role required: admin

## Procedure

1.  Activate the Triage legal request agentic workflow, Transfer legal request AI agent, and Record field value prediction AI agent.

    1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

    2.  Select the tab for the asset type you want to activate.

    3.  Select the asset to open the node map view.

    4.  Select **Activate**.

    5.  Select **Save**.

    For more information, see [Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-aia-new.md).

2.  Activate the **Triage Legal Request Prediction** and **Get category of the legal request** skills if they are inactive.

    1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub**.

    2.  Select the **AI Skills** tab.

    3.  Navigate to **Employee** &gt; **LSD**.

    4.  On the skill tile, select **Activate skill**.

3.  Activate the Triage Legal request use case business rule.

    For more information, see [Activate business rule for the Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/lsd-agentic-config-BR.md).

4.  Include the legal practice application tables for AI Search indexing.

    For more information, see [Add legal request tables for data indexing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/add-tables-legal-requests.md).


## Result

The Triage legal requests agentic workflow is configured and ready to use.

-   **[Activate business rule for the Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/lsd-agentic-config-BR.md)**  
Activate the business rules for the Triage legal requests agentic workflow in the ServiceNow Otto for Legal Service Delivery \(LSD\) application.
-   **[Add legal request tables for data indexing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/add-tables-legal-requests.md)**  
Add the legal request tables to be considered for data indexing for AI Search in the ServiceNow Otto for Legal Service Delivery \(LSD\) application. The legal request tables are indexed so that you can get relevant AI Search results for the legal records.
-   **[Configure the semantic index for legal request tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/create-record-legal-requests.md)**  
Configure the semantic index settings to define how AI Search indexes the content from the legal request tables in the ServiceNow Otto for Legal Service Delivery \(LSD\) application.
-   **[Add fields to the semantic index for legal records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/add-field-legal-requests.md)**  
Add the description, short description, and legal category field to the semantic index record to be indexed for a semantic search in the ServiceNow Otto for Legal Service Delivery \(LSD\) application. During AI Search, the legal records are retrieved based on the description, short description, and legal category fields that are added in the semantic index.
-   **[Add restricted caller access privileges for accessing the legal request table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/lsd-agentic-rca-config.md)**  
Create restricted caller access \(RCA\) privileges to ensure authorized access to the legal request table in the ServiceNow Otto for Legal Service Delivery \(LSD\) application.

**Parent Topic:**[AI capabilities for ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/now-assist-lsd-configuring.md)

