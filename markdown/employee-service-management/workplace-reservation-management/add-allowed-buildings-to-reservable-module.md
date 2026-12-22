---
title: Add workplace locations to a reservable module
description: Configure workplace locations that must be available to users for reservation when they select a reservable module. Restrict the usage of a workplace by adding only those workplaces that are can be reserved.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-reservation-management/add-allowed-buildings-to-reservable-module.html
release: brazil
product: Workplace Reservation Management
classification: workplace-reservation-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure a reservable module, Configure, Workplace Reservation Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add workplace locations to a reservable module

Configure workplace locations that must be available to users for reservation when they select a reservable module. Restrict the usage of a workplace by adding only those workplaces that are can be reserved.

## Before you begin

Role required: sn\_wsd\_rsv.admin

## About this task

Add workplace locations to a reservable module so that employees can access only those workplaces while making a reservation. By default, there are no workplace locations added to a reservable module.

## Procedure

1.  Navigate to **All** &gt; **Workplace Reservation Management** &gt; **Administration** &gt; **Reservable Module**.

2.  Select the reservable module to which you want to add workplace locations.

3.  On the form, scroll down to the Workplace Locations related list.

4.  Click **Edit...**.

5.  On the Edit members form, set the filter option **Active** to **True**.

6.  Select the workplace locations by doing the following:

    1.  Select the workplace location from the **Collection** column on the left.

    2.  Move the selection to the **Workplace Locations List** column on the right.

        To move the location, use the add/remove icon \(\[Omitted image "add-remove-icon.png"\] Alt text: Add remove time slot icon\).

    3.  Click **Save**.


## Result

The workplace locations are added to the reservable module. When an employee selects the reservable module to make a reservation, only the configured workplace locations are displayed.

**Parent Topic:**[Configure a reservable module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-reservation-management/config-reservable-module.md)

