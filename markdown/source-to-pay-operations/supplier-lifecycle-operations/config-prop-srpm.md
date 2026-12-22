---
title: Properties for Supplier Relationship and Performance Management
description: Use the system property for Supplier Relationship and Performance Management to set the scale of the overall supplier score and the performance domain scores.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/config-prop-srpm.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: reference
last_updated: "2026-11-27"
reading_time_minutes: 1
breadcrumb: [Supplier Relationship and Performance Management configuration, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Properties for Supplier Relationship and Performance Management

Use the system property for Supplier Relationship and Performance Management to set the scale of the overall supplier score and the performance domain scores.

Enter `sys_properties.list` in the navigation filter and open the **sn\_kpi.scale\_factor** property.

**Note:** This property is available only if you have installed the KPI Framework \(com.snc.sn\_kpi\) plugin.

<table id="table_srpm_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**sn\_kpi.scale\_factor**

</td><td>

Scale factor for the overall supplier score and the performance domain scores. These scores are calculated from the weighted scores of the supplier’s KPIs, scaled by the value of this property, and displayed as a percentage on the **Performance** tab of the supplier record.-   Type: Integer
-   Default value: 100

For information about viewing these scores, see [View supplier performance dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/view-supplier-performance-dashboard.md).

</td></tr></tbody>
</table>**Parent Topic:**[Supplier Relationship and Performance Management configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/configuring-supplier-performance-mgmt.md)

