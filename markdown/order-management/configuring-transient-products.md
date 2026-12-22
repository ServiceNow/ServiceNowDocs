---
title: Defining transient products
description: When you create product offerings and technical specifications, you can identify single-use products and services as transient, to differentiate them from persistent products. Examples of one-time use products include installation or consulting services.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configuring-transient-products.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Defining transient products

When you create product offerings and technical specifications, you can identify single-use products and services as transient, to differentiate them from persistent products. Examples of one-time use products include installation or consulting services.

When new orders with transient products are submitted for fulfillment in ServiceNow® Order Management, the product inventory records are created with an Installation pending state. After new orders with transient products are fulfilled, the sold product or product inventory state changes to Inactive. Your fulfillment managers can then quickly see which products aren’t part of the active inventory. Agents can’t perform Move, Add, Change, Disconnect \(MACD\) actions on inactive sold product or product inventory records.

## Guidelines for defining transient products

When you’re defining product offerings, use the **Transient** option in the Create New Product Offering form to identify a transient product. If the product has associated technical specifications, you also set the **Transient** option in the appropriate Product, Service, and Resource Specification forms.

When defining transient products, note the following restrictions:

-   Create New Product Offering form: The **Transient** option and the **Create contract** option can't be enabled at the same time for the product.
-   Parent and child product offerings: Transient parent product offerings and parent specifications must have transient child product offerings and child specifications. The child product offerings of a transient parent can't be contract offerings. However, non-transient parent product offerings and parent specifications can have transient child product offerings and child product specifications.
-   Linking product offerings to product specifications: A transient product offering must be linked to a transient product specification and vice versa. When you select a product specification for a product offering, the **Transient** option is set from the specification and can't be changed.
-   Specification relationships: When defining specification relationships for a transient product, you can associate only a transient service specification or resource specification. A non-transient child specification isn't blocked, so check the child specification's **Transient** setting before you add the relationship. Transient product orders are decomposed as indicated in the associated specification.
-   Existing relationships: If you turn on the **Transient** option for a product offering in the In Draft state that has child offering relationships, the form warns you that all existing relationships for the offering will be removed. The relationships are removed when you save. Don't add child offerings to a transient offering while it's in the In Draft state, because saving the offering for any reason removes them.
-   Turning on the **Transient** option for a published product offering doesn't require creating a new version. You can't turn it off for a published product offering. To make the offering non-transient, create a new version and clear the option in the new version.
-   Transient bundles: To create a transient bundle, create the bundle product offering without selecting the **Transient** option, add its transient child product offerings \(the child offerings must be published\), and publish the bundle. Then open the published bundle, select the **Transient** option, and save. This minor update doesn't create a new version, and the bundle keeps its child offering relationships.

For details on setting the **Transient** option for product offerings and specifications, see [Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md).

**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

