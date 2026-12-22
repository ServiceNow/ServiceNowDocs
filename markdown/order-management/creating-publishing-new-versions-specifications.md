---
title: Specification versioning
description: A specification version is a new draft copy of a published product, service, or resource specification. Create a version when engineering changes affect the characteristics, characteristic options, or rules of a specification, so that you can offer the improved item in your product catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/creating-publishing-new-versions-specifications.html
release: brazil
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 5
breadcrumb: [Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Specification versioning

A specification version is a new draft copy of a published product, service, or resource specification. Create a version when engineering changes affect the characteristics, characteristic options, or rules of a specification, so that you can offer the improved item in your product catalog.

Your product catalogs define the products, services, and resources available to your customers so they can decide what to purchase from you. Your catalog items continue to evolve over time to accommodate the changes that are related to how your items are sold, configured, and delivered to your customers. Typically, these changes are related to engineering improvements that make the products, services, and resources more marketable and appealing to your customers. The changes usually are to the fit, form and function, characteristics, and characteristic options, and specification relationships of your catalog items. For example, a home internet product may evolve over multiple revisions to support changes that are related to pricing and increased internet speeds.

By creating new specification and product offering versions for your products, you enable your agents to work with the latest versions of your product and service offerings when they sell more expensive, complementary, upgraded, or related products to your customers.

## Specification versioning workflow

As a product catalog manager, you do the following actions when you create a version of a specification for use in a product offering:

1.  [Create and publish a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-publish-new-version-specification.md)

    Create a version of each affected specification and update its characteristics, characteristic options, and rules.

2.  [Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md)

    Create a product offering, and then publish it when you update your product catalog.

3.  [Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md)Upgrade existing product inventory to the new version.

4.  [Retiring or archiving versioned specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retiring-archiving-versioned-specifications-product-offerings.md)

    Retire or archive old or unused specifications, and product offerings.


## What a new specification version contains

When you create a version for a currently published specification, the system copies the following data into, or populates, the new specification record as follows:

1.  Copies the following fields with these basic specification details:
    -   **Category**
    -   **Type**
    -   **Start** and **End** date
    -   **Description**
    -   **External ID**
    -   **External code** and **Line**
    -   **Cost to company**
    -   **Composite**
    -   **Installation required**
    -   **Location specific**
2.  Blanks out the **External Version** field.

    **Note:** The **External ID** and **External Version** fields don't appear on the specification forms by default but can be added by changing the form layouts.

3.  Sets the version fields, such as **Version** and **Display name**.
4.  Copies the characteristics and characteristic options. For more information, see [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md).
5.  Copies the specification relationships. In each copied relationship, the new version becomes the source specification. For example, if SD-WAN Edge Device was the source specification and you create SD-WAN Edge Device version 2, version 2 becomes the source specification. For more information, see [Create specification relationships and quantity mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-specification-rels.md).
6.  Copies the following rules automatically, if the application that provides each rule is installed on your instance:

    -   Attribute mappings. For more information, see [Defining mappings for attribute value propagation to domain orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-define-propagate-domain-order-attributes.md).
    -   Quantity mappings.
    -   Decomposition rules.
    -   Compatibility rules. For more information, see [Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md).
    In the copied attribute mappings, quantity mappings, and decomposition rules, the new version replaces the previous version as the source specification.

    **Warning:** Attribute mapping rules and decomposition rules that were created with the condition builder aren't copied to the new version. Recreate these rules on the new version before you publish it.


-   **[Create and publish a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-publish-new-version-specification.md)**  
Create and publish a version of an existing specification in a Published state so that you can offer an improved version of it to your customers in your product catalog.
-   **[Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md)**  
When you publish a new version of a product or service specification, existing product inventory still points to the earlier version. Upgrade the inventory to move it to the new version through change orders, so that later MACD \(Move, Add, Change, Disconnect\) operations on that inventory use the new version.

**Parent Topic:**[Publishing and managing catalog entity versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publishing-managing-catalog-entity-versions.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

