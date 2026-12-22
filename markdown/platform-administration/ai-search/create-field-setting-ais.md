---
title: Create a field setting for an AI Search indexed source
description: Define an indexed source field setting to configure AI Search content indexing behavior for a specific field on source table records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/create-field-setting-ais.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Field settings, Indexed sources, Configure, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Create a field setting for an AI Search indexed source

Define an indexed source field setting to configure AI Search content indexing behavior for a specific field on source table records.

## Before you begin

Role required: ais\_admin

## About this task

For details on available field settings and values, see [List of AI Search indexed source field settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/field-settings-list-ais.md).

## Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources**.

2.  Open the indexed source that you want to define a field setting for.

3.  In the Field Settings &amp; Mapping related list, select **New**.

4.  On [the Field Setting form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/field-setting-form-ais.md), fill in the fields.

5.  Select **Submit**.


## Result

The new field setting appears in the Field Settings &amp; Mapping related list.

## What to do next

The new field setting takes effect for future updates to the specified field on the indexed source table. To apply the new field setting to previously indexed records, perform a full table reindex for the indexed source. For details on this procedure, see [Perform a full table index or reindex for a single AI Search indexed source](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/index-single-source-ais.md).

A **no\_text\_index** field setting stops updates to the specified field from creating new index events as soon as you submit it. To remove the field's existing values from the AI Search index, reindex the indexed source. For large source tables, reindex one indexed source at a time during off-peak hours.

**Parent Topic:**[Field settings for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/field-settings-ais.md)

