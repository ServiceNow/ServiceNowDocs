---
title: Error while parsing search results
description: Error while parsing search results in semantic filter service: \{error\}
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/parse-search-result.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, PARSE\_SEARCH\_RESULT]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Error while parsing search results

Error while parsing search results in semantic filter service: \{error\}

Internal name: PARSE\_SEARCH\_RESULT.

Severity: Hard Error when AI Search or RAG results can't be parsed. Warning \(Soft error\) when a segment filter can't be parsed.

Reason: The search results from the semantic filter service could not be parsed. If the AI Search or RAG results can't be parsed, the request fails. If a segment filter can't be parsed, that segment is dropped and the search continues.

Action: Try the request again. If the error persists, contact your administrator.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

