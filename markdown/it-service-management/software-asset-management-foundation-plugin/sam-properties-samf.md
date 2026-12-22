---
title: Basic Software Asset Management properties
description: You can set default reconciliation properties such as reconciliation run with custom license metrics, and reconciliation debugging settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/software-asset-management-foundation-plugin/sam-properties-samf.html
release: brazil
product: Software Asset Management Foundation plugin
classification: software-asset-management-foundation-plugin
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Basic Software Asset Management Administration, Basic Software Asset Management, ITSM Software Asset Management, Asset Management common applications, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Basic Software Asset Management properties

You can set default reconciliation properties such as reconciliation run with custom license metrics, and reconciliation debugging settings.

These properties are available for Basic Software Asset Management.

To access these properties, navigate to **Software Asset** &gt; **Administration** &gt; **Properties**.

<table id="table_ygc_2lb_dbb"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Run reconciliation with all available custom license metricscom.snc.samp.recon.enablecustommetrics

</td><td>

Enable custom license metrics when running reconciliation.

 If you have a custom license metric configured, it is not applied when this property is set to **No**.

 -   **Type**: Reconciliation
-   **Default value**: Yes

</td></tr><tr><td>

Enable debugging of reconciliation resultscom.snc.samp.debug

</td><td>

Enable debugging of reconciliation results to troubleshoot a result.

 **Note:** Enabling debugging may have an impact on performance.

 -   **Type**: Reconciliation
-   **Default value**: No

</td></tr></tbody>
</table>**Parent Topic:**[Basic Software Asset Management Administration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/software-asset-management-foundation-plugin/c_SAMAdministrationSAMF.md)

