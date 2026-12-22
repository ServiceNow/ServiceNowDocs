---
title: Add Service Locations functionality to a work order catalog item in the Customer Service Portal
description: Add Service Locations functionality to a work order or work order task catalog item to enable the ability to add a location on demand.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/configure-service-location-record-producer.html
release: brazil
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Service locations]
breadcrumb: [Service Locations, Set up workforce, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add Service Locations functionality to a work order catalog item in the Customer Service Portal

Add Service Locations functionality to a work order or work order task catalog item to enable the ability to add a location on demand.

## Before you begin

Role required: catalog\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Catalog Definitions** &gt; **Record Producers**.

2.  Select the record producer for the catalog item for which you want to include the ability to add ad hoc service locations.

3.  In the Variable Sets related list, click **Edit**.

4.  Move **sn\_service\_location\_variable\_set** to the Variable Sets list.

5.  Click **Save**.


## Result

Ad hoc locations can now be included in the modified workAd-hoc locations can be included in the modified work order or work order task catalog item.

## What to do next

[Set the limit of maximum service locations added per day](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/workforce-optimization-for-field-service/set-max-locations-limit.md)

