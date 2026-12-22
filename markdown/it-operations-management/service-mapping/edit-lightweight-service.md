---
title: Edit a Lightweight service
description: Change the details, depth, or tags of a Lightweight service in Common Service Data Model \(CSDM\) and update its map.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/edit-lightweight-service.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-10-21"
reading_time_minutes: 1
keywords: [service mapping, lightweight service, edit service]
breadcrumb: [Lightweight Service Model, Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Edit a Lightweight service

Change the details, depth, or tags of a Lightweight service in Common Service Data Model \(CSDM\) and update its map.

## Before you begin

Role required: app\_service\_admin

## About this task

A Lightweight service stays Lightweight when you edit it. The map also updates automatically within a few minutes when CIs, relations, or tags change. For more information about how Lightweight services store and update topology data, see [Service Mapping Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/sm-lightweight-service-model.md).

## Procedure

1.  Navigate to **CSDM** &gt; **Manage Technology Management Services** &gt; **Service Instance**.

2.  Open the Lightweight service.

3.  Change the details of the service.

    1.  On the **Provide Basic Details** step, change the name, short description, owner, or operational status of the service.

    2.  Select **Next**.

4.  Change the population settings of the service.

    1.  On the **Populate the Application Service** step, select the card of the service population method.

    2.  In the **Choose a Method** dialog box, change the settings of the method.

        |Service type|Action|
        |------------|------|
        |Dynamic|Change the **Levels** value.|
        |Tag-Based|Change the **Tag Key** and **Value** pairs. To add or remove a pair, use the **Add tag key value** and **Remove tag key value** icons.|

    3.  Select **Save**.

5.  Select **Update**.

    The service instance is updated. For a Tag-Based service, the tag changes also update the map. For a Dynamic service, the map updates after you recalculate the service.


## Result

The service is still Lightweight and the map of a Tag-Based service reflects the changes.

## What to do next

For a Dynamic service, recalculate the service to update its map.

1.  In the navigation filter, enter `cmdb_ci_service_calculated_list.do`.
2.  In the **Calculated Application Services** list, open the Dynamic service.
3.  In the **Related Links** section of the service record, select **Recalculate Service**.

