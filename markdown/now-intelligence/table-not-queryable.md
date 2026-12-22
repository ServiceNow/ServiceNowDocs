---
title: The resolved table cannot be queried
description: The resolved table cannot be queried.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/table-not-queryable.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, TABLE\_NOT\_QUERYABLE]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# The resolved table cannot be queried

The resolved table cannot be queried.

Internal name: TABLE\_NOT\_QUERYABLE.

Severity: Hard Error.

Reason: In record mode, the generated query has no table, or the table chosen for the question doesn't exist on the instance, so its records can't be read. When the table doesn't exist, this error is reported only if the table is opted in for record-level analysis. A table that doesn't exist and isn't opted in is reported as TABLE\_NOT\_ELIGIBLE instead.

Action: Check that the table exists on the instance. If the table was removed, ask your administrator to remove it from the semantic layer and from the tables opted in for record-level analysis. Then try the question again. For more information, see [Configure record level analysis in AI Data Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/record-level-analysis.md).

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

