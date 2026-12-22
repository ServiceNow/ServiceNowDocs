---
title: Creating and publishing product offering versions
description: As a product catalog manager, you can create and publish the product offering versions that list the improved products and services that you can offer to your customers in a product catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/creating-publishing-new-versions-product-offerings.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 5
breadcrumb: [Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Creating and publishing product offering versions

As a product catalog manager, you can create and publish the product offering versions that list the improved products and services that you can offer to your customers in a product catalog.

## Overview of product offering versions

You create product offering versions for an existing product that you are improving. You typically create versions of product offerings by combining new versions of product, service, and resource specifications. Proper versioning enables your customer service agents to know what the latest versions of your product and service offering. This information enables you to sell more expensive, complementary, upgraded, or related products to your customers.

## Creating versions of product offerings

When you create a version of a product offering, do the following actions:

1.  Create and assign a version number in each of the product, service, or resource specifications or product offering records that are affected by the changes. To reflect the engineering changes that were made to the physical product, edit the following data that is associated with the product offering version:
    -   Characteristics
    -   Characteristic options
    -   Product specifications
2.  Create the required specification relationships, decomposition rules, and attribute mappings for each specification in the new version. To learn more, see:
    -   [Specification versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-specifications.md)
    -   [Create and publish a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-publish-new-version-specification.md)
3.  Create the product offering, and then publish it when you update your product catalog.
4.  Retire or archive old or unused specifications, and product offerings. To learn more, see [Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md).
5.  Upgrade existing product inventory to the new specification version. Publishing the new version doesn't move inventory to it, so inventory stays on the earlier specification version until you upgrade it, which generates change orders. To learn more, see [Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md).

## Updates and validations that are performed when you create and publish a product offering version

When you create a version for a currently published product offering, the ServiceNow AI Platform® copies the following data into, or populates, the new product offering record with the following data:

1.  Copies the following fields with these basic product offering details:
    -   **Product specification**
    -   **Contract term**
    -   **Monthly recurring charges**
    -   **Non recurring charges**
    -   **Description**
    -   **Offering catalog**
    -   **Distribution channel**
    -   **Start** and **End** date
2.  Populates the following fields with the detailed information that you enter for the new product offering version:
    -   **Version**. The next incremental number is displayed.
    -   **Display name**. The display name is the system-assigned concatenation of the product offering name and its current version number. You can overwrite this field.
    -   **Initial version**. The name of the base version of the product offering appears but can't be changed.
    -   **Previous version**: The name of the product offering is as it was in the previous version.

When you publish the updated product version, your edits go through additional validations. To learn more about these validations and how to resolve errors, see [Create and publish a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-publish-new-version-specification.md).

## Minor updates that don't require a new version

A minor update is an eligible change that you can make to a published product offering without creating a new version of the offering. Minor updates help you maintain a live catalog without recreating the offering and its related configuration for supported optional additions.

Add optional characteristics and optional child offerings to a published product offering without creating a new version of the parent offering. Specify a future effective date for a child-offering relationship so that the child becomes available for transactions on or after that date. Previously, these changes required a new version of the published offering and could require you to recreate related configuration. For more information, see [Minor changes to published product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/minor-updates-published-offerings-specs.md).

-   **[Add an optional characteristic to a published offering or specification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-optional-characteristic.md)**  
Add an optional characteristic to a published product offering or specification without creating a new version.
-   **[Add an optional child offering or specification to a published record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-optional-child-offering.md)**  
Add an optional child product offering or specification to a published parent without creating a new parent version.

**Parent Topic:**[Publishing and managing catalog entity versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publishing-managing-catalog-entity-versions.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

