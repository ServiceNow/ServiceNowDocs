---
title: View import job status
description: Check the status of an import job for product catalog or pricing entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/view-import-job-status.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View import job status

Check the status of an import job for product catalog or pricing entities.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin for catalog entities and sn\_csm\_pricing.pricelist\_administrator for pricing entities

## Procedure

1.  Navigate to the product catalog or pricing module.

    -   To check product catalog entities, navigate to **All** &gt; **Product Catalog Management** &gt; **Catalog Import**.
    -   To check pricing entities, navigate to **All** &gt; **Pricing** &gt; **Import**.
2.  Select the links under **Related Links** to view import job status:

    -   Import sets - View the import sets for this data set.
    -   Loaded Data - View the newly imported data for catalog entities in the Catalog Import Data Source table \[sn\_prd\_pm\_catalog\_import\_data\_source\] or for pricing entities in the Pricing Import Data Source \[ sn\_csm\_pricing\_import\_data\_source\] or sn\_csm\_ctxrul\_mgt\_import\_data\_source staging tables.
    -   Run Robust Transform - Transforms a loaded import set using a robust transform.
    -   Import Log - Opens the import log.

## Result

If an error occurs while records are written during the import, for example when a record fails to publish, the import log shows the error and the reason for it.

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

