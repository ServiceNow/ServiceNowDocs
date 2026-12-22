---
title: ServiceNow AI Platform tables excluded from AI Search indexing
description: AI Search excludes the following ServiceNow AI Platform tables when indexing content. You can't configure these tables, or tables derived from them, as AI Search indexed sources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/excluded-tables-ais.html
release: brazil
product: AI Search
classification: ai-search
topic_type: reference
last_updated: "2026-11-25"
reading_time_minutes: 1
breadcrumb: [Reference, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# ServiceNow AI Platform tables excluded from AI Search indexing

AI Search excludes the following ServiceNow AI Platform tables when indexing content. You can't configure these tables, or tables derived from them, as AI Search indexed sources.

-   AI Search External Search User Mapping Base \[ais\_external\_search\_user\_mapping\]
-   Base Configuration Item \[cmdb\]
-   Email \[sys\_email\]
-   Event \[sysevent\]
-   Import Set Row \[sys\_import\_set\_row\]
-   Log \[syslog\]
-   Queue \[ecc\_queue\]
-   Replicated Operation \[sys\_replication\_queue\]
-   Sys Audit \[sys\_audit\]

These tables are excluded from indexing because they don't perform well for search use cases. It's more efficient to access information in these tables via Knowledge Graph queries than it is to index their data and search for it. For details on Knowledge Graph and its query support, see [Knowledge Graph](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/knowledge-graph-landing.md).

**Parent Topic:**[AI Search reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/reference-ais.md)

