---
title: Teradata authentication method fields
description: Fields that appear on the New Teradata Connection form depending on the selected authentication method and OAuth credential type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/teradata-authentication-method-fields-zcc.html
release: brazil
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
keywords: [Teradata, authentication, personal authentication, zero copy connector, OAuth, Access Token]
breadcrumb: [Connection form fields, Reference, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Teradata authentication method fields

Fields that appear on the New Teradata Connection form depending on the selected authentication method and OAuth credential type.

## Authentication method: Basic Authentication

Select this option to use basic authentication with a database username and password.

|Field|Description|
|-----|-----------|
|Database username|Username associated with the database.|
|Database password|Password associated with the username.|

## Authentication method: OAuth

Select this option to use OAuth authentication, then select the OAuth credential type. Teradata supports both secret-based and JWT authentication methods, both of which fall under OAuth.

## OAuth credential type: Teradata Service Principal

Select this option to use a Teradata service principal for secret-based authentication.

|Field|Description|
|-----|-----------|
|Client id|Client ID issued by Teradata for authentication.|
|Client Secret|Secret key associated with the client ID.|

## OAuth credential type: Bearer Token

Select this option to use JWT-based authentication with a private key and JWS certificate.

|Field|Description|
|-----|-----------|
|Private Key|Private key for JWT authentication. Upload the private key file by selecting **Attach Private Key**, or copy and paste the contents of the key file.|
|JWS Certificate|JWS certificate for JWT authentication. Upload the certificate file by selecting **Attach JWS Certificate**, or copy and paste the contents of the certificate file.|
|Client Id|Client ID associated with the Teradata application.|

## OAuth credential type: Access Token

Select this option if you created a record in the Application Registries \[oauth\_entity\] table with a Teradata or IdP service principal for authentication.

This option keeps credentials within the instance and uses the ServiceNow AI Platform OAuth framework for token lifecycle management. For details on creating an OAuth entity profile, see [Use a third-party OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/web-services/t_UseAThirdPartyOAuthProvider.md). When configuring the profile, select **Client Credentials** as the grant type. If your OAuth provider requires scopes, add them on the OAuth Entity Scopes tab. Consult your data source or identity provider documentation for the required scope values.

Select the OAuth entity profile for your Teradata or IdP service principal.

Select the OAuth integration type that you want to use:

-   **System**: Use the selected OAuth entity profile for all users of this connection. This is the default option.
-   **Personal**: Require each user to authenticate individually with their own credentials before they can access Teradata data through this connection. Select **Get OAuth Token** to open the authentication flow in a new browser tab and sign in.

    **Note:** Each user can view, renew, or revoke their personal access token from the Personal Integrations Dashboard in the Zero Copy Connector Hub. If a user's token expires or is missing, an alert appears when that user tries to access data assets for this connection, with a link to sign in again.


**Parent Topic:**[Connection form fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/connection-form-fields-zcc.md)

**Related topics**  


[Create a Teradata connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-teradata-connection.md)

[Personal authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/personal-auth-zcc.md)

