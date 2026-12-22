---
title: Restrict filters and breadcrumbs with fixed queries
description: In the record list view, users can navigate to different subsets of a table using breadcrumbs and filters. You can limit access to parts of the table by restricting active links in breadcrumbs or by suppressing breadcrumbs and filters for specific roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/list-administration/t\_RestrictBreadcrmbsWFixedQueries.html
release: brazil
product: List Administration
classification: list-administration
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Administer, List administration, Forms, fields, and lists, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Restrict filters and breadcrumbs with fixed queries

In the record list view, users can navigate to different subsets of a table using breadcrumbs and filters. You can limit access to parts of the table by restricting active links in breadcrumbs or by suppressing breadcrumbs and filters for specific roles.

## Before you begin

Role required: admin

## About this task

A breadcrumb option enables an administrator to control the base view of a record list presented to users. By adding a fixed query to the argument for a module, an administrator can prevent users from expanding their view past a specified starting point. The argument for this fixed query is written as **&amp;sysparm\_fixed\_query=active=true**. A use case for this query is to prevent users from using the breadcrumbs to switch a list of open incidents to a list of all incidents. When users select **Incident** &gt; **Open**, they are limited to viewing and filtering a list of open \(active=true\) incidents.

**Note:** Creating a new ACL allows all users to save filters by default. This overrides any custom ACLs in place if administrators are restricting filter access. The ACL gives all users access to the User field by default, and access to the Group field only if users have the filter\_group role and are in the currently selected group.

## Procedure

1.  Point to the application menu that contains the module to edit and select the edit application \(pencil\) icon.

    To open the module directly, point to the module and select the edit module \(pencil\) icon.

2.  Select the module to edit.

    For example, select **Open**.

3.  In the **Link Type** section of the Module form, select **List of Records** for the **Link type**.

4.  Delete the **Active is true** filter, if present.

5.  Add `&sysparm_fixed_query=active=true` to the **Arguments** field and update the record.


