---
title: Activate the display of product catalog visuals
description: Turn on the display of product images shown in the product tiles of product catalogs by using the sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui system property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-activate-catalog-visuals.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate the display of product catalog visuals

Turn on the display of product images shown in the product tiles of product catalogs by using the sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui system property.

## Before you begin

The application scope must be set to Product Catalog Management Core. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

The **sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui** system property controls the images displayed in commercial product catalogs. This property doesn’t apply to service catalogs or product inventory catalogs.

## Procedure

1.  Navigate to **All** and in the filter enter `sys_properties.list`.

2.  Open the **sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui** system property.

3.  In the **Value** field, enter `true` to activate the display of product offering images in the product catalog.

4.  Select **Update**.

    The product offering visuals are loaded in the catalog. If a product offering doesn't have a visual, the text **Image not available** is presented in the product offering tile instead.


**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

