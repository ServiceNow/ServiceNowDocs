---
title: Add Code field values to catalog entities
description: Add the Code field values for the main product catalog entities. The system uses this field as a way to identify catalog entities uniquely and to determine whether the Code field values for an export catalog entity are to be inserted or updated in the target instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/run-fix-script-sched-job-export.html
release: brazil
topic_type: task
last_updated: "2026-11-16"
reading_time_minutes: 2
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add Code field values to catalog entities

Add the Code field values for the main product catalog entities. The system uses this field as a way to identify catalog entities uniquely and to determine whether the Code field values for an export catalog entity are to be inserted or updated in the target instance.

## Before you begin

Role required: admin

## About this task

The Code values for product catalog entities are system-generated values based on the catalog entity name, such as the name of a product offering. If the Code field values for the main catalog entities are empty, run certain on-demand scheduled jobs and fix scripts to add the Code field values for the main product catalog entities.

Both the scheduled jobs and fix scripts add the Code field values for the catalog entities.

## Procedure

1.  On the source instance, navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  Set the application scope to Product Catalog Management Core using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

3.  Run the following jobs by selecting the job name, and then selecting **Execute Now**.

    1.  **Migrate prod chars values to char options**
    2.  **Schedule job to modify code field on characteristic records that contain special characters**
    3.  **Schedule job to populate code field on master entities**
    4.  **Schedule job to populate name field on product offering characteristics**
    5.  **Schedule Job with upgrade script to populate code**
4.  Navigate to **All** &gt; **System Definition** &gt; **Fix Scripts**.

5.  In the filter, enter `*code` in the **Name** field to view the list of applicable fix scripts.

6.  Run the following fix scripts by selecting the script name and then selecting **Run Fix Script**.

    You can run these fix scripts in any order. Set the application scope to the script's target application using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

    |Fix script|Application scope|
    |----------|-----------------|
    |Populate Code Field|Product Catalog Management Core|
    |Populate Code Field|Compatibility Management|
    |Populate Code Field|Attribute propagation|
    |Populate Code Field Decomposition Rule|Order Management|

7.  Repeat the steps on the target instance.


## Result

Your product catalog admin can export product catalog entities from the source instance and import them to the target instance.

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

