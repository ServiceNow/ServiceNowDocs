---
title: Establish an SAP connection
description: After you deploy the Advanced Business Application Programming \(ABAP\) program in your SAP system, create a connection profile to establish a connection between your SAP system and your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/software-asset-management/add-sap-connection.html
release: zurich
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 5
keywords: [establish SAP connection, SAP connection profile, basic authentication, SAP connection setup, ABAP program, SAP WSDL, SAP credential alias, MID Server, SAP data pull]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management]
---

# Establish an SAP connection

After you deploy the Advanced Business Application Programming \(ABAP\) program in your SAP system, create a connection profile to establish a connection between your SAP system and your ServiceNow instance.

## Before you begin

Before establishing a connection between SAP and your ServiceNow instance, your SAP system network must be accessible to external applications like ServiceNow. If external connections are blocked, a MID Server can be installed. A MID Server enables communication and data movement between a ServiceNow instance and external applications or data sources. For instructions, see [Installing the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/servicenow-platform/mid-server-installation.md).

If you already have a MID Server installed in the network and connected to your ServiceNow instance, this SAP connection automatically uses it.

Role required: admin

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

Default price list that should be considered for reconciliation.

</td></tr><tr><td>

WSDL

</td><td>

Web Service Description Language \(WSDL\) URL from the SOA manager that includes an IP address that is used to connect to the SAP system.**Note:** Don’t change the SAP WSDL name. The WSDL service definition name must be /NOW/SAMP and the service binding name must be NOW\_SAMP. The only WSDL name that can be changed is the WSDL generation name.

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

Check box to specify USMM role-based optimization that must be applied during reconciliation.

</td></tr><tr><td>

Last run

</td><td>

Date and time that data was last pulled for the SAP connection.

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

</td></tr><tr><td colspan="2">

User Mapping

</td></tr><tr><td>

SAP user field

</td><td>

SAP users across different clients that are mapped to a corresponding ServiceNow user.

</td></tr><tr><td>

User field

</td><td>

ServiceNow user field.**Note:** Changing the values in the User Mapping fields after data is pulled causes the mapping between discovered users and system users to be lost. The mapping between discovered users and the **Rights used by** and **Rights needed by** fields is also lost.

</td></tr><tr><td colspan="2">

Configuration

</td></tr><tr><td>

Fetch roles

</td><td>

Controls the data pull from SAP for roles data.

</td></tr><tr><td>

Fetch engine usage

</td><td>

Controls the data pull from SAP for engine usage data.

</td></tr><tr><td>

Fetch digital access usage

</td><td>

Controls the data pull from SAP for digital access usage data.

</td></tr><tr><td>

Fetch activity

</td><td>

Controls the data pull from SAP for user activity and web activity data.

</td></tr><tr><td>

Fetch user transactions

</td><td>

Controls the data pull from SAP for user transaction activity data.

</td></tr></tbody>
</table>5.  In the SAP Credentials related list, view the credentials you used to create the connection.

    **Note:** Only one credential record should be active for a given SAP connection. To determine the roles associated with your credentials, contact your SAP Basis administrator. Your administrator assigns respective roles to your SAP user ID credentials.

6.  To test your SAP connection and if you're running the latest version of the ABAP program, select the **Test SAP Connection and Version** related link.

    **Note:** If you upgrade your ServiceNow instance, you must download and deploy the new version of the ABAP program and reconfigure a service provider with the SOA Manager.

7.  To send a request to the custom ABAP program to collect the SAP data into the custom tables again, select the **Refresh data in SAP** related link.

8.  If the SAP data you pulled is corrupted and you want to see current data, select the **Pull all SAP Data to ServiceNow** related link.

    SAP data is scheduled to be pulled regularly.

9.  View SAP clients in the SAP Clients related list.

    The SAP clients are generated when SAP data is pulled during the scheduled job.

10. Select **Update**.


## Result

You can start creating software models and entitlements.

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[Tables installed with the SAP publisher pack]()

[Deploy the ABAP program for SAP]()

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

