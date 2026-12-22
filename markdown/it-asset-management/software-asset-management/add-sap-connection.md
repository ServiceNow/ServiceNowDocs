---
title: Establish an SAP connection using basic authentication
description: After you deploy the Advanced Business Application Programming \(ABAP\) program in your SAP system, create a connection profile to establish a connection between your SAP system and your ServiceNow instance using basic authentication.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/add-sap-connection.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 7
keywords: [SAP publisher overview, deployment type, SAP System Users, SAP reconciliation, establish SAP connection, SAP connection profile, basic authentication, SAP connection setup, ABAP program, SAP WSDL, SAP credential alias, MID Server, SAP data pull]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Establish an SAP connection using basic authentication

After you deploy the Advanced Business Application Programming \(ABAP\) program in your SAP system, create a connection profile to establish a connection between your SAP system and your ServiceNow instance using basic authentication.

## Before you begin

Before establishing a connection between SAP and your ServiceNow instance, your SAP system network must be accessible to external applications like ServiceNow. If external connections are blocked, a MID Server can be installed. A MID Server enables communication and data movement between a ServiceNow instance and external applications or data sources. For instructions, see [Installing the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-installation.md).

If you already have a MID Server installed in the network and connected to your ServiceNow instance, this SAP connection automatically uses it.

Role required: sam\_admin

## Procedure

1.  Navigate to **All** &gt; **SAP Compliance and Optimization** &gt; **Connection Setup** and select **New**.

2.  On the form, fill in the fields.

<table id="table_llt_dlc_hfb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the connection profile.

</td></tr><tr><td>

Default price list

</td><td>

Default price list that should be considered for reconciliation. **Note:** If connecting to SAP S/4HANA Cloud Private Edition, select **SAP S/4HANA Private Cloud**. For more information, see [Price Lists for Private Cloud](https://support.sap.com/en/my-support/systems-installations/glac/private-cloud-metering/price-lists-pce.html).

</td></tr><tr><td>

Connection type

</td><td>

Values include:-   Basic Auth
-   OAuth 2.0
**Important:** The Basic Auth authentication method is planned for deprecation by SAP. You should use the OAuth 2.0 authentication for a secure and compliant integration. For more information, see [Establish an SAP connection using OAuth 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/add-sap-connection-oauth.md).

</td></tr><tr><td>

WSDL

</td><td>

Web Service Description Language \(WSDL\) URL from the SOA manager that includes an IP address that is used to connect to the SAP system.This is the same value that you generated in the [Create a WSDL for the SAP service definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/create-wsdl-sap-service.md) procedure.

**Note:** Don’t change the SAP WSDL name. The WSDL service definition name must be /NOW/SAMP and the service binding name must be NOW\_SAMP. The only WSDL name that can be changed is the WSDL generation name.

</td></tr><tr><td>

User name

</td><td>

User name used to connect to the SAP system.

</td></tr><tr><td>

Password

</td><td>

Password used to connect to the SAP system.

</td></tr></tbody>
</table>3.  Select **Submit**.

    The initial connection is established.

4.  Select the SAP connection and review the fields on the record.

<table id="table_vzk_fwb_qfb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the connection profile. The value is generated in the SAP Connection Setup form.

</td></tr><tr><td>

Default price list

</td><td>

Default price list that should be considered for reconciliation. The value is generated in the SAP Connection Setup form.

</td></tr><tr><td>

Use USMM Role Optimization

</td><td>

The option to specify USMM role-based optimization that must be applied during reconciliation.

</td></tr><tr><td>

Last run

</td><td>

Date and time when the data was last pulled for the SAP connection.

</td></tr><tr><td>

SOAP message

</td><td>

SOAP message that has the SAP WSDL information.

</td></tr><tr><td>

Credential alias

</td><td>

Connection alias that contains the credentials for the connection. The connection alias resolves your connection and credentials at runtime.

</td></tr><tr><td>

Active

</td><td>

Option that indicates that the SAP connection is active.

</td></tr><tr><td>

Connection type

</td><td>

This field is automatically populated based on your connection type.

</td></tr><tr><td colspan="2">

User Mapping

</td></tr><tr><td>

SAP user field

</td><td>

SAP users across different clients that are mapped to a corresponding ServiceNow user.

</td></tr><tr><td>

User field

</td><td>

ServiceNow user field.**Note:** Changing the values in the User Mapping fields after data is pulled results in the loss of the mapping between discovered users and system users. The mapping between discovered users and the **Rights used by** and **Rights needed by** fields is also lost.

</td></tr><tr><td colspan="2">

Configuration

</td></tr><tr><td>

Fetch roles

</td><td>

Controls the data pull from SAP for roles data.**Note:** To fetch roles data from the SAP system, set this field to true.

</td></tr><tr><td>

Fetch engine usage

</td><td>

Controls the data pull from SAP for engine usage data. **Note:** To fetch engine usage data from the SAP system, set this field to true.

</td></tr><tr><td>

Fetch digital access usage

</td><td>

Controls the data pull from SAP for digital access usage data. **Note:** To fetch digital access usage data from the SAP system, set this field to true.

</td></tr><tr><td>

Fetch activity

</td><td>

Controls the data pull from SAP for user activity and web activity data.**Note:** To fetch activity data from the SAP system, set this field to true.

</td></tr><tr><td>

Fetch user transactions

</td><td>

Controls the data pull from SAP for user transaction activity data.**Note:** To fetch user transactions data from the SAP system, set this field to true.

</td></tr></tbody>
</table>5.  View the credentials that you used to create the connection in the SAP Credentials related list.

    **Note:** Only one credential record should be active for a given SAP connection. To determine the roles associated with your credentials, contact your SAP Basis administrator. Your administrator assigns respective roles to your SAP user ID credentials.

6.  If you're running the latest version of the ABAP program, test your SAP connection by selecting the **Test SAP Connection and Version** related link.

    **Note:** If you upgrade your ServiceNow instance, you must download and deploy the new version of the ABAP program and reconfigure a service provider with the SOA Manager.

7.  Send a request to the custom ABAP program to collect the SAP data into the custom tables again by selecting the **Refresh data in SAP** related link.

    The request schedules the [background jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-integration-architecture.md) that run in the SAP system. After you upgrade to Brazil or a later release, this step and the next step populate the deployment type value for each SAP user.

8.  Pull the latest SAP data to ServiceNow by selecting the **Pull all SAP Data to ServiceNow** related link.

    After you upgrade to Brazil or a later release, run this step after the **Refresh data in SAP** step so that reconciliation picks up the deployment type value. SAP data is scheduled to be pulled regularly.

9.  Update connection information or switch to a different authentication method by selecting the **Update connection** related link.

    1.  In the Update Connection dialog box, select the authentication method.

    2.  Enter the connection details based on the authentication method that you select.

    3.  Select **Submit**.

10. View SAP clients in the SAP Clients related list.

    The SAP clients are generated when SAP data is pulled during the scheduled job.

11. Select **Update**.


## Result

You can start creating software models and entitlements.

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[SAP publisher pack integration architecture]()

[Tables installed with the SAP publisher pack]()

[Transform maps for the SAP publisher pack]()

[SAP integration setup]()

[Establish an SAP connection using OAuth 2.0]()

[Create software models for SAP]()

[Create entitlements for SAP]()

[Create a custom SAP named user type]()

[Map a role to a named user type]()

[Create custom SAP price lists]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[SAP USMM-based optimization]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

