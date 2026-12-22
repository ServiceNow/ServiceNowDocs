---
title: Horizontal relationships between products
description: By using a compatibility rule, you can define the horizontal relationships between your product, service, and resource specifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/horizontal-relationships.html
release: brazil
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 3
breadcrumb: [Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Horizontal relationships between products

By using a compatibility rule, you can define the horizontal relationships between your product, service, and resource specifications.

When you create a product catalog, you can create a vertical relationship, which is the relationship between your parent and child entities. As a product catalog manager, you can also enable a horizontal relationship, which is a relationship between a product to product, product to service, or product to resource, by defining compatibility rules in the product catalog.

## Using a horizontal relationship

The compatibility rules include the horizontal relationships between your product, service, and resource specifications. Your customers can place orders for enterprise products where a product can depend on another product in the same or different product offering, like a sibling or a peer.

A compatibility rule defines a Requires or Excludes relationship between a source specification and a target specification.

Let's look at an example of a horizontal relationship, such as the relationship between the Voice over Internet Protocol \(VoIP\) and an internet service. VoIP requires an active internet connection but VoIP and an internet service are defined in a different product hierarchy. With a horizontal relationship, you can define a Requires relationship between VoIP and an internet service in the product catalog to support the order creation process for VoIP and to fulfill the order.

To configure a compatibility rule for a horizontal relationship, see [Compatibility rules for horizontal relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-compatibility-management.md).

## How compatibility rules relate to decomposition rules

Compatibility rules and decomposition rules both apply to order fulfillment, but they control different relationships.

-   **Decomposition rules**

    Work on vertical relationships. You define them on the specification relationships of a product specification. During order decomposition, they determine which associated specifications become domain orders. For example, a rule can exclude the WAN optimization service when the customer doesn't select that option.

-   **Compatibility rules**

    Work on horizontal relationships. They check whether specifications from different product hierarchies are ordered correctly together, such as VoIP requiring an internet service.


Decomposition runs first and creates the domain orders. Compatibility rules are checked before the order is approved, and a failure at that point doesn't stop decomposition. They're checked again when each domain order of an add or change order closes. If that check fails, the domain order can't close, the error is added to its work notes, and fulfillment stops until you provide the related items. For the check to pass, link each source order line item to its related order line item or product inventory as a related item.

Starting with the August 2025 release, you can configure both rule types with the condition builder when the `sn_prd_pm.enable_fulfillment_rules_with_condition_builder` system property is enabled.

To learn more, see [Create decomposition rules for specification relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-create-decomposition-rules.md) and [Validate the related items of a customer order for its compatibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-fulfillment-validate-related-items.md).

**Parent Topic:**[Setting up specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-product-catalog.md)

**Related topics**  


[Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md)

[Order management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-order-management.md)

