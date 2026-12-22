---
title: Test the tokenizer service connection
description: Verify that your ServiceNow instance connects to the tokenizer service so that you can confirm agents can reveal PANs and view dispute documents before you go live.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/test-tokenizer-service-connection.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 3
keywords: [test tokenizer service connection, test card data security, verify oauth configuration, get oauth token, test pan reveal, test document access, outbound http requests, service token, client token, data token signer]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Test the tokenizer service connection

Verify that your ServiceNow instance connects to the tokenizer service so that you can confirm agents can reveal PANs and view dispute documents before you go live.

## Before you begin

Before you test, complete the following:

-   Set up the Service Token, Client Token, and Data Token Signer connections. See [Set up OAuth for Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-oauth-for-card-data-security.md).
-   Identify a dispute task whose transaction has a payment card with a token from your tokenizer service vault.

Role required: admin

## About this task

Each test exercises one or more of the three connections. The OAuth token test checks the Service Token connection. The PAN reveal test checks the Client Token and Data Token Signer connections. The document test checks the Service Token connection for the document list and the Client Token connection for opening a document.

## Procedure

1.  Verify that the OAuth configuration for Card Data Security is complete.

    For the expected record names and values, see [Tokenizer service connection values](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

    1.  Verify that there are three certificates, three JWT keys, three JWT providers, and three OAuth 2.0 credentials, one of each for the Service Token, Client Token, and Data Token Signer connections.

    2.  Verify that there are two Application Registries: Skyflow Service Token OAuth Entity and Skyflow CAA OAuth Entity.

    3.  Verify that the Skyflow CAA OAuth Entity Application Registry has one extra OAuth entity profile named Skyflow Data Token Signer Profile.

    4.  Verify that the Skyflow Data Token Signer Credential uses the Skyflow Data Token Signer Profile OAuth entity profile.

        **Note:** If the Data Token Signer credential uses a default profile, it signs with the wrong key and every PAN reveal fails with an `Invalid Token` error.

    5.  Verify that the Key Id of each JWT key matches the `keyID` value in its own credential file.

    6.  Verify that each connection and credential alias uses the correct credential.

2.  Test the Service Token credential.

    1.  Navigate to **All** &gt; **Integration Hub** &gt; **Connections &amp; Credentials** &gt; **Credentials**.

    2.  Open the Skyflow Service Token Credential record.

    3.  Under Related Links, select **Get OAuth Token**.

        **Note:** Do not select **Get OAuth Token** for the Client Token or Data Token Signer credentials. For those credentials, a "tokens are not available" message is expected.

        The message `OAuth token flow completed successfully` appears.

3.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

4.  Open the dispute task that you identified for testing.

5.  Select the **Dispute Workspace** tab.

    Use the **Dispute Workspace** tab of the dispute task, not the dispute case page.

    The Card details section shows a masked card number and an eye icon.

6.  Test the PAN reveal.

    1.  In the Card details section, select the eye icon.

        The full card number appears.

    2.  Select the eye icon to mask the card number.

    3.  Select the eye icon to reveal the card number again.

        The full card number appears again.

7.  Test document access.

    1.  In the Attachments section, select the **Merchant** tab.

        The number of listed documents matches the count on the tab, such as Merchant \(3\).

    2.  Select a document.

        The document opens in the viewer.

8.  Navigate to **All** &gt; **System Logs** &gt; **Outbound HTTP Requests**.

9.  Filter the list for requests to the tokenizer service, such as requests whose URL contains `skyflow`.

    **Tip:** While the dispute workspace loads, the system log can record the errors `Vault API alias sys ID is required` and `External document ID is required`. You can ignore these errors.

    All requests return status 200, and no requests return status 401.


## Result

Your instance authenticates with the tokenizer service, reveals PANs, and retrieves documents from the vault.

## What to do next

After all tests pass, delete the local JKS files and downloaded copies of the credential files. Keep the credential files and JKS passwords only in your secret manager.

**Warning:** Do not delete `client-signing.json` from your secret manager. You can download this file only once from the tokenizer service.

