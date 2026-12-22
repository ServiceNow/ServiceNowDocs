---
title: Configure an SNC connection in Zero Copy Connector for ERP
description: Learn how to set up an SNC connection, including preparing the environment, configuring the SAP system, and testing the configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-configure-an-snc-connection-in-erp-canvas.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, snc, configure, test, connection, kerberos, security, sn\_erp\_integration.ERP\_Canvas\_RFC]
breadcrumb: [SAP SNC, Connecting Zero Copy Connector for ERP to SAP ECC and SAP S/4HANA, Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure an SNC connection in Zero Copy Connector for ERP

Learn how to set up an SNC connection, including preparing the environment, configuring the SAP system, and testing the configuration.

## Before you begin

Role required: admin

Confirm that you have the following:

-   An SNC-compatible security library, such as SAP Secure Login Library or a Kerberos-based library.
-   Administrative access to the SAP system and the server where it's hosted.

## Procedure

1.  Install the required security library on the MID Server by navigating to **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Search for and open the **Zero Copy Connector for ERP RFC** alias with the ID sn\_erp\_integration.ERP\_Canvas\_RFC.

3.  In **Related Links**, select **Create New Connection &amp; Credential**.

    \[Omitted image "erpc-snc-connection1.png"\] Alt text: Alias record with name, ID, and related link option highlighted.

4.  Complete the form.

    For information about the fields, see [Configure the Zero Copy Connector for ERP credentials and connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/set-up-erp-integration-connection.md).

5.  Restart the MID Server to apply the changes.

    For more information, see [Manually start, stop, and restart a MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_InstallMIDServerAsWinService.md).

6.  Verify that the SNC configuration is working correctly.

    1.  Go to **All** &gt; **Workflow Studio**.

    2.  On the home page, select **Actions**.

    3.  Hover over the **Name** column and select the filter icon.

        \[Omitted image "erpc-snc-connection2.png"\] Alt text: Workflow Studio actions tab with name column filter icon highlighted.

    4.  Filter for **contains** and type `heartbeat`.

    5.  Select **Apply**.

    6.  Select **HeartBeat**.

    7.  Select **Test**.

    8.  Specify a **system** and then select **Run Test**.

        \[Omitted image "erpc-snc-connection3.png"\] Alt text: Test action window with system field and run test button highlighted.

    9.  When the test is complete, select the link **Your test has finished running. View the Action execution details**.

    10. Verify that the connection properties set are passed as input.

    11. Verify that **isAlive** is true, and if it's false, validate the parameters.


-   Confirm that the security library is correctly installed and accessible. For more information, see [The SAP Security Library \(SAPSECULIB\)](https://help.sap.com/docs/SAP_NETWEAVER_700/12a37b156c5310149ffbe290df0708d6/b8821ff4dadd11d2a60a0000e835363f.html) on the SAP help site.
-   Verify that the SNC parameters are correctly set. For more information, see [Setting the SNC Parameters](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2f64847a81a84bda878e32d5a4dae0a2/ce1dfd3d4aefd95ee10000000a114084.html) on the SAP help site.
-   Check the SNC PSE for validity and correct DN entries. For more information, see [Creating or Replacing a PSE](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/59/6b653a0c52425fe10000000a114084/content.htm?no_cache=true) on the SAP help site.
-   Confirm that the SAP clients are properly configured to use SNC. For more information, see [Configuring MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configure-mid-server.md).

**Parent Topic:**[Using a Secure Network Communication \(SNC\) connection in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-use-an-snc-connection-in-erp-canvas.md)

