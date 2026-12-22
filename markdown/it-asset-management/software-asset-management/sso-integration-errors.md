---
title: SSO integration errors and resolutions
description: Resolve common authentication, connection, and license-related errors in SSO integration profiles and scheduled jobs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/sso-integration-errors.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2025-07-14"
reading_time_minutes: 3
keywords: [SSO integration errors, SSO integration profile errors, scheduled job errors, authentication errors, SSO connection errors, SAML errors]
breadcrumb: [Reference, Software Asset Management, IT Asset Management, Asset Management]
---

# SSO integration errors and resolutions

Resolve common authentication, connection, and license-related errors in SSO integration profiles and scheduled jobs.

**Note:** Resolve missing scopes in the vendor's OAuth application and missing roles on the user account. For the scopes and roles that each SSO integration requires, see the Minimal user permissions table in the setup topic for that integration.

<table id="table-sso-integration-errors"><thead><tr><th>

Error

</th><th>

Cause

</th><th>

Resolution

</th></tr></thead><tbody><tr><td>

SAML assertion validation failure

</td><td>

SAML assertion signature is invalid or the signing certificate has expired.

</td><td>

Update the signing certificate in the identity provider and the service provider configuration, and then test the SSO connection.

</td></tr><tr><td>

SSO job fails with an expired OAuth token

</td><td>

Identity provider OAuth application doesn’t issue refresh tokens, so the job can’t authenticate again after the access token expires.

</td><td>

Configure the identity provider OAuth application to issue refresh tokens \(offline access\), and then re-authorize the integration profile.

</td></tr><tr><td>

Directory job times out on the first run

</td><td>

First job run pulls every user and group in the directory, which takes longer for large directories.

</td><td>

Run the job again and let the first full pull finish. Later runs pull only changes and finish faster.

</td></tr><tr><td>

Application count in the identity provider doesn’t match the instance

</td><td>

Directory users and groups jobs haven’t finished, or later delta runs haven’t caught up.

</td><td>

Verify that the directory users and groups jobs completed, and let later delta runs update the count.

</td></tr><tr><td>

Microsoft Entra ID counts disabled users as licensed

</td><td>

Disabling a user in Microsoft Entra ID blocks access but keeps the user’s group and role memberships.

</td><td>

-   Select the **Exclude disabled accounts** option on the Microsoft Entra ID integration profile
-   Set **Assignment required** to **Yes** for the affected applications.

</td></tr><tr><td>

Reclamation candidates aren't updated

</td><td>

Directory users and groups job runs generate SSO reclamation candidates. Reconciliation doesn’t.

</td><td>

Verify that the directory users and groups jobs completed successfully.

</td></tr><tr><td>

Okta authorization fails because a security policy blocks refresh tokens

</td><td>

Okta integration supports only OAuth 2.0 authorization code with refresh tokens. It doesn’t support client credentials with JWT authentication.

</td><td>

Permit the Okta OAuth application to issue refresh tokens. If your policy can’t permit this, use a direct integration for the application where one is available.

</td></tr><tr><td>

Onboarding validation fails for multiple Microsoft tenants

</td><td>

Several tenants share one app registration and client ID, which onboarding validation doesn’t support.

</td><td>

Create a separate app registration and integration profile for each tenant.

</td></tr><tr><td>

License not available after a user is disabled in the identity provider

</td><td>

Without SCIM provisioning, disabling a user blocks sign-in, but the account remains in the SaaS application.

</td><td>

Configure SCIM provisioning for the application, or use a direct integration for the application where one is available.

</td></tr><tr><td>

SSO redirect loop

</td><td>

Service provider and identity provider metadata are mismatched, or the SSO URL is misconfigured.

</td><td>

Verify the SSO URL, entity ID, and metadata on both the identity provider and the service provider.

</td></tr><tr><td>

Integration profile type isn't available

</td><td>

Profile type for the SSO application isn't active.

</td><td>

Activate the profile type for the SSO application.

</td></tr><tr><td>

SSO application is inactive after an upgrade

</td><td>

Dependent applications or plugins were not activated during the upgrade.

</td><td>

Activate the SSO application and its dependencies, and then run the jobs again.

</td></tr><tr><td>

API change or retirement

</td><td>

Vendor changed or retired the API that the integration uses.

</td><td>

Upgrade the SSO application to a version that supports the current vendor API. Check the KB article in the Related information section.

</td></tr></tbody>
</table>**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/references.md)

**Related topics**  


[Generate troubleshooting guidance for SaaS and SSO integrations by using ServiceNow Otto for Software Asset Management \(SAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/troubleshooting-saas-now-assist-sam.md)

[Integrate with SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/saas-sso-integration.md)

[Subscription identifiers for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/subscription-identifiers.md)

[Reclamation rules for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/reclamation-rules.md)

[SaaS integration errors and resolutions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/saas-integration-errors.md)

[KB article: Basic guide to troubleshoot integration profile issues](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2977963)

