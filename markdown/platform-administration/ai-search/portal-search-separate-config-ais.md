---
title: Separating portal search and chat assistant search application configurations
description: By default, the search application configuration specified for a chat assistant overrides the search application configurations for portal apps that use the dynamic window enhanced chat experience and that are configured as display experiences for that assistant. You can configure portal search and the chat assistant to use separate search application configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/ai-search/portal-search-separate-config-ais.html
release: australia
product: AI Search
classification: ai-search
topic_type: concept
last_updated: "2026-12-16"
reading_time_minutes: 3
keywords: [chat assistant, dynamic window, enhanced chat, portal search, search application configuration, search profile, Summary Genius Results]
breadcrumb: [Search application configurations, Configure, AI Search, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Separating portal search and chat assistant search application configurations

By default, the search application configuration specified for a chat assistant overrides the search application configurations for portal apps that use the dynamic window enhanced chat experience and that are configured as display experiences for that assistant. You can configure portal search and the chat assistant to use separate search application configurations.

## Default behavior

When a portal that uses the dynamic window enhanced chat experience is configured as a display experience for a chat assistant, portal search and the chat assistant default to sharing a single search application configuration. The search application configuration created for the assistant, typically **ServiceNow Otto for Virtual Agent \(default\)** or a copy of it, replaces the search application configuration mapped to the portal.

The search application configuration specifies the search profile the app uses, and that search profile specifies the search sources and Genius Result configurations the app uses.

## Separating search application configurations

In Assistant Designer, the **For portals or mobile experiences using enhanced chat, override portal/mobile search sources with these sources** option on the **Search sources** screen specifies whether the chat assistant search application configuration overrides the search application configurations for portal apps that you configure as display experiences for the assistant. This option is selected by default.

Setting the option to false for a chat assistant has the following effects on the assistant and on portal apps configured as its display experiences:

-   The search application configuration for the assistant keeps the same configuration, including the same search profile, search sources, and Genius Results.
-   The Faceted Search and Typeahead Service Portal widgets detect the separate configurations for affected portal apps. These widgets use the search application configurations mapped to the records for affected portals in the Portal \[sp\_portal\] table instead of the one for the assistant.
-   When you edit the Portal \[sp\_portal\] table record for an affected portal in form view, no message appears indicating that a different search application configuration is in use.
-   When you edit an affected portal in the AI Search Admin console, the console opens the search application configuration mapped to the portal, not the one for the assistant.
-   Calls to the API installed with ServiceNow Otto for AI Search change only the search application configuration for the assistant. They don't change the search application configurations mapped to affected portals.
-   To display ServiceNow Otto Summary Genius Results in search results for an affected portal, map this Genius Result configuration to the portal's search profile in the AI Search Admin console. For details on how these results behave in this configuration, see [ServiceNow Otto Summary Genius Results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/now-assist-multi-content-qna-genius-results.md).

To learn about assigning search sources and configuring display experiences for a chat assistant in Assistant Designer, see [Create a chat assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/create-assistant.md).

## Limitations

Separate search application configurations have the following limitations:

-   This override only occurs for portal apps that use the dynamic window enhanced chat experience. You can't separate the search application configurations for portal apps that use the full page enhanced chat experience, or for the ServiceNow Otto panel when it's enabled for global or workspace search.
-   When you separate the search application configurations for a portal app, search results in that app don't include skills-based sources, because the results can't hand off to the chat client. For the best experience, don't link skills-based sources to the search profile used in the search application configuration for any affected portal app.

**Parent Topic:**[Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/defining-search-app-cfgs-ais.md)

