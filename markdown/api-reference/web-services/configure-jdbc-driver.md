---
title: Configure ServiceNow Live Connect JDBC driver on a client machine
description: Configure the JDBC driver to connect to your ServiceNow instance and query your data.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/configure-jdbc-driver.html
release: australia
product: Web Services
classification: web-services
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Configure ServiceNow Live Connect JDBC driver on a client machine

Configure the JDBC driver to connect to your ServiceNow instance and query your data.

## Before you begin

-   The ServiceNow Live Connect JDBC driver is downloaded. See [Download the Live Connect drivers on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/download-sql-api-drivers.md).
-   JDK 21 \(recommended\) or JDK 17 is installed. Driver versions earlier than v4.2.0 support only JDK 17. In the ServiceNow Store, driver v4.2.0 is listed as Live Connect app version 3.0.
-   A valid ServiceNow user account \(personal or service account\) with the required roles. See [Assign roles and create service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-service-account.md).
-   The client machine IP address is included in the Live Connect IP filter criteria. See [Create IP filter criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-ip-filter-criteria.md).
-   The ServiceNow instance URL and user account credentials \(personal or service account\) must be available.
-   If you plan to connect using OAuth instead of basic authentication, JWT bearer OAuth is configured on your instance. See [Configure JWT bearer OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/enable-oauth-for-live-connect.md).

Role required: admin

## Procedure

1.  Locate the ServiceNow JDBC driver JAR file on your client machine.

    The file is typically named `servicenow-jdbc-driver.jar`.

2.  Add the JDBC driver to your application's classpath or configure it in your BI tool's driver management section.

    The method varies by application. Consult your BI tool documentation for instructions.

3.  Configure the JDBC connection URL:

    ```
    jdbc:servicenow://https://<instance-name>.service-now.com
    ```

    Example:

    ```
    jdbc:servicenow://https://exampleinstance.service-now.com
    ```

    **Note:** The driver ignores query parameters in the connection URL, so a URL such as `jdbc:servicenow://host?user=...&password=...` doesn't work. Set credentials and every other setting as driver connection properties.

4.  Select an authentication method and configure the driver properties.

<table id="choicetable_cry_fmy_hkc"><tbody><tr><td id="d663707e218">

**Method**

</td><td>

Properties

</td></tr><tr><td id="d663707e227">

**Basic Authentication**

</td><td>

Set **user** to the user ID with the **sn\_jdbc\_rest\_access** role and **password** to the user password. For personal user accounts using basic authentication, the **snc\_basic\_auth\_api\_access** role must also be assigned.

</td></tr><tr><td id="d663707e248">

**OAuth**

</td><td>

Set **useoauth** to `true`, and set **oauthclientid**, **oauthclientsecret**, **oauthjwtprivatekeypath**, and **oauthjwtsubject**. The driver uses the JWT bearer grant. For all OAuth properties, see [OAuth connection properties for ODBC and JDBC drivers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/oauth-connection-properties-for-odbc-and-jdbc-drivers.md).

</td></tr></tbody>
</table>    **Note:** If you already have an OAuth access token, you can set **oauthgranttype** to `access_token` and pass the token in **oauthaccesstoken** instead. The driver presents the token as is and doesn't refresh it or retry failed requests. After the token expires, requests fail with HTTP 401 errors until you open a new connection with a new token, so this option isn't recommended for unattended use.

5.  To verify the connection, test that the JDBC driver connects to your ServiceNow instance.

    Most BI tools and database clients provide a **Test Connection** button.

    A confirmation message appears if the connection is successful.


## Result

The JDBC driver is configured. Your BI tool or application can connect to ServiceNow and execute SQL queries against authorized tables.

**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

