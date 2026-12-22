---
title: Configure ServiceNow Live Connect ODBC driver on a client machine
description: Configure the ODBC driver with your instance URL, BCFIPS JAR file paths, and authentication credentials to enable BI tools to access your ServiceNow data.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/configure-odbc-driver.html
release: australia
product: Web Services
classification: web-services
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Configure ServiceNow Live Connect ODBC driver on a client machine

Configure the ODBC driver with your instance URL, BCFIPS JAR file paths, and authentication credentials to enable BI tools to access your ServiceNow data.

## Before you begin

-   A valid ServiceNow user account \(personal or service account\) with the required roles must be available. See [Assign roles and create service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-service-account.md).
-   The client machine IP address must be included in the Live Connect IP filter criteria. See [Create IP filter criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-ip-filter-criteria.md).
-   The ServiceNow instance URL and user account credentials must be available.

Role required: admin

## Procedure

1.  From the Start menu, select and hold \(or right-click\) **ServiceNow Live Connect - ODBC Manager** &gt; **Management Console**, select **Run as administrator**, then navigate to **Services** &gt; **ServiceNow\_ODBC** &gt; **Service Settings** &gt; **IP Parameters**.

2.  To let the driver load the BCFIPS JAR files in SOAP mode, append their paths to the **ServiceJVMClassPath** parameter.

    **Note:** Complete this step only if the driver runs in SOAP mode. The installer sets the driver to REST mode \(**EnableSnOdbcPassThrough** set to `true`\), which OAuth requires. In REST mode, skip this step.

    Separate each path with a semicolon. The JAR files are in the dependencies folder from the driver download \(see [Download the Live Connect drivers on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/download-sql-api-drivers.md)\).

    Example paths:

    `<Windows-machine-local-path>\<folder-name>\bc-fips-2.0.0.jar;<Windows-machine-local-path>\<folder-name>\bcpkix-fips-2.0.7.jar;<Windows-machine-local-path>\<folder-name>\bcutil-fips-2.0.3.jar`

    If you move the JAR files to a different location in the future, update the paths in the **ServiceJVMClassPath** parameter.

    \[Omitted image "sql-api-odbcdriver-ip-parameters.png"\] Alt text: Management Console showing ServiceJVMClassPath parameter in IP Parameters section

3.  Do this only if you want to authenticate using OAuth.

    1.  Open the **DataSourceIPCustomProperties** parameter.

    2.  Update the value to turn on REST mode and OAuth, and add the JWT bearer properties.

        Set the following properties:

        -   **UseOAuth** — set to `true`
        -   **EnableSnOdbcPassThrough** — set to `true`. Include this property regardless of how the DSN was created. If it is missing, the driver uses the username and password and ignores the OAuth properties.
        -   **OAuthClientId**
        -   **OAuthClientSecret**
        -   **OAuthJwtPrivateKeyPath**
        -   **OAuthJwtSubject**
        OAuth works only in REST mode. For descriptions of all OAuth properties, see [OAuth connection properties for ODBC and JDBC drivers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/oauth-connection-properties-for-odbc-and-jdbc-drivers.md).

        Example:

        ```
        url=https://<instance>.service-now.com;UseOAuth=true;EnableSnOdbcPassThrough=true;OAuthClientId=<client ID>;OAuthClientSecret=<client secret>;OAuthJwtPrivateKeyPath=C:\secure\jwt-signing-pkcs8.pem;OAuthJwtSubject=odbc.integration
        ```

    **Warning:** If your client secret contains a semicolon, the ODBC driver can't parse the connection string correctly because semicolons separate the key-value pairs. Regenerate the client secret until it doesn't contain a semicolon, then use that secret in your ODBC configuration.

4.  From the Start menu, select and hold \(or right-click\) **ODBC Data Source** \(32-bit or 64-bit, matching your installed driver\), then select **Run as administrator**.

5.  In the **System DSN** tab, create a DSN or configure an existing DSN.

6.  Enter the following connection settings:

<table id="table_uzk_qm1_n3c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Data Source Name**

</td><td>

Unique identifier for this connection \(for example, Instance1\).

</td></tr><tr><td>

**Description**

</td><td>

Optional description of the data source.

</td></tr><tr><td>

**Service Name**

</td><td>

Name configured during installation \(for example, ServiceNow\_ODBC\).

</td></tr><tr><td>

**Service Data Source**

</td><td>

Service name configured during installation.

</td></tr><tr><td>

**Custom Properties**

</td><td>

`url=https://<instance>.service-now.com`, where &lt;instance&gt; is your instance name.Enter connection properties as semicolon-separated key-value pairs. At minimum, include your instance URL. To connect using OAuth instead of a username and password, also set `EnableSnOdbcPassThrough=true` and add the OAuth properties described in [OAuth connection properties for ODBC and JDBC drivers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/oauth-connection-properties-for-odbc-and-jdbc-drivers.md).

</td></tr></tbody>
</table>7.  Select **Apply**.

8.  To verify the connection, select **Test Connect** and enter your user account credentials based on your authentication method:

    -   Basic authentication: Enter the username and password.
    -   OAuth: OAuth credentials are used automatically from your earlier configuration.
    A confirmation message appears if the connection is successful.

9.  Select **OK** to save the configuration.


## Result

The ServiceNow Live Connect ODBC driver is configured. You can connect ODBC-compatible applications such as Power BI or Excel to this data source to access your ServiceNow data.

**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

