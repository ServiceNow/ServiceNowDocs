---
title: Enable specification version updates in change orders
description: Verify that change orders can move product inventory to a newer specification version, so that the change orders that the upgrade inventory job creates can be processed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-configure-specification-version-update.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Inventory upgrades to a new specification version, Specification versioning, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable specification version updates in change orders

Verify that change orders can move product inventory to a newer specification version, so that the change orders that the upgrade inventory job creates can be processed.

## Before you begin

The application scope must be set to Order Management. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

To let change orders update the specification version of product inventory, set the **sn\_ind\_tmt\_orm.allowSpecVersionUpdateInChangeOrder** system property to `true`.

The property is set to true by default. The upgrade inventory job creates change orders that move product inventory to a newer specification version. If the property is set to false, those change orders aren't processed. The property doesn't control whether the **Upgrade inventory** button appears.

## Procedure

1.  Navigate to **All** and enter `sys_properties.list` in the navigation filter.

2.  In the **System Properties** list, search for `sn_ind_tmt_orm.allowSpecVersionUpdateInChangeOrder` then select to open the system property.

3.  In the **Value** field, make sure that the value is **true**.

4.  Select **Update**.

    Change orders, including the ones that the upgrade inventory job creates, can move product inventory to a newer specification version.


**Parent Topic:**[Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

