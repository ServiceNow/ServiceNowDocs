---
title: OAuth connection properties for ODBC and JDBC drivers
description: Set these properties on the ODBC or JDBC driver to connect to Live Connect using OAuth instead of a username and password.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/oauth-connection-properties-for-odbc-and-jdbc-drivers.html
release: australia
product: Web Services
classification: web-services
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [OAuth]
breadcrumb: [Reference, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# OAuth connection properties for ODBC and JDBC drivers

Set these properties on the ODBC or JDBC driver to connect to Live Connect using OAuth instead of a username and password.

## ODBC custom property keys

Add these keys as semicolon-separated key-value pairs along with the existing URL key. For the complete configuration procedure, see [Configure ServiceNow Live Connect ODBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-odbc-driver.md).

|Key|Description|
|---|-----------|
|UseOAuth|Set to true to connect using OAuth instead of a username and password.|
|EnableSnOdbcPassThrough|Set to true. OAuth works only in REST mode. If this key isn't set to true, the driver authenticates with the DSN user name and password and ignores the OAuth keys. Always include this key, however the DSN was created.|
|OAuthClientId|Client ID from the JWT bearer integration on your instance.|
|OAuthClientSecret|Client secret that the JWT bearer integration on your instance generates.|
|OAuthJwtPrivateKeyPath|Path to the private key file that signs the JWT assertion. The key must be an unencrypted PKCS\#8 PEM file.|
|OAuthJwtSubject|User that the driver connects as. The value must match the user field set on the JWT bearer integration, and the user can't have the admin role. If not set, the DSN user name is used.|
|OAuthJwtKid|Optional. Key ID \(kid\) of the JWT verifier map record. It identifies the certificate that the instance uses to verify the driver's signed requests. If not set, the instance tries each certificate mapped to the JWT bearer integration. Set it only when the instance must use one specific certificate, for example during key rotation.|
|OAuthTokenUrl|Optional. Token endpoint URL. Defaults to `https://<instance>.service-now.com/oauth_token.do`.|

If you use OAuth with a driver earlier than v4.2.0, set these keys instead. For the setup on your instance, see [Configure ROPC OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-ropc-oauth-for-live-connect.md).

|Key|Description|
|---|-----------|
|UseOAuth|Set to true to connect using OAuth instead of a username and password.|
|OAuthClientId|Client ID from the ROPC integration on your instance.|
|OAuthClientSecret|Client secret from the ROPC integration on your instance.|
|OAuthRefreshToken|Refresh token used to obtain new access tokens without re-authenticating.|

**Note:** If your client secret contains a semicolon, it conflicts with the semicolon-delimited format of the custom properties string. Regenerate the client secret until it doesn't contain a semicolon.

## JDBC driver properties

Configure these properties in your JDBC client's driver properties list. Set every property as a driver connection property, including **user** and **password** for basic authentication. The driver ignores query parameters in the connection URL.

**Note:** The location of driver properties varies by client application \(for example DBeaver or Tableau\) but follows the standard JDBC specification. Look for Driver Properties, Advanced Properties, or Connection Properties in your client tool.

|Property|Description|
|--------|-----------|
|useoauth|Set to true to connect using OAuth instead of a username and password.|
|oauthclientid|Client ID from the JWT bearer integration on your instance.|
|oauthclientsecret|Client secret that the JWT bearer integration on your instance generates.|
|oauthjwtprivatekeypath|Path to the private key file that signs the JWT assertion. The key must be an unencrypted PKCS\#8 PEM file.|
|oauthjwtsubject|User that the driver connects as. The value must match the user field set on the JWT bearer integration, and the user can't have the admin role. If not set, the driver uses the **user** property.|
|oauthjwtkid|Optional. Key ID \(kid\) of the JWT verifier map record. It identifies the certificate that the instance uses to verify the driver's signed requests. If not set, the instance tries each certificate mapped to the JWT bearer integration. Set it only when the instance must use one specific certificate, for example during key rotation.|
|oauthtokenurl|Optional. Token endpoint URL. Defaults to `https://<instance>.service-now.com/oauth_token.do`.|

If you use OAuth with a driver earlier than v4.2.0, set these properties instead, along with the existing **user** and **password** properties. For the setup on your instance, see [Configure ROPC OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-ropc-oauth-for-live-connect.md).

|Property|Description|
|--------|-----------|
|useoauth|Set to true to connect using OAuth instead of a username and password.|
|oauthclientid|Client ID from the ROPC integration on your instance.|
|oauthclientsecret|Client secret from the ROPC integration on your instance.|
|oauthrefreshtoken|Refresh token used to obtain new access tokens without re-authenticating.|

**Parent Topic:**[Live Connect reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/troubleshooting.md)

