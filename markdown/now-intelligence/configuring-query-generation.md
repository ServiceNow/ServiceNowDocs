---
title: Configuring Query Generation
description: Select the tables that are subject to Query Generation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/configuring-query-generation.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
keywords: [Query Generation, semantic layer, configuration, tables]
breadcrumb: [Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
---

# Configuring Query Generation

Select the tables that are subject to Query Generation.

## Configuration overview

You must activate the Query Generation skills for it to be used. You may also change which tables are included and have semantic generation enabled.

**Note:** Query Generation skills are activated by default. The skills are not available in the AI Admin Hub. As a consequence, Query Generation uses the model provider that is set for the instance. You cannot set a provider for the skill group or for individual Query Generation skills.

-   **[Add a table to the semantic data layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/add-table-semantic-layer.md)**  
Add more tables to the Query Generation semantic layer so that users can use ServiceNow Otto for Platform Analytics applications to ask questions about the data in those tables.
-   **[Enable semantic generation for tables in the semantic layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/enable-semantics-generation.md)**  
Tables can be included in the semantic table configuration but have semantic generation turned off. Enable semantic generation to include that table in Query Generation. Deactivate irrelevant data to improve results.
-   **[Indicator scope control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-scope-control.md)**  
Indicator Scope Control provides an admin-curated list that boosts selected Performance Analytics indicators in ambient AI search results, with optional custom descriptions to improve search accuracy.
-   **[Enabling access to protected scope applications for AI Data Explorer and Query Generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/enable-aide-secure-scope-apps.md)**  
AI Data Explorer and Query Generation require additional security configuration to access tables in protected scopes such as Human Resources or Employee Profile scopes.
-   **[Tuning the semantic layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/semantic-layer-tuning-overview.md)**  
The semantic layer maps natural language questions to ServiceNow AI Platform® tables and fields. Tune the semantic layer to improve AI Data Explorer accuracy for your organization's terminology and data structure.

**Parent Topic:**[Query Generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/query-generation.md)

