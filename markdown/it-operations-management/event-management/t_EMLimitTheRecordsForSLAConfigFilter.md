---
title: Limit the records for the SLA configuration filter
description: If too many records are returned by the SLA configuration filter, you can add a property to set the maximum number of records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/t\_EMLimitTheRecordsForSLAConfigFilter.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create an SLA configuration for CIs, SLAs for application services and CIs, Manage and monitor alerts, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Limit the records for the SLA configuration filter

If too many records are returned by the SLA configuration filter, you can add a property to set the maximum number of records.

## Before you begin

Role required: evt\_mgmt\_admin

## About this task

By default, the size of dynamic CI group records is limited to 10,000 elements. Exceeding this limit can affect system stability. If the filter configuration for a specified dynamic CI group returns too many records, you can limit the number of records. Set the value of the sa.qbs.max\_num\_of\_cis property to limit the returned records. For more information, see [Create a Dynamic CI Group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/create-it-services.md).

## Procedure

1.  Enter `sys_properties.list` in the application navigator.

2.  Add the following property:

    **sa.qbs.max\_num\_of\_cis**

3.  Set the value to an integer that represents the maximum number of records to return.


**Parent Topic:**[Create an SLA configuration for CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/t_EMCreateAnSLAConfiguration.md)

