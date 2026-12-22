---
title: Install Zero Copy Connector for ERP
description: Install Zero Copy Connector for ERP from the ServiceNow Store, so that you can connect to SAP and other ERP systems and start building models on the ServiceNow AI Platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/install-erp-integration.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-10-23"
reading_time_minutes: 2
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, install, store]
breadcrumb: [Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Install Zero Copy Connector for ERP

Install Zero Copy Connector for ERP from the ServiceNow Store, so that you can connect to SAP and other ERP systems and start building models on the ServiceNow AI Platform.

## Before you begin

For a complete list of prerequisites for installing Zero Copy Connector for ERP, including licensing information, see [Requirements for installing Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-prereqs-for-installation.md).

Role required: admin

## About this task

Before you can configure ERP systems, build models, or work with ERP data on the ServiceNow AI Platform, you must install Zero Copy Connector for ERP from the ServiceNow Store. Than, confirm entitlements for the product and its dependent applications.

## Procedure

1.  Go to the [ServiceNow Store](https://store.servicenow.com).

2.  In search enter, `Zero Copy Connector for ERP`.

3.  Select the **Zero Copy Connector for ERP** tile.

4.  Select **Buy**.

5.  Log in using your ServiceNow credentials.

    Federal customers should select **Are you a federal customer?** and follow the instructions. If you don't have ServiceNow credentials and aren't a federal customer, select **Are you a customer who doesn't have ServiceNow ID?** and follow the instructions.

6.  Check that you have entitlements \(or licenses\) to the product and dependent applications by viewing **Your Subscription Status**.

7.  Select **Request Install**.

8.  When complete, confirm the installation of Zero Copy Connector for ERP.

9.  Select **Close** to return to the ServiceNow Store.


## Result

Zero Copy Connector for ERP is installed on your instance. Complete the post-installation steps below before configuring ERP systems or building models.

## What to do next

An admin or a user with the sn\_erp\_integration.erp\_admin role must enable the **sn\_erp\_integration.enableModelModification** property for you to edit, customize, and clone ERP models and tables.

-   The property must be enabled on the correct scope.
-   After enabling the property, Zero Copy Connector for ERP retrieves all tables and BAPIs \(Business Application Programming Interface\) to use when managing models.
-   The property must be configured for either a non-production or production state. \(Enabling the property on a production instance can create metadata records when new models and fields are added in Zero Copy Connector for ERP.\)
-   System properties are maintained in the System Property table \[sys\_properties\], which you can access by entering `sys_properties.list` directly in the Navigator Filter.

**Parent Topic:**[Configuring Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-integration-configuration-overview.md)

