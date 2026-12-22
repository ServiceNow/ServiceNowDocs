---
title: Switch Live Connect drivers from ROPC to JWT bearer OAuth
description: Reconfigure your ODBC and JDBC drivers to use the OAuth JWT bearer grant if they use the OAuth resource owner password credentials \(ROPC\) grant.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/switch-from-ropc-to-jwt-oauth.html
release: australia
product: Web Services
classification: web-services
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [OAuth, JWT bearer grant, ROPC]
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Switch Live Connect drivers from ROPC to JWT bearer OAuth

Reconfigure your ODBC and JDBC drivers to use the OAuth JWT bearer grant if they use the OAuth resource owner password credentials \(ROPC\) grant.

## Before you begin

-   The ODBC or JDBC driver v4.2.0 or later must be downloaded, because earlier versions don't support the JWT bearer grant. In the [ServiceNow Store](https://store.servicenow.com/store), driver v4.2.0 is listed as Live Connect app version 3.0. See [Download the Live Connect drivers on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/download-sql-api-drivers.md).
-   JWT bearer OAuth is configured on each instance that the drivers connect to, including instances on earlier releases. Complete the instance steps that create the certificate record, the JWT bearer integration, and the JWT verifier map. See [Configure JWT bearer OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/enable-oauth-for-live-connect.md).

Role required: admin

## About this task

Switching grants requires configuring JWT bearer OAuth on your instance and updating the driver properties on each client machine. The process involves removing the ROPC properties \(password, refresh token\) and adding the JWT bearer properties \(private key path, subject\).

## Procedure

1.  Install the updated driver on each client machine that connects with OAuth.

    -   For the ODBC driver, see [Install the ServiceNow Live Connect ODBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/install-odbc-driver.md).
    -   For the JDBC driver, add the new JAR file to your BI tool or application as described in [Configure ServiceNow Live Connect JDBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-jdbc-driver.md).
2.  Update the driver's OAuth properties.

<table id="choicetable_switch_ropc_jwt"><thead><tr><th align="left" id="d924357e147">

Driver

</th><th align="left" id="d924357e150">

Changes

</th></tr></thead><tbody><tr><td id="d924357e156">

**ODBC**

</td><td>

In the **DataSourceIPCustomProperties** parameter or the DSN **Custom Properties** field:

 1.  Remove **OAuthRefreshToken** and any access token you added.
2.  Add `EnableSnOdbcPassThrough=true`, **OAuthJwtPrivateKeyPath**, and **OAuthJwtSubject**.
3.  Keep **UseOAuth**.
4.  Set **OAuthClientId** to the client ID of the JWT bearer integration.
5.  Set **OAuthClientSecret** to the client secret of the JWT bearer integration.
 See [Configure ServiceNow Live Connect ODBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-odbc-driver.md).

</td></tr><tr><td id="d924357e226">

**JDBC**

</td><td>

In your client's driver properties:

 1.  Remove **oauthrefreshtoken**.
2.  Add **oauthjwtprivatekeypath** and **oauthjwtsubject**.
3.  Keep **useoauth**.
4.  Set **oauthclientid** to the client ID of the JWT bearer integration.
5.  Set **oauthclientsecret** to the client secret of the JWT bearer integration.
6.  Move any settings from the connection URL's query string, such as `?user=...&password=...`, into driver connection properties. The driver ignores query parameters in the URL.
 See [Configure ServiceNow Live Connect JDBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-jdbc-driver.md).

</td></tr></tbody>
</table>3.  Test the connection.

    -   For the ODBC driver, see [Test Live Connect ODBC driver connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/test-sql-api-odbc-driver-connection-using-interactive-sql.md).
    -   For the JDBC driver, use the **Test Connection** option in your BI tool or database client.

**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

