---
title: Defining product characteristics
description: Define the characteristics and characteristic options that define and describe your products.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/defining-prod-characteristics.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Defining product characteristics

Define the characteristics and characteristic options that define and describe your products.

Characteristics are reusable attributes. You create them once and add them to product specifications and product offerings. Use characteristics to model the variations of a product instead of creating a separate offering for each one. Fewer offerings make the catalog easier to maintain and let pricing rules use characteristic values.

For example, if a product offering is a bike, the characteristics might include bike size and color. The characteristic options are the choices, such as the various bike sizes and colors available. Characteristics and characteristic options for products are displayed in the product configurator when agents configure products for opportunities, quotes, and orders and when customers order products using the Business Portal.

## Characteristic data input types

When you define product characteristics and characteristic options, you provide basic attribute information, including the characteristic name and the data input type for the characteristic options. The data input type indicates how the characteristic options are entered in the product configurator, such as single line text or choice selection.

The following data input types are available for characteristic options:

-   Address - Mail address
-   Attachment - External document to be attached
-   CheckBox - Select or clear an option
-   Choice - Options that can be chosen, presented as radio buttons or available from a drop-down list
-   Decimal - Numbers that require a decimal point to indicate fractional amounts
-   Date - Date picker for selecting day, month, and year
-   Date/Time - Date picker for selecting day, month, year and time of day
-   Duration - Period of time
-   Email - Email address
-   Label
-   Single Line Text - Free-form text
-   Integer - Whole numbers
-   Yes/No - Yes/no response
-   Object - Structure that represents a hierarchy of attributes, also called complex characteristics. An object has parent attribute with one or more child attributes.
-   Array - Multiple instances of the same attribute type: Array.Date, Array.Datetime, Array.Decimal, Array.Integer, Array.Object, and Array.Single Line Text

You can use the Object type to build a hierarchy of complex characteristics, which has a top-level parent attribute with one or more child attributes. The child characteristics can be any of the data input types, including objects with data arrays.

You can add characteristic options only to characteristics with the Choice, Yes/No, or CheckBox input type. For Yes/No and CheckBox characteristics, the options are created automatically. If you change the input type of a characteristic, its options are deleted. You can't edit a characteristic that is used in a published product offering or specification.

Use an array input type when a product needs a repeating set of the same attribute. Instead of creating numbered characteristics, such as Vehicle 1 and Vehicle 2, you define one array characteristic. Agents or customers then enter as many values as the product needs, within the limits that you set. An array can hold simple values, such as Array.Single Line Text, or objects, such as Array.Object, where each entry is a group of child attributes. For example:

-   Array.Object: A vehicle insurance product has a Covered vehicles characteristic. Each entry is an object with Make and Model child attributes, for example Toyota Camry and Honda Civic.
-   Array.Single Line Text: In the following Routing Addresses example, Filter Prefixes holds a list of prefixes, and Downstream ASNs holds a list of autonomous system numbers.

To set how many entries an array allows, use the Min and Max values. Both values are 1 by default. Min must be 0 or more, Max must be more than 0, and Min can't be more than Max. The BGP characteristic in the following example shows an array of objects with both limits set.

The following example shows a characteristic hierarchy for Routing Addresses, which is a parent-level attribute with an object data type. This attribute has the following child attributes: Procurement Date, Route, Additional Address Required, BGP, Routing Type, and Address Supplier. Notice that the BGP child characteristic is an array of objects with a minimum size of 2 and maximum size of 4.

\[Omitted image "complex-char-nodes-array.png"\] Alt text: Order for configurable product offering that has complex characteristics for the Routing Addresses of the SD WAN Controllerv2. Shows the input prompts for the BGP characteristic options.

## Setting up complex characteristics

Defining a hierarchical attribute structure involves setting up the parent attribute, for example routing addresses, as an object type. You then define the characteristic relationships between the parent attribute and child attributes to establish the hierarchical structure and the order in which the child characteristics display in the product configurator.

Build the hierarchy from the bottom up. Create the child characteristics first, then the object characteristics that contain them. You can add an object characteristic as a child only after it has its own child characteristics.

For details on defining characteristics, see [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md).

## Characteristic carryover from orders to product inventory

You don't mark a characteristic as an order characteristic or a product characteristic. Where you add the characteristic decides where it appears. The characteristics that you add to a product offering and its specification appear on the order line item when the product is ordered.

When an order line item with the Add or Change action is fulfilled and the order isn't canceled, the order characteristics for the specification of the product inventory record are copied to that record, with their selected options and values.

Yes/No, CheckBox, and Choice characteristics that are defined on the product model aren't copied to the product inventory record as separate characteristics. They stay on the product model that the product inventory record references.

To set the characteristics of child \(implicit\) product inventory records, define the characteristics on the product offering relationship.

Set up the catalog structure before this step. Next, create specifications if you plan to use Order Management for fulfillment, or go directly to creating product offerings.

-   **[Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)**  
Add product characteristics and characteristic options that you can later add to your product offerings in Sales Customer Relationship Management.
-   **[Add characteristic and characteristic options to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-characteristics-to-product-offering.md)**  
Add characteristic and characteristic options to an existing product offering using the Product Offering Characteristics tab in Sales Customer Relationship Management.
-   **[Characteristic values in product inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/characteristic-values-product-inventory.md)**  
Characteristics that belong to a product specification are requested on orders, carried through fulfillment, and copied to the product inventory record when it becomes active.
-   **[Create and publish a template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-slice-template.md)**  
Create and publish a template so that you can define the 5G network services for your organization.

**Parent Topic:**[Configuring product offerings and catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

