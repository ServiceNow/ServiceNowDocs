---
title: Changing a product offering within the same product family
description: A change order moves an active customer to another offering with the same product specification structure. The existing offering is modified, not replaced.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/change-offer-same-product-family-somt.html
release: brazil
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 3
keywords: [change of offer, offer upgrade, offer downgrade, product family, transition matrix, product inventory, change order, specification version]
breadcrumb: [MACD for Product Inventory, Order management for SOMT, Explore, Sales Customer Relationship Management for Telecommunications, Telecommunications, Media, and Technology \(TMT\)]
---

# Changing a product offering within the same product family

A change order moves an active customer to another offering with the same product specification structure. The existing offering is modified, not replaced.

With change of offer, Sales CRM for Telecommunications handles the move as a single change order. The customer's service stays active while the product is reconfigured.

For example, to upgrade a customer from Mobile Plan S to Mobile Plan L, submit one change order that references Mobile Plan L. You don't need to cease one offering and provide another.

## Enabling change of offer

A change of offer is submitted through the TMF 622 Product Order API as a pair of order line items: an add for the new product offering and a delete for the existing product inventory. The **sn\_ind\_tmt\_orm.seamless\_change\_offer\_enabled** system property controls how the platform processes this pair.

-   If the property is set to true, the add and delete pair is interpreted as a change of offer.
-   If the property is set to false, the add and delete are processed independently, as separate orders.

If the property doesn't exist, the platform treats it as false, so existing order behavior isn't affected.

## Change of offer processing

When a change order moves a customer to a new product offering in the same product family, the platform does the following:

-   Retains the existing product inventory records instead of ceasing and re-creating them. If needed, the records are reparented to align with the new offering.
-   Updates the product offering and product model on the reused product inventory to match the new offering.
-   Renames the parent product inventory record to match the new product offering, so customers and support agents don't see the previous offering name.
-   Skips re-orchestration and fulfillment of services that already exist and are still required by the new offering.

## Requirements and limitations

**Note:** Change of offer is supported only through the TMF 622 Product Order API.

-   The customer must have an active offering in the same product family as the new offering.
-   The current and new offerings must share the same underlying product specification structure.
-   Only simple product offerings with specifications are supported. Bundled product offerings and product offerings without specifications aren't supported.
-   If a change order includes a characteristic that isn't supported by the new product offering, the characteristic is ignored. If it includes a characteristic value that isn't supported, the value is ignored and the existing value is kept.

## Moving to an offering based on a newer specification version

When a specification is updated to a new version, that version can be referenced by a new product offering. A customer can then move from the existing offering to the new one through a change order. The order is accepted when it references the new offering and the new specification version. The specification version must already be active.

This move is supported only when the new specification version adds characteristics or characteristic options. It isn't supported when the new specification version removes existing characteristics or characteristic options.

After the order is accepted, the platform decomposes it by using the decomposition rules associated with the new specification version. The platform then handles the specifications from the previous decomposition as described in the following table.

|Specification|Result|
|-------------|------|
|Present in the existing order and still required by the new specification version|Retained.|
|Present in the existing order but no longer required by the new specification version|Marked inactive.|
|Not present in the existing order but required by the new specification version|Created and marked active.|

The reused product inventory records are updated with the new characteristic values. Their name, product offering, specification, and model reflect the new offering, specification version, and model.

**Related topics**  


[TMF APIs for TMT](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/tmt-api-reference.md)

