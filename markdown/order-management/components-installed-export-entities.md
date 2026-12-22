---
title: Components installed with Export entities
description: Tables and user roles are installed with activation of the Export entities \(sn\_export\_entities\) plugin.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-export-entities.html
release: brazil
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Product Catalog Management reference, Lead-to-cash foundation, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Export entities

Tables and user roles are installed with activation of the Export entities \(sn\_export\_entities\) plugin.

## Roles installed

<table id="table_roles_export_entities"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Export user

 \[sn\_export\_entities.export\_user\]

</td><td>

Creates, reads, updates, and deletes records in the Catalog Export Request \[sn\_csm\_export\_catalog\_export\_request\] table.

</td><td>

None

</td></tr><tr><td>

Export import integrator

 \[sn\_export\_entities.export\_import\_integrator\]

</td><td>

For integration and service accounts that export and import catalog entities across instances.

</td><td>

-   sn\_export\_entities.export\_user
-   sn\_prd\_pm.product\_catalog\_admin, when installed
-   sn\_csm\_pricing.pricelist\_administrator, when installed
-   sn\_csm\_ctxrul\_mgt.context\_rule\_administrator, when installed

</td></tr></tbody>
</table>## Tables installed

<table id="table_tables_export_entities"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Catalog Export Request

 \[sn\_csm\_export\_catalog\_export\_request\]

</td><td>

Stores catalog export requests and tracks the status of each export job.

</td></tr></tbody>
</table>**Parent Topic:**[Product Catalog Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-reference.md)

