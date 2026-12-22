---
title: Run scheduled job to populate product offering categories
description: After upgrading to the Zurich release and the ServiceNow Otto for Sales Automation plugin is installed, run a scheduled job that generates the product offering categories for pre-existing product offerings in the product catalog with AI Search.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/run-scheduled-job-prod-offer-categories.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [AI Search for product catalog, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Run scheduled job to populate product offering categories

After upgrading to the Zurich release and the ServiceNow Otto for Sales Automation plugin is installed, run a scheduled job that generates the product offering categories for pre-existing product offerings in the product catalog with AI Search.

## Before you begin

The application scope must be set to Product Catalog Management Core. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## About this task

Run the scheduled job called **Scheduled job to populate product\_offering\_categories glide list for product offerings** only if you've upgraded from a release before the Brazil release. This job adds the product offering categories field to the Product Offering table. If you're a new customer using the Brazil release or Zbooted, do not run this job.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled jobs**.

2.  In the **Search** field, enter **Scheduled job to populate product\_offering\_categories glide list for product offerings**.

3.  Select **Execute Now** to run the scheduled job.


## What to do next

Run the scheduled job to index the tables, publish the stop word dictionary, and publish search profiles.

**Parent Topic:**[Configuring AI Search for the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-ai-search-prod-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

