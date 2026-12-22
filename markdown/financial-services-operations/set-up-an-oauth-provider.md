---
title: Set up an Application Registry
description: Configure an OAuth provider to enable secure authentication between ServiceNow and a third-party tokenizer service for Card Data Security. This setup establishes the necessary connection credentials and JWT configuration required for secure data tokenization operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-an-oauth-provider.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
keywords: [set up oauth provider, oauth provider, oauth application registry, jwt bearer, private key jwt, token url, client id, oauthdatasecurityutil, outbound oauth provider, third-party oauth connection]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up an Application Registry

Configure an OAuth provider to enable secure authentication between ServiceNow and a third-party tokenizer service for Card Data Security. This setup establishes the necessary connection credentials and JWT configuration required for secure data tokenization operations.

## Before you begin

This task requires the following:

-   A JWT provider for your connection. See [Set up a JWT Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-provider.md) for more information.
-   The credentials JSON file for your connection.

Role required: admin

## About this task

Create one Application Registry for the Service Token connection and one for the Client Token connection. The Data Token Signer connection doesn't get its own registry. Instead, it uses an extra OAuth entity profile on the Client Token registry. For the values that differ by connection, see [Application Registry and OAuth entity profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **Application Registry**.

2.  For Service Token and Client Token setup, select **New**.

    For Data Token Setup, you will add an extra OAuth entity profile on the Client Token registry. See Step 6.

3.  Select **Connect to a third party OAuth Provider - Outbound**.

4.  Enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Registry name for your connection|
    |**Client ID**|The `clientID` value from the credentials file for your connection|
    |**Client Secret**|&lt;blank&gt;|
    |**OAuth API script**|OAuthDataSecurityUtil|
    |**Default Grant Type**|JWT Bearer|
    |**Send credentials**|As Private Key JWT|
    |**Token URL**|The `tokenURI` value from the credentials file for your connection|
    |**JWT Provider**|JWT provider for your connection|

5.  Select **Save**.

    A default profile is created for the registry.

    **Note:** If the Data Token Signer uses the default profile, it signs with the wrong key and PAN reveals fail with an Invalid Token message.

6.  If you are setting up the Data Token Signer connection, in the **OAuth Entity Profiles** related list of the Client Token registry record, select **New**.

    Enter the following field values:

    |Field|Value|
    |-----|-----|
    |**Name**|Skyflow Data Token Signer Profile|
    |**JWT Provider**|Skyflow Data Token Signer JWT Provider|
    |**Is default**|Not selected|

7.  Select **Update**.


## Result

The Application Registry is created.

