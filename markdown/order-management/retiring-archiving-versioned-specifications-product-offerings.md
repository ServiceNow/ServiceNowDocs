---
title: Retiring or archiving versioned specifications and product offerings
description: As a product catalog manager, you can move a published specification or a product offering to a Retired state, and then to an Archived state when they are no longer in use or are being sold. When you retire a specification version, you can't use it in a product offering or create specification versions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/retiring-archiving-versioned-specifications-product-offerings.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retiring or archiving versioned specifications and product offerings

As a product catalog manager, you can move a published specification or a product offering to a Retired state, and then to an Archived state when they are no longer in use or are being sold. When you retire a specification version, you can't use it in a product offering or create specification versions.

Retiring and archiving are one-way states. A specification or product offering moves through the following states: In Draft, Published, Retired, and Archived. You can retire only a published record, and you can archive only a retired record. The following conditions apply when archiving or retiring a product offering or specification:

-   A retired or archived record is read-only, and you can't create new versions from it. You can create a version only from the latest published version.
-   Retired and archived records are treated as inactive.
-   Retiring a product offering changes only its state. The offering isn't removed from its catalogs or categories, and its related offerings don't change.
-   You can't retire a specification while published product offerings or other specifications use it.
-   While a specification version is retired or archived, you can't publish or modify the product offerings that use it. An error message appears and your change isn't saved. For example:

    ```
    Product Offering cannot be published or modified when the specification state is in the retired or archived state.
    ```

-   You can't retire a category while catalogs, categories, or product offerings are linked to it.
-   You can't retire a catalog while it has categories or while it's the default catalog.
-   You can't restore a retired or archived record. To sell a product again, copy the old product offering and publish the copy as a new product offering.

If your admin has turned on extended life cycle statuses, you can also retire a product offering or specification directly from the Staged state, without publishing it first. For details, see [Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md).

## How retired and archived versions affect orders and inventory

On an add order, you can't confirm an order line for a retired or archived product offering. The check runs when you confirm the order line, not when you create it, so an add order that you created while the offering was still published fails at confirmation and stays in the New state. For example:

```
Cannot confirm order line <order line number> because product offering is retired/archived
```

To complete the sale, add an order line that uses the latest published version of the offering to a new order, or cancel the order.

Change orders and delete orders against existing product inventory aren't affected. Retiring or archiving a product offering doesn't stop your customer's existing service from being changed or disconnected.

Existing product inventory stays on the earlier specification version until you upgrade it. For more information, see [Inventory upgrades to a new specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-specification-version-update.md).

-   **[Retire or archive a specification version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retire-archive-specification.md)**  
Move a published specification version to a Retired or Archived state when the version is no longer in use or being sold to your customers. When you retire a specification version, you can't use it in a product offering or create a specification version.
-   **[Retire or archive a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/retire-and-archive-product-offering.md)**  
Move a published product offering version to a Retired state, and then to an Archived state when it is no longer in use or being sold to your customers. When you retire a product offering version, you can't use it in a product catalog.

**Parent Topic:**[Publishing and managing catalog entity versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publishing-managing-catalog-entity-versions.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

