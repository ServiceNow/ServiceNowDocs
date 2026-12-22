---
title: Customer Dispute Management data model
description: Customer Dispute Management stores disputes in a table that extends the complaint case. The record keeps the regulatory authorities that disputes are referred to in a table of its own.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/cdm-data-model.html
release: brazil
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 1
keywords: [customer dispute management, data model, tables]
breadcrumb: [Explore, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Customer Dispute Management data model

Customer Dispute Management stores disputes in a table that extends the complaint case. The record keeps the regulatory authorities that disputes are referred to in a table of its own.

## Tables

|Table|Extends|Description|
|-----|-------|-----------|
|CDM Complaint \(sn\_telco\_adr\_mgmt\_complaint\)|sn\_complaint\_case|Holds the customer dispute, including the submitter type, intake channel, key findings, dispute resolution code, and the impacted inventory. Audited.|
|CDM Regulatory Data \(sn\_telco\_adr\_mgmt\_regulatory\_data\)|None|Holds the regulatory authorities that disputes can be referred to, each with a name, description, and country. Audited.|

## Relationships

The dispute table relates to the following records:

-   Each dispute can reference one regulatory body, held in `sn_telco_adr_mgmt_regulatory_data` through the **Regulatory body name** field. A regulatory body can be referenced by many disputes.
-   Each regulatory body record references one country, held in `core_country`.
-   Each dispute can reference many product offering categories, held in `sn_prd_pm_product_offering_category`, as impacted inventory.
-   A dispute inherits the account, contact, consumer, and case fields from the complaint case it extends.

## Platform dependencies

The dispute and regulatory tables depend on `sn_complaint_case` from the Case Playbook for Complaints application, `sn_prd_pm_product_offering_category` from the product catalog, and `core_country` from the platform.

**Related topics**  


[Components installed with Customer Dispute Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/cdm-components-installed.md)

