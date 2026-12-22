---
title: Create a product offering version
description: Create a version of a product offering when updates are needed to a published offering in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-product-config-create-new-version.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering version

Create a version of a product offering when updates are needed to a published offering in Sales Customer Relationship Management.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

After a product offering is published, you can change it only through minor updates or by creating a new version. For the changes that you can make without a new version, see [Make minor updates to published product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/make-minor-updates-published-product-offerings.md).

You can also ask the product offering agent in the ServiceNow Otto panel to create a new version of a published product offering. For more information, see [Manage product offerings using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publish-offering-product-catalog-agent.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select the product offering that you’re working with from the list.

4.  Open the product offering and select **Create New Version**.

    The **Create New Version** option is available only for the latest published version of the offering.

    The next version of the product offering opens in the In Draft state, and the version number is added to its display name, for example v2. The previous version stays published.

    In the new version, the **Version** number goes up by one and the version number is added to the display name, for example v2. Initial version points to the base version, and Previous version points to the version that you created it from. Other details, such as Code, Description, Contract term, and charges, are copied from the previous version. The new version also gets the characteristics, units of measure, categories, and relationships of the previous version.

5.  In the **Details** tab, make and save any changes, and then publish the offering.

    Version history is maintained. Each version has its own life-cycle status.


## What to do next

-   [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)
-   [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)
-   [Add product catalog categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-categories.md)
-   [Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md)
-   [Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)
-   [Create product offering relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-relationship-groups.md)

**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

