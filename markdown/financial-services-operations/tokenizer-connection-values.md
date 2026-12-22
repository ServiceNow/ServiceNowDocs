---
title: Tokenizer service connection values
description: Values that differ for the Service Token, Client Token, and Data Token Signer connections when you set up Card Data Security with a tokenizer service. Values that are the same for all three connections are in each setup task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/tokenizer-connection-values.html
release: brazil
topic_type: reference
last_updated: "2026-11-25"
reading_time_minutes: 2
keywords: [tokenizer connection values, service token values, client token values, data token signer values, card data security record names, jwt claim values, connection credential alias names]
breadcrumb: [Card Data Security Reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Tokenizer service connection values

Values that differ for the Service Token, Client Token, and Data Token Signer connections when you set up Card Data Security with a tokenizer service. Values that are the same for all three connections are in each setup task.

## JKS file

|Value|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Source credential file|`server-credentials.json`|`client-credentials.json`|`client-signing.json`|
|JKS file|`server.jks`|`client.jks`|`signer.jks`|
|Key alias|`skyflow-server`|`skyflow-client`|`skyflow-signer`|

## Certificate

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Name|Skyflow Service Token Certificate|Skyflow Client Token Certificate|Skyflow Data Token Signer Certificate|
|Key store password|Password of `server.jks`|Password of `client.jks`|Password of `signer.jks`|
|Attachment|`server.jks`|`client.jks`|`signer.jks`|

## JWT key

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Name|Skyflow Service Token JWT Key|Skyflow Client Token JWT Key|Skyflow Data Token Signer JWT Key|
|Signing Keystore|Skyflow Service Token Certificate|Skyflow Client Token Certificate|Skyflow Data Token Signer Certificate|
|Key Id|`keyID` from `server-credentials.json`|`keyID` from `client-credentials.json`|`keyID` from `client-signing.json`|
|Signing Key|Password of `server.jks`|Password of `client.jks`|Password of `signer.jks`|

## JWT provider

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Name|Skyflow Service Token JWT Provider|Skyflow Client Token JWT Provider|Skyflow Data Token Signer JWT Provider|
|Signing configuration|Skyflow Service Token JWT Key|Skyflow Client Token JWT Key|Skyflow Data Token Signer JWT Key|
|Standard claim `iss`|`clientID` from `server-credentials.json`|`clientID` from `client-credentials.json`|`clientID` from `client-signing.json`|
|Standard claim `sub`|Service Token|Client Token|Data Token Signer|
|Standard claim `aud`|`tokenURI` from `server-credentials.json`|`tokenURI` from `client-credentials.json`|`tokenURI` from `client-signing.json`|
|Custom claim `key`|`keyID` from `server-credentials.json`|`keyID` from `client-credentials.json`|`keyID` from `client-signing.json`|

## Application Registry and OAuth entity profile

The Data Token Signer connection doesn't have its own Application Registry. It uses an extra OAuth entity profile on the Skyflow CAA OAuth Entity registry.

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Registry name|Skyflow Service Token OAuth Entity|Skyflow CAA OAuth Entity|Skyflow CAA OAuth Entity \(shared with Client Token\)|
|Client ID|`clientID` from `server-credentials.json`|`clientID` from `client-credentials.json`|Not applicable|
|Token URL|`tokenURI` from `server-credentials.json`|`tokenURI` from `client-credentials.json`|Not applicable|
|Registry JWT Provider|Skyflow Service Token JWT Provider|Skyflow Client Token JWT Provider|Not applicable|
|OAuth entity profile|Skyflow Service Token OAuth Entity default\_profile, created automatically|Skyflow CAA OAuth Entity default\_profile, created automatically|Skyflow Data Token Signer Profile, created manually|

## OAuth 2.0 credential

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Name|Skyflow Service Token Credential|Skyflow Client Token Credential|Skyflow Data Token Signer Credential|
|OAuth Entity Profile|Skyflow Service Token OAuth Entity default\_profile|Skyflow CAA OAuth Entity default\_profile|Skyflow Data Token Signer Profile|

## Connection and credential alias

|Field|Service Token|Client Token|Data Token Signer|
|-----|-------------|------------|-----------------|
|Alias|`sn_data_sec.CardDataSecurity_ServiceToken`|`sn_data_sec.CardDataSecurity_ClientToken`|`sn_data_sec.CardDataSecurity_DataTokenSigner`|
|Connection name|Skyflow Service Token Connection|Skyflow Client Token Connection|Skyflow Data Token Signer Connection|
|Credential|Skyflow Service Token Credential|Skyflow Client Token Credential|Skyflow Data Token Signer Credential|

**Parent Topic:**[Card Data Security Reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/card-data-security-reference.md)

