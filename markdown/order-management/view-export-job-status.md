---
title: View export job status
description: Check the status of an export job for product catalog or pricing entities to see if it's in progress or completed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/view-export-job-status.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View export job status

Check the status of an export job for product catalog or pricing entities to see if it's in progress or completed.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin for catalog entities, sn\_csm\_pricing.pricelist\_administrator for pricing entities

## About this task

**Note:** The system automatically deletes export requests and their attachments. Requests in the Requested, Completed, or Error state are deleted 7 days after they're created. Requests in the In progress state are deleted 1 month after they're created. This applies to exports you run from the UI too, so download your export data within 7 days.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Export** &gt; **Export Entities**.

    The **Export Entities** list shows the status of export jobs.

4.  In the **State** column for the export job, view the status.


## What to do next

If the export job is complete, [import the product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-product-catalog-entities.md) or [import the pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-pricing-entities.md) to your target instance.

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

