---
title: Configure UI actions in the Now Mobile Agent application
description: Enable or disable the desired UI actions on the mobile device to minimize the load on the mobile resources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/mobile-experience-for-field-service-management-glide-family/configure-ui-actions-mobile.html
release: brazil
product: Mobile Experience for Field Service Management \(Glide Family\)
classification: mobile-experience-for-field-service-management-glide-family
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the Now Mobile Agent application, Setting up Field Service Mobile Agent, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure UI actions in the Now Mobile Agent application

Enable or disable the desired UI actions on the mobile device to minimize the load on the mobile resources.

## Before you begin

Role required: admin

## Procedure

1.  In the desktop application navigator, enter `sys_sg_button_instance.list and press **Enter**`.

2.  Set the filter condition on the **Function Instances** form to **\[Application\] \[is\] \[Field Service Mobile\]**.

3.  Right-click the **Function** field and select **Group**.

4.  Set the **Active** field to **false** for the buttons you want to disable in the Field Service mobile interface.


