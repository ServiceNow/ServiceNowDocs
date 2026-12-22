---
title: Manage Tokenizer Resource Configurations
description: The Tokenizer Resource Configurations table contains entries for each endpoint that sends and receives tokenized data. It defines which REST message function Card Data Security uses based on the API path, HTTP method, and target system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/manage-tokenizer-resource-configurations.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [tokenizer resource configurations, tokenizer resource configuration table, rest message function, api endpoint mapping, http method configuration, target system, sn\_data\_sec\_resource\_config, manage tokenizer endpoints, card data security endpoints]
breadcrumb: [Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage Tokenizer Resource Configurations

The Tokenizer Resource Configurations table contains entries for each endpoint that sends and receives tokenized data. It defines which REST message function Card Data Security uses based on the API path, HTTP method, and target system.

Each endpoint entry has an associated REST message function. These REST messages are defined in the REST Message table. See [Set up tokenized REST message record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-rest-message-function.md) for more information.

**Note:** Card Data Security includes REST messages for Visa Resolve Online \(VROL\) and Mastercom.

## Accessing Tokenizer Resource Configurations

To access Tokenizer Resource Configurations, navigate to **All** &gt; **Card Operations** &gt; **Card Data Security** &gt; **Tokenizer Resource Configurations**.

## List of fields

|Field|Description|
|-----|-----------|
|Name|Name of the tokenizer resource configuration record.|
|HTTP method|The HTTP method of the request \(e.g. GET, POST, PUT, PATCH, or DELETE\).|
|Path|Path of the API \(e.g. /mastercom/v6/claims/\{claim-id\}\).|
|Target system|The Third-Party System the method is connecting to \(e.g. Visa Resolve Online \(VROL\), Mastercom\).|
|REST message function|The REST message function, which is defined in the REST message record. See [Set up tokenized REST message record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-a-rest-message-function.md) for more information.|
|Security system|The name of the tokenizer service being used.|

