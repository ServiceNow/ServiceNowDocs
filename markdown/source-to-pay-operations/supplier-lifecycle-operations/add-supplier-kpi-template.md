---
title: Create KPIs by adding suppliers to a KPI template
description: Add suppliers to KPI templates to generate KPI records and collection tasks automatically.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/add-supplier-kpi-template.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Supplier Lifecycle Operations, SLO, Source-to-Pay Workspace, KPI template, collection tasks, Performance management, Suppliers, segmentation rule]
breadcrumb: [Supplier Relationship and Performance Management configuration, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Create KPIs by adding suppliers to a KPI template

Add suppliers to KPI templates to generate KPI records and collection tasks automatically.

## Before you begin

Role required: sn\_kpi.admin or sn\_slm.manager or sn\_slm.admin

## About this task

The **Supplier** related tab for a KPI template displays the following information:

-   Automatically displays suppliers that match a segmentation rule that is linked to this KPI template.
-   Displays suppliers that you add manually by selecting **Add**.

## Procedure

1.  Navigate to **All** &gt; **Supplier Lifecycle Operations** &gt; **Source-to-Pay Workspace**.

2.  Select the list icon \(\[Omitted image "cases-list-icon.png"\] Alt text: List icon.\) and navigate to **Lists** &gt; **Performance management** &gt; **KPI Templates**.

3.  In the Name column, select the link to the KPI template.

4.  Select the **Suppliers** tab and select **Add**.

    The Add supplier dialog box is displayed which shows the list of existing suppliers. You can select suppliers from this list to generate template-corresponding KPIS for the selected suppliers.

5.  Select **Add**.

    Template-corresponding KPIs are created for the added suppliers and the newly added supplier is shown in the **Suppliers** related tab for the KPI template. Also, corresponding KPI collection tasks are created for the suppliers.

    **Note:** The same result can be achieved by adding a template to a supplier record.


## What to do next

[Run segmentation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/run-segmentation-rule.md).

**Parent Topic:**[Supplier Relationship and Performance Management configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/configuring-supplier-performance-mgmt.md)

