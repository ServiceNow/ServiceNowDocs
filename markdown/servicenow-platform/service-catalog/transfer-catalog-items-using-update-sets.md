---
title: Transfer catalog items using update sets
description: Transfer catalog items published through Catalog Builder from one instance to another easily by using update sets that Catalog Builder creates each time you publish the item. For example, you can transfer catalog items created by a business user from a non-production to production instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-catalog/transfer-catalog-items-using-update-sets.html
release: australia
product: Service Catalog
classification: service-catalog
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Creating or editing catalog item template, Catalog Builder, Service Catalog, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Transfer catalog items using update sets

Transfer catalog items published through Catalog Builder from one instance to another easily by using update sets that Catalog Builder creates each time you publish the item. For example, you can transfer catalog items created by a business user from a non-production to production instance.

## Before you begin

You can access update sets for a catalog item only if it is created or modified in Catalog Builder.

Catalog Builder creates an update set only when you submit or publish the item. No update set exists while the item is in Draft state. Each publish creates a new update set, so an item that has been published several times has several update sets.

For information on creating a catalog item in Catalog Builder, see [Create a catalog item using a template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/create-cat-item-template-cat-builder.md).

For information on editing a catalog item in Catalog Builder, see [Edit a catalog item in Catalog Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/edit-cat-item-cat-builder.md).

Role required: catalog\_admin, catalog\_builder\_editor

## Procedure

1.  Access the update sets for a catalog item by navigating to **All &gt; System Update Sets &gt; Local Update Sets**.

2.  Search for the update sets by the name, `CB_<Template Name>_<Catalog Item Name>_<Date and Time Stamp>`. The timestamp identifies the publish that the update set belongs to.

    **Note:** If a catalog item contains related records such as Variables, Variable Sets, Available For, or Not Available For in a scope other than the current item scope, then such items are transferred in a batch where the related record update set's parent field is set as the update set of the parent catalog item. For more information, see [Update set batching](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/us-hier-overview.md).

3.  Transfer the update sets for the publishes you want to move from the source instance to the target instance.

    Catalog Builder creates these update sets in the Complete state, so you don't need to complete them manually. For more information, see [Update set transfers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/update-set-transfers.md).

    **Note:** If you want to set the prefix of update sets, use the **glide.sc.cb.item.update\_set\_prefix** property. The property defines the naming format for catalog item update sets. You can use a static name or optionally include the following variables: $\{template\_name\}, $\{item\_name\}, and $\{timestamp\}. Format example: CatalogItem\_$\{item\_name\}\_$\{timestamp\} Default value: CB\_$\{template\_name\}\_$\{item\_name\}\_$\{timestamp\}


**Parent Topic:**[Creating or editing catalog item template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/create-cat-item-template-cat-builder.md)

