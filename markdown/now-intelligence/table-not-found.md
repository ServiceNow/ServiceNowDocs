---
title: Table is not present to check permissions
description: Table is not present to check permissions:
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/table-not-found.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, TABLE\_NOT\_FOUND]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Table is not present to check permissions

Table is not present to check permissions:

Internal name: TABLE\_NOT\_FOUND.

Severity: Warning \(Soft error\) when other tables or columns remain. Hard Error when none remain.

Reason: AI Search returned a table that doesn't exist on the instance, so its permissions can't be checked and the table is dropped from the search results. This text isn't sent as an error on its own. It appears, followed by the table name, in the details of a NO\_ENTITY\_ACCESS or NO\_DIMENSION\_ACCESS error. If other tables or columns remain, the request continues and the error is a warning. If none remain, the request fails with NO\_ENTITY\_ACCESS or NO\_DIMENSION\_ACCESS.

Action: Check whether the table was removed from the instance, for example when a plugin was deactivated. If it was, ask your administrator to remove the table from the semantic layer.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

