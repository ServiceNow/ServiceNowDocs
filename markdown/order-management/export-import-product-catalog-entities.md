---
title: Exporting and importing product catalog entities
description: As a product catalog admin, you can both export and import product catalog entities between ServiceNow instances. For example, you can promote catalog entities from a non-production instance to a production instance. Each process involves a separate set of steps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/export-import-product-catalog-entities.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Configuring product offerings and catalogs, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exporting and importing product catalog entities

As a product catalog admin, you can both export and import product catalog entities between ServiceNow instances. For example, you can promote catalog entities from a non-production instance to a production instance. Each process involves a separate set of steps.

## Managing product catalog entities

The first step before exporting product catalog entities is adding the **Code** field values to product catalog entities. The **Code** field value is used by the system to determine whether an entity is to be inserted or updated in the target instance.

You then choose the product catalog entities to be exported and run the export process.

After you export your product catalog entities, certain base entities must be imported first to your target instance, such as characteristics, characteristic options, template, and Unit of Measure \(UOM\), since they're referenced by product offerings, product specifications, and service specifications. For this reason, import certain product catalog entities to your target instance in the following order:

1.  Import the exported base entities.
2.  Import the product offering catalog if you're exporting product offerings.
3.  Import product offerings and product specifications.

## Export and import process

Follow these steps to export and import product catalog entities.

|Step|Description|
|----|-----------|
|[Add Code field values to catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/run-fix-script-sched-job-export.md)|Add the **Code** field values for the main product catalog entities on your source and target instances.|
|[Export product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/export-product-catalog-entities.md)|Export product catalog entities from one instance to another. The entities are exported as JSON and are downloaded to your local download directory.|
|[View export job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/view-export-job-status.md)|Check the state of the export job.|
|[Import product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/import-product-catalog-entities.md)|Import product entities exported as JSON files to another instance.|
|[View import job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/view-import-job-status.md)|Check the state of the import job.|

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/using-product-catalog.md)

[Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/product-catalog-managment.md)

