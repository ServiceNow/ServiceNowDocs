---
title: AI Search Assist record producer integration for Service Portal
description: AI Search Assist is a Service Portal widget that uses AI Search to improve incident deflection by displaying the most relevant set of related Catalog Item and knowledge article search results within a record producer. You can use AI Search Assist instead of Contextual Search.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/ai-search-assist.html
release: brazil
product: AI Search
classification: ai-search
topic_type: concept
last_updated: "2026-10-23"
reading_time_minutes: 2
breadcrumb: [Integrate, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# AI Search Assist record producer integration for Service Portal

AI Search Assist is a Service Portal widget that uses AI Search to improve incident deflection by displaying the most relevant set of related Catalog Item and knowledge article search results within a record producer. You can use AI Search Assist instead of Contextual Search.

## AI Search Assist overview

AI Search Assist can help a user find the most relevant Catalog Items and knowledge articles in a search on your portal. For example, a user who creates an Incident via the Service Portal can see related Catalog Items that they can order. The user can also view related knowledge articles to assist them to resolve the issue on their own without involving the service desk.

AI Search Assist helps with incident deflection for incident record producers, deflecting incidents by helping end users resolve issues before they raise an incident.

AI Search Assist supports ServiceNow mobile.

**Note:** AI Search Assist doesn't support external users. If an external user tries to use an Assist UI action, the system returns an error.

AI Search Assist doesn't support Summary Genius Results. Summary Genius Results use an improved LLM pipeline that includes Knowledge Graph support, and AI Search Assist can't display them. To display Genius Results, use the . AI Search Assist displays only AI Search results.

For more information about Summary Genius Results, see [ServiceNow Otto Summary Genius Results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/now-assist-multi-content-qna-genius-results.md).

## Activation information

The AI Search Assist plugin \(com.snc.ai\_search\_assist\) is a ServiceNow AI Platform® application that is activated by default when AI Search is active.

-   **[Configure AI Search Assist for a record producer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configure-ai-search-assist.md)**  
Configure AI Search Assist settings for a record producer to help users view related Catalog Item and knowledge article search results.
-   **[AI Search Assist roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/ai-search-assist-role.md)**  
AI Search Assist includes the following roles.
-   **[AI Search Assist properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/ai-search-assist-properties.md)**  
The AI Search Assist properties determine when searching begins based on characters entered and the time that has elapsed. These properties reduce the impact of searches for systems with many Catalog Items or Knowledge articles.
-   **[Domain separation and AI Search Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/ai-search-assist-domain-separation.md)**  
Domain separation is supported for AI Search Assist. Domain separation enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can control several aspects of this separation, including which users can see and access data.

**Parent Topic:**[Integrating AI Search into other ServiceNow AI Platform applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/integrate-ais.md)

