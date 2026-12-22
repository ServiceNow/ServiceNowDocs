---
title: Oracle DB authentication method fields
description: Fields that appear on the Oracle Connection form depending on the selected authentication method.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/oracle-db-authentication-method-fields-zcc.html
release: brazil
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [Oracle DB, authentication, personal authentication, zero copy connector, OAuth, Access Token]
breadcrumb: [Connection form fields, Reference, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Oracle DB authentication method fields

Fields that appear on the Oracle Connection form depending on the selected authentication method.

## Authentication method: Username / Password

Select this option to use basic authentication with a database username and password.

|Field|Description|
|-----|-----------|
|Database username|Username associated with the database.|
|Database password|Password associated with the username.|

## Authentication method: OAuth

Oracle DB supports only the Access Token credential type. Select this option if you created a record in the Application Registries \[oauth\_entity\] table with an Oracle DB or IdP service principal for authentication.

This option keeps credentials within the instance and uses the ServiceNow AI Platform OAuth framework for token lifecycle management. For details on creating an OAuth entity profile, see [Use a third-party OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/web-services/t_UseAThirdPartyOAuthProvider.md). When configuring the profile, select **Client Credentials** as the grant type. If your OAuth provider requires scopes, add them on the OAuth Entity Scopes tab. Consult your data source or identity provider documentation for the required scope values.

Select the OAuth entity profile for your Oracle DB or IdP service principal.

Select the OAuth integration type that you want to use:

-   **System**: Use the selected OAuth entity profile for all users of this connection. This is the default option.
-   **Personal**: Require each user to authenticate individually with their own credentials before they can access Oracle DB data through this connection. Select **Get OAuth Token** to open the authentication flow in a new browser tab and sign in.

    **Note:** Each user can view, renew, or revoke their personal access token from the Personal Integrations Dashboard in the Zero Copy Connector Hub. If a user's token expires or is missing, an alert appears when that user tries to access data assets for this connection, with a link to sign in again.


**Parent Topic:**[Connection form fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/connection-form-fields-zcc.md)

**Related topics**  


[Create an Oracle DB connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-oracle-connection-zcc.md)

[Personal authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/personal-auth-zcc.md)

