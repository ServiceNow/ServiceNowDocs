---
title: Set up a JWT Provider
description: Configure a JWT Provider to enable secure token-based authentication for Card Data Security by setting up signing configurations and claim values. This provider generates JSON Web Tokens that authenticate requests to the tokenizer service using credentials from your tokenizer service JSON file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-a-jwt-provider.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
keywords: [set up jwt provider, jwt provider, json web token provider, signing configuration, standard claims, custom claims, claim value, tokenuri, clientid, jwt bearer token, configure jwt provider]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a JWT Provider

Configure a JWT Provider to enable secure token-based authentication for Card Data Security by setting up signing configurations and claim values. This provider generates JSON Web Tokens that authenticate requests to the tokenizer service using credentials from your tokenizer service JSON file.

## Before you begin

Role required: admin

This task needs the following:

<table id="table_sfc_tyn_kjc"><tbody><tr><td>

Service Token, Client Token, Data Token Signer

</td><td>

-   A JWT key for your connection. See [Set up a JWT key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-key.md) for more information.
-   The credentials JSON file from the tokenizer service for your connection.

</td></tr><tr><td>

Verifi

</td><td>

A JWT key created for Card Data Security. See [Set up a JWT key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-key.md) for more information.See [Set up Verifi integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-oauth-for-card-data-security.md) for a list of required values.

</td></tr></tbody>
</table>## About this task

For service token, client token, or data token signer, complete this task once for each connection. For the values that differ by connection, see [JWT provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **JWT Providers**.

2.  Select **New**.

3.  For service token, client token, or data token signer, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|JWT provider name for your connection|
    |**Expiry interval \(sec\)**|60|
    |**Signing configuration**|JWT key for your connection|

    For a Verifi integration, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Name of the JWT provider|
    |**Expiry interval**|Token expiry duration in seconds, as provided by Verifi|
    |**Signing configuration**|The Verifi JWT key created for Card Data Security|

4.  Select **Save**.

5.  Do the following in the **Standard Claims** related list.

<table id="choicetable_cxk_mzn_kjc"><tbody><tr><td id="d83093e323">

**Service Token, Client Token, Data Token Signer**

</td><td>

In the `iss` record, set **Claim Value** to the `clientID` value from the credentials file for your connection, and set **Claim Value Type** to string.

 In the `aud` record, set **Claim Value** to the `tokenURI` value from the credentials file for your connection, and set **Claim Value Type** to string.

 In the `sub` record, set **Claim Value** to the name of your connection, and set **Claim Value Type** to string.

</td></tr><tr><td id="d83093e374">

**Verifi**

</td><td>

In the `iss` record, update the value to the Issuer ID provided by Verifi.

</td></tr></tbody>
</table>6.  For service token, client token, or data token signer, insert a new row in the **Custom Claims** related list and enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Claim Name**|key|
    |**Claim Value Type**|string|
    |**Claim Value**|The `keyID` value from the credentials file for your connection|

7.  Select **Update**.


## Result

A JWT provider record is created with updated claim values.

