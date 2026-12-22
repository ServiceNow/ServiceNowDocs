---
title: Set up a JWT key
description: Configure a JWT key to enable secure authentication for Card Data Security. This is used to sign the authentication tokens that ServiceNow sends to external systems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-a-jwt-key.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
keywords: [set up jwt key, jwt key, json web token key, signing keystore, signing key, key id, system oauth jwt keys, card data security jwt, configure jwt key, x509 certificate signing]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a JWT key

Configure a JWT key to enable secure authentication for Card Data Security. This is used to sign the authentication tokens that ServiceNow sends to external systems.

## Before you begin

This task needs the following:

<table id="table_sfc_tyn_kjc"><tbody><tr><td>

Service Token, Client Token, Data Token Signer

</td><td>

-   A certificate created for Card Data Security. See [Create an X.509 Certificate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-an-x-509-certificate.md) for more information.
-   The key alias that was defined when generating the JKS file for Card Data Security. See [Create a JKS file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-a-jks-file.md) for more information.
-   The credentials JSON file obtained from the tokenizer service.

</td></tr><tr><td>

Verifi

</td><td>

See [Set up Verifi integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-oauth-for-card-data-security.md) for a list of required values.

</td></tr></tbody>
</table>Role required: admin

## About this task

For service token, client token, or data token signer, complete this task once for each connection. For the values that differ by connection, see [JWT key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **JWT Keys**.

2.  Select **New**.

3.  For a tokenizer server connection, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|JWT key name for your connection|
    |**Signing Keystore**|Certificate for your connection|
    |**Key ID**|The `keyID` value from the credentials file for your connection|
    |**Signing Algorithm**|RSA 256|
    |**Signing Key**|Password of the JKS file for your connection|

    For a Verifi integration, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Name of the JWT key|
    |**Signing Algorithm**|HMAC256, or the value specified by Verifi at the time of account creation|
    |**Signing Key**|The key alias defined when generating the JKS file|
    |**Key ID**|The `keyID` value from the credentials JSON file|

4.  Select **Submit**.


## Result

A JWT Key record is created.

