---
title: SpendInt APIs
description: SpendInt APIs allow external procurement systems to send catalog, pricing, order, and shipment data to ServiceNow, synchronizing procurement data from third-party systems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/spendint-api-spo.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 6
keywords: [SpendInt API, inbound REST API, procurement integration, Source-to-Pay Integration Framework, catalog ingestion, price updates, order acknowledgements, shipment updates, sn\_spend\_intg]
breadcrumb: [Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# SpendInt APIs

SpendInt APIs allow external procurement systems to send catalog, pricing, order, and shipment data to ServiceNow, synchronizing procurement data from third-party systems.

The Source-to-Pay Integration Framework provides the SpendInt API in the **sn\_spend\_intg** namespace. The API supports data-level, asynchronous integrations where external systems send updates to ServiceNow after the source system changes data.

## Before you begin

Register the supplier in Third-Party Registration with **SpendInt API** selected. For more information, see [Third‑party registration for PIF and PFTF integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/third-party-registration-for-pif-pftf.md).

## Purpose and usage

SpendInt APIs are appropriate when procurement data is created or managed outside ServiceNow and must be pushed into ServiceNow to support purchasing, fulfillment, and financial workflows.

## Supported data scenarios

A dedicated SpendInt endpoint under the `/api/**sn\_spend\_intg**/spendint` path handles each inbound procurement scenario.

**Important:** The Spend Invoice API \(`POST /**sn\_spend\_intg**/spendint/invoice`\) is not supported. To create invoices from external systems, use the [AP Invoice API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/ap-invoice-api.md).

<table><thead><tr><th>

Data scenario

</th><th>

Purpose

</th><th>

SpendInt API

</th></tr></thead><tbody><tr><td>

Catalog ingestion

</td><td>

Create or update supplier products, product models, categories, and related attributes

</td><td>

`POST /**sn\_spend\_intg**/spendint/catalog`

</td></tr><tr><td>

Price updates

</td><td>

Update pricing for existing supplier product records

</td><td>

`POST /**sn\_spend\_intg**/spendint/price`

</td></tr><tr><td>

Availability updates

</td><td>

Update product availability or stock information

</td><td>

`POST /**sn\_spend\_intg**/spendint/availability`

</td></tr><tr><td>

Order acknowledgements

</td><td>

Send order confirmation details after a purchase is submitted

</td><td>

`POST /**sn\_spend\_intg**/spendint/orderack`

</td></tr><tr><td>

Shipment updates

</td><td>

Send shipping and delivery status for orders

</td><td>

`POST /**sn\_spend\_intg**/spendint/shipment`

</td></tr><tr><td>

Invoice ingestion

</td><td>

Send invoice data generated in external systems into ServiceNow.

 **Important:** The Spend Invoice API \(`POST /**sn\_spend\_intg**/spendint/invoice`\) is not supported. To create invoices from external systems, use the [AP Invoice API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/ap-invoice-api.md).

</td><td>

`POST /**sn\_spend\_intg**/spendint/invoice`

</td></tr></tbody>
</table>For details about individual APIs, request payloads, and field mappings, see the [SpendInt API reference documentation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/api-reference/spendint-api.md).

## Data processing

SpendInt endpoints receive inbound payloads and write them to integration staging tables managed by the Source-to-Pay Integration Framework. The framework then validates and transforms the data into the appropriate procurement records, such as products, orders, or shipments.

This design separates data ingestion from record creation, allowing consistent handling of supplier data across integration scenarios.

## Model matching during catalog ingestion

During catalog ingestion, the framework determines a supplier product's model through two paths. By default, the framework uses manufacturer part number matching. When a Software Product Definition is found, SAM Pro uses that definition instead.

-   **Hardware Asset Management \(HAM\), Enterprise Asset Management \(EAM\), Software Asset Management \(SAM\) without Pro, and SAM Pro when no Software Product Definition is found**
    -   The system searches for a model using the manufacturer part number and manufacturer.
    -   If found, the model is assigned to the supplier product. Otherwise, a new model is created.
    -   If the manufacturer part number is empty, the supplier part number is used as the model number.
    -   Supplier part number is mandatory and determines whether the supplier product is created or updated.
-   **SAM Pro when Software Product Definition is found**
    -   The manufacturer part number is matched to the publisher part number on the Software Product Definition.
    -   SAM Pro uses that definition to find or create the canonical software model.
    -   The imported manufacturer is not used in this path.
    -   The canonical model is assigned to the supplier product.

## Access and processing

The SpendInt API receives data that external systems send. It does not pull catalogs from external systems. All SpendInt endpoints accept POST requests, and callers must have the `sn_spend_intg.procurement_integrator` role.

By default, each request is processed asynchronously. To process a request immediately, add the `mode=sync` query parameter.

The structure of the payload, not the endpoint, determines how the request is processed. The system identifies the payload type from its top-level key.

-   `products`: catalog payload. Price and availability updates are also sent in the catalog payload format.
-   `sales_order_lines`: order acknowledgement payload.
-   `shipment_lines`: shipment payload.
-   `invoice_lines`: invoice payload. Not supported. See the important note above the endpoints table.

A catalog payload must include the `customer_id`, `catalog_id`, `supplier_id`, and `products` attributes. A successful request returns a 200 response with `{"response": "success"}`. If the request is not valid, the response is a 400 error with a list of messages.

Punchout suppliers use separate endpoints under `/api/sn_spend_intg/punchout/{supplier sys_id}` for the order message, order confirmation, and shipping confirmation.

## System properties

<table><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

`sn_spend_intg.rest.payload.processor.factory`

Type: String

Default value: `DefaultPayloadProcessorFactory`

</td><td>

Specifies a custom payload processor factory class. Change it only if you want to use custom processors.

</td></tr><tr><td>

`sn_spend_intg.third_party_integration.error.batch_size`

Type: Integer

Default value: `100`

</td><td>

The maximum number of import errors in each outbound error record.

</td></tr></tbody>
</table>**Parent Topic:**[Integrate Sourcing and Procurement Operations with other applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/integrating-spo.md)

**Related topics**  


[Sourcing and Procurement Operations integration with Asset Management]()

[Sourcing and Procurement Operations integration with Employee Center]()

[Sourcing and Procurement Operations integration with third-party sourcing solutions]()

[Sourcing and Procurement Operations integration with Third-party Risk Management]()

[Sourcing and Procurement Operations integration with Project Management]()

[Sourcing and Procurement Operations integration with Celonis]()

[Sourcing and Procurement Operations integration with Field Service Management]()

[Source-to-Pay Operations integration with Contract Management Pro]()

[ERP source validation on Sourcing and Procurement Operations objects]()

[Procurement File Transfer Framework]()

