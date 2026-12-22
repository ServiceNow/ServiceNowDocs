---
title: RaptorDB Professional
description: RaptorDB Professional is a ServiceNow database tier that adds analytical processing to the transactional performance of RaptorDB Standard. A single engine runs both workload types on the same data, so you can report on and analyze operational records without exporting them to an external system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/raptordb-pro.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Explore, RaptorDB Professional, Extend ServiceNow AI Platform capabilities]
---

# RaptorDB Professional

RaptorDB Professional is a ServiceNow database tier that adds analytical processing to the transactional performance of RaptorDB Standard. A single engine runs both workload types on the same data, so you can report on and analyze operational records without exporting them to an external system.

RaptorDB Professional underpins ServiceNow core services, applications, and data.

**Note:** The roll-out of RaptorDB Professional is not tied to your organization's upgrade to Brazil. Contact your account team for more information.

## Licensing

Check your entitlements to determine whether you have access to RaptorDB Professional.

## Benefits

RaptorDB Professional adds capabilities that RaptorDB Standard does not provide: column-store indexing and parallel query processing for analytical queries on large tables, and support for shared, replicated, and self-hosted instance topologies. It is also the database tier required for Live Connect and Live Archive.

## Features

|Feature|Details|
|-------|-------|
|PostgreSQL foundation|Built on PostgreSQL with ServiceNow optimizations for ServiceNow AI Platform workloads.|
|Hybrid transactional-analytical processing \(HTAP\)|Runs transactional and analytical workloads simultaneously on a single engine, without maintaining a separate analytics system.|
|Optimized for ServiceNow workloads|Query performance optimized for ServiceNow AI Platform applications and workloads.|
|Enhanced analytics with built-in column store|Accelerates analytical queries through integrated columnar storage and parallel query processing. For more information, see [Create a table index](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateCustomIndex.md).|
|Advanced instance topology support|Supports complex deployment configurations across ServiceNow AI Platform instances, including shared and replicated topologies.|
|Support for self-hosted environments|Available for organizations running ServiceNow AI Platform in self-hosted deployments.|
|Live Connect|Available starting from Australia.|
|Live Archive|Available starting from Australia.|

## Verify your RaptorDB Professional migration

Column-store indexing is available only in RaptorDB Professional. To verify, check whether column-store indexing is enabled.

1.  Log in to the instance with the admin role.
2.  In a browser, go to `https://<instance-name>.service-now.com/xmlstats.do?include=database`, where *&lt;instance-name&gt;* is the name of your instance.
3.  Search the page for `<db.columnstore_index>`.
4.  Check the value of `db.columnstore_index`. If the value is `true`, the instance uses RaptorDB Professional.

## Assess performance after migration

To compare the performance of your instance across two periods, such as before and after the migration, run the script in the [RaptorDB Post-Migration: How to Compare Performance Metrics Between MariaDB and RaptorDB \[KB2045445\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2045445) article in the Now Support Knowledge Base. The script reports the average response time, processing time, and SQL time for each period.

Compare periods within the last 6 to 8 weeks. The script uses transaction log data, which is kept only for that long.

After your instance moves to RaptorDB Professional, you can add column-store indexes to large tables to speed up analytical queries. For more information, see [Create a table index](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateCustomIndex.md).

**Note:** Work with Now Support before you create indexes or make other performance changes.

