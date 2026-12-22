---
title: Perform a full table index or reindex for multiple AI Search indexed sources
description: Make content from multiple internal indexed sources searchable by performing a full table index. This procedure indexes existing records from the source tables and any child tables configured for indexing. You can manually reindex content from internal indexed sources by repeating this procedure.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/index-multiple-sources-ais.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Indexing content from indexed sources, Indexed sources, Configure, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Perform a full table index or reindex for multiple AI Search indexed sources

Make content from multiple internal indexed sources searchable by performing a full table index. This procedure indexes existing records from the source tables and any child tables configured for indexing. You can manually reindex content from internal indexed sources by repeating this procedure.

## Before you begin

Your indexed sources must be active and internal \(referring to ServiceNow AI Platform® tables\). To index content from indexed sources for external documents, see [Indexing and searching external content in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/external-content-ais.md).

Role required: ais\_admin

## About this task

After you define an indexed source, AI Search begins automatically indexing to reflect changes to records in the selected source table and its specified child tables. The results of all record create, update, and delete operations in these tables are reflected in the search index. AI Search doesn't index content from unmodified records in these tables until you perform a full table index.

Use this procedure to index searchable content from existing records in indexed sources, or to manually reindex content for indexed sources that have already been indexed.

**Note:** Each full table index adds events to the ais\_index event queue, one event for each batch of 10,000 records found on the table. After an indexing task starts, you can't cancel or pause it. Don't start more than one indexing task for the same indexed source, because simultaneous tasks slow event processing. If the ais\_index event queue already has a backlog, the indexing task starts after earlier events are processed.

If an indexed source contains unindexed records, the Indexed Sources list displays an informational message and marks the new source with an alert triangle icon \[Omitted image "icon-alert-triangle.png"\] Alt text:. A similar informational message appears on the Indexed Source form. Make sure to perform a full table index for each indexed source that displays the alert triangle icon.

## Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources**.

2.  Select the indexed sources with content that you want to make searchable.

    To select all indexed sources on the page, follow the instructions for your list version in [Perform actions on selected items in a list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/configure-use-list-functions.md).

3.  In the **Actions on selected rows…** menu, select **Index All Tables**.

    The Indexed Source History page for the last selected index appears. A message reports that AI Search has queued an indexing task for the indexed source.

4.  Refresh the Indexed Source History form page to monitor the progress of the indexing task.

    When the task completes, the **Ingestion State** field shows **indexed**.

5.  To return to the list of indexed sources, select the back icon \[Omitted image "FormBackUI15.png"\] Alt text:.


## Result

AI Search indexes content from existing records in the indexed sources. Indexing continues on a scheduled basis. You don't need to repeat this task for the indexed sources unless you want to reindex their content before the next scheduled indexing run.

## What to do next

Define search sources to make searchable content from indexed sources available in user search experiences. For details on creating search sources, see [Create a search source for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/create-search-source-ais.md).

**Parent Topic:**[Indexing content from AI Search indexed sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/indexing-content-ais.md)

