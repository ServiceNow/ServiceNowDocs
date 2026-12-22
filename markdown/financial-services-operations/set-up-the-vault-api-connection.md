---
title: Set up the Connection &amp; Credential aliases
description: Configure the Connection &amp; Credential records for Card Data Security. This establishes the primary outbound connection that routes requests from ServiceNow to external APIs via the tokenizer service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-the-vault-api-connection.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
keywords: [set up vault api connection, connection credential records, carddatasecurity servicetoken, carddatasecurity clienttoken, carddatasecurity datatokensigner, vault id, connection url, tokenuri, integration hub connections, credential aliases]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up the Connection &amp; Credential aliases

Configure the Connection &amp; Credential records for Card Data Security. This establishes the primary outbound connection that routes requests from ServiceNow to external APIs via the tokenizer service.

## Before you begin

For Verifi integration, this requires a JWT provider created from the procedure in [Set up a JWT Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-provider.md).

Role required: admin

## About this task

For service token, client token, and data token signer setup, complete this task once for each connection. For the values that differ by connection, see [Connection and credential alias](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **Integration Hub** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Select the Connection &amp; Credential Alias record.

    -   Service token, client token, and data token signer: the alias for your connection.
    -   Verifi integration: **Verifi**.
3.  In Related Links, select **Create New Connection &amp; Credential**.

4.  In the Connections related list, select **New**.

5.  For service token, client token, and data token signer, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Connection name for your connection|
    |**Credential**|Credential for your connection|
    |**Connection URL**|The vault URL from the tokenizer service. Include `https://` and do not add a path. \(To find this value, sign in to the tokenizer service website, select the vault, and then select **About** in the navigation panel.\)|
    |**vault\_id Attribute**|The vault ID of the data vault in the tokenizer service. \(To find this value, sign in to the tokenizer service website, select the vault, and then select **About** in the navigation panel.\)|

    For Verifi integration, enter the following field values.

    |Field|Value|
    |-----|-----|
    |**Name**|Name of the HTTP\(s\) connection|
    |**Connection URL**|The tokenizer service endpoint URL designated for accessing Verifi APIs internally|
    |**Issuer**|The Issuer ID provided by Verifi|
    |**JWT Provider**|The JWT Provider created from the procedure in [Set up a JWT Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-jwt-provider.md)|
    |**API Version**|The API version provided by Verifi, as necessary|

6.  Select **Submit**.


## Result

The Card Data Security connection records are configured.

