---
title: Exporting and importing product catalog entities
description: As a product catalog admin, you can both export and import product catalog entities between ServiceNow instances. For example, you can promote catalog entities from a non-production instance to a production instance. Each process involves a separate set of steps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/export-import-product-catalog-entities.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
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

Import doesn't preserve the sys\_ids of catalog entities. If flows or subflows on the target instance reference catalog entities by sys\_id, update those references to the sys\_ids of the entities on the target instance.

## Export and import process

Follow these steps to export and import product catalog entities.

|Step|Description|
|----|-----------|
|[Add Code field values to catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-fix-script-sched-job-export.md)|Add the **Code** field values for the main product catalog entities on your source and target instances.|
|[Export product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-product-catalog-entities.md)|Export product catalog entities from one instance to another. The entities are exported as JSON and are downloaded to your local download directory.|
|[View export job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-export-job-status.md)|Check the state of the export job.|
|[Import product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-product-catalog-entities.md)|Import product entities exported as JSON files to another instance.|
|[View import job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-import-job-status.md)|Check the state of the import job.|

## Export and import product catalog entities using REST APIs

By default, the `sn_export_entities.export_import_signature_enabled` property is set to true, requiring export payloads to be signed using RS256. The target instance verifies the signature during import and returns a 400 SIGNATURE\_REQUIRED error if the payload is unsigned.

Signing and signature verification are optional. To disable both, set the property to false. If you keep signing enabled, configure signing and signature verification on the source and target instances before running your first REST API export and import.

|Step|Description|
|----|-----------|
|[Set up signing for catalog export payloads](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-export-signing.md)|On the export instance, set up a cryptographic module and key, a module access policy, and the signing properties. Give the public certificate and key ID to the admins of each import instance.|
|[Set up signature verification for catalog imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-import-verification.md)|On the import instance, set up signature verification so that the instance accepts payloads signed by the export instance.|
|[Export catalog entities through the REST API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/catalog-export-api.md)|Export catalog entities with the Catalog Export API, then get the signed payload from `GET /export/job/{job_id}/data`.|
|[Import catalog entities through the REST API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/catalog-import-api.md)|Import the payload with `POST /import` on the Catalog Import API. The import instance verifies the signature before it imports the entities.|

-   **[Add Code field values to catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/run-fix-script-sched-job-export.md)**  
Add the Code field values for the main product catalog entities. The system uses this field as a way to identify catalog entities uniquely and to determine whether the Code field values for an export catalog entity are to be inserted or updated in the target instance.
-   **[Export product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-product-catalog-entities.md)**  
Export product catalog entities as a JSON file and save the file to your local download directory so that it can be imported to another ServiceNow instance.
-   **[View export job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-export-job-status.md)**  
Check the status of an export job for product catalog or pricing entities to see if it's in progress or completed.
-   **[Import product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/import-product-catalog-entities.md)**  
Import product catalog entities by using the ServiceNow Platform import function.
-   **[View import job status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-import-job-status.md)**  
Check the status of an import job for product catalog or pricing entities.
-   **[Set up signing for catalog export payloads](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-export-signing.md)**  
Set up signing on the export instance so that catalog export payloads are signed with RS256 by using a key in a Key Management Framework \(KMF\) cryptographic module, and the import instance can verify where they came from.
-   **[Set up signature verification for catalog imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-import-verification.md)**  
Set up signature verification on the import instance so that it accepts catalog imports only when they are signed by an export instance that you trust.

**Parent Topic:**[Maintaining and scaling the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/maintaining-scaling-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

