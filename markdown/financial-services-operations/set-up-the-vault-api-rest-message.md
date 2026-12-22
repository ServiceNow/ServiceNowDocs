---
title: Set up the API REST message
description: Configure the API REST message for your integration. This step points outbound REST messages to the correct tokenizer service endpoint.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-the-vault-api-rest-message.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [set up oauth vault api rest message, data security vault api, rest message oauth, tokenuri endpoint, oauth 2.0 authentication, oauth profile, data security rest message, vault api rest message configuration]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up the API REST message

Configure the API REST message for your integration. This step points outbound REST messages to the correct tokenizer service endpoint.

## Before you begin

Role required: admin

For service token, client token, and data token signer, this task requires an OAuth Provider created for Card Data Security. See [Set up an Application Registry](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-an-oauth-provider.md) for more information.

## Procedure

1.  Navigate to **All** &gt; **System Web Services** &gt; **Outbound** &gt; **REST Message**.

2.  Select the REST Message record.

    -   For service token, client token, and data token signer, select **Data Security Vault API**
    -   For Verifi integration, select **Verifi**.
3.  In the **Endpoint** field, update the value.

    -   For service token, client token, and data token signer, enter the Vault URL from the tokenizer sevice.

        **Note:** To find the vault URL, sign in to the tokenizer service website, select the vault, and then select **About** in the navigation panel.

    -   For Verifi integration, enter the tokenizer connection URL configured to route Verifi API calls.
4.  For service token, client token, and data token signer, in the **Authentication** tab, enter the following field values.

<table id="choicetable_lyy_3yy_23c"><thead><tr><th align="left" id="d87688e185">

Field

</th><th align="left" id="d87688e188">

Value

</th></tr></thead><tbody><tr><td id="d87688e194">

**Authentication type**

</td><td>

OAuth 2.0

</td></tr><tr><td id="d87688e203">

**OAuth profile**

</td><td>

The default\_profile for the connection you are configuring:-   Service token: Skyflow Service Token OAuth Entity default\_profile


</td></tr></tbody>
</table>5.  Select **Update**.


## Result

The REST Message record is updated with the correct URL and OAuth profile. It holds the vault request paths. The Service Token alias supplies the sign-in. Server-side document calls use both.

