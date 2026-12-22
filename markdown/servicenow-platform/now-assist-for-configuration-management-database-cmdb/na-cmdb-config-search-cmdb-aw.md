---
title: Configure the Search CMDB agentic workflow
description: Review and configure the settings of the Search CMDB agentic workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-config-search-cmdb-aw.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Search the CMDB, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure the Search CMDB agentic workflow

Review and configure the settings of the Search CMDB agentic workflow.

## Before you begin

The **Index All Tables** and **Index Selected Table/s** actions require the ais\_admin role, which the sn\_query\_gen.admin role includes.

Role required: sn\_query\_gen.admin

## About this task

Query Generation skills activate automatically the first time you use an application that calls them.

## Procedure

1.  Navigate to **Query Generation** &gt; **Indexed Sources**.

2.  Open the **Query Generation Entity Source** record.

3.  Select **Index All Tables** or **Index Selected Table/s**.

    The Indexed Source History page appears with a message that the indexed source is queued for indexing.

4.  Repeat step 3 for the **Query Generation Dimension Source** record.


## What to do next

To monitor the progress of an indexing task, refresh the Indexed Source History page. When the **Ingestion State** field shows **indexed**, indexing is complete. If the field shows **cancelled** or **error**, indexing didn't complete successfully.

**Related topics**  


[Use ServiceNow Otto to search the CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-awf-search.md)

