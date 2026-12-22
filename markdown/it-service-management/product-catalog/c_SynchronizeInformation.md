---
title: Synchronize information
description: Certain information is synchronized between models, product catalog items, and vendor catalog items.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/product-catalog/c\_SynchronizeInformation.html
release: brazil
product: Product Catalog
classification: product-catalog
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Vendor catalog items, Product Catalog, Asset Management common applications, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Synchronize information

Certain information is synchronized between models, product catalog items, and vendor catalog items.

When working with models, product catalog items, and vendor catalog items, keep the following in mind:

-   Changes to model record update vendor catalog items automatically only if the vendor catalog items are published, not linked.
-   If a model is linked to a vendor catalog item, any changes to the model do not update the vendor catalog item.
-   After publishing a vendor catalog item or model to the hardware or software catalog, some fields become read-only on the vendor catalog item or product catalog item record. Information can only be updated on the model record.

List of synchronized fields:

-   Description
-   Short description
-   Name
-   Product ID
-   Price
-   Vendor
-   Specs
-   Features
-   Model
-   UPC
-   Model number
-   Cost
-   Manufacturer

**Parent Topic:**[Vendor catalog items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/product-catalog/c_ManageVendorCatalogItems.md)

**Related topics**  


[Create a vendor catalog item]()

[View a vendor list]()

