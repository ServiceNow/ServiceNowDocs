---
title: Invalid field for entity
description: Invalid field for entity:
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/invalid-field.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, INVALID\_FIELD]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Invalid field for entity

Invalid field for entity:

Internal name: INVALID\_FIELD.

Severity: Hard Error when the field is used in a group-by breakdown \(buildGroupByBreakdown\). Warning \(Soft error\) when it is used elsewhere in an aggregate, group by, trend by, order by, or filter.

Reason: The field used in an aggregate, group by, trend by, order by, or filter does not exist on the table. In a group-by breakdown, the request fails. Elsewhere, the query continues without the field.

Action: Check the field name, and rephrase the question using a field that exists on the table.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

