---
title: Schedule a CMDB 360 query for a report
description: Set up a schedule to regularly query for CMDB 360 data. Use scheduled queries to provide CMDB 360 data to reports you create, which can provide insight into how discovery sources populate the CMDB and the reliability of those discovery sources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/workspc-mltsrc-query-schedule.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [CMDB 360 experience in a workspace, CMDB 360, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Schedule a CMDB 360 query for a report

Set up a schedule to regularly query for CMDB 360 data. Use scheduled queries to provide CMDB 360 data to reports you create, which can provide insight into how discovery sources populate the CMDB and the reliability of those discovery sources.

## Before you begin

Ensure that you run the CMDB 360 query at least once.

Role required: sn\_cmdb\_user and either cmdb\_ms\_admin or cmdb\_ms\_editor.

## Procedure

1.  Navigate to **Workspaces** &gt; **CMDB Workspace** &gt; **Insights**. In the Insights page navigation panel, select **CMDB 360**.

2.  On the Saved queries tile, create or access a CMDB 360 query.

    If you created a new query, you must run the query at least once before you can select **Create Schedule** on the query results page.

3.  Select **Schedule query** on the Results Layout page of the query.

    To create a schedule for the Compare attributes values query, select **Schedule query** on the Discovery Sources page.

4.  Specify a **Run** frequency and time you want to schedule the query to run.

    When you select Weekly or Monthly, you must also select a day of the week or calendar day, respectively.

5.  Select **Save**.


## What to do next

Create a CMDB 360 report to integrate CMDB 360 query results with platform [Reporting capabilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting-landing-page.md). Each run of the query automatically updates the generated report.

**Related topics**  


[Create a Get Records query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/workspc-mltsrc-query-get-records.md)

[Create a Find Gap query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/workspc-mltsrc-query-find-gap.md)

[Create a Compare Attribute Values query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/workspc-mltsrc-query-comp-attr-value.md)

