---
title: Source type life cycle management
description: Health Log Analytics \(HLA\) automatically deletes source types that are no longer needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-source-type-cleanup.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [ServiceNow, Health Log Analytics, HLA, source type, cleanup, rules, thresholds]
breadcrumb: [Administer HLA, Configuring, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Source type life cycle management

Health Log Analytics \(HLA\) automatically deletes source types that are no longer needed.

When a data input is deleted, HLA deletes its default source type and all related entries in other tables along with it.

These cleanups prevent leftover source types from accumulating in the Source Type table and make it easier to find the records you need when debugging. You can turn this off. For more information, see [Turn off automatic source type deletion in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-disable.md).

## What HLA removes with a source type

When a source type is deleted, HLA does the following:

-   Deletes the source type's property records in the `sn_occ_st_property` table.
-   Removes the source type from the excluded source types of lexical keywords in the sn\_occ\_lexical\_keywords table. The other excluded source types of the keyword stay unchanged.
-   Removes the source type from the source types of content packs in the sn\_occ\_content\_pack table.
-   Keeps log sources in the sn\_occ\_sources table that referred to the source type, but clears their source type reference so the log source can stream again under a different source type.

## Source types HLA doesn't delete automatically

When you delete a data input, HLA deletes only its default source type. It keeps the following source types:

-   The fallback source type of the data input.
-   Source types that the system created because the raw log field of the data input identified them.

HLA doesn't delete a source type automatically in any of the following cases:

-   A content pack contains the source type. Content pack source types are shipped configuration, so no automatic rule deletes them.
-   Another data input still uses the source type. Deleting a data input never deletes a source type that remains mapped to a different data input.

## Audit log

For every automatic deletion, HLA writes an audit log line that names the data input, the deleted source type, and the reason that it qualified for deletion.

-   **[Turn off automatic source type deletion in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-disable.md)**  
By default, Health Log Analytics deletes a data input's default source type when you delete the data input. Turn this off if you want to keep those source types instead.

**Parent Topic:**[Administering Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-administer.md)

**Related topics**  


[Turn off automatic source type deletion in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-disable.md)

[Source type cleanup rules in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-rules.md)

