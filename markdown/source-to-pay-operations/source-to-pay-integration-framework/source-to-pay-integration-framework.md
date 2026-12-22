---
title: Source-to-Pay integration framework
description: Within the Source-to-Pay \(S2P\) integration framework, you can install an optional third-party ERP application that supports primary data, fixed assets, purchase order, receipt, invoice, and tax integrations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/source-to-pay-integration-framework.html
release: brazil
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 3
breadcrumb: [Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Source-to-Pay integration framework

Within the Source-to-Pay \(S2P\) integration framework, you can install an optional third-party ERP application that supports primary data, fixed assets, purchase order, receipt, invoice, and tax integrations.

Primary data entities include:

-   Supplier
-   Profit center
-   Cost center
-   Ledger accounts
-   Purchase organizations
-   Asset category
-   Material mapping
-   Unit of measure

While the third-party application is the system of record for primary data, S2P is the system of record for purchase orders and receipts. Invoices are either created manually in S2P or through an external supplier portal \(for example, Ariba\). For tax calculation and integration, see [Tax calculations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/tax-calculations.md).

The integration between S2P and the third-party application requires settings on both sides so that these applications function properly together.

-   [Integration settings on Source-to-Pay side](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/source-to-pay-integration-framework/integration-settings-psm-side.md)
-   Integration setting on the third-party side.

## Applications required for third-party integration

The integration requires the ERP Integration Framework store application.

## Permissions and roles for third-party integration

The following ServiceNow roles are required for integration:

-   System administrator \(admin\) for installation of the integration application.
-   Procurement Specialist \(sn\_shop.procurement\_specialist\) for defining the ERP source.
-   FCA Integration user \(sn\_fcms\_intg.integration\_user\) for ERP source configurations such as web service authorization, web services for Park and Post, Reverse, and User and Role mapping.

    Add the following roles to the FCA Integration user:

    -   Import\_transformer
    -   Soap

## MID Server required for third-party integration

This integration requires an installed and configured MID Server in your ServiceNow instance to connect to the ERP system server. See [Installing the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-installation.md) for details.

**Note:** The MID Server integration is required only for an ERP integration using SOAP services.

## Procurement Integration Framework and Procurement File Transfer Framework

The Procurement Integration Framework \(PIF\) \(scope `sn_spend_intg`\) provides staging tables, transform maps, and workflows that exchange catalog, price, availability, ordering, shipment, and invoice data with third-party suppliers. PIF requires the ERP integration plugin \(`sn_fcms_integrations`\).

The Procurement File Transfer Framework \(PFTF\) \(scope `sn_spend_ftp_intg`\) extends PIF with SFTP file transfer for systems that cannot use REST or SOAP. PFTF requires PIF, the IntegrationHub SSH and SFTP action steps, and the IntegrationHub REST flow trigger. You also need a MID Server and an SFTP server.

PIF and PFTF use the following roles:

-   Integration admin \(`sn_spend_intg.admin`\) has access to the outbound interface tables.
-   Procurement Integrator \(`sn_spend_intg.procurement_integrator`\) is required to call the SpendInt REST API endpoints.

PIF and PFTF use the following system properties:

-   `sn_spend_intg.rest.payload.processor.factory` \(default `DefaultPayloadProcessorFactory`\)
-   `sn_spend_intg.third_party_integration.error.batch_size` \(default 100\)
-   `sn_spend_ftp_intg.filebased.payload.processor.factory` \(default `DefaultPayloadProcessorFactory`\)

To set up the integration:

1.  Install PIF and its required plugin.
2.  For file transfer, install PFTF and set up the MID Server and the SFTP server.
3.  Assign the roles to your integration users.
4.  Register each supplier in Third-Party Registration and create the category and unit mappings. For the registration and file-transfer tasks, see the Sourcing and Procurement Operations documentation.
5.  For REST, have the third party send data to the SpendInt API endpoints.
6.  For file transfer, configure the six data sources, activate and schedule the six scheduled imports, and create FTP Integration Configurations for exports.

