---
title: Card Data Security configuration
description: Plan and configure your implementation of Card Data Security by following the tasks listed in this configuration overview.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/configuring-card-data-security.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [configure card data security, card data security setup steps, install card data security, provision tokenizer service, card vault setup, set up oauth card data security, tokenizer route configuration, tokenizer resource configurations, card data security configuration checklist, set up connections card data security]
breadcrumb: [Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Card Data Security configuration

Plan and configure your implementation of Card Data Security by following the tasks listed in this configuration overview.

## How it works

To set up Card Data Security, you need to do the following:

-   Create a server-side account in the tokenizer service for server-side document operations.
-   Create a client-side account in the tokenizer service for browser card and document operations, and for signing the one-time PAN reveal.
-   Use credential files to set up ServiceNow connections for each of these \(3 in total\).

The following table illustrates what you need and what each is used for.

|Tokenizer service accounts|Credential files|ServiceNow connections|Used for|
|--------------------------|----------------|----------------------|--------|
|Server-side account|server-credentials.json|ServiceToken|Server-side document operations|
|Client-side account|client-credentials.json|ClientToken|Browser card and document operations|
|client-signing.json|DataTokenSigner|Signing the one-time PAN reveal component|

## Configuration overview

Refer to the following steps to set up and configure Card Data Security.

<table id="table_gsz_1jw_33c"><thead><tr><th>

Step

</th><th>

Description

</th><th>

Where to perform

</th></tr></thead><tbody><tr><td>

[Provision our tokenizer service and complete the onboarding procedure](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2830577)

</td><td>

Ensure that you have provisioned our tokenizer service and that you have completed the onboarding procedure. Tokenizer service accounts are hosted on multi-tenant shared infrastructure, isolated by account and vault boundaries.

 For more information, contact your ServiceNow account representative.

</td><td>

Tokenizer service

</td></tr><tr><td>

[Create tokenizer service vault](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2830577)

</td><td>

Set up the vault by uploading the schema file in our tokenizer service. This creates the tables that will contain the PCI data from Third-Party Systems.

</td><td>

Tokenizer service

</td></tr><tr><td>

[Set up connections, roles, and service accounts in the tokenizer service](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2830577)

</td><td>

Set up the connections, roles, and service accounts to enable communication between your ServiceNow instance, the tokenizer service, and the Third-Party System.

</td><td>

Tokenizer service

</td></tr><tr><td>

[Visa dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-visa-disputes.md)

 [Mastercard dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-mastercard-disputes.md)

</td><td>

Install and set up integrations to the Third-Party Systems \(such as Financial Services Operations Integration with Visa, and Financial Services Operations Integration with Mastercard\). Card Data Security requires these integrations to function correctly.

</td><td>

ServiceNow

</td></tr><tr><td>

[Install Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-card-data-security.md)

</td><td>

Install Card Data Security \(sn\_data\_sec\) from the ServiceNow Store.

</td><td>

ServiceNow

</td></tr><tr><td>

[Set up OAuth for Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-oauth-for-card-data-security.md)

</td><td>

For OAuth authentication, follow these steps to set up connectivity with your ServiceNow instance. These connections are required to get file metadata and download URLs from files hosted in the tokenizer service vault.

**Note:** You must set up OAuth to use the Card Data Security container components, including the [PAN reveal components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/reveal-a-pan-using-card-data-security.md) and the [file viewing component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

</td><td>

ServiceNow

</td></tr><tr><td>

[Set up tokenized HTTP connection &amp; credential aliases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-a-new-tokenizer-route.md)

</td><td>

For API authentication, define the connection and credentials in ServiceNow to communicate to the Third-Party System via our tokenizer service.

</td><td>

ServiceNow

</td></tr><tr><td>

[Manage Tokenizer Resource Configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/manage-tokenizer-resource-configurations.md)

</td><td>

Review the entries for each endpoint that sends and receives tokenized data.

</td><td>

ServiceNow

</td></tr><tr><td>

[Customize your card disputes workflow with the Card Data Security container](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/card-data-security-component.md)

</td><td>

Card Data Security includes a [PAN reveal component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/reveal-a-pan-using-card-data-security.md) and a [document viewing component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

 To make changes, you can modify the preconfigured Card Data Security components using UI Builder.

</td><td>

ServiceNow

</td></tr></tbody>
</table>