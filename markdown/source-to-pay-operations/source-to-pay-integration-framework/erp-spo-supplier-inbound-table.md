---
title: Supplier Stage inbound staging table
description: The Supplier Stage inbound \[sn\_fcms\_intg\_imp\_supplier\] staging table temporarily stores important data about suppliers before this data is sent to the primary table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/erp-spo-supplier-inbound-table.html
release: brazil
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [ERP Integration Framework, Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Supplier Stage inbound staging table

The Supplier Stage inbound \[sn\_fcms\_intg\_imp\_supplier\] staging table temporarily stores important data about suppliers before this data is sent to the primary table.

The following table lists the fields for the Supplier Stage inbound \[sn\_fcms\_intg\_imp\_supplier\] staging table.

|Field|Data type|Description|
|-----|---------|-----------|
|Company|String|Name of the company that the supplier is linked to.|
|Zip/Postal code|String|The zip code of the supplier location.|
|ERP source|String|ERP source from which data is imported.|

