---
title: Operation-level security for models
description: Control access to model operations with user roles and groups.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erp-canvas-set-operation-level-security-on-a-model.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [erp, canvas, erp canvas, model, security, operation, model security, integration, data hub, zero, copy, connector, sap]
breadcrumb: [ERP model operations, Using, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Operation-level security for models

Control access to model operations with user roles and groups.

## Model operation security

Users with the sn\_erp\_integration.erp\_user role can read every model operation record, whatever roles and groups the operation specifies.

The roles and user groups on a model operation don't control who can view, edit, or clone the operation. They're checked only when the operation runs, for example when a remote table is queried, an extraction runs, or a flow runs the Use ERP Data action.

To run a model operation, you must have at least one of the roles specified on the operation or be a member of at least one of its user groups. If an operation has no roles and no user groups, it isn't restricted, and any user who can read the operation can run it. You can add multiple user roles and groups as needed.

If you don't have one of the operation's roles and aren't in one of its user groups, the operation is refused when it runs and returns a permission error, for example `User doesn't have access to the operation <operation sys_id>`. For help resolving the error, see [Zero Copy Connector for ERP troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-troubleshooting.md).

**Note:** Operations that are installed with a content pack store their roles as sys\_ids instead of role names. Because the runtime check compares role names, users who don't have the admin role are refused when they run these operations, even if they have one of the operation's roles. Models that you clone from a content pack keep the same stored roles.

On a single model, different operations can have different permissions. For example, a financial data model can have some users with only read access to review data, but they can't update or create a financial record. For that same model, you can give other users or groups access to update and create financial records.

\[Omitted image "erp-operation-security1.png"\] Alt text: Manage model page with create, read, and update operations that have user or group roles assigned for security.

## Security of existing operations

To help prevent disruptions, all existing model operations have been assigned the admin role and the erp\_user role by default.

You can edit these permissions on the existing operations at any time to suit your needs. To change the permissions, select the edit \(pencil\) icon \[Omitted image "pencil-outline-24.svg"\] Alt text: on the model operation card.

The **Edit operation** dialog shows the roles and user groups on an operation as pills. If there are more than fit on two rows, the list collapses to two rows and shows a button with the number of hidden items, for example **+3 more**. Select the button to see the full list, and select **Show less** to collapse it again. To remove a role or group, select the remove icon on its pill. When you save your changes, the message `Model operation permissions updated successfully.` appears.

\[Omitted image "erp-operation-security2.png"\] Alt text: Manage model page with create, read, and update operations that have the admin and erp\_user role assigned.

## Additional resources

To learn more about adding an operation, see [Add an operation to a model in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-manage-models-read-op.md).

You can clone a model even if you don't have the roles or user groups on its operations. For more information, see [Clone an ERP model in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-clone-data-model.md).

**Parent Topic:**[Add an operation to a model in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-manage-models-read-op.md)

