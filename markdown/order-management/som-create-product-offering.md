---
title: Create product offerings
description: Create and publish a product offering in Sales Customer Relationship Management. Product offerings represent entities that can be ordered from the provider of the catalog and includes pricing information. Once published, product offerings are available to agents as they create leads, opportunities, quotes, and orders and to customers placing orders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-product-offering.html
release: brazil
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 16
breadcrumb: [Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create product offerings

Create and publish a product offering in Sales Customer Relationship Management. Product offerings represent entities that can be ordered from the provider of the catalog and includes pricing information. Once published, product offerings are available to agents as they create leads, opportunities, quotes, and orders and to customers placing orders.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select **New**.

    **Note:** You can also create a product offering from the product specification.

4.  In the Details tab, fill in the fields.

<table id="table_customer_order_workspace"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-assigned number for the product offering.

</td></tr><tr><td>

Name

</td><td>

Alternative name for the product offering to differentiate it from similar product names.

</td></tr><tr><td>

Display name

</td><td>

Name of the product offering to be added.

</td></tr><tr><td>

Code

</td><td>

System-generated code based on the product name. Although system generated, you can edit the code to represent a SKU or any other industry-specific product codes. You can change the code only in the first version of the offering while it's in the In Draft state. If the **sn\_prd\_pm.enable\_advanced\_configuration** system property is set to `true`, the code also becomes read-only after the offering is first synced with ServiceNow CPQ, because the blueprint ID is based on the code. The code can include any character except an asterisk \(\*\) or a percent sign \(%\). When you save, letters are converted to uppercase and any \* or % characters are removed. For example, `bl-ui.test/1` is saved as `BL-UI.TEST/1`, and `BL*UI` is saved as `BLUI`. The code must be unique for the offering version. If the saved code matches an existing code, the record isn't saved; enter a different code.

</td></tr><tr><td>

Product offering family

</td><td>

The product offering family to which this product belongs. Select the product offering family, which is a collection of products that share similar or common features. A product offering can belong to a single family only.

</td></tr><tr><td>

Sellable

</td><td>

Indicates whether the product offering can be sold as a standalone item. If cleared, the product offering can be sold only as part of a bundle. Selected by default.

</td></tr><tr><td>

Configuration Status

</td><td>

Indicates the status of the product offering: -   None: The product offering is not configured. This is the default value.
-   Creating: Creation of the product offering in ServiceNow CPQ Administration is in progress. This status also appears while a configuration update is in progress.
-   Created: The product offering is created in ServiceNow CPQ Administration and is available as a blueprint.
-   Error: An error occurred while creating blueprint for the product offering in ServiceNow CPQ Administration.
Configuration Status applies only when the **sn\_prd\_pm.enable\_advanced\_configuration** system property is set to `true`. It appears in the Record Information pane of the offering. When that property is set to true, every offering, configurable or not, is sent to ServiceNow CPQ when it's published, and only offerings with the Created status appear to agents in the product catalog.

</td></tr><tr><td>

Configurable

</td><td>

Option that indicates the product is customizable by agents and customers. The configurator they use depends on the **sn\_prd\_pm.enable\_advanced\_configuration** system property \(see [Enable the ServiceNow CPQ Configurator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-advanced-configurator.md)\):-   `true`: Agents and customers configure the offering with the CPQ Configurator.
-   `false`: Agents and customers configure the offering with the ServiceNow product configurator.


</td></tr><tr><td>

Allow multiple configurations

</td><td>

Option that enables agents or customers to create and manage multiple configurations of a child product offering so each configuration can be handled as a separate line item in a configurable product. **Note:** If the product has an associated product specification, this option is enabled automatically and can't be deselected.

You can't select both **Allow multiple configurations** and **Enable ramps**.

On a published offering, you can select this option, but you can't clear it.

For more information on how multiple configurations work in configurable products, see [Multiple configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/multiple-child-offering-configurations.md).

</td></tr><tr><td>

Transient

</td><td>

Option indicating that the product is for one-time use. **Note:** When the order for a transient product is completed, the sold product or product inventory record for the product is set to an Inactive state, to differentiate the product from persistent products.

-   Move, Add, Change, Disconnect \(MACD\) actions can't be performed on the sold product or product inventory records of transient product offerings.
-   The **Create contract** option is not applicable to transient product offerings.
For more information on transient products, see [Defining transient products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-transient-products.md).

If the offering has a product specification, the **Transient** option is set from the specification and can't be changed. A transient offering can have only transient child offerings that aren't contract offerings. If you select this option for an offering in the In Draft state that has child offering relationships, the form warns you and the relationships are removed when you save. Don't add child offerings to a transient offering while it's in the In Draft state, because saving the offering for any reason removes them. Instead, build a transient bundle as described in the next paragraph.

</td></tr><tr><td>

Description

</td><td>

Short description of the product offering. The description helps the agent identify the product when creating a lead, opportunity, quote, or order. This field is required and can be up to 4000 characters.

</td></tr><tr><td>

State

</td><td>

State of the product offering. States include In Draft, In Test, Staged, Published, Archived, and Retired. The In Test and Staged states are available only when extended life cycle states are enabled. This field is read-only. You can update product offerings In Draft state.On a published offering, you can change only the **Name**, **Display name**, **Description**, **Sellable**, **Allow multiple configurations**, and **Transient** fields. This is a minor update and doesn't create a new version of the offering.

You can't change an offering while its configuration is syncing with ServiceNow CPQ, or when its product specification is Retired or Archived.

</td></tr><tr><td>

Start date

</td><td>

Date that the product offering is available for Sales Customer Relationship Management applications.

</td></tr><tr><td>

End date

</td><td>

Date that the product offering is deleted from Sales Customer Relationship Management applications. The end date must be after the start date and in the future.

</td></tr><tr><td>

Offering type

</td><td>

Type of product offer. The default value is Product. Select one of the following:-   Product: A product entity that an agent or customer can add to a Sales CRM transaction. For example, agents can add products to a lead, opportunity, quote, or order from the CRM Workspace. Customers can add products to an order from the Business Portal.
-   Entitlement: An entity such as a warranty or subscription that can be added to a lead, opportunity, quote, or order by an agent.
An entitlement offering can have only entitlement offerings as child offerings. A product offering can have both product and entitlement child offerings. For example, a router product offering can include a warranty entitlement offering as a child, but a warranty entitlement offering can't include the router.

If you add a product offering as a child of an entitlement offering, the relationship isn't saved.

On a draft offering, if you change the offering type from Product to Entitlement, a dialog warns that changing the type removes all the offering's relationships and characteristics. When you save, the offering's relationships to child offerings, including entitlement child offerings, and its characteristics are deleted. After you save, re-create the entitlement child offerings and characteristics that you need.

If any child offering has the Product offering type, you can't change the offering type from Product to Entitlement. You can't change the offering type of a published offering.

</td></tr><tr><td>

Offering sub-type

</td><td>

Category of the offering. This field is optional, has no default value, and is available for both the Product and Entitlement offering types. For example, select Subscription for a product offering that is billed as a software subscription, or Warranty for a warranty entitlement offering. Available options include:-   Warranty
-   Extended warranty
-   License
-   Subscription


</td></tr><tr><td>

Distribution channel

</td><td>

Option to set and lock in a distribution channel. For example, you can specify web as a channel. You can specify multiple channels.If you're using the Service Exchange Order Management for Providers application, enter Service Exchange.

</td></tr><tr><td>

Owner

</td><td>

Person responsible for the product offering.

</td></tr><tr><td>

Product specification

</td><td>

Functional view of a product offering that drives order fulfillment. Select the product specification associated with the product offering. **Note:** Only published specifications whose **Transient** setting matches the offering appear. If the `sn_prd_pm.enable_extended_product_lifecycle` and `sn_prd_pm.enable_product_lifecycle_prepublish_visibility` properties are both set to true, In Test and Staged specifications also appear.

If you change the product specification later, all characteristics of the offering are deleted after you confirm the change.

</td></tr><tr><td>

Product model

</td><td>

Name of the product model.**Important:** If you select a product model and save the offering, all relationship groups of this product offering are deleted. Its child offering relationships are no longer assigned to a relationship group. To keep relationship groups, don't select a product model for the offering.

The product model and the product specification of the offering must match. When you select a product model, its product specification is set on the offering. If you then select a different product specification, a product model of another specification is cleared.

You can't add child offering relationships or relationship groups to an offering that has a product model.

</td></tr><tr><td>

Copy child specification characteristics

</td><td>

Option that when selected copies all child specification characteristics in a specification hierarchy. For example, if the product offer has an associated product specification, this option indicates that the characteristics are inherited from the child specifications in addition to the parent specification. This option is selected by default.This field displays when a product specification for a composite product is entered and the product offering is saved.

</td></tr><tr><td>

Pricing method

</td><td>

Pricing method for the product. This field is optional. In a bundle, child offerings can use a different pricing method from the parent offering. For example, a bundle can include a router with a one-time fee and an internet service with a recurring fee. Available options include:-   None
-   One time: A single fee for the product.
-   Recurring: A fee that occurs at scheduled intervals. You can set the **Periodicity** for a recurring fee.
**Note:** If you're creating a configurable product offering that can have ramps, select Recurring as the **Pricing method** so that the **Enable ramps** option can be selected.

</td></tr><tr><td>

Periodicity

</td><td>

Recurring pricing: Monthly or annually. This field is available only when the **Pricing method** is Recurring. It's then required, and the default value is Monthly.

</td></tr><tr><td>

Monthly recurring charges

</td><td>

Charges that are applied monthly.

</td></tr><tr><td>

Non recurring charges

</td><td>

Charges that are applied once. Supported for backward compatibility. Use price lists to define prices.

</td></tr><tr><td>

Enable ramps

</td><td>

Option that enables the ramp feature, where sales agents can create ramps for transaction lines, such as quotes, to schedule price and quantity increases over certain time periods. To learn more, see [Price and quantity ramps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/defining-products-with-ramps.md).You can't select both **Enable ramps** and **Allow multiple configurations** at the same time.

You can't save an offering with **Enable ramps** selected if the offering has a product specification, or if an offering in its hierarchy has one. If the specification is on an offering in the hierarchy, the error message names that offering.

</td></tr><tr><td>

Create contract

</td><td>

Option indicating to agents that entitlement contracts can be added to the product order. If selected, service contracts are created after order fulfillment. Used when entitlements are managed as contracts.**Note:** For transient product offerings, this option isn’t available.

</td></tr><tr><td>

Contract term

</td><td>

Length of the contract:-   Not Applicable: This is the default value. For transient product offerings, this value is set and can't be changed.
-   12 months
-   24 months
-   36 months
-   48 months
-   60 months


</td></tr><tr><td>

Version

</td><td>

Version number that is assigned to this product offering version.

</td></tr><tr><td>

Initial version

</td><td>

Name of the initial version of the product offering.

</td></tr><tr><td>

Previous version

</td><td>

Several versions of a product offering can exist. This field lets you view previous versions.

</td></tr></tbody>
</table>5.  Select **Save**.

    The product offering is saved in the In Draft state.


## What to do next

Complete the product offering before you publish it. After an offering is published, you can change it only through minor updates or by creating a new version. Add the following to the offering as needed:

-   [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)
-   [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)
-   [Add product catalog categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-categories.md)
-   [Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md)
-   [Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)
-   [Add a unit of measure to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-unit-of-measure.md)
-   [Create product offering relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-relationship-groups.md)

When the offering is complete, open it and select **Publish**. Publish in this order: the catalog, then the category, then the product offering. To be published, the offering must be assigned to a published leaf category.

The states that you can move the offering to depend on whether extended life cycle states are enabled. If they're enabled, the offering moves from In Draft to In Test, then to Staged, and then to Published. If they aren't enabled, you publish the offering directly from In Draft. You can retire a published offering and archive a retired offering, but an offering can't return to In Draft. If the offering has product model mappings, the mappings are checked when you publish.

To change a published offering, see [Make minor updates to published product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/make-minor-updates-published-product-offerings.md) or [Create a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-create-new-version.md).

If the **sn\_prd\_pm.enable\_advanced\_configuration** system property is set to `true`, publishing also sends the offering to ServiceNow CPQ. For a configurable offering, **Publish** appears only after you select **Create configuration** and the Configuration Status is Created. For instructions, see [Create configurable product offerings and associated blueprints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-configurable-prod-offerings.md).

You can also create, complete, and publish a product offering conversationally with the product offering agent in the ServiceNow Otto panel. For steps, see [Create a product offering using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offering-product-catalog-agent.md).

-   **[Create configurable product offerings and associated blueprints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-configurable-prod-offerings.md)**  
Create a configurable product offering and generate an associated blueprint using the CPQ Configurator. The blueprint contains the product structure and holds the offering's attributes, relationships, and configuration rules, such as determination, product action, and hiding rules, and controls how agents and customers configure the offering during runtime.
-   **[Defining transient products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-transient-products.md)**  
When you create product offerings and technical specifications, you can identify single-use products and services as transient, to differentiate them from persistent products. Examples of one-time use products include installation or consulting services.
-   **[Add product catalog categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-categories.md)**  
Use the Product Offering Categories tab to organize your products in groups in Sales Customer Relationship Management.
-   **[Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)**  
Add visuals to your product offering in Sales Customer Relationship Management to show what the product looks like in the product catalog.
-   **[Activate the display of product catalog visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-catalog-visuals.md)**  
Turn on the display of product images shown in the product tiles of product catalogs by using the sn\_prd\_pm.show\_product\_visuals\_on\_catalog\_ui system property.
-   **[Add a unit of measure to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-unit-of-measure.md)**  
Add a unit of measure \(UOM\) to a product offering in Sales Customer Relationship Management.
-   **[Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)**  
Add related contracts to your product offerings in the Sales Customer Relationship Management application.
-   **[Create a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-create-new-version.md)**  
Create a version of a product offering when updates are needed to a published offering in Sales Customer Relationship Management.

**Parent Topic:**[Creating product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-product-offerings.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

