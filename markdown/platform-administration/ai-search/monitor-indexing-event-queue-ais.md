---
title: Monitor the AI Search indexing event queue
description: Review events in the AI Search indexing queue.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/monitor-indexing-event-queue-ais.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 4
breadcrumb: [AI Search logging and debugging, Administer, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Monitor the AI Search indexing event queue

Review events in the AI Search indexing queue.

## Before you begin

Role required: admin

## About this task

AI Search adds an index event to the ais\_index event queue in the Event \[sysevent\] table for each change to an indexed source record. The AIS Index Event Processor scheduled job processes these events.

About every five minutes, AI Search records the queue size and the number of processed events in the AI Search Index Events stats \[ais\_index\_queue\_stats\] table. If the queue keeps growing while few or no events are processed, index updates are delayed and search results might not reflect recent record changes.

To find the tables and fields that generate the most events, review ais\_index queue events in the Events \[sysevent\] table.

## Procedure

1.  Navigate to **All** &gt; **System Logs** &gt; **Events**.

    The Events \[sysevent\] table list view appears.

2.  In the filter for the **Queue** field, enter value `=ais_index` and press Enter.

3.  Right-click or long-press the **Table** column label and select **Group By Table** from the context menu.

    The grouped record count for a table shows how many indexing queue events exist for that table. Tables with higher row counts add more events to the ais\_index event queue.

4.  Expand the group for a table to display and analyze individual event records for that table.

    In each ais\_index queue event record, the **Parm1** field value shows the table fields that were indexed as part of the event. The **Parm2** field value shows the action \(insert, update, or delete\) that triggered the indexing event. The **State** field value shows whether the event is ready \(awaiting processing\) or processed \(complete\),

    If the **Parm1** field values for a table's indexing events include fields that users don't search, consider excluding those fields from indexing. This reduces the load on the indexer and helps keep the queue size down. To exclude a field from indexing, create a **no\_text\_index** field setting for it in its indexed source. For details on the **no\_text\_index** field setting, see [List of AI Search indexed source field settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/field-settings-list-ais.md).

    You can review the high-churn field audit to identify frequently updated fields that may be candidates for exclusion. To learn about high-churn field auditing, see [High-churn field detection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/high-churn-field-detection-ais.md).

    If you see the ais\_index event queue for one or more tables continue to grow indefinitely while no events are processed, create a Customer Service and Support case at [https://support.servicenow.com/now?draw=case](https://support.servicenow.com/now?draw=case).

5.  To halt creation of new ais\_index queue events for a table during a severe backlog, set its indexed source to inactive.

    1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources**.

    2.  Edit the record for the indexed source that specifies the affected table in its **Source** field value.

        For example, to halt creation of new ais\_index queue events for the kb\_knowledge table, edit the Knowledge Table indexed source record with `Knowledge [kb_knowledge]` specified as its **Source** field value.

    3.  On the Indexed Source form, clear the **Active** option.

    4.  Select **Update**.

        The system stops creating new ais\_index queue events for the indexed source's table. Search results for the table are no longer updated.

6.  To restart creation of new ais\_index queue events for a table once a backlog is processed, reactivate its indexed source.

    1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources** and edit the record for the table's indexed source.

    2.  On the Indexed Source form, select the indexed source's **Active** option and select **Update**.

        The system begins creating new ais\_index queue events for the indexed source's table. Changes to source records made while the indexed source was inactive aren't reflected in search results until you reindex the indexed source.

    3.  Reindex content for the reactivated indexed source.

        For details on this procedure, see [Perform a full table index or reindex for a single AI Search indexed source](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/index-single-source-ais.md).


## What to do next

For more details on monitoring the ais\_index event queue, see [KB2316618](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2316618) on the Now Support site.

**Parent Topic:**[AI Search logging and debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/logging-debugging-ais.md)

