---
title: Run scheduled job to publish stop words dictionary, search profiles, and index tables
description: After upgrading to the Brazil release and the ServiceNow Otto for Sales Automation plugin has been installed, run a scheduled job that publishes the stop word dictionary, search profiles, and index tables for using AI Search in the product catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/run-sched-job-index-stopwords-profile.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [AI Search for product catalog, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Run scheduled job to publish stop words dictionary, search profiles, and index tables

After upgrading to the Brazil release and the ServiceNow Otto for Sales Automation plugin has been installed, run a scheduled job that publishes the stop word dictionary, search profiles, and index tables for using AI Search in the product catalog.

## Before you begin

ServiceNow Otto for Sales Automation plugin must be installed.

The application scope must be set to Product Catalog Management Core. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled jobs**.

2.  In the **Search** field, enter `Scheduled job to publish stopwords dictionary, search profiles and index tables`.

3.  Select **Execute Now** to run the scheduled job.


## Result

The stop words dictionary, search profiles, and index tables for running AI Search in the product catalog are published.

**Parent Topic:**[Configuring AI Search for the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-ai-search-prod-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

