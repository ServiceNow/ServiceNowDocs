---
title: Disable migration of single dashboards
description: Hide the banner on individual dashboards that enables owners to migrate dashboards that they own.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/data-migration-disable-single-migr.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [single dashboard migration]
breadcrumb: [Platform Analytics Migration Center, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Disable migration of single dashboards

Hide the banner on individual dashboards that enables owners to migrate dashboards that they own.

## Before you begin

Role required: admin.

## About this task

Add a system property to prevent users from migrating their own dashboards.

## Procedure

1.  Navigate to **sys\_properties.list**.

2.  Add the system property **com.glide.par.coreui\_single\_migration.enabled** if it does not already exist.

    For more information, see [Available system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_AvailableSystemProperties.md).

3.  Set **com.glide.par.coreui\_single\_migration.enabled** to `false`.


## Result

The banner with the button to convert individual dashboards from Core UI to Next Experience is hidden.

