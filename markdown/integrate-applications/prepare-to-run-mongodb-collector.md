---
title: Prepare to run the MongoDB collector
description: Create a MongoDB user and configure authentication before running the collector.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/prepare-to-run-mongodb-collector.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [MongoDB metadata collector, Configuring metadata collectors, Data Catalog, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Prepare to run the MongoDB collector

Create a MongoDB user and configure authentication before running the collector.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **MongoDB Project properties** &gt; **Database Access**.

2.  Select **Add new database user**.

3.  Select an authentication method:

    -   User-password \(SCRAM\) authentication
    -   X.509 authentication
    -   AWS authentication
4.  Configure user permissions.

    -   For built-in roles: Assign the Read any database role.
    -   For specific privileges: Assign Read permission for every database that you want to collect.

**Parent Topic:**[MongoDB metadata collector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/mongodb-metadata-collector.md)

