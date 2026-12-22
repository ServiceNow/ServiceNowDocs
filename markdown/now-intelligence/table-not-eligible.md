---
title: The resolved table is not opted in for record-level analysis
description: The resolved table is not opted in for record-level analysis.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/table-not-eligible.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, TABLE\_NOT\_ELIGIBLE]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# The resolved table is not opted in for record-level analysis

The resolved table is not opted in for record-level analysis.

Internal name: TABLE\_NOT\_ELIGIBLE.

Severity: Hard Error.

Reason: In record mode, Query Generation returns the records behind the generated query only for tables that are opted in for record-level analysis. The table chosen for the question isn't opted in. This error is also returned for any eligibility problem that isn't recognized. Because the opt-in check runs before the checks for whether the table exists and whether the user can read it, a table that doesn't exist or that the user can't read is also reported with this error if it isn't opted in.

Action: If the table should be available for record-level analysis, add it to the supported tables or remove it from the excluded tables. For more information, see [Configure record level analysis in AI Data Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/record-level-analysis.md).

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

