---
title: Enable AI Search in product catalog
description: Use the sn\_prd\_pm.enable\_ai\_search\_in\_catalog property to enable AI Search in the product catalog interface for Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/enable-ai-search-catalog.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [AI Search for product catalog, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable AI Search in product catalog

Use the sn\_prd\_pm.enable\_ai\_search\_in\_catalog property to enable AI Search in the product catalog interface for Sales Customer Relationship Management.

## Before you begin

The application scope must be set to Product Catalog Management Core. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

The **sn\_prd\_pm.enable\_ai\_search\_in\_catalog** system property checks that the Product Offering \[sn\_prd\_pm\_product\_offering\] and the Product Specification \[sn\_prd\_pm\_product\_specification\] tables are indexed for use in AI Search. This property also verifies that the AI Search plugin is installed. If you're upgrading from an earlier release, use this property to enable AI Search.

## Procedure

1.  Navigate to **All** and in the filter enter `sys_properties.list`.

2.  Open the **sn\_prd\_pm.enable\_ai\_search\_in\_catalog** system property.

3.  Set the property value for enabling AI Search in the **Value** field.

    -   Enter `true` to enable AI Search.
    -   Enter `false` to suppress AI Search if it's currently enabled. If this property is set to `false`, the simple keyword search feature is used in the product catalog interface.
4.  Select **Update**.

    If you enable this property, AI Search features are available in the product catalog interface.


**Parent Topic:**[Configuring AI Search for the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-ai-search-prod-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

