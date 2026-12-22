---
title: Exporting and importing pricing entities
description: As a pricing admin, you can both export and import pricing entities between ServiceNow instances. For example, you can promote pricing entities such as price lists from a non-production instance to a target production instance. Each process involves a separate set of steps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/export-import-pricing-entities.html
release: brazil
topic_type: concept
last_updated: "2026-11-27"
reading_time_minutes: 5
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exporting and importing pricing entities

As a pricing admin, you can both export and import pricing entities between ServiceNow instances. For example, you can promote pricing entities such as price lists from a non-production instance to a target production instance. Each process involves a separate set of steps.

## Before exporting and importing pricing entities

Before you export your pricing entities to a target instance, note the following prerequisites:

-   **Import product-related entities to your target instance**

    Verify that your product catalog admin has first imported the product catalog base entities, product offering catalog, and product offerings to your target instance. Your pricing entities are associated with product offerings and catalogs, so the offering and catalog information must exist before you import pricing entities. For more information on the product entities that must be imported to your target instance, see [Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md).

-   **Export the update set for decision table changes to your target instance before exporting the associated pricing matrix or attribute adjustment**

    If you have a new version of pricing matrix that has decision table changes, such as a reference to a new product offering or a new attribute adjustment rule, ask your admin to export the named update set in the Price Management scope to your target instance. Then export the pricing matrix or attribute adjustment and import it in to the target instance. For more information, see [Export pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-pricing-entities.md) and [Import pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-pricing-entities.md).


## Promoting attribute adjustments

An attribute adjustment stores its rule as a decision table. The rows of the decision table identify characteristic options by sys\_id. When you import characteristics and characteristic options, they get new sys\_ids on the target instance and are matched to the source records by their Code. The pricing import uses the Code values to update the rule so that it refers to the target records.

For the rule to work on the target instance, promote an attribute adjustment in the following order:

1.  Commit the update set that contains the attribute adjustment rule on the target instance.
2.  Import the characteristics and characteristic options that the rule uses.
3.  Import the attribute adjustment.

During the pricing import, the decision rows and the product characteristics of the attribute adjustment are updated to the target sys\_ids. A characteristic option that already has the same sys\_id on both instances stays unchanged. The imported attribute adjustment is in the Draft state and gets a new number on the target instance, so search for it by its Code.

Consider an example of a Tier characteristic that has three options: Gold, Silver, and Bronze. The attribute adjustment rule adds a markup amount of 100 for Gold, 200 for Silver, and 300 for Bronze. The table shows how the Gold row changes as you promote the attribute adjustment.

|Stage|Gold option on the target|Gold row condition on the target|
|-----|-------------------------|--------------------------------|
|1. Update set committed|Doesn't exist yet|Tier is sys\_id A \(the Gold option on the source\)|
|2. Catalog entities imported|Exists, with Code TIER\_GOLD and a new sys\_id B|Tier is sys\_id A, which doesn't exist on the target, so the row can't match|
|3. Attribute adjustment imported|sys\_id B|Tier is sys\_id B. The import found Gold by its Code, TIER\_GOLD, so the markup of 100 applies to Gold again|

The Silver and Bronze rows change the same way. If you import the attribute adjustment before the catalog entities, the import can't find the options by Code, and the rows keep the source sys\_ids.

The pricing import doesn't update the reference qualifier of the rule's inputs. If an input's reference qualifier lists characteristic or characteristic option sys\_ids, it still lists the source sys\_ids after the import. The rule evaluates correctly, but the value list for that input in Workflow Studio is empty. You can't add or change rows for that input or test the decision table. To restore the value list, update the reference qualifier on the target instance with the target sys\_ids. For the steps, see [Import pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-pricing-entities.md).

To show only Gold and Silver in the value list for the Tier input, the reference qualifier on the source instance is `characteristic=<Tier sys_id>^sys_idIN<Gold sys_id>,<Silver sys_id>,` with the source sys\_ids. After the import, the Gold, Silver, and Bronze rows refer to the target options, but the reference qualifier still lists the source sys\_ids. No characteristic option on the target matches them, so the value list for Tier is empty. At transaction time, the rows still apply: a quote line with Gold gets the markup of 100. To show Gold and Silver again, replace the three sys\_ids in the reference qualifier with the sys\_ids of Tier, Gold, and Silver on the target instance.

## Export and import process for pricing entities

Follow these steps to export and import pricing entities.

|Step|Description|
|----|-----------|
|[Export pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-pricing-entities.md)|Export pricing entities from one instance to another. The entities are exported as JSON and are downloaded to your local download directory.|
|[View export job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-export-job-status.md)|Check the state of the export job.|
|[Import pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-pricing-entities.md)|Import pricing entities exported as JSON files to another instance.|
|[View import job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-import-job-status.md)|Check the state of the import job.|

