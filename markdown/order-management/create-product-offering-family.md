---
title: Create a product offering family
description: Create a product offering family for products with similar or common features that have multiple variations. You can apply common rules or attributes for product offerings at the product offering family level instead of applying them individually to each product offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-product-offering-family.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Setting up catalog structure, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering family

Create a product offering family for products with similar or common features that have multiple variations. You can apply common rules or attributes for product offerings at the product offering family level instead of applying them individually to each product offering.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin, sn\_prd\_pm.product\_catalog\_manager

## About this task

A product offering family is a collection of product offerings that share similar or common features. You can use a product family to create a hierarchical classification of product offerings, like a category tree. A product family can have parent-child relationships, where each node in the family tree can have a parent, forming a multi-level hierarchy. With this structure, you can apply attributes, business rules, and product updates to a product family, rather than change products individually.

With a product family you can do the following:

-   Aggregate sales data by family, such as total revenue across sub-family products, as a rollup dimension for sales forecasting.
-   Define rules, such as a pricing rule, that target a family by referencing the product offering family field on the product offering.

For example, a product offering family hierarchy could be Hardware &gt; Computers &gt; Laptops. Rules aren't inherited through the family hierarchy. A rule defined for the Computers family doesn't automatically apply to the Laptops sub-family or to the product offerings under it. Define a rule for each family that you want it to apply to. After you create product offering families, you assign a product offering to a product offering family when you create a product offering.

**Note:** A product offering family can't be its own ancestor or descendant. If you select a parent family that would create a circular hierarchy, the save is blocked with an error.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offering Families**.

4.  Select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Number|System-assigned number for the product offering family.|
    |Name|Name of the product offering family.|
    |Description|Short description of the product offering family.|
    |Parent family|If the product offering family that you're creating is a child of an existing product offering family, select the parent product offering family.|

6.  Select **Save**.

    The product offering family is available for use and can be selected when you create a product offering.


## What to do next

[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Parent Topic:**[Setting up catalog structure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/plan-setup-catalog-structure.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

