---
title: Unsupported field types in Query Generation
description: Query Generation explicitly does not support some field types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/querygen-unsupported-field-types.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [unsupported field types, reference fields, Query Generation]
breadcrumb: [Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Unsupported field types in Query Generation

Query Generation explicitly does not support some field types.

## Unsupported field types

-   Variables
-   Tags
-   Domain Path

Reference fields are supported, but the referenced table must be included in the semantic layer. For example, a user query on caller\_id.department succeeds only if the Department table is in the semantic layer.

**Parent Topic:**[Query Generation reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-generation-reference.md)

