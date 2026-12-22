---
title: Add an optional child offering or specification to a published record
description: Add an optional child product offering or specification to a published parent without creating a new parent version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/add-optional-child-offering.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Creating and publishing product offering versions, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add an optional child offering or specification to a published record

Add an optional child product offering or specification to a published parent without creating a new parent version.

## Before you begin

Both the parent record and the child record you're adding are published.

The parent product offering isn't a simple offering and has no product specification.

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

Set a future effective start date for the new child relationship. The parent keeps its current version even after the date arrives.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings**.

4.  Open the published parent product offering.

5.  In the **Product Offering Relationships** tab, add the optional child offering and set a future effective start date.

    The child is automatically added as optional. The effective start date must be later than today. You can't make it mandatory on a published record.

6.  Select **Save**.


## Result

The child relationship becomes effective on the date you set, without creating a new version of the parent.

**Parent Topic:**[Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md)

**Related topics**  


[Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md)

[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

