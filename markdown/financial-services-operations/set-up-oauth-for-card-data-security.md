---
title: Set up OAuth for Card Data Security
description: After you configure your tokenizer service, follow these steps to connect your ServiceNow instance to the tokenizer service. This connection is required to get file metadata and download URLs from files hosted in the tokenizer service vault.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-oauth-for-card-data-security.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [set up oauth card data security, oauth authentication, jwt authentication, json web token, context-aware token, service token, client token, data token signer, carddatasecurity servicetoken, carddatasecurity clienttoken, carddatasecurity datatokensigner, tokenizer service authentication]
breadcrumb: [Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up OAuth for Card Data Security

After you configure your tokenizer service, follow these steps to connect your ServiceNow instance to the tokenizer service. This connection is required to get file metadata and download URLs from files hosted in the tokenizer service vault.

In ServiceNow, you need to configure three connections:

-   Service Token
-   Client Token
-   Data Token Signer

The following table illustrates what you need and what each is used for.

|Tokenizer service accounts|Credential files|ServiceNow connections|Used for|
|--------------------------|----------------|----------------------|--------|
|Server-side account|server-credentials.json|Service Token|Server-side document operations|
|Client-side account|client-credentials.json|Client Token|Browser card and document operations|
|client-signing.json|Data Token Signer|Signing the one-time PAN reveal component|

## Set up the tokenizer service connections

Complete the following tasks in order for each connection: Service Token, Client Token, and Data Token Signer. For the values to enter for each connection, see [Tokenizer service connection values](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

1.  [Create a JKS file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-a-jks-file.md)
2.  [Create an X.509 Certificate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-an-x-509-certificate.md)
3.  [Set up a JWT key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-key.md)
4.  [Set up a JWT Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-provider.md)
5.  [Set up an Application Registry](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-an-oauth-provider.md)

    **Important:** For Data Token Signer, don't create an Application Registry. Add a profile to the Skyflow CAA OAuth Entity registry instead.

6.  [Set up an OAuth 2.0 credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-an-oauth-credential.md)
7.  [Set up the Connection &amp; Credential aliases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-the-vault-api-connection.md)
8.  For Service Token only: [Set up the API REST message](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-the-vault-api-rest-message.md)

After you set up all three connections, see [Test the tokenizer service connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/test-tokenizer-service-connection.md).

## Set up Verifi integration

Prepare the following values before you set up this integration. Obtain these values from your Verifi onboarding documentation or account manager, and from your tokenizer service connection setup procedure.

-   Signing algorithm: typically HMAC256 \(confirm with Verifi\).
-   JWT Signing Key: a unique key provided by Verifi.
-   JWT Expiry Interval: value in seconds, provided by Verifi.
-   Issuer ID: provided by Verifi.
-   API Version: provided by Verifi.
-   Tokenizer service connection URL: URL used to route requests to Verifi's APIs.
-   Tokenizer service API key: provided by the tokenizer service during connection setup.

Perform the following tasks:

1.  [Set up a JWT key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-key.md)
2.  [Set up a JWT Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-provider.md)
3.  [Set up the Connection &amp; Credential aliases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-the-vault-api-connection.md)
4.  [Set up an OAuth 2.0 credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-an-oauth-credential.md)
5.  [Set up the Verifi Connection &amp; Credential Alias](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-verifi-connection-credential-alias.md)
6.  [Set up the API REST message](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-the-vault-api-rest-message.md)

