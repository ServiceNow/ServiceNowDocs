---
title: Exclude a table from cloning
description: Exclude a table to create an empty but usable table on the target instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/t\_ExcludeATableFromCloning.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Instance Clone, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Exclude a table from cloning

Exclude a table to create an empty but usable table on the target instance.

## Before you begin

Role required: clone\_admin

For information on excluding a table from cloning, see [General guidelines for excluding a table from cloning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/clone-exclusions-guidelines.md).

## Procedure

1.  Navigate to **All** &gt; **Clone Admin Console** &gt; **Clone Home**.

2.  Select the **Configuration** tab.

3.  Select **Exclusions**.

4.  Select **New**.

5.  Enter the table **Name**.

    **Note:** Entering a parent table results in the clone process also excluding its child tables. For example, excluding the task table would also exclude the Change, Incident, and Problem tables.

6.  Select **Save**.


