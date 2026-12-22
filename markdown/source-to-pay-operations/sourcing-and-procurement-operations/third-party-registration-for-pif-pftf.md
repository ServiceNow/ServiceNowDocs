---
title: Third‑party registration for PIF and PFTF integrations
description: Third‑party registration enables you to configure supplier integrations for Source-to-Pay Integration Framework \(PIF\) and Procurement File Transfer Framework \(PFTF\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/third-party-registration-for-pif-pftf.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-11-26"
reading_time_minutes: 1
breadcrumb: [Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Third‑party registration for PIF and PFTF integrations

Third‑party registration enables you to configure supplier integrations for Source-to-Pay Integration Framework \(PIF\) and Procurement File Transfer Framework \(PFTF\).

Navigate to **All** &gt; **Procurement Integrations** &gt; **Setup** &gt; **Third-Party Registration**. For third-party registration, following are the fields:

Supplier is required. The form has three options that decide which sections appear:

-   **cXML punchout support**: shows the cXML punchout setup section, which contains **Require catalog index file upload?**, **cXML domain** and **cXML identity** \(both required\), **User agent**, and a list of third-party cXML connections.
-   **APIs exchange**: shows the APIs configuration section with a list of third-party API connections.
-   **SpendInt API**: shows the SpendInt API section.

When you select **SpendInt API**, **Customer id** and **Provider name** are required.

|Field|Description|
|-----|-----------|
|Provider name|Unique identifier for the supplier.|
|Supplier|Name of the supplier in the ServiceNow records.|
|Customer id|Unique identifier for the customer.|
|Import catalog|Supplier is allowed to import catalog, which includes price and availability.|
|Post order|Supplier is allowed to post orders.|
|Import invoice|Supplier is allowed to import invoices.|
|Allow purchase order revision|Supplier allows purchase orders to be revised after confirmation.|
|Import shipment|Supplier is allowed to import shipments.|
|Allow multi location order|Supplier allows orders to be split for multi-location shipping.|

**Parent Topic:**[Procurement File Transfer Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/procurement-file-transfer-framework.md)

