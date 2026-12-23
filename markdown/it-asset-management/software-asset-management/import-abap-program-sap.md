---
title: Deploy the ABAP program for SAP
description: To begin establishing a connection between your SAP system and your ServiceNow instance, deploy the Advanced Business Application Programming \(ABAP\) program. Deploying the ABAP program allows data to be shared between SAP and your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/software-asset-management/import-abap-program-sap.html
release: zurich
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 4
keywords: [ABAP program, deploy ABAP program, SAP transport files, transport request, STMS, SAP Transport Management System, SOA Manager, WSDL URL, satellite transport, central transport, SAP integration]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management]
---

# Deploy the ABAP program for SAP

To begin establishing a connection between your SAP system and your ServiceNow instance, deploy the Advanced Business Application Programming \(ABAP\) program. Deploying the ABAP program allows data to be shared between SAP and your ServiceNow instance.

## Before you begin

To access the ABAP program, download the SAP ABAP for Software Asset Management application from the [ServiceNow Store](https://store.servicenow.com/). Make sure you download the application version that is compatible with the Zurich release.

Role required: sam\_admin

## About this task

To deploy the ABAP program, import the transport files that are provided through the SAP ABAP for Software Asset Management application and then configure a service provider with the service-oriented architecture \(SOA\) Manager.

**Note:** If you upgrade your ServiceNow instance, you must download and deploy the version of the ABAP program that is compatible with the new release. You must then reconfigure a service provider with the SOA Manager.

For SAP setup information, see [SAP – ITAM Product SAP technical information \(KB0813999\)](https://support.servicenow.com/kb_view.do?sysparm_article=KB0813999).

For more information about SAP and its related tools, see the [SAP Help Portal](https://help.sap.com/viewer/index).

## Procedure

1.  In your SAP system, import the transport files by using the SAP Transport Management System \(STMS\).

    1.  Copy and extract the `COFILE` and `DATA` files to your directory.

    2.  Start STMS and select **Import Overview**.

    3.  Double-click the target system, select **Extras** &gt; **Other Requests** &gt; **Add**, and then enter the transport request number.

    4.  Highlight the request and select **Request** &gt; **Import**.

    5.  From the Import Transport Request window, enter the client number in the **Target Client** field.

    6.  Select the **Options** tab, and then select the **Ignore Invalid Component Version** check box.

    7.  Select **OK**.

2.  In your SAP system, configure a service provider with the SOA Manager.

    1.  Start the SOA Manager and select **Service Administration** &gt; **Web Service Configuration**.

    2.  Select **Service Definition** from the **Search By** field.

    3.  Enter the service definition location in the **Search Pattern** field.

    4.  Select **Go**.

    5.  From the Search Results pane, select the service definition row, and then select **Apply Selection**.

    6.  From the Configurations tab, select **Create**.

    7.  Complete the following fields.

        |Field|Description|
        |-----|-----------|
        |Service Name|Name of the service.|
        |Description|Description of the service.|
        |New Binding Name|Name of the binding.|

    8.  Select **Apply Settings**.

    9.  Select **Provider Security** &gt; **Message Authentication**, and then select the **User ID/Password** check box.

    10. Select **Save**.

    11. Select **Overview** &gt; **Open Design time WSDL document**.

        A browser window opens and a new WSDL is generated.

    12. Select **Open Service WSDL Generation**.

    13. Copy the link from the **WSDL URL for Binding** field.

3.  Verify the RFC connection.


## What to do next

Return to your ServiceNow instance to establish your SAP connection.

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[Tables installed with the SAP publisher pack]()

[Establish an SAP connection]()

[Create entitlements for SAP]()

[Create software models for SAP]()

[Create a custom SAP named user type]()

[Map a role to a named user type]()

[Create custom SAP price lists]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[SAP USMM-based optimization]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

