---
title: Zero Copy Connector for ERP release notes
description: The ServiceNow Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.The ServiceNow Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.The ServiceNow Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.The ServiceNow Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/zero-copy-connector-for-erp-rn.html
release: brazil
topic_type: topic
last_updated: "2026-10-20"
reading_time_minutes: 4
keywords: [erp, canvas, erp canvas, model, integration, data hub, zero, copy, connector, sap, erp data, connect]
breadcrumb: [App development and low-code release notes, Product release notes]
---

# Zero Copy Connector for ERP release notes

The ServiceNow® Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.

## About Zero Copy Connector for ERP

-   Retrieve and update data from an ERP system, such as SAP, SuccessFactors, Workday, or Oracle E-Business Suite.
-   Create models that include ERP system data in remote tables and extraction tables.
-   Use extracted and transformed data to build applications that access the models.
-   Accelerate application development with Zero Copy Connector for ERP content packs that contain predefined models and process extensions.

See [Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-overview.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Zero Copy Connector for ERP by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Additional requirements**

    SAP ECC, SAP S/4 HANA, and Oracle E-Business Suite \(12.2 and later\) are the available systems that integrate with Zero Copy Connector for ERP.


**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/build-automate-rn-landing.md)

## Brazil Patch 4 \(10.8.1, December 2026\)

The ServiceNow® Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.

### What's new

-   **[Operation-level permissions for models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-set-operation-level-security-on-a-model.md)**

    Control who can run each model operation by assigning user roles and user groups to it. Roles and groups are checked each time the operation runs, for example when a remote table is queried, an extraction runs, or a flow uses the Use ERP Data action. They don't control who can view, edit, or clone the operation. Existing operations are assigned the admin and erp\_user roles so current access isn't interrupted.

-   **[Timeout for RFC extractions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erpc-create-a-scheduled-extraction.md)**

    RFC extractions that never get a response from the MID Server are now set to Error after a timeout, instead of staying in progress. Set the timeout with the `sn_erp_integration.etl.rfc_response_timeout_minutes` system property. The default is 30 minutes, and a value of 0 or less turns it off. A MID Server response that arrives after the extraction is set to Error is ignored. OData and REST extractions aren't affected.


### What's changed

-   **[AI capabilities inactive by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/ai-in-zero-copy-connector-for-erp.md)**

    On new installations of the ServiceNow Otto for Zero Copy Connector plugin, the ERP data discovery and ERP data query skills, the Explore ERP models agentic workflow, and the AI agents are inactive. An admin must activate each one before users can use it. If you upgrade and these capabilities are already active, they stay active.

-   **[Run now for scheduled extractions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erpc-create-a-scheduled-extraction.md)**

    The **Run now** button on scheduled extractions appears only for users with the sn\_erp\_integration.erp\_admin or maint role. Users with only the platform admin role no longer see it.

-   **[Export models as an ERP admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erpc-export-and-import-custom-models.md)**

    Users with the sn\_erp\_integration.erp\_admin role can export models again, including internal models. The exported update set includes the application name, scope, and version.

-   **[Clone content pack models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-clone-data-model.md)**

    Cloning a model from a content pack now copies all of its operations, with their entities and fields, even when operations are restricted by roles or groups. Previously, the cloned model had blank model entities and entity fields.


### What's deprecated or removed

-   **[erp\_data\_pill role removed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-roles.md)**

    The erp\_data\_pill role was removed. The sn\_erp\_integration.erp\_user role replaces it, and users keep the same access.

-   **[Ask AI for adding a model entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/ai-in-zero-copy-connector-for-erp.md)**

    The capability to add an entity to a model by using Ask AI is no longer available in the product.

-   **[Scheduled extractions list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erpc-create-a-scheduled-extraction.md)**

    The **Edit** button no longer appears on the Scheduled Extractions list. To edit a scheduled extraction, select its name.


## Brazil Early Availability 2 \(10.7.1, October 2026\)

The ServiceNow® Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.

### What's new

-   **[Support for Workday RaaS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/obtain-data-from-workday-using-raas.md)**

    Add Workday RaaS reports to read operations by pasting a sample report response.


## Brazil Early Availability \(10.6.0, September 2026\)

The ServiceNow® Zero Copy Connector for ERP application enables you to connect to an Enterprise Resource Planning \(ERP\) system of record, query remote tables, and build data models to use ERP data. Zero Copy Connector for ERP was enhanced and updated in the Brazil release.

### What's new

-   **[Support for Oracle E-Business Suite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-oracle-rest-support.md)**

    Select Oracle E-Business Suite \(12.2 or later\) as the ERP software when you configure an ERP system record. Oracle E-Business Suite connects through REST.

-   **[Use Oracle EBS ISG services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-create-an-oracle-ebs-connection.md)**

    Add Oracle E-Business Suite Integrated SOA Gateway \(ISG\) services to a model using their Web Application Description Language \(WADL\) definitions. When you create a model entity for a WADL operation, Zero Copy Connector for ERP generates its fields from the operation's WADL and XSD definitions.

-   **[AI search for WADL service endpoints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-canvas-oracle-ebs-wadl-support.md)**

    Search for endpoints of discovered WADL services from the interface using AI Search.

-   **[Row count for the scriptable API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-api-getrowcount.md)**

    Call the `getRowCount()` method on the `API` class to return the total number of rows that a query matches without retrieving the records. Configure the query as you would for `execute()`.


