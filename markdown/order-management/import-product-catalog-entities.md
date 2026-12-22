---
title: Import product catalog entities
description: Import product catalog entities by using the ServiceNow Platform import function.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/import-product-catalog-entities.html
release: brazil
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 2
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Import product catalog entities

Import product catalog entities by using the ServiceNow Platform import function.

## Before you begin

The application scope must be set to Product Catalog Management Core. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: sn\_prd\_pm.product\_catalog\_admin

## About this task

You import certain product catalog entities to your target instance in the following order:

-   Import the exported base entities, for example characteristics, characteristic options, template, and Unit of Measure \(UOM\).
-   Import the product offering catalog if you're exporting product offerings.
-   Import service specifications, product specifications, and then product offerings.

## Procedure

1.  Go to the target instance where you want to import the data.

2.  Navigate to **All** &gt; **Product Catalog Management** &gt; **Catalog Import** &gt; **Import**.

    The Catalog Import Data Source window opens.

3.  Attach the JSON file by selecting the **Attachments** \[Omitted image "paperclip-fill-24.svg"\] Alt text: icon.

4.  Select **Choose file** and select the file you want to import.

    Versioned entities can be imported in any order. However, if you have many versioned entities that must be imported, the lowest version of the entity must be imported before higher versions of the entity.

    **Note:** When you're importing files to a target instance, import the files in a certain order, based on the type of entity:

    1.  Import the exported base entities first, for example characteristics, characteristic options, template, and Unit of Measure \(UOM\).
    2.  Import the product offering catalog if you're exporting product offerings.
    3.  Import service specifications, product specifications, and then product offerings.
5.  When the file is uploaded, close the Attachments window.

6.  Under Related Links, select **Load All Records**.

    The data from the imported file loads, and a Progress window opens showing the imported job.

7.  Select **Run Robust Transform**, then select the **Transform** button.

8.  In the Progress window under the Next Steps section, select the imported file name to view the results.

    The imported data is loaded into the correct tables.

9.  Navigate to the Entity list view of the entity that you imported to check the imported data.


## What to do next

-   [View export job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-export-job-status.md)
-   [View import job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-import-job-status.md)

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

