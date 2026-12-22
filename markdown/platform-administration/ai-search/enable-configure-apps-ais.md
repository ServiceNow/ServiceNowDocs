---
title: Enabling and configuring AI Search in ServiceNow AI Platform applications
description: Configure and use the AI Search engine in the Customer Service Management, Now Mobile, Service Portal, and Virtual Agent applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/ai-search/enable-configure-apps-ais.html
release: australia
product: AI Search
classification: ai-search
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 3
breadcrumb: [Configure, AI Search, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Enabling and configuring AI Search in ServiceNow AI Platform applications

Configure and use the AI Search engine in the Customer Service Management, Now Mobile, Service Portal, and Virtual Agent applications.

For each supported ServiceNow AI Platform application that you want to use AI Search in, define a search application configuration and specify AI Search as the search engine. To learn more about search application configurations, see [Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/defining-search-app-cfgs-ais.md).

Some applications support additional configuration for AI Search, as described in the following sections.

## Customer Service Management \(CSM\)

[Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/customer-service-management/c_CustomerServiceManagement.md) enables you to provide service and support for external customers through communication channels such as web, email, chat, telephone, and social media. The CSM application includes Customer and Consumer Service Portals that support AI Search.

For details on configuring the Customer and Consumer Service Portals to use AI Search, see [Configure AI Search for the Customer and Consumer Service Portals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/customer-service-management/config_AI_search_csm_csp.md). To activate AI Search widgets so that guest users on these portals can use AI Search, see [Enabling AI Search in the Customer and Consumer Service Portals for unauthenticated users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/customer-service-management/configure_search_csp_guestuser.md).

## Now Mobile

Enable your users to submit incidents and requests, manage tasks, and access company resources from anywhere using the [Now Mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/mobile-employee-experience.md) app.

For details on configuring and using AI Search as the Now Mobile search engine, see [AI Search in mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/text-search-advanced-now.md).

## Service Portal

[Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/c_ServicePortal.md) is a portal framework that enables administrators to build a mobile-friendly self-service experience for users. It interacts with parts of the ServiceNow AI Platform, so users can access specific platform features using Service Portal.

For details on enabling and using AI Search as the Service Portal search engine, see [Enable and configure AI Search in Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/enable-ais-sp.md).

If a portal uses the dynamic window enhanced chat experience, portal search uses the search application configuration specified for the chat assistant by default. To use separate search application configurations for portal search and the chat assistant, see [Separating portal search and chat assistant search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/portal-search-separate-config-ais.md).

## Virtual Agent

[Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/virtual-agent-landing-page.md) is a platform for providing user assistance through conversations within a messaging interface. Use Virtual Agent to design and build automated conversations that help your users quickly obtain information, make decisions, and perform common work tasks.

For information on how Virtual Agent uses AI Search, see [Improving the user experience with AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/va-ai-search.md).

## AI Search for Next Experience

The AI Search for Next Experience ServiceNow® Store application enables administrators to configure AI Search as the search engine for Unified Navigation searches in Next Experience, including global search and configurable workspace search.

For more information on how you can configure and use AI Search for Next Experience in global search and configurable workspace search, see [AI Search for Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/ais-next-experience-app.md).

**Parent Topic:**[Configuring AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/configuring-ais.md)

