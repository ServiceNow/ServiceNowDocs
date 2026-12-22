---
title: Customize fields for mapping location
description: Customize ad-hoc fields for setting location appropriate location for work orders pr work order tasksCustomize ad-hoc fields to set appropriate location for work orders or work order tasks when you add location using map interface.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/customize-fields-for-mapping-location.html
release: brazil
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Service Locations, Set up workforce, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customize fields for mapping location

Customize ad-hoc fields for setting location appropriate location for work orders pr work order tasksCustomize ad-hoc fields to set appropriate location for work orders or work order tasks when you add location using map interface.

## Before you begin

Role required: wm\_admin

## About this task

You can customize the fields for a location that is added through map interface. This allows you to create and use locations more accurately for work orders.

For example, you can customize the location to add additional fields like **Sub-locality** or **Street 2** and map them appropriately with the location returned by map interface like Google map interface.

## Procedure

1.  Navigate to **All**, type `sys_ux_client_script_include.list`, and press Enter.

2.  From the UX Client Script Includes list, select `ResponseHandlerServiceLocation` client script include.

3.  On the UX Client Script Include form, edit the **Script** field to modify the script.

4.  Select **Update**.


## Result

The location table and records will be updated as peraccording to the customized location.

## What to do next

[Add Service Locations functionality to a work order catalog item in the Customer Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/workforce-optimization-for-field-service/configure-service-location-record-producer.md)

**Related topics**  


[Field Service with Service Locations Support components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/service-locations-components.md)

[Assign ad-hoc Service Locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/field-service-with-service-locations.md)

