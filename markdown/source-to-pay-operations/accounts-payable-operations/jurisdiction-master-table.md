---
title: Jurisdictions main table
description: The reference \[sn\_fin\_jurisdiction\] table that the Jurisdiction field on the invoice tax line points to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/jurisdiction-master-table.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Jurisdictions main table

The reference \[sn\_fin\_jurisdiction\] table that the Jurisdiction field on the invoice tax line points to.

## Jurisdictions main table fields

The reference \[sn\_fin\_jurisdiction\] table holds the set of taxing jurisdictions that the tax integration matches against. Each jurisdiction's type and authority are defined once and reused on every tax line. The following table describes the fields.

|Field|Description|
|-----|-----------|
|Jurisdiction code|Unique code that identifies the jurisdiction and serves as its reference key \(example, SANTA\_CLARA\).|
|Jurisdiction name|Descriptive name of the jurisdiction \(example, "SANTA CLARA COUNTY TUT 2026 \(D22\).|
|Jurisdiction type|Level or category of the jurisdiction.|
|Tax authority|Taxing authority or levy associated with the jurisdiction \(example, Local Sales and Use Tax\).|

**Parent Topic:**[Accounts Payable Operations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/acc-pay-reference.md)

**Related topics**  


[Accounts Payable Operations properties]()

[Create New Invoice Line form]()

[Case exclusion reference fields]()

[Create invoice cost allocation form]()

[Outbound cost allocation staging table]()

[Distribution set form]()

[Create New Invoice case form]()

[Create New Invoice task form]()

[Invoice processing case form]()

[Tax lines]()

[Invoice exception form]()

[Request Help form]()

[Data required for invoice processing]()

[Invoice exception definition form]()

[Approval Rule form]()

[Approval Plan form]()

[Determination rule fields]()

[Accounts Payable Operations glossary]()

