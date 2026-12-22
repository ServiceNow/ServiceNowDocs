---
title: Using a Secure Network Communication \(SNC\) connection in Zero Copy Connector for ERP
description: Use Secure Network Communication \(SNC\) for data communications between ServiceNow MID Server and SAP systems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-use-an-snc-connection-in-erp-canvas.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: concept
last_updated: "2026-08-05"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, security network communication, snc, security, data, communication, connection]
breadcrumb: [Connecting Zero Copy Connector for ERP to SAP ECC and SAP S/4HANA, Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Using a Secure Network Communication \(SNC\) connection in Zero Copy Connector for ERP

Use Secure Network Communication \(SNC\) for data communications between ServiceNow MID Server and SAP systems.

Secure Network Communication \(SNC\) is a security feature in SAP systems that confirms that the data transmitted over the network is protected by encryption, authentication, and integrity checks. SNC provides a secure communication pathway between SAP systems and external components, safeguarding sensitive information from unauthorized access, tampering, and eavesdropping.

SNC enables you to:

-   Enhance security: By encrypting the data transmitted over the network, SNC helps prevent unauthorized access and helps protect confidentiality.
-   Check data integrity: Integrity checks confirm that the data isn't altered during transmission, protecting against tampering.
-   Authenticate communication parties: SNC provides strong authentication methods to verify the identities of the entities involved in the communication.

## SNC architecture

SNC operates within the SAP NetWeaver Application Server \(AS\) environment. It uses the Generic Security Services Application Program Interface \(GSS-API\) to integrate with external security libraries and products. Commonly used security libraries include Kerberos-based solutions and SAP's own Secure Login Library \(SLL\).

-   **[Configure an SNC connection in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-configure-an-snc-connection-in-erp-canvas.md)**  
Learn how to set up an SNC connection, including preparing the environment, configuring the SAP system, and testing the configuration.

**Parent Topic:**[Connecting Zero Copy Connector for ERP to SAP ECC and SAP S/4HANA](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-connect-to-sap.md)

