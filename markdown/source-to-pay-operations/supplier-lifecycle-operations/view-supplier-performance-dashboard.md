---
title: View supplier performance dashboard
description: You can view the overall supplier score, risk score, individual KPI scores, and performance domain-specific scores in the supplier performance dashboard.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/view-supplier-performance-dashboard.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Supplier Lifecycle Operations, supplier performance dashboard, supplier score, risk score, performance domain, KPI scores]
breadcrumb: [Using Supplier Relationship and Performance Management, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# View supplier performance dashboard

You can view the overall supplier score, risk score, individual KPI scores, and performance domain-specific scores in the supplier performance dashboard.

## Before you begin

Role required: sn\_kpi.admin or sn\_slm.manager or sn\_slm.admin

## Procedure

1.  Navigate to **All** &gt; **Supplier Lifecycle Operations** &gt; **Source-to-Pay Workspace**.

2.  Under Quick actions, select Manage my suppliers.

3.  Under My suppliers, select the legal name of the supplier.

4.  Select the **Performance** tab.

    The **Performance** tab displays the overall score and risk profile of the supplier. You can also view the performance domain-wise KPI scores of the supplier.

    **Note:** From the March 2026 Brazil release, all scores are calculated up to three decimal places. To implement this change, [Run fix script to update the KPI weighted score field in the KPI score table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/run-fixscript-update-kpi-weighted-score.md).

    All the KPIs are grouped by the performance domain set in the KPI template that they were created from.

    \[Omitted image "kpi-dashboard.png"\] Alt text: Dashboard with the supplier score trend, supplier risk, performance domains, and KPI cards for overall ESG.

    **Note:** If **FedEx Dataworks** is integrated, the **FedEx Dataworks - supplier performance benchmarking** section is accessible for suppliers that have a FedEx Dataworks Supplier ID. Relationship managers can retrieve FedEx Dataworks logistics performance metrics for those suppliers. For more information see, [View supplier metrics using FedEx Dataworks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/fedex-supplier-performance-benchmarking.md).


## Result

The supplier performance dashboard is displayed with information on the latest scores of the supplier.

**Parent Topic:**[Using Supplier Relationship and Performance Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/using-supplier-relationship-and-performance-management.md)

**Related topics**  


[Using Supplier Relationship and Performance Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/using-supplier-relationship-and-performance-management.md)

[Run segmentation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/run-segmentation-rule.md)

[Complete a KPI collection task from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/complete-kpi-task-spw.md)

[Complete a KPI collection task from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/complete-kpi-task-scp.md)

[View KPI data from the List page of the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/view-kpi-data-slo.md)

[Manage supplier KPIs from the supplier record page of the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/kpi-mgmt-tab-supplier.md)

