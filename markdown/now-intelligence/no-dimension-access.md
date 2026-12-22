---
title: From search results, user does not have access to columns
description: From search results, user does not have access to the column\(s\)
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/no-dimension-access.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, NO\_DIMENSION\_ACCESS]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# From search results, user does not have access to columns

From search results, user does not have access to the column\(s\)

Internal name: NO\_DIMENSION\_ACCESS.

Severity: Hard Error when none of the requested columns are readable by the user. Warning \(Soft error\) when only some of the columns are blocked.

Reason: The search results show that the user does not have access to the table column\(s\) \(dimensions\). If the user can read none of the matched columns, the request fails. If only some are blocked, the request continues without the blocked columns.

Action: Check the user roles against the table column's ACL rules. Grant the user read access to the column, or ask the user to rephrase the question using columns they can read.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

