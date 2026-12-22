---
title: KPI templates
description: KPI templates are created to define KPIs that can be used to measure supplier performance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/kpi-templates.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: concept
last_updated: "2026-08-24"
reading_time_minutes: 2
keywords: [KPI templates, Manual KPI, Automated KPI, Integration KPI]
breadcrumb: [Supplier Relationship and Performance Management configuration, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# KPI templates

KPI templates are created to define KPIs that can be used to measure supplier performance.

You can define KPI templates and thresholds to collect the metrics systematically for evaluating supplier performance. KPI templates can be of the following types:

-   **Manual KPI templates**: KPIs created from the manual KPI templates requires users \(internal or external\) to manually input KPI data based on the frequency schedules. This option is available both for quantitative and qualitative KPIs. For more information, see [Create manual KPI templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/create-kpi-template-slo.md).
-   **Automated KPI templates**: KPIs created from the automated KPI templates extract and calculate data directly from the specified table using a specified method \(count, sum, average, max, min, or latest value\) based on the frequency schedules. This option is only available for quantitative KPIs. For more information, see [Create automated KPI templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/create-auto-kpi-template.md).

    **Note:**

    To enable the Automated KPIs feature after an upgrade, run the fix scripts **KPI - Dec 25 records script** and **KPI - Dec 25 data records script**. For more information, see [Run fix scripts to enable Automated KPI collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/run-fixscript-automated-kpis.md).

-   **Integration KPI templates**: KPIs created from integration KPI templates retrieve data automatically from external sources such as FedEx DataWorks. The external source is specified in the **External source** field, which references the ERP source table. This option is only available for quantitative KPIs. For more information about FedEx DataWorks integration, see [FedEx Dataworks Integration for Supplier Lifecycle Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/fedex-dataworks-overview.md).

-   **[Create manual KPI templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/create-kpi-template-slo.md)**  
Create manual KPI templates to define KPIs that require users to manually input KPI data based on the frequency schedules.
-   **[Create automated KPI templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/create-auto-kpi-template.md)**  
Create automated KPI templates to eliminate manual data input by configuring data sources and calculation methods.

**Parent Topic:**[Supplier Relationship and Performance Management configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/configuring-supplier-performance-mgmt.md)

