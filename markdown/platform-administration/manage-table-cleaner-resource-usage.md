---
title: Manage table cleaner resource usage
description: Control the system resources used table cleaner by updating the table cleaner job.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/manage-table-cleaner-resource-usage.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Deleting older or unwanted records in Core UI, Manage data growth in Core UI, Data Management, Tables and data, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Manage table cleaner resource usage

Control the system resources used table cleaner by updating the table cleaner job.

## Before you begin

Role required: admin

## About this task

By default, the table cleaner job runs asynchronously with multiple producer threads creating chunks of records for deletion and multiple consumer threads processing the chunks and deleting records.

You can mitigate the impact to system performance by starting a table cleaner run using a smaller dataset, checking resource usage as it runs, and then adjusting the number of producer and consumer threads as necessary to complete the job with minimal impact to your users.

## Procedure

1.  Open the DMJobs \[sys\_dm\_job\] table by entering `sys_dm_job.list` in the filter navigator.

2.  Select the DMTableCleaner job record.

3.  Contact ServiceNow Support to change the number of producers or consumers devoted to creating or deleting chunks of records.

4.  Select **Update**.


## Result

Table cleaner begins the next run using the updated DMTableCleaner job configuration.

## What to do next

Check the status of the next table cleaner run by checking the values in the Chunks Errored column in the DMJob Runs \[sys\_dm\_run\] table. If a problem occurs, determine whether the issue occurred in all chunks or a single chunk. View the status of the individual chunks in the DMJob Chunks \[sys\_dm\_chunk\] table by checking the values in the Message and State columns.

**Parent Topic:**[Deleting older or unwanted records in Core UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/deleting-older-records.md)

