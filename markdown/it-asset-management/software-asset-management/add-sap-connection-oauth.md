---
title: Establish an SAP connection using OAuth 2.0
description: Create a connection profile to establish a connection between your SAP system and your ServiceNow instance using OAuth 2.0 authentication.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/add-sap-connection-oauth.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 7
keywords: [SAP connection OAuth 2.0, establish SAP connection, SAP connection profile, OAuth access token, SAP connection setup, MID Server, SAP data pull, SAP license management]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Establish an SAP connection using OAuth 2.0

Create a connection profile to establish a connection between your SAP system and your ServiceNow instance using OAuth 2.0 authentication.

## Before you begin

Before establishing a connection between SAP and your ServiceNow instance, make sure that the following conditions are met:

-   Your SAP system network must be accessible to external applications like ServiceNow.
-   If external connections are blocked, a MID Server must be installed. A MID Server enables communication and data movement between a ServiceNow instance and external applications or data sources. For instructions, see [Installing the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-installation.md).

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

Default price list that should be considered for reconciliation.**Note:** If connecting to SAP S/4HANA Cloud Private Edition, select **SAP S/4HANA Private Cloud**. For more information, see [Price Lists for Private Cloud](https://support.sap.com/en/my-support/systems-installations/glac/private-cloud-metering/price-lists-pce.html).

</td></tr><tr><td>

Connection type

</td><td>

Values include:-   Basic Auth
-   OAuth 2.0


</td></tr><tr><td>

Connection URL

</td><td>

The base URL to connect to the SAP instance.

</td></tr><tr><td>

OAuth Client ID

</td><td>

Client ID for your SAP connection.

</td></tr><tr><td>

OAuth Client Secret

</td><td>

Client secret for your SAP connection.

</td></tr></tbody>
</table>    **Note:** You can get the OAuth Client ID and Client Secret when you register your SAP application.

3.  Select **Submit**.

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

REST message

</td><td>

REST message that contains the SAP API information.

</td></tr><tr><td>

OAuth entity profile

</td><td>

The OAuth entity profile that contains the credentials for the connection.

</td></tr><tr><td>

Active

</td><td>

Option that indicates that the SAP connection is active.

</td></tr><tr><td>

Connection type

</td><td>

This field is automatically populated based on your connection type.

</td></tr><tr><td class="sub-head" colspan="2">

User Mapping

</td></tr><tr><td>

SAP user field

</td><td>

SAP users across different clients that are mapped to a corresponding ServiceNow user.

</td></tr><tr><td>

User field

</td><td>

ServiceNow user field.**Important:** Changing the values in the User Mapping fields after data is pulled results in the loss of the mapping between discovered users and system users. The mapping between discovered users and the **Rights used by** and **Rights needed by** fields is also lost.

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
</table>5.  Generate an access token by selecting the **Get OAuth Token** related link.

    **Note:** You must be in the local network of SAP to generate the access token.

    1.  Log in using your SAP credentials.

    2.  In the Access Permission Request dialog box, select **Allow** for the scopes that you added during the application registration.

        A message is displayed on the SAP Connection form indicating that the OAuth refresh token is available.

6.  If you're running the latest version of the ABAP program, test your SAP connection by selecting the **Test SAP Connection and Version** related link.

    **Note:** If you upgrade your ServiceNow instance, you must download and deploy the compatible version of the ABAP program and reconfigure a service provider with the SOA Manager.

7.  Send a request to the custom ABAP program to collect the SAP data into the custom tables again by selecting the **Refresh data in SAP** related link.

    The request schedules the [background jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-integration-architecture.md) that run in the SAP system. After you upgrade to Brazil or a later release, this step and the next step populate the deployment type value for each SAP user.

8.  Pull the latest SAP data to ServiceNow by selecting the **Pull all SAP Data to ServiceNow** related link.

    After you upgrade to Brazil or a later release, run this step after the **Refresh data in SAP** step so that reconciliation picks up the deployment type value. SAP data is scheduled to be pulled regularly.

9.  Select **Submit**.

10. View SAP clients in the SAP Clients related list.

    The SAP clients are generated when SAP data is pulled during the scheduled job.

11. Select **Update**.


## Result

The SAP connection is established.

## What to do next

You can start creating software models and entitlements.

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[SAP publisher pack integration architecture]()

[Tables installed with the SAP publisher pack]()

[Transform maps for the SAP publisher pack]()

[SAP integration setup]()

[Establish an SAP connection using basic authentication]()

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

