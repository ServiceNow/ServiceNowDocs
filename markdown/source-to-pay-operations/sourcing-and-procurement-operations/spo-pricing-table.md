---
title: Pricing \[sn\_shop\_m2m\_product\_contract\] table
description: The Pricing \[sn\_shop\_m2m\_product\_contract\] table stores contract-specific product pricing information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/spo-pricing-table.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Primary data tables, Reference, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Pricing \[sn\_shop\_m2m\_product\_contract\] table

The Pricing \[sn\_shop\_m2m\_product\_contract\] table stores contract-specific product pricing information.

This table contains the following fields.

|Field|Data type|Description|
|-----|---------|-----------|
|Contract|Reference|Contract associated with the supplier product.|
|Price|Currency|Single contractual price associated with the supplier product.|
|Maximum price|Currency|Maximum price from price breaks for the supplier product.|
|Minimum price|Currency|Minimum price from price breaks for the supplier product.|
|Original unit cost|Currency|Original unit cost of the supplier product.|
|Price type|Choice|Type of contractual pricing for the supplier product. The options are Single Price or Price Break.|
|Display name|String|Display name for this relation.|
|Price duration|Choice|Whether the contractual price is for a one-time purchase or a term purchase. The options are One Time or Term.|
|ERP source|Reference|ERP source system associated with the supplier product contract.|

**Parent Topic:**[Primary data tables for Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/spo-primary-data-tables.md)

**Related topics**  


[Fixed Asset \[sn\_fin\_fixed\_asset\] table]()

[Finance Exchange Rates \[sn\_fin\_fx\_rate\] table]()

[Ledger Account table]()

[GL rule \[sn\_fin\_gl\_rule\] table]()

[Threshold rule \[sn\_fin\_gl\_threshold\_rule\] table]()

[Industry \[sn\_fin\_industry\] table]()

[Ledger \[sn\_fin\_ledger\] table]()

[Legal Entity \[sn\_fin\_legal\_entity\] table]()

[Office Location table]()

[Organization \[sn\_fin\_organization\] table]()

[Approval Group \[sn\_shop\_approval\_group\] table]()

[Approval Rule \[sn\_shop\_approval\_rule\] table]()

[Approval Rule Composition table]()

[Attribute \[sn\_shop\_attribute\] table]()

[Attribute Set \[sn\_shop\_attribute\_set\] table]()

[Attribute Type \[sn\_shop\_attribute\_type\] table]()

[Delivery Location \[sn\_shop\_delivery\_location\] table]()

[Job Code \[sn\_shop\_job\_code\] table]()

[Payment Terms \[sn\_shop\_payment\_term\] table]()

[Price Break \[sn\_shop\_price\_break\] table]()

[Product group \[sn\_shop\_product\_group\] table]()

[Product Visuals \[sn\_shop\_supplier\_product\_artifact\] table]()

[Shipping methods \[sn\_shop\_shipping\_method\] table]()

