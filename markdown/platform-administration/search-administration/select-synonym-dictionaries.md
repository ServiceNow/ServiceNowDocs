---
title: Select synonym dictionaries for a table
description: Search administrators can specify one or more synonym dictionaries available to a particular table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/search-administration/select-synonym-dictionaries.html
release: brazil
product: Search Administration
classification: search-administration
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Zing can expand search results with synonyms, Zing text indexing and search engine, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Select synonym dictionaries for a table

Search administrators can specify one or more synonym dictionaries available to a particular table.

## Before you begin

Role required: ts\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Text Indexes**.

2.  Select the table for which you want to change search behavior.

    The system displays the Text index record for the table.

3.  Select the **Index Synonym Dictionaries** tab.

4.  Select **New**.

5.  Select a synonym dictionary in the **Synonym Dictionary** field on the **Index Synonym Dictionary** form.

6.  Select **Submit**.


## Result

Text searches on this table use the selected synonym dictionaries.

**Parent Topic:**[Zing can expand search results with synonyms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-administration/search-synonyms-expand-results.md)

**Related topics**  


[Enable search synonyms]()

[Create synonym dictionaries]()

[Disable synonyms for a table]()

[Debug synonym searches]()

