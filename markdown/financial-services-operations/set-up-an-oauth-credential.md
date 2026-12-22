---
title: Set up an OAuth 2.0 credential
description: Create a credential to enable secure authentication for Card Data Security integrations. This credential authenticates your ServiceNow instance with the tokenizer service gateway.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-an-oauth-credential.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
keywords: [set up oauth credential, oauth 2.0 credentials, create oauth credential, integration hub credentials, oauth entity profile, card data security oauth credential, authenticated connections]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up an OAuth 2.0 credential

Create a credential to enable secure authentication for Card Data Security integrations. This credential authenticates your ServiceNow instance with the tokenizer service gateway.

## Before you begin

For service token, client token, and data token signer setup, this task requires an Application Registry created for Card Data Security. See [Set up an Application Registry](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-an-oauth-provider.md) for more information.

For Verifi integration, this task requires the unique API key provided by the tokenizer service during connection setup.

Role required: admin

## About this task

For service token, client token, and data token signer setup, complete this task once for each connection. For the values that differ by connection, see [OAuth 2.0 credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **Integration Hub** &gt; **Connections &amp; Credentials** &gt; **Credentials**.

2.  Select **New**.

3.  Select the credential type.

    -   For service token, client token, and data token signer, select **OAuth 2.0 Credentials**.
    -   For Verifi integration, select **API Key Credentials**.
4.  For service token, client token, and data token signer, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Credential name for your connection|
    |**OAuth Entity Profile**|OAuth entity profile for your connection|

    For Verifi integration, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**API Key**|&lt;The unique API key provided by the tokenizer service during connection setup&gt;|

5.  Select **Submit**.

6.  If you are configuring the Service Token, select **Get OAuth Token** in Related Links to confirm that the OAuth token flow works successfully.

    **Note:** Do not select **Get OAuth Token** for Client Token or Data Token Signer credentials; it will return a "tokens are not available" message.


## Result

The credential record is created.

