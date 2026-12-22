---
title: Retire or archive a product offering version
description: Move a published product offering version to a Retired state, and then to an Archived state when it is no longer in use or being sold to your customers. When you retire a product offering version, you can't use it in a product catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/retire-and-archive-product-offering.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Retiring or archiving versioned specifications and product offerings, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retire or archive a product offering version

Move a published product offering version to a Retired state, and then to an Archived state when it is no longer in use or being sold to your customers. When you retire a product offering version, you can't use it in a product catalog.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

You can maintain only one active version of the product offering. After a product offering is retired or archived, you can't do the following actions:

-   Update the product offering version.
-   Use it in a product catalog.

Open add orders that already reference this product offering version can't be confirmed, and they stay in the New state. To move such an order forward, change the order line to the latest published version of the product offering, or cancel the order. Change orders and delete orders against existing product inventory still work, so your customers' existing services aren't affected. For more information, see [Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings**.

    A list of product offering records is displayed.

4.  Select the product offering that you want to retire or archive.

5.  To view the versions that are related to this product offering, select **Versions \(n\)**, where n represents the number of base and previous product offering versions.

    You can select one or more versions to retire or archive.

6.  Select the versions you want to retire.

7.  In the Confirmation dialog box, select **Retire**.

    The product offering state changes to Retired. You can't make changes to it or create versions from it.

8.  To archive the retired product offering version, select **Archive**.

9.  In the Confirmation dialog box, select **Archive**.

    The product offering state changes to Archived.


## What to do next

You can't restore a retired or archived product offering. To sell the product again, open the old product offering, select **Copy**, and publish the new product offering.

**Parent Topic:**[Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md)

**Related topics**  


[Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md)

[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

