---
title: Configure JWT bearer OAuth for Live Connect
description: Configure OAuth as an additional authentication method for Live Connect connections. This adds OAuth alongside basic authentication without replacing it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/enable-oauth-for-live-connect.html
release: australia
product: Web Services
classification: web-services
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 8
keywords: [OAuth, JWT bearer, Live Connect authentication, RSA key, signing certificate, OpenSSL, ODBC, JDBC]
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Configure JWT bearer OAuth for Live Connect

Configure OAuth as an additional authentication method for Live Connect connections. This adds OAuth alongside basic authentication without replacing it.

## Before you begin

This procedure applies to driver v4.2.0 and later. If you use OAuth with an earlier driver version, see [Configure ROPC OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-ropc-oauth-for-live-connect.md).

-   The Live Connect plugin must be installed on your instance. See [Install Live Connect on your ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/install-sql-api-plugin.md).
-   Roles must be assigned to user accounts and ACLs must be configured. See [Assign roles and create service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-service-account.md) and [Create Access Control Lists \(ACLs\) for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/create-acls-sql-api.md).
-   The user account that the drivers connect as must have the sn\_odbc\_rest\_access role \(ODBC\) or the sn\_jdbc\_rest\_access role \(JDBC\), and must not have the admin role. By default, the instance doesn't issue JWT bearer access tokens to users who have the admin role.

    For details on platform support for OAuth, see [Configure an OAuth JSON web token bearer grant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/configure-an-oauth-jwt-bearer-grant.md).

-   OpenSSL 1.1.1 or later must be installed on the client machine. OpenSSL 3.x is recommended. To verify, run `openssl version`. You can use another tool instead of OpenSSL. The tool must create an unencrypted RSA private key in PKCS\#8 PEM format \(`-----BEGIN PRIVATE KEY-----`\) and an X.509 certificate in PEM format.

Role required: admin

## About this task

Setting up JWT bearer OAuth requires changes on both the client machine and your instance. For background on how the grant works, see [JWT bearer OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/jwt-bearer-oauth-for-live-connect.md).

## Procedure

1.  On the client machine, open a command prompt \(Windows\) or a terminal \(macOS or Linux\) and run the key-generation command for your operating system.

    Windows \(Command Prompt or PowerShell\), on one line:

    ```
    openssl req -x509 -newkey rsa:2048 -nodes -keyout jwt-signing.key -out jwt-signing.crt -days 730 -subj "/CN=live-connect-driver"
    ```

    macOS or Linux \(bash or zsh\):

    ```
    openssl req -x509 -newkey rsa:2048 -nodes -keyout jwt-signing.key \
        -out jwt-signing.crt -days 730 -subj "/CN=live-connect-driver"
    ```

    The command creates two files: `jwt-signing.key` \(the private key\) and `jwt-signing.crt` \(a certificate containing the public key, valid for two years\).

    **Note:** If you use OpenSSL 3.0 or later, you can use `-noenc` instead of `-nodes`. Earlier versions, including the LibreSSL build included with macOS, support only `-nodes`.

2.  Convert the private key to unencrypted PKCS\#8 format, which is the only key format the drivers can read.

    ```
    openssl pkcs8 -topk8 -nocrypt -in jwt-signing.key -out jwt-signing-pkcs8.pem
    ```

    This command is the same on Windows, macOS, and Linux. The command creates the `jwt-signing-pkcs8.pem` file. Store it in a secure location, because it is unencrypted.

    If you use an existing private key, convert it to unencrypted PKCS\#8 format using the same command.

    **Warning:** On Windows, save key files as UTF-8. If you save or copy a key with PowerShell 5.1 redirection \(`>`\) or `Out-File`, the file is written as UTF-16, and the drivers can't read it.

3.  On your instance, navigate to **All** &gt; **System Definition** &gt; **Certificates**.

4.  Select **New**.

5.  On the Certificate form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |**Name**|Unique name for the certificate, for example, Live Connect JWT certificate.|
    |**Short description**|Brief description, for example, Certificate for Live Connect JWT bearer OAuth.|
    |**Format**|Leave as **PEM**.|
    |**Type**|Leave as **Trust Store Cert**.|
    |**PEM Certificate**|Open `jwt-signing.crt` in a text editor and paste its full contents, including the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines. Paste only the certificate, never the private key.|

    The certificate expires in two years. To be reminded before it expires, keep **Expiration notification** selected and check the users in **Notify on expiration**.

6.  Select **Submit**.

    The certificate appears in the X.509 Certificates list, with the **Valid from** and **Expires** dates read from the certificate.

7.  Navigate to **All** &gt; **System OAuth** &gt; **Inbound Integrations**.

    The Inbound Integrations page opens in Machine Identity Console.

8.  Select **New integration**, and then select **OAuth - JWT bearer grant**.

9.  In the **Details** section of the record form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |**Name**|Unique name for the integration, for example, Live Connect JWT.|
    |**Provider name**|Name of the service provider whose application connects to your instance through the drivers, for example, Microsoft for Power BI.|
    |**Client secret**|Leave the generated value. The drivers must send this secret with their token requests.|
    |**User field**|User field that matches the subject the drivers send. The default is **Email**. If the subject is a user name, such as `odbc.integration`, select **User ID**.|
    |**Enable JTI Verification**|Leave selected, with **JTI claim** set to `jti`. The drivers send a new JTI with every token request.|
    |**JWKS URL \(JSON Web Key Set\)**|Leave blank. This setup verifies the drivers' requests with the certificate record you created.|
    |**Active**|Leave selected.|

    **Note:** Note the **Client ID** and **Client secret** values, which the instance generates. You need them when you configure your Live Connect clients.

10. In the **Auth scope** section, add an auth scope to allow the drivers' tokens to call the Live Connect APIs.

    **Allow access only to APIs in selected scope** is selected by default. With this setting, the integration can access only the APIs listed in its selected auth scopes.

    1.  To create a scope for Live Connect, select **Create auth scope**, enter a name, and select **Save**.

        A dedicated scope avoids changing access for other clients, because editing **Limit authorization to the following APIs** affects all clients that share a scope.

    2.  In the **Auth scope** field, select the scope you created.

    3.  In the **Limit authorization to the following APIs** field, add the API for each driver you use: the JDBC REST API for the JDBC driver and the ODBC egress API for the ODBC driver.

        If the scope doesn't include the API for your driver, every request fails with the error `Access to unscoped api is not allowed`.

11. Select **Save** to create the integration.

    Leave the settings in the **Advanced options \(optional\)** section at their default values. You can add the JWT verifier map only after you save the record.

12. Select the add icon \(**+**\) next to the **JWT verifier map** field to link the integration to your certificate.

    The verifier map identifies which certificate the instance uses to check the driver's requests.

    The JWT verifier map dialog opens.

13. In the dialog, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |**Name**|Unique name for the verifier map, for example, Live Connect JWT verifier.|
    |**Kid**|Leave the generated value. The Kid \(key ID\) identifies this certificate. If the **OAuthJwtKid** \(ODBC\) or **oauthjwtkid** \(JDBC\) property isn't set, the instance tries each certificate mapped to the integration. Set the property to this value only when the instance must use one specific certificate, for example during key rotation.|
    |**Sys certificate**|Certificate record you created earlier, for example, Live Connect JWT certificate.|
    |**Shared key**|Leave blank. This setup uses your certificate instead of a shared key.|

14. To add the verifier map to the integration, select **Save**.

    The verifier map appears in the **JWT verifier map** field.


## Result

Clients configured with the OAuth properties can authenticate to Live Connect using OAuth. Basic authentication remains available for clients that have not been updated. For information about the OAuth properties, see [OAuth connection properties for ODBC and JDBC drivers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/oauth-connection-properties-for-odbc-and-jdbc-drivers.md).

If token requests fail with `400 invalid_grant` and the message `Grant access token to admin is not allowed`, the user that the drivers connect as has the admin role. Set **OAuthJwtSubject** \(ODBC\) or **oauthjwtsubject** \(JDBC\) to a user that doesn't have the admin role.

**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

