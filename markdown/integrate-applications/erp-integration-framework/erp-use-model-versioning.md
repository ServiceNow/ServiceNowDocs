---
title: Use model versioning
description: Use model versioning in Zero Copy Connector for ERP \(Enterprise Resource Planning\) to determine the version of a model on development and production instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erp-use-model-versioning.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, model, version, variant, history]
breadcrumb: [ERP models, Using, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Use model versioning

Use model versioning in Zero Copy Connector for ERP \(Enterprise Resource Planning\) to determine the version of a model on development and production instances.

## Before you begin

For versioning to take place, the **sn\_erp\_integration.enableModelModification** system property must be set to true on your development instance. For more information about the system property, see [Building and managing models to work with ERP data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/work-with-erp-data-models.md).

Role required: sn\_erp\_integration.erp\_admin

## About this task

As you work with model records on a development instance, at certain intervals you’re likely to export the model, and then import the model to your production instance. Each time you export a model, the version number increases by one on the development instance. The version number appears in the model list and on individual model records. By checking the model list on your development and production instances, you can determine if the most recent version of a model is used on your production instance.

## Procedure

1.  Navigate to **All** &gt; **Zero Copy Connector for ERP** &gt; **Zero Copy Connector for ERP Home**.

2.  Open the ERP models page by selecting the models icon \[Omitted image "erpc-data-model-icon.png"\] in the side panel.

    View the **Version** column in the list.

    \[Omitted image "erp-model-versions1.png"\] Alt text: Model list with version column highlighted.

3.  Select a model in the list to open a record.

4.  View the version on the individual model record.

    \[Omitted image "erp-model-versions2.png"\] Alt text: Model record with version number highlighted.


**Parent Topic:**[Building and managing models to work with ERP data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/work-with-erp-data-models.md)

