---
title: Configurations are invalid
description: Configurations are invalid
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/invalid-configurations.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [Query Generation, error message, INVALID\_CONFIGURATIONS]
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configurations are invalid

Configurations are invalid

Internal name: INVALID\_CONFIGURATIONS.

Severity: Hard Error.

Reason: The table, view, or indicator configuration is invalid, or the indicator was not found or is unavailable.

Action: Check the table, view, or indicator name, and confirm that the indicator is available on this instance.

**Note:**

This error is the fallback for any other data-fetch error. Also check the logs of the application that called Query Generation. For example, if the query was originally in an AI Data Explorer exploration, check the AI Data Explorer logs on the PAAI Canvas logs \[paai\_canvas\_log\] table.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/query-gen-error-messages.md)

