---
title: Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions
description: Configure the Microsoft Entra ID app, certificate, and MID Server host that the Mailbox actions use to sign in to Exchange Online with a certificate instead of a user name and password.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.html
release: australia
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 4
breadcrumb: [Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
---

# Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions

Configure the Microsoft Entra ID app, certificate, and MID Server host that the Mailbox actions use to sign in to Exchange Online with a certificate instead of a user name and password.

## Before you begin

-   Make sure that MID Server is setup and configured
-   The MID Server is a Windows MID Server that can reach Exchange Online and is configured to use PowerShell. With certificate-based authentication, ExchangeOnlineManagement \(EXO\) module version 3.7.0 and later are supported.
-   An app registered in Microsoft Entra ID. See [Configure OAuth for Microsoft Exchange Online spoke Graph actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/reg-app-msexch-online.md). You can use the app you registered for the Graph actions, or a separate app.
-   Roles required for the Microsoft Entra ID tasks: Application Administrator to grant consent, and Privileged Role Administrator to assign the directory role.
-   Role required: admin

## About this task

The Mailbox actions use the certificate first. If the certificate isn’t configured or its sign-in fails, they fall back to the Windows credential on the connection. See [\(Optional\) Create a Windows credential as a fallback for the Microsoft Exchange Online Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-cred-ms-exchg-online-mailbox-action.md).

## Procedure

1.  Configure the Microsoft Entra ID app for certificate-based authentication
2.  Create a certificate. On a Windows machine, open Windows PowerShell as an administrator and run:

    ```
    $cert = New-SelfSignedCertificate -Subject "CN=ServiceNow Exchange Online Mailbox" -CertStoreLocation "Cert:\LocalMachine\My" -KeySpec KeyExchange -NotAfter (Get-Date).AddYears(1)
    ```

    Export the certificate to 2 files:

    -   A `.pfx` file, with the private key. You import it on the MID Server host if the certificate isn’t already there.

        ```
        $cert | Export-PfxCertificate -FilePath C:\certs\exo-mailbox.pfx -Password (Get-Credential).Password
        ```

    -   A `.cer` file, with the public key only. You upload it to the app registration in the next step.

        ```
        $cert | Export-Certificate -FilePath C:\certs\exo-mailbox.cer
        ```

    Note the certificate thumbprint \(`$cert.Thumbprint`\). You enter it in the connection record.

    **Note:** The computer where you create the certificate determines whether you must import it on the MID Server host.

    -   If you create the certificate on the MID Server host in `Cert:\LocalMachine\My`, as in the command above, you don't need to import it.
    -   If you create it in `Cert:\CurrentUser\My`, the MID Server actions find it only when that user account runs the MID Server service. Otherwise, import the .pfx file.
    -   If you create it on another machine, import the .pfx file on each MID Server host.
    The `(Get-Credential).Password` command opens a prompt. Enter any user name. Only the password is used, to protect the .pfx file.

3.  In the app registration, open **Certificates &amp; secrets** and upload the `.cer` file.

    **Note:** You must never upload the `.pfx` file.

    \[Omitted image "ms-exchange-online-certs-secrets.png"\] Alt text: Certificates &amp; secrets page showing the uploaded certificate with its thumbprint and expiry date.

4.  Open **API permissions** &gt; **Add a permission** &gt; **APIs my organization uses** &gt; **Office 365 Exchange Online** &gt; **Application permissions**. Select `Exchange.ManageAsApp`, then grant admin consent.

    \[Omitted image "ms-exchange-online-api-permissions.png"\] Alt text: API permissions page showing Exchange.ManageAsApp with admin consent granted.

5.  Assign a directory role to the app. In **Roles &amp; admins**, open **Exchange Administrator**, select **Add assignments**, and select the app.

    Exchange Administrator is recommended. Other supported roles: Global Reader \(read-only\), Compliance Administrator, Security Administrator and Global Administrator \(not recommended\). Any other role fails with "The role assigned to application isn’t supported in this scenario".

    \[Omitted image "ms-exchange-online-add-asignmnts.png"\] Alt text: Exchange Administrator assignments page with the app added.

    For more information, see the Microsoft documentation on [App-only authentication for unattended scripts in Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/app-only-auth-powershell-v2).

6.  Prepare the MID Server host
7.  Only if you created the certificate on another machine, import it with its private key into the local machine store on the MID Server host:

    ```
    Import-PfxCertificate -FilePath C:\certs\exo-mailbox.pfx -CertStoreLocation Cert:\LocalMachine\My -Password (Get-Credential).Password
    ```

    Or import it into `Cert:\CurrentUser\My` of the account that runs the MID Server service. If the certificate was imported or created under another account than the MID Server service account, give the MID Server service account read access to the private key.

8.  Install the ExchangeOnlineManagement module for all users:

    ```
    Install-Module ExchangeOnlineManagement -Scope AllUsers
    ```

    The MID Server runs as a Windows service. A module installed with `-Scope CurrentUser` isn’t visible to it.

9.  Check the setup.

    On the MID Server host, in PowerShell, run:

    ```
    Connect-ExchangeOnline -CertificateThumbPrint "<thumbprint>" -AppId "<Client ID>" -Organization "<tenant domain>"
    Get-Mailbox -ResultSize 5
    Disconnect-ExchangeOnline
    ```

    If the mailboxes are listed, the setup works. Permission and role changes can take a few minutes to apply. This step only checks that the certificate, the permission and the role work; the actions don’t need it.

10. Repeat the MID Server host steps on every MID Server that can run the Mailbox actions.


## Result

The app, certificate and MID Server host are ready. Next, [Create a connection record for the Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-conn-record-ms-exch-online-mailbox.md).

## What to do next

If you're upgrading from an earlier version, your existing Mailbox connections that use a Windows credential \(user name and password\) continue to work. Microsoft no longer supports user name and password sign-in for Exchange Online PowerShell, so switch to certificate-based authentication:

1.  Complete the Microsoft Entra ID and MID Server host steps in this topic
2.  Edit your existing Microsoft Exchange Online MID connection. See [Create a connection record for the Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-conn-record-ms-exch-online-mailbox.md).
3.  Set Client ID, Certificate Thumbprint, and Organization.

Before the certificate expires, renew it. See [Renew the certificate for the Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/renew-cert-ms-exch-online-mailbox.md).

