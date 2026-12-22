---
title: Inventory upgrades to a new specification version
description: When you publish a new version of a product or service specification, existing product inventory still points to the earlier version. Upgrade the inventory to move it to the new version through change orders, so that later MACD \(Move, Add, Change, Disconnect\) operations on that inventory use the new version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-specification-version-update.html
release: brazil
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 4
breadcrumb: [Specification versioning, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Inventory upgrades to a new specification version

When you publish a new version of a product or service specification, existing product inventory still points to the earlier version. Upgrade the inventory to move it to the new version through change orders, so that later MACD \(Move, Add, Change, Disconnect\) operations on that inventory use the new version.

Updating specification versions helps with:

-   Introducing new characteristics along with their options.
-   Adding new options to existing characteristics and removing existing characteristics or their options.
-   Renaming existing characteristics and options.
-   Incorporating new relationships and updating or removing existing relationships.
-   Adding compatibility rules.

## Specification version updates

The following list shows the types of specification version updates that can occur:

-   Characteristics
    -   New
    -   Changed - enumerations
    -   Removed
-   Child Relationships \(bundled/composed\)
    -   New
    -   Removed
    -   Change cardinality
-   Horizontal Relationships/Compatibility Rules
-   Attribute Mapping Rules

## How the upgrade inventory job works

When you upgrade inventory, an upgrade inventory job moves the product inventory that uses an earlier specification version to the latest published version, as follows:

1.  On an earlier version of a product or service specification, you select **Upgrade inventory**. This action appears only on a version that isn't the latest published version.
2.  An upgrade inventory job is created in the Ready state. Its source specification is the version that you upgrade from, and its target specification is automatically set to the latest published version of the same specification.
3.  The job is validated. If a validation fails, the job moves to the Error state and the **Error Message** field shows the reason. For example, the job fails if the source or target specification has no product offering.
4.  The job moves to the In progress state and adds one inbound queue record for each active product inventory record that uses the source specification. Inbound queue records are processed every 15 minutes.
5.  For each inbound queue record, a change order is created against the latest published product offering of the target specification, or against the target service specification. The change order is in the New state for you to review and approve. When the change order is created, the inbound queue record moves to the Completed state and its **Record id** field shows the change order number. If the change order can't be created, the inbound queue record moves to the Error state.
6.  A scheduled job that runs every 4 hours sets the upgrade inventory job to Completed when no inbound queue records are still in progress. A Completed job can include inbound queue records that failed. Completed means that the change orders were created. It doesn't mean that the change orders are fulfilled.

## How characteristic values are carried over

Each change order that the job creates carries over characteristic values as follows:

-   Characteristics that exist in both versions keep their existing values.
-   A new mandatory characteristic gets its default characteristic option. If the characteristic has no options, it's left empty.
-   New optional characteristics aren't added.
-   New mandatory bundled child products are added.

On the change order, each order line item shows the previous and current value of each characteristic. You can't enter characteristic values on the job. To change a value, update the characteristic option on the change order before you approve it.

## Upgrade inventory workflow

1.  Verify that change orders can update the specification version of product inventory. For more information, see [Enable specification version updates in change orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update.md).
2.  Upgrade the inventory from the earlier specification version, and then review and process the generated change orders. For more information, see [Upgrade inventory to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update-silent-batch-utility.md).
3.  Monitor the upgrade inventory job and resolve any errors. For more information, see [Monitor upgrade inventory jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-view-upgrade-inventory-job-status.md).

-   **[Enable specification version updates in change orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update.md)**  
Verify that change orders can move product inventory to a newer specification version, so that the change orders that the upgrade inventory job creates can be processed.
-   **[Upgrade inventory to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configure-specification-version-update-silent-batch-utility.md)**  
Upgrade existing product inventory from an earlier specification version to the latest published version, so that your customers' inventory reflects the changes in the new version.
-   **[Monitor upgrade inventory jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-view-upgrade-inventory-job-status.md)**  
View the status of an upgrade inventory job and find out why records failed.

**Parent Topic:**[Specification versioning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-specifications.md)

