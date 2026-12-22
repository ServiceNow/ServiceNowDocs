---
title: Composite path is unsupported for this operation
description: Composite path is unsupported for this operation
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/composite-path-unsupported.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, COMPOSITE\_PATH\_UNSUPPORTED]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Composite path is unsupported for this operation

Composite path is unsupported for this operation

Internal name: COMPOSITE\_PATH\_UNSUPPORTED.

Severity: Hard Error when the relationship path is used in a group-by breakdown \(buildGroupByBreakdown\). Warning \(Soft error\) when it is used elsewhere in an aggregate, group by, trend by, or order by.

Reason: The relationship path \(-&gt;\) is used in an aggregate, group by, trend by, or order by, and those operations don't support composite paths. In a group-by breakdown, the request fails. Elsewhere, the query continues.

Action: Rephrase the question using a field on the table itself, instead of a field reached through a relationship.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

