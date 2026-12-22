---
title: Add an operation to a model in Zero Copy Connector for ERP
description: Add an operation to an ERP model in Zero Copy Connector for ERP to define how the model retrieves data, writes data, or creates a new instance of the business object.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-manage-models-read-op.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, model, operation, create, update, read, crud]
breadcrumb: [Using, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Add an operation to a model in Zero Copy Connector for ERP

Add an operation to an ERP model in Zero Copy Connector for ERP to define how the model retrieves data, writes data, or creates a new instance of the business object.

## Before you begin

Role required: sn\_erp\_integration.erp\_admin

This video was recorded in the Zurich release.

\[Omitted video\] Description: Video that shows how to add an operation to a model in Zero Copy Connector for ERP.

-   Read operations retrieve ERP data by reading a table or using a BAPI, RFC, OData, or REST.
-   Update operations use a BAPI, RFC, OData, IDoc, or REST to write updates to the ERP system.
-   Create operations use a BAPI, RFC, OData, IDoc, or REST to create an instance of the business object in the SAP system.

**Note:** For update operations where ETag is required and OData services are used, the ETag is fetched by default and sent with the update call. Verify that you don't make overriding changes.

## Procedure

1.  Navigate to **All** &gt; **Zero Copy Connector for ERP** &gt; **Zero Copy Connector for ERP Home**.

2.  Open the ERP model page by selecting the models icon \[Omitted image "erpc-data-model-icon.png"\] Alt text: in the side panel.

3.  Select the model to which you want to add an operation.

4.  Select the **Manage model** button.

5.  Select **Add model operation**.

    \[Omitted image "erpc-model-operation-page-manager-ys2.png"\] Alt text: Add model operation button appears on the ERP model manager page.

6.  In the **Select operation** field, specify the type of operation you're adding.

    -   **Update** sends data back to write to the ERP system.
    -   **Read** reads and retrieves data from the ERP system and brings it onto the ServiceNow AI Platform.
    -   **Create** is used to create a new instance of the business object in the SAP system.
    \[Omitted image "erpc-add-operation-modal.png"\] Alt text: Specify the type of operation you're adding

7.  Select the user roles or user groups that can run the model operation; If you don't select any, the operation isn't restricted.

    The roles and user groups control who can run the operation, not who can view, edit, or clone it. The roles and user groups are checked each time the operation runs.

    To prevent disruptions, all existing model operations have been assigned the admin role and the erp\_user role by default. You can edit these permissions on the existing operations at any time to suit your needs. To change the permissions, select the edit \(pencil\) icon \[Omitted image "pencil-outline-24.svg"\] Alt text: on the model operation card. For more information about model operation security, see [Operation-level security for models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-set-operation-level-security-on-a-model.md).

    If you select more roles or groups than fit on two rows, each list collapses to two rows and shows a button with the number of hidden items, for example **+3 more**. Select the button to see the full list, or select **Show less** to collapse it again. To remove a role or group, select the remove icon on its pill.

    \[Omitted image "erpc-add-operation-model-roles-groups.png"\] Alt text: Specify the user roles and groups.

8.  Select **Save**.

    The operation tile is displayed with the roles and groups you added.

    \[Omitted image "erp-operation-security1.png"\] Alt text: Manage model page with create, read, and update operations that have user or group roles assigned for security.


## Result

The foundation of the operation is created.

## What to do next

Next, you must add the read or update entity to the operation. For more information, see [Adding an entity to a Zero Copy Connector for ERP model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/add-an-entity-to-model.md).

You can select the delete icon \(\[Omitted image "trash-outline-24.svg"\]\) on the operation's card to remove any operations you don't need, or to start over.

-   **[Operation-level security for models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-set-operation-level-security-on-a-model.md)**  
Control access to model operations with user roles and groups.
-   **[Add joins between ERP tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-add-join-data-model.md)**  
Link multiple ERP \(Enterprise Resource Planning\) tables to build an ERP model in Zero Copy Connector for ERP using table joins.

**Parent Topic:**[Using Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/work-with-erp-systems-connections-and-remote-tables.md)

