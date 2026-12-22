---
title: Fixed asset integration
description: Fixed assets are created automatically in Source-to-Pay \(S2P\) on creation of a purchase order, when capitalization policy criteria are satisfied, and synchronized to the ERP system asynchronously.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/fixed-asset-integration.html
release: brazil
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Source-to-Pay integration framework, Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Fixed asset integration

Fixed assets are created automatically in Source-to-Pay \(S2P\) on creation of a purchase order, when capitalization policy criteria are satisfied, and synchronized to the ERP system asynchronously.

The following fields are added in the Fixed Asset table to integrate with the ERP systems:

-   Depreciation lifecycle
-   Depreciation term
-   Salvage value

Whenever the **Depreciated amount**, **Remaining value**, and **Salvage value** fields are updated in the ERP system, depending on the depreciation term defined in the ERP, the values are synced back to S2P for the corresponding fixed asset. A configurable scheduled job Fetch Fixed Asset Details defined in S2P determines the frequency to retrieve this data from the ERP system.

For more information on automatic fixed asset creation, see [Fixed asset creation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/fixed-asset-creation.md).

