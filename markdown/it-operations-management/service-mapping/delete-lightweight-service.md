---
title: Delete a Lightweight service
description: Remove a Lightweight service and its configuration records from the instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/delete-lightweight-service.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-10-21"
reading_time_minutes: 1
keywords: [service mapping, lightweight service, delete service]
breadcrumb: [Lightweight Service Model, Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Delete a Lightweight service

Remove a Lightweight service and its configuration records from the instance.

## Before you begin

Role required: app\_service\_admin

## About this task

A Lightweight service stores only the current service topology. For more information, see [Service Mapping Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/sm-lightweight-service-model.md).

## Procedure

1.  Navigate to **CSDM** &gt; **Manage Technology Management Services** &gt; **Service Instance**.

2.  Open the Lightweight service that you want to delete.

3.  Select **Delete**.

4.  In the **Delete Service** dialog box, select **Delete**.


## Result

The system removes the service and its Lightweight configuration records, and the service doesn't reappear. Other services that share the same CIs or tags continue to update.

