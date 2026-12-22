---
title: Track work orders on the Business Organization Support Portal
description: Enable your location staff to track work orders for their business locations using the Business Organization Support Portal \(BOSP\). It enables you to view and manage work orders, helping you track tasks and updates directly related to your specific locations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/track-work-orders-on-the-blsp.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use Business Organization Support Portal, Customer communication, Use, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Track work orders on the Business Organization Support Portal

Enable your location staff to track work orders for their business locations using the Business Organization Support Portal \(BOSP\). It enables you to view and manage work orders, helping you track tasks and updates directly related to your specific locations.

## Before you begin

Role required: admin, sn\_customerservice.service\_organization\_contributor, sn\_customerservice.svc\_location\_manager\_contributor, sn\_bus\_loc.location\_relationship\_manager, or sn\_customerservice.svc\_location\_manager

**Note:** To access the complete work order functionality, a sn\_fsm\_servicedesk\_agent role is added to the sn\_customerservice.service\_organization\_contributor role.

## About this task

Work orders are requests for off-site work. Users with the appropriate roles create the work orders and provide the necessary information needed for the work order tasks. These orders include information about the requested services, including customer names and addresses, the work locations, and any related configuration items. Each work order includes one or more tasks that contain specific details about the work to be performed, such as required agent skills or part requirements.

For more information about work orders, see [Manage work orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/c_ManageWorkOrders.md).

**Important:** Some table and field labels have been changed across recent releases. For a mapping of former labels to current labels, see [Service Model Foundation renamed Entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/renamed-entities.md).

## Procedure

1.  Navigate to **Home** &gt; **Your Information** &gt; **Business Locations**.

2.  On the Business Location Details page, select the business location that you want to track the work order for.

3.  From the list of work orders at your business location, select a work order number to view its details, including location, activity, and tasks.

    **Note:** External location contributors can't access the **Work Order Tasks** tab.


