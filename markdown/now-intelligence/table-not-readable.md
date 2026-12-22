---
title: You do not have read access to the resolved table
description: You do not have read access to the resolved table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/table-not-readable.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, TABLE\_NOT\_READABLE]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# You do not have read access to the resolved table

You do not have read access to the resolved table.

Internal name: TABLE\_NOT\_READABLE.

Severity: Hard Error.

Reason: In record mode, the table chosen for the question is opted in for record-level analysis, but the user doesn't have read access to it, so its records aren't returned.

Action: Check the user roles against the table's read ACL rules. If the user should see these records, grant read access to the table. Otherwise, ask a question about a table the user can read. For more information, see [Configure record level analysis in AI Data Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/record-level-analysis.md).

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

