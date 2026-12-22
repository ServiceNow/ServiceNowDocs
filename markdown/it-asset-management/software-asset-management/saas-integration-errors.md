---
title: SaaS integration errors and resolutions
description: Resolve common authentication, connection, job, and vendor service errors in SaaS integration profiles and scheduled jobs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/saas-integration-errors.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-10-27"
reading_time_minutes: 5
keywords: [SaaS integration errors, integration profile errors, scheduled job errors, authentication errors, connection errors]
breadcrumb: [Reference, Software Asset Management, IT Asset Management, Asset Management]
---

# SaaS integration errors and resolutions

Resolve common authentication, connection, job, and vendor service errors in SaaS integration profiles and scheduled jobs.

**Note:** Resolve missing scopes in the vendor's OAuth application and missing roles on the user account. For the scopes and roles that each SaaS integration requires, see the Minimal user permissions table in the setup topic for that integration.

<table id="table-saas-integration-errors"><thead><tr><th>

Error

</th><th>

Cause

</th><th>

Resolution

</th></tr></thead><tbody><tr class="sub-head"><td class="sub-head" colspan="3">

Authentication errors

</td></tr><tr><td>

401 Unauthorized

</td><td>

Access token is invalid or expired, or the authorization header is malformed.

</td><td>

-   Verify that the access token is valid and not expired.
-   Re-authorize the integration profile and run the connection test again.

</td></tr><tr><td>

401 Unauthorized — invalid username or password

</td><td>

Client ID, client secret, or API token in the connection and credential record is incorrect or expired.

</td><td>

Correct the values in the connection and credential record, and then re-authorize the integration profile.

</td></tr><tr><td>

403 Forbidden — invalid scope

</td><td>

OAuth application registered with the vendor is missing a required scope.

</td><td>

Add the required scope to the OAuth application in the vendor's admin console, and then re-authorize the integration profile.

</td></tr><tr><td>

403 Forbidden — missing role

</td><td>

User account that authorized the connection doesn't have the required API role or privilege.

</td><td>

Assign the required role to the user account in the vendor's admin console and run the connection test again.

</td></tr><tr><td>

Expired or invalid token

</td><td>

Access token or refresh token is no longer valid.

</td><td>

Re-authorize the integration profile. If the token expires repeatedly, verify the refresh token settings in the vendor's OAuth application.

</td></tr><tr><td>

Connection validation failure

</td><td>

Client ID, client secret, token URL, or refresh URL doesn't match the vendor's OAuth application.

</td><td>

Update the connection and credential record so that the values match the vendor's OAuth application exactly.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="3">

Connection and configuration errors

</td></tr><tr><td>

404 Not Found — organization ID missing

</td><td>

Organization or tenant ID on the integration profile is missing or incorrect. Cloning of an instance might result in the loss of Identifiers.

</td><td>

Copy the organization ID from the vendor's admin console and enter it on the integration profile.

</td></tr><tr><td>

Invalid connection URL or wrong instance pinged

</td><td>

Connection URL is malformed, points to the wrong region, or points to a test organization.

</td><td>

-   Correct the connection URL so that it matches the API base URL in the vendor's documentation.
-   Verify the instance.

</td></tr><tr><td>

Redirect URL doesn't match

</td><td>

Redirect or Callback URL in the vendor's OAuth application doesn't match your instance.

</td><td>

Set the callback URL in the vendor's OAuth application to `https://<instance-name>.service-now.com/oauth_redirect.do`.

</td></tr><tr><td>

OAuth 2.0 isn't available as an authentication type

</td><td>

OAuth 2.0 plugin \(com.snc.platform.security.oauth\) isn't active.

</td><td>

Verify that the OAuth 2.0 plugin is active on your instance.

</td></tr><tr><td>

Integration profile type isn't available

</td><td>

Profile type for the SaaS application isn't active.

</td><td>

Activate the profile type for the SaaS application.

</td></tr><tr><td>

Job runs in the wrong application scope

</td><td>

Integration profile exists in the wrong application scope.

</td><td>

Create the integration profile again in the correct application scope.

</td></tr><tr><td>

Requests from IP addresses are blocked

</td><td>

Vendor's IP allow list blocks requests from the instance or MID Server.

</td><td>

Add the instance and MID Server IP addresses to the allow list in the vendor's security settings.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="3">

Job and data errors

</td></tr><tr><td>

Scheduled job fails

</td><td>

Authentication, connection, or configuration error during the job run.

</td><td>

-   Check the error message in the samp\_job\_log record and match it to the authentication or connection errors.
-   Verify that the plugin and spoke are on a version compatible with the instance release.

</td></tr><tr><td>

Connection test passes but scheduled job fails

</td><td>

Download or usage subflow encounters an API or data error during the job run.

</td><td>

Check the job log for a missing organization ID, a rate limit, or a change to the vendor API.

</td></tr><tr><td>

Job succeeds but no usage data appears

</td><td>

Usage data from the vendor is aggregated overnight, or the account has no users in scope.

</td><td>

Wait for approximately 24 hours and run the job again. Verify that the account can view users in the vendor's admin console.

</td></tr><tr><td>

No outbound API calls observed

</td><td>

A flow error is preventing the API call from triggering.

</td><td>

Check the recent execution in the sys\_flow\_context table for errors or exceptions. Verify that the correct flows are referenced on the profile.

</td></tr><tr><td>

Subscription data isn't populated

</td><td>

Job didn't complete, or the account can't view subscriptions.

</td><td>

Run the download job again. Verify the scopes and permissions, and also verify that subscriptions are visible to the account in the vendor's admin console.

</td></tr><tr><td>

Reclamation rule isn't created

</td><td>

Subscription download job failed, so no subscription data is available.

</td><td>

Resolve the subscription download job error, and then run the job again.

</td></tr><tr><td>

Software model is empty on a subscription

</td><td>

Subscription identifier isn't recognized in the Content Library.

</td><td>

Run the content update and the subscription download job again. If the identifier is still unrecognized, map it to a software model or submit a content request. For more details on submitting a content request, see [IT Asset Management content request process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/content-request-itam.md).

</td></tr><tr><td>

Scheduled job is missing after an upgrade

</td><td>

Job was replaced or set to inactive during the upgrade.

</td><td>

Verify that the current job exists and is active, and then run it manually.

</td></tr><tr><td>

SaaS application is inactive after an upgrade

</td><td>

Dependent applications or plugins weren't activated during the upgrade.

</td><td>

Activate the SaaS License Management application and its dependencies, and then run the jobs again.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="3">

Vendor service errors

</td></tr><tr><td>

429 Too Many Requests

</td><td>

Vendor API received too many requests in a short time.

</td><td>

Run the job again later. Avoid scheduling jobs for the same profile at overlapping times.

</td></tr><tr><td>

500 Internal Server Error or 504 Gateway Timeout

</td><td>

Vendor API is temporarily unavailable.

</td><td>

Run the job again after a short interval. If the error persists, check the vendor's service status and contact ServiceNow support with the job log.

</td></tr><tr><td>

API change or retirement

</td><td>

Vendor changed or retired the API that the integration uses.

</td><td>

Upgrade the SaaS License Management application to a version that supports the current vendor API. Check the KB article in the Related information section.

</td></tr></tbody>
</table>**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/references.md)

**Related topics**  


[Generate troubleshooting guidance for SaaS and SSO integrations by using ServiceNow Otto for Software Asset Management \(SAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/troubleshooting-saas-now-assist-sam.md)

[Integrate with SaaS applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/create-integration-profile.md)

[Subscription identifiers for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/subscription-identifiers.md)

[KB article: Basic guide to troubleshoot integration profile issues](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2977963)

