---
title: Change the principal class selection limit
description: Edit the Scope Limit field of the Data Foundations content template record to control how many principal classes a selection can include.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-df-change-scope-limit.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 1
keywords: [principal class selection limit, Scope Limit field, sn\_cmdb\_advisor\_content\_template, principal class limit exceeded, Data Foundations advisor scope]
breadcrumb: [About principal classes, Use Data Foundations advisor, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Change the principal class selection limit

Edit the **Scope Limit** field of the Data Foundations content template record to control how many principal classes a selection can include.

## Before you begin

Role required: sn\_cmdb\_admin

## About this task

The default limit is 200 principal classes. When a selection exceeds the limit, the selection dialog box displays a message indicating that the limit is exceeded. The message also states the maximum number of options that you can select.

## Procedure

1.  In the navigation filter, enter `sn_cmdb_advisor_content_template.list` and press the Enter key.

2.  Open the record that has Data Foundations in the **Product** field.

3.  In the **Scope Limit** field, enter the maximum number of principal classes to allow.

    If the field is empty, CMDB success advisor uses the default limit of 200.

    Increasing the value might affect performance.

4.  Select **Update**.


## Result

The new limit applies the next time the CMDB success advisor page loads.

## What to do next

Reload the page if it is already open.

**Related topics**  


[Manage principal classes in the Data Foundations advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-df-manage-scope.md)

