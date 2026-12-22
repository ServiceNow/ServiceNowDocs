---
title: Enable Lightweight services by default
description: Set the system property that creates Dynamic and Tag-Based services as Lightweight services.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/enable-lightweight-services-by-default.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-10-21"
reading_time_minutes: 1
keywords: [service mapping, lightweight service, system property]
breadcrumb: [Lightweight Service Model, Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable Lightweight services by default

Set the system property that creates Dynamic and Tag-Based services as Lightweight services.

## Before you begin

-   Verify that your instance release supports the Lightweight Service Model, starting with the Brazil release or Australia Patch 7.
-   Verify that the Domain Separation plugin isn't active on your instance.

Role required: admin

## About this task

By default, Dynamic and Tag-Based services use the traditional model. When you set the **sn\_app\_service\_ext.sm.lightweight.by\_default** system property to `true`, these services are created as Lightweight.

For the services that the property affects, see [Service Mapping Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/sm-lightweight-service-model.md).

## Procedure

1.  In the navigation filter, enter `sys_properties_list.do`.

2.  Open the **sn\_app\_service\_ext.sm.lightweight.by\_default** property, set the value to `true`, and save the record.


## Result

Dynamic and Tag-Based services that you create are Lightweight services.

## What to do next

To create services with the traditional model again, set the value of the property to `false`.

