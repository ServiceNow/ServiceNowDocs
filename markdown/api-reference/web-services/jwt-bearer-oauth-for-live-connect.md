---
title: JWT bearer OAuth for Live Connect
description: The Live Connect ODBC and JDBC drivers support OAuth as an authentication method. The JWT \(JSON Web Token\) bearer grant lets them authenticate a user account using a signed token instead of a password.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/jwt-bearer-oauth-for-live-connect.html
release: australia
product: Web Services
classification: web-services
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [OAuth, JWT bearer, Live Connect authentication]
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# JWT bearer OAuth for Live Connect

The Live Connect ODBC and JDBC drivers support OAuth as an authentication method. The JWT \(JSON Web Token\) bearer grant lets them authenticate a user account using a signed token instead of a password.

Basic authentication sends a user name and password with every request. OAuth provides a token-based alternative that doesn't send a password. Configuring OAuth adds it as an available authentication method; it doesn't remove or replace basic authentication.

The Live Connect ODBC and JDBC drivers use the OAuth JWT bearer grant. The driver uses a private key stored on the client machine to request an access token from your instance.

## How the JWT bearer grant works

When the ODBC or JDBC driver connects with OAuth:

1.  The driver signs a token request with the private key on the client machine.
2.  Your instance checks the signature with the matching certificate and finds the user the driver connects as.
3.  The instance returns an access token, which the driver uses for its queries.
4.  Shortly before the token expires, the driver signs a new request. No password or refresh token is involved.

You set this up on both the client machine and your instance. See [Configure JWT bearer OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/enable-oauth-for-live-connect.md).

## OAuth grant types by driver version

In the [ServiceNow Store](https://store.servicenow.com/store), driver v4.2.0 is listed as Live Connect app version 3.0.

|Driver version|OAuth grant type|Setup procedure|
|--------------|----------------|---------------|
|Earlier than v4.2.0|Resource owner password credentials \(ROPC\)|[Configure ROPC OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configure-ropc-oauth-for-live-connect.md)|
|v4.2.0 and later|JWT bearer|[Configure JWT bearer OAuth for Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/enable-oauth-for-live-connect.md)|

If you're not sure which driver version is installed, ask the administrator who installed it. For the ODBC driver, check the installed apps list in Windows Control Panel. For the JDBC driver, the version is in the driver JAR file name. For example, 4.2.0 is the driver version for Live Connect app version 3.0.

**Warning:** If you install driver v4.2.0 or later on a client that uses ROPC, OAuth connections fail until you reconfigure the driver to use the JWT bearer grant. See [Switch Live Connect drivers from ROPC to JWT bearer OAuth](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/switch-from-ropc-to-jwt-oauth.md).

**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

