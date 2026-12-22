---
title: Prepare Live Archive for production
description: Plan your production go-live of Live Archive with ServiceNow, and prepare your instance by reviewing customizations and archived records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/prepare-live-archive-production.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [Live Archive production readiness]
breadcrumb: [Configure, Data Management, Tables and data, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Prepare Live Archive for production

Plan your production go-live of Live Archive with ServiceNow, and prepare your instance by reviewing customizations and archived records.

## Before you begin

Before you install Live Archive on a production instance, open a support case. ServiceNow works with you on the installation, including manual steps that protect the stability of your instance and its database. It also helps protect it from slow queries against archived tables.

Role required: admin

## About this task

Archive tables use the `ar_` prefix. Review business rules, script includes, scheduled scripts, UI actions, and scoped applications for references to archive tables. A script that queries an `ar_` table without a selective filter can run long enough to time out and consume database resources. For example, a REST endpoint that reads an entire archived table. ServiceNow can also identify queries against archive tables from your instance's query history.

## Procedure

1.  Confirm that Archive Log \[sys\_archive\_log\] entries exist for the records that you have archived.

    **Warning:** Restore depends on Archive Log entries. Don't delete them.

    1.  Navigate to **All** &gt; **System Archiving** &gt; **Archive Log**.

    2.  In the **To table** column, search for the archive table, such as `ar_incident`.

    3.  Confirm that the list shows entries for the records that you archived.

        Each entry shows the source table in the **From table** column and the record number in the **Display value** column. A date in the **Restored** column means that the record was restored.


## Result

Your customizations and restore path are reviewed, and ServiceNow can plan your production go-live with you.

**Parent Topic:**[Configuring Data Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/configuring-data-management.md)

