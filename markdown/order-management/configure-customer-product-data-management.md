---
title: Configure customer product data management
description: Use the sn\_ind\_tmt\_orm.enable\_prod\_invt\_for\_order\_management system property to create sold products or product inventory records after an order is completed and fulfilled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-customer-product-data-management.html
release: brazil
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 1
breadcrumb: [Configure order fulfillment, Order management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure customer product data management

Use the sn\_ind\_tmt\_orm.enable\_prod\_invt\_for\_order\_management system property to create sold products or product inventory records after an order is completed and fulfilled.

## Before you begin

The application scope must be set to Order Management. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

The following table lists the values that you can set for the sn\_ind\_tmt\_orm.enable\_prod\_invt\_for\_order\_management system property depending on whether you want to create an entry in the Sold Products \[sn\_install\_base\_sold\_product\] table or Product Inventory \[sn\_prd\_invt\_product\_inventory\] table after an order is fulfilled.

|Value|Description|
|-----|-----------|
|True|Create a record in the Product Inventory \[sn\_prd\_invt\_product\_inventory\] table. This is the default setting.|
|False|Create a record in the Sold Products \[sn\_install\_base\_sold\_product\] table.|

**Note:** You can choose to create either sold products or product inventory records, but not both.

## Procedure

1.  Log in to the ServiceNow instance.

2.  Navigate to **All** and enter `sys_metadata.list` in the navigation filter.

3.  On the Application Files list view, search and select the `sn_ind_tmt_orm.enable_prod_invt_for_order_management` property from the Display name column.

4.  On the System Property form, specify a value in the **Value** depending on how you want to create inventory records.

5.  Select **Update**.


**Parent Topic:**[Configure order fulfillment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-order-fulfillment.md)

**Related topics**  


[Creation of sold product and product inventory records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-sold-product-creation.md)

[Managing post-fulfillment order changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/managing-orders.md)

[Product data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/product-data.md)

