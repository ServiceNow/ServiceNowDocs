---
title: Characteristic values in product inventory
description: Characteristics that belong to a product specification are requested on orders, carried through fulfillment, and copied to the product inventory record when it becomes active.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/characteristic-values-product-inventory.html
release: brazil
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [product characteristics, product inventory, customer input required, fulfillment]
breadcrumb: [Defining product characteristics, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Characteristic values in product inventory

Characteristics that belong to a product specification are requested on orders, carried through fulfillment, and copied to the product inventory record when it becomes active.

In Order Management, you don't mark a characteristic as a product characteristic or an order characteristic. A characteristic becomes part of the product when you add it to the product specification. Its value then travels from the order, through fulfillment, to the product inventory record.

## Characteristic membership in a product

When you add a characteristic to a product offering, the Product Offering Characteristic record links the characteristic to the product specification through the **Specification** field. Every characteristic linked to the specification is part of the product.

If the product specification has child specifications, the **Copy child specification characteristics** option on the product offering is available. When it's selected, the characteristics of the child specifications are added to the product offering as product offering characteristics.

For the steps, see [Add characteristic and characteristic options to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-characteristics-to-product-offering.md).

## Value sources for characteristics

The **Customer input required** option on the Product Offering Characteristic record controls where the value comes from. The option is selected by default.

-   **Selected**

    The customer provides the value on the order line when ordering.

-   **Cleared**

    The value is not requested on the order. It is provided during fulfillment, for example, on an order task.


The characteristics that appear on an order task are defined by the request definition characteristics of the task's request definition. When the task is created, it shows the current characteristic values from the order. When a fulfiller changes a value on the task and saves it, the new value is written to the matching characteristic of the fulfillment order.

## Characteristic values during fulfillment

When the order is decomposed, all characteristics of the specification are added to the fulfillment orders, whatever the **Customer input required** setting. For example, a characteristic that the customer did not provide on the order line is still present on the fulfillment order, so it can be completed during fulfillment.

## Characteristics copied to product inventory

When fulfillment completes and the product inventory record becomes active for an order with an add or change action, the characteristics and their values are copied to the product characteristics of the product inventory record. For each characteristic, both the value and the selected option are copied. Values copied this way include values entered on order tasks during fulfillment.

If the product inventory record has no specification, the characteristics of the order line are used instead.

## Copying values to other records

To also copy a characteristic value to a configuration item \(CI\), install base item, or asset field, select **Populate Mappings** on the specification record. Records are created in the Specification Product Instance Mapping \[sn\_prd\_pm\_specification\_char\_product\_instance\_mapping\] table for the characteristics of the specification.

The Specification Product Instance Mapping \[sn\_prd\_pm\_specification\_char\_product\_instance\_mapping\] table records link a characteristic of a specification to asset, configuration item \(CI\), and install base item fields.

The **Populate Mappings** button appears on the specification form only when the **sn\_prd\_invt.generateAssetCIIBI** system property is set to `true`. By default, the property is set to `false`.

**Parent Topic:**[Defining product characteristics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/defining-prod-characteristics.md)

